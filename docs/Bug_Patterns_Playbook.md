# Bug Patterns Playbook

This document has two parts. **Part 1** abstracts three bug *shapes* found and fixed
in this repo (a Linux out-of-tree WiFi driver, `rtl8852cu`) into transferable
patterns — if you are an AI or a person auditing an *unfamiliar* codebase, that part
is written to be useful there too, not just here. **Part 2** is a plain changelog of
everything else this collaboration committed that isn't a general pattern — included
for completeness, not because it generalizes.

If you only care about hunting for bugs elsewhere, read Part 1 and skip Part 2.

---

# Part 1: Transferable patterns

Two of the three are null-pointer-dereference shapes; the third is about verifying
bulk automated code transformations. All three share a common trait: they produce
code that **compiles cleanly and passes a casual review**, and only fail at runtime
under a specific condition that's easy to not think to test. That's what makes them
worth documenting — a linter or a compiler will not catch any of them.

## Pattern A: Async-dispatch-vs-teardown race

**Shape:** a pointer field inside a long-lived context struct is legitimately set to
`NULL` (or freed) by some "teardown" function — call it `end()`, `abort()`,
`deinit()`, `reset()`, `stop()`. Elsewhere, a *different* function dereferences that
same field without checking it — and that function is not called synchronously from
the same logical operation as the teardown, but is invoked **asynchronously**: from
a message handler, a timer callback, a completion callback, or anything dispatched
through a queue rather than a direct call stack.

The bug window: something gets queued or scheduled *while the field is still valid*.
Before it is actually handled, the teardown function runs and nulls the field. The
handler has no way to know this happened in between unless it explicitly re-checks —
and in a codebase with its own hand-rolled dispatch engine (not a heavily-hardened
third-party framework), that re-check is easy to forget in exactly one call site out
of several.

**Why it's worth grep-hunting rather than just code-reading:** once you find one
instance, the *same field* almost always has more than one unguarded dereference
site, because one teardown function typically has several async consumers. In this
repo, finding the first instance (`sctrl->scan_ch` in `phl/phl_cmd_scan.c`) led
directly to finding two more unguarded sites for the *same field* in the *same
file*, and then, by repeating the exact same search on a structurally similar field
in a sibling file, six more sites in `phl/phl_cmd_dispatch_engine.c`.

### Worked example 1: `sctrl->scan_ch`

`phl/phl_cmd_scan.c` — `sctrl->scan_ch` is nulled by `_cmd_scan_end()` and
`_cmd_scan_req_deinit()` during scan abort/teardown. `MSG_EVT_LISTEN_STATE_EXPIRE`
and `MSG_EVT_SWCH_DONE` are handled asynchronously via `phl_disp_eng_send_msg()` — a
message queued before teardown can still be dispatched after `scan_ch` went NULL.

The file's own author had *already documented* this hazard in one place but not
propagated the guard everywhere:

```c
/* For the first time, param->scan_ch would be NULL */
/* Current channel scan_mode */
if (sctrl->scan_ch && sctrl->scan_ch->scan_mode == BACKOP_MODE) {
    tx_pause = false;
}
```

...while a sibling function, reached via the async path, dereferenced the same field
unguarded:

```c
// before
scan_ch->pass_t = phl_get_passing_time_ms(scan_ch->start_t);
```
```c
// after
if (!scan_ch) {
    PHL_ERR("%s :: scan_ch is NULL !\n", __func__);
    return false;
}
scan_ch->pass_t = phl_get_passing_time_ms(scan_ch->start_t);
```

Two more sites in the same file, same field, same fix shape:

```c
// MSG_EVT_LISTEN_STATE_EXPIRE handler, passive branch
- if (phl_cmd_chk_ext_act_scan(param, sctrl_idx)) {
+ if (sctrl->scan_ch && phl_cmd_chk_ext_act_scan(param, sctrl_idx)) {
```
```c
// MSG_EVT_SWCH_DONE handler
- PHL_INFO("\tMSG_EVT_SWCH_DONE :: duration=%d\n", sctrl->scan_ch->duration);
+ if (sctrl->scan_ch)
+     PHL_INFO("\tMSG_EVT_SWCH_DONE :: duration=%d\n", sctrl->scan_ch->duration);
```

### Worked example 2: `disp_eng->dispatcher[i]`

Same shape, different object, in `phl/phl_cmd_dispatch_engine.c`. Per-slot pointers
in an array are nulled one at a time during teardown, and 4 functions in the file
already guarded it:

```c
if (disp_eng->dispatcher[i] == NULL)
    continue;
```

...but 6 others didn't, including the lookup function used by nearly every public
API in the file:

```c
// before
(*dispr) = disp_eng->dispatcher[band_idx];
return RTW_PHL_STATUS_SUCCESS;
```
```c
// after
if (disp_eng->dispatcher[band_idx] == NULL)
    return RTW_PHL_STATUS_FAILURE;
(*dispr) = disp_eng->dispatcher[band_idx];
return RTW_PHL_STATUS_SUCCESS;
```

The fix in every case mirrors a guard idiom the *same file* already used somewhere
else for the *same field* — no new style invented, just propagated.

## Pattern B: newly-reachable dead code exposes a latent NULL-return gap

**Shape:** a lookup/accessor function has always been able to return `NULL` on a
miss (e.g. "no interface matches this address," "no entry found for this key") — and
some caller has always failed to check for it. This was never a live bug, because
the code path that hits the miss case was never actually exercised: it was gated
behind a feature flag, an `#ifdef`, or a mode that was off, uncompiled, or unused in
practice. The bug activates the moment that gate opens — a new feature is enabled, a
config flag flips, a previously-decorative code path starts actually running — and
the NULL-return case that was always theoretically possible becomes real.

**Why this one is easy to miss in review:** the diff that introduces the bug is often
just the feature-flag flip itself, or an unrelated small addition — the actually-
broken code was written and merged long before, and passed review because "it
compiles and the tests didn't hit that path." A reviewer of the flag-flipping commit
has no reason to suspect a function three call-levels away that they didn't touch.

### Worked example: `adapter_link`

In this repo, `CONFIG_WIFI_MONITOR` was newly enabled. That turned on a code path
where a received frame doesn't match any known interface (`rtw_get_iface_by_macddr()`
returns NULL for sniffed monitor-mode frames — there's no "owning" interface for a
frame you're just observing), which had never been exercised while monitor mode was
compiled out. Two functions dereferenced the resulting NULL `adapter_link` without a
check:

```c
// core/rtw_wlan_util.c — after
void rtw_get_oper_chdef(...)
{
    if (!adapter->phl_role || !adapter_link)
        return;
    ...
}
```
```c
// core/monitor/rtw_radiotap.c — after
if (padapter_link) {
    /* fields that depend on padapter_link only accessed inside this guard */
}
```

**How to hunt for this pattern specifically:** when a repo's history shows a feature
flag, `#ifdef`, or config option being newly turned on (check recent commits/PRs for
exactly this), treat every function reachable *only* from that newly-live path as
suspect, even if the function itself wasn't touched in the enabling commit.
Specifically check every value returned by a lookup/accessor function called from
that path for a NULL-check at each call site — lookup functions that "shouldn't
normally fail" are exactly the ones nobody checks.

## Pattern C: a bulk automated transform that compiles clean but changes behavior

**Shape:** applies whenever a mechanical, automated rewrite touches many files at
once — a codemod, a search-and-replace script, an LLM-driven bulk edit, a linter
autofix, a macro-expansion or preprocessor-conditional simplification. The rewrite
tool's own self-check is usually "does the output still parse / compile / pass a
structural validator (balanced braces, balanced `#if`/`#endif`)." That check proves
the output is *valid*, never that it's *behaviorally equivalent* to the input — and
for anything whose meaning depends on more than surface syntax (preprocessor
conditionals, macro expansion, generated code, operator precedence assumptions), a
tool can produce perfectly valid, silently wrong output.

### Worked example: dropping pre-6.0 kernel-compat conditionals

A script collapsed dead `LINUX_VERSION_CODE`/config-version preprocessor branches
across ~56 files (~868 sites) once this project's minimum supported kernel moved
past various historical version checks (e.g. code that only ever ran on kernels
older than the new floor gets deleted, and the wrapping `#if` collapses).

**First attempt** shipped after passing structural validation (balanced directive
nesting) and looking correct on manual spot-checks — and compiled with 0 errors.
It broke the driver on real hardware: the USB device still enumerated (`lsusb` saw
it), but no `wlan*` interface ever appeared, `dmesg` was empty, and the DKMS build
itself reported no errors. **A completely silent failure** — not a crash, not a
build diagnostic, just wrong behavior that satisfied the compiler fine. Reverted
once the regression was found.

**Root cause**, found on the second attempt: the script's expression parser only
understood relational operators (`>=`, `<`, etc.) as part of a special-cased
`LINUX_VERSION_CODE ... KERNEL_VERSION(...)` text pattern. Any *other* bare
relational comparison ANDed alongside one — e.g.
`#if (LINUX_VERSION_CODE >= KERNEL_VERSION(3,0,0)) && (CONFIG_IFACE_NUMBER >= 2)` —
had its second clause's tokens silently dropped by the generic tokenizer, collapsing
the whole thing to `#if CONFIG_IFACE_NUMBER` (a truthy/existence check) instead of
`#if CONFIG_IFACE_NUMBER >= 2`. With a single-interface build, that flipped a
`wiphy` capability field from correctly-unset to incorrectly-set — almost certainly
why `cfg80211` refused to register the interface. Valid C. Wrong semantics. No
compiler diagnostic is possible for this class of bug, by construction.

**The fix that mattered wasn't the parser patch — it was the verification method**
added on the second attempt: a **directives-only preprocessor-equivalence diff**.
For every compiled `.c` file, run the real compiler's preprocessor with the actual
build's flags (`gcc <real -D/-I set, extracted from a `make V=1` build> -E
-fdirectives-only -P`) on both the original and the rewritten source, then diff the
two output trees (`diff -rq -w`, ignoring whitespace so a merely-reformatted-but-
equivalent removal doesn't show up as noise). A genuine semantic difference shows up
as a real content diff. This pinpointed the exact 2 broken lines out of 410 compiled
files and 3500+ changed lines of diff — a level of confidence manual review did not
reach on the first attempt, and could not have reached, since the bug produced
syntactically perfect, individually-plausible-looking code at every site.

**Generalizable lesson:** "compiles clean" and "passes a structural validator" are
not proof a bulk automated text transformation preserved behavior, for any
transform where meaning depends on more than syntax validity. If a transform's own
test is "does it still compile" or "is nesting balanced," that test cannot catch a
transform that produces different-but-valid output — you need to diff against
something that reflects *actual resolved behavior* (preprocessed output, an AST, a
semantic model — whatever the language's real meaning layer is), not the
transformed source text itself. This generalizes well beyond C preprocessor
directives: the same failure mode applies to any large LLM-driven or scripted
find-and-replace pass over a codebase.

## Avoiding false positives (this matters as much as finding real ones)

A dereference that looks unguarded is not automatically a bug. The most common way
to be wrong: **a correlated guard exists somewhere else in the same code path** —
some other field or condition that is always true/false in exact lockstep with the
"nullable" pointer, so checking *it* is equivalent to checking the pointer, even
though the pointer itself is never directly tested at that call site.

Three real examples from auditing this repo, all initially flagged as candidates,
all correctly ruled out on closer reading. A fourth example closes the loop from
the other direction — a candidate that *was* genuinely dead, and what it actually
took to confirm that with confidence:

1. **`ch_idx` as an accidental NULL-guard for `scan_ch`.** Two ACS functions
   dereferenced `scan_ch->acs_idx` with no visible check on `scan_ch`. But the call
   site already checked `sctrl->ch_idx < 0` — and `ch_idx` is initialized to `-1` and
   only ever advances in the exact same function, at the exact same point, where
   `scan_ch` is first assigned non-NULL. Tracing both fields' init/update sites
   confirmed they change in lockstep. Not a bug.

2. **A power-save mode flag as a guard for `ps->sta`.** `_cfg_bcn_tracking()`
   dereferenced `ps->sta->bcn_i.cfg` with no direct check, but is only reachable when
   `ps->ps_mode == PS_MODE_LPS`, and every code path that sets that mode does so only
   after a call that also sets `ps->sta` as a side effect of succeeding. Tracing every
   assignment site of both the mode and the pointer confirmed the correlation. Not a
   bug.

3. **A thread-join as an implicit lifetime guard.** A background-module struct is
   captured by pointer when a message is sent, and freed later during teardown — a
   classic-looking use-after-free shape. But every real teardown call site was
   preceded by a call that fully stops and *joins* the dispatcher thread(s) first, so
   no thread remains alive to process a stale message by the time the free happens.
   Confirmed by tracing the actual call sites, not by assuming the shape implies the
   bug. Not a bug.

4. **The flip side: clearing the bar to actually remove an extern-linkage symbol.**
   `rtw_phl_dump_mdl()` (`phl/phl_cmd_dispatch_engine.c`) was non-`static`, declared
   as public API in two headers, and had zero callers anywhere in the tree —
   genuinely dead, not a false positive, but a much higher bar to confirm than a
   `static` symbol confined to one file. Confirming it took more than a repo grep:
   checking it wasn't in the module's `EXPORT_SYMBOL` list (ruling out use from
   *outside* this module entirely), checking there was no sibling chip-variant
   source tree in the checkout that could hold an out-of-sight caller, checking for
   no macro-concatenated or table-driven reference under any spelling of the name,
   and — after removal — confirming via `nm` on the rebuilt object and the final
   `.ko` that the symbol was actually gone, not just absent from a grep.
   Extern-linkage removal deserves this whole bar; a `static`-in-one-file symbol
   doesn't need most of it, because the language itself already rules out the risks
   the bar exists to catch.

**The rule:** before fixing (or even reporting) a candidate, trace whether an
early return, an enclosing `if`, or a correlated flag/index/refcount elsewhere in the
same code path already rules out the null/freed case. If you can't confirm
reachability with confidence, say so explicitly and don't guess — a wrong "fix" that
adds a needless check is low-cost, but a wrong "fix" that papers over a *different*
real bug by making a crash silently do nothing is worse than not touching it.

## A repeatable recipe

1. Identify long-lived context/state structs — ones whose pointers are read across
   more than one function call, not just locals within a single call stack.
2. For each pointer-typed field, grep for explicit nulling or freeing
   (`= NULL`, `free(...)`, `kfree(...)`, language-appropriate equivalents). Each hit
   is evidence the field is *designed* to become invalid at some point in normal
   operation — that's not the bug, that's the setup for finding one.
3. Grep every dereference of that same field across the file (and check whether the
   struct/field is used in sibling files too).
4. For each dereference site with no visible guard, classify it: is it reached
   synchronously, in the same logical operation that established the field's
   validity (usually safe by construction), or reached via an async boundary —
   message handler, timer callback, completion callback, deferred/queued work
   (the risk category)?
5. Before concluding a site is a real bug, actively look for a correlated guard (see
   above) that already rules out the null case through a different field or flag.
   Don't stop at "I don't see a direct check on this exact pointer" — trace the
   actual reachability.
6. When you confirm one genuine instance, don't stop — grep every other dereference
   of the *same field* in the file, then check whether structurally similar fields
   in sibling files (same subsystem, same "teardown nulls it, async handler reads
   it" shape) have the same gap. One confirmed instance is a strong prior that more
   exist nearby.
7. Fix with the smallest possible guard, matching whatever idiom the codebase
   already uses elsewhere for the same or a similar field. Don't introduce a new
   style, don't refactor beyond the guard itself, don't add unrelated validation.
8. If the codebase is large enough that reading every file inline isn't practical,
   splitting the sweep across parallel review passes (each covering a distinct
   subset of files, each given the *same* pattern description and the *same*
   false-positive discipline above) scales this well — that's exactly how the
   6-sibling-file sweep in this repo was done, and it correctly returned "no bug
   here" for most of them rather than forcing false-positive fixes to justify the
   effort.
9. Separately from all of the above: whenever a change is a *bulk mechanical
   rewrite* rather than a hand-written fix (Pattern C), don't trust "it compiles" as
   sufficient. Diff against the actual resolved/semantic output, not the source
   text, before shipping it.

---

# Part 2: Everything else this collaboration committed

Repo-specific, not general patterns — included for completeness, not because it
generalizes to other codebases.

- **`20955bd` — Add opt-in `rtw_6g_ap` module param for 6GHz LPI AP mode.** Ported an
  upstream community PR that adds a module parameter bypassing this driver's blanket
  "forbid 6GHz AP mode" restriction, which exists because full regulatory
  enforcement (AFC — Automatic Frequency Coordination) isn't implemented. 6GHz AP
  operation *without* AFC is legally permitted as Low Power Indoor (LPI) operation
  in some jurisdictions. The param makes enabling it a conscious, documented opt-in
  (`MODULE_PARM_DESC` spells out the legal caveat) rather than leaving the
  capability silently unreachable. A feature addition, not a bug fix.

- **`f5b21ae` — Add performance improvement plan and VM handoff notes.** Two docs,
  no code: a staged plan for a scan-latency/CPU-overhead investigation (gated on
  measuring a real baseline before changing anything), and a context-snapshot doc
  for continuing that work from a second machine, since Claude Code sessions don't
  sync across machines and repo files are the only thing that reliably transfers.

- **Merge-conflict resolution (`c994a1f`, merging `main` into the kernel-cleanup
  branch).** Not a bug, a real 3-way conflict: one branch had stripped a dead
  `#if LINUX_VERSION_CODE >= KERNEL_VERSION(3,9,0)` wrapper (as part of the Pattern C
  cleanup above), while the other had added the `rtw_6g_ap` gating condition inside
  that same wrapper. Both changes were valid and non-overlapping in intent; the
  resolution kept both (dropped the dead wrapper, kept the gating condition).
  Notable only as a reminder that auto-merge silently reverting a hunk to the
  merge-base version (rather than leaving conflict markers) can happen — worth
  double-checking the three actual git stages (`git show :1:`/`:2:`/`:3:path`)
  directly rather than trusting a combined diff's hunk count at face value.

- **`ebab27f` — Investigate wifite channel-set hot path; document dead ends and a
  found bug.** Follow-up to the `f5b21ae` performance plan above: traced the actual
  code path behind monitor-mode channel hopping to test that plan's Phase 2 theory,
  that async command-dispatch/queue overhead was worth optimizing. It wasn't
  reachable at all. Neither driver-side command mechanism considered —
  `phl_cmd_dispatch_engine.c`'s async dispatcher, nor `core/rtw_cmd.c`'s separate H2C
  command queue — is ever hit by wifite's hopping, confirmed twice over: first by
  gated timing instrumentation (`DBG_CHANSET_TIMING`, off by default) that produced
  zero output on a real run, then by `strace` showing `airodump-ng` actually issues
  `NL80211_CMD_SET_WIPHY`, not `NL80211_CMD_SET_CHANNEL` as the original static trace
  had assumed. That command maps to `cfg80211_rtw_set_wiphy_params()`, which turned
  out to be an unimplemented stub — a dead `#if 0` body copy-pasted from an unrelated
  Intel driver, referencing types and macros that don't exist in this codebase,
  leaving only an unconditional `return 0` that silently does nothing while
  reporting success. A real bug, found as a side effect of chasing a performance
  question, not fixed here — worth its own look separately. The exact
  kernel-to-driver dispatch past the netlink layer remains unresolved; would need
  kernel source or kprobe/ftrace tracing to go further. Also flagged
  `rtw_phl_dump_mdl()` (zero callers anywhere in the tree) dead with a TODO rather
  than deleting it on the spot — later actually removed once verified more
  rigorously, see the `f854cda` entry below — and consolidated
  `PERFORMANCE_PLAN.md`/`VM_HANDOFF.md` with a current-status summary reflecting the
  full investigation. Not a Part 1
  pattern by itself — the theory that motivated the trace turned out to be wrong,
  twice, and the stub bug was found, not fixed — but a worked example of the same
  discipline Part 1 argues for: falsify with real evidence (instrumentation, then
  `strace`) instead of trusting a static call-graph read, and don't stop
  investigating just because the first mechanism checked turns out not to be it.

- **`9326957` — Record Phase 0 baseline, gate always-on scan-cycle debug logging.**
  Closes the loop on the performance plan's Phase 1: measured baseline scan-cycle
  timing (~5.0s for a 39-channel sweep) and CPU usage (47.5%/74.4% avg/peak) on real
  hardware, then found `DBG_SCAN_CHAN_DUMP` wasn't the only always-on logging
  culprit — four more `PHL_INFO()` calls in the same scan message handlers had no
  `#ifdef` at all and printed by default (`phl_log_level` defaults to a level that
  lets bare `PHL_INFO()` through). Gated all five behind the same flag rather than a
  half-fix. Verified via a `dmesg` diff of an identical channel span before/after:
  line count for that span dropped from 150 to 112, matching four call sites going
  from firing every channel to zero. Also did the scoped re-check this playbook's
  own recipe recommends (step 8) — swept `phl_cmd_dispatch_engine.c`/
  `phl_cmd_dispatcher.c` for the same always-on-logging shape, found none; that
  whole path already logs through a component flag that's off by default, unlike
  `phl_cmd_scan.c`'s bare calls.

  One catch worth its own callout, generalizable well past this repo: gating one of
  the five required commenting out the single-statement body of a **braceless**
  `if (sctrl->scan_ch)`, which was immediately followed by an unconditional `break`.
  Without adding braces first, `#ifdef`-ing out just the `PHL_INFO(...)` line would
  have left `break;` as the *only* remaining statement — and since C binds an
  unbraced `if`'s body to whichever single statement follows, `break` itself would
  have silently become the `if`'s body, turning a guaranteed break into one that
  only fires when `scan_ch` happens to be set. Caught before it shipped, not after —
  but it's the same family of bug as the infamous SSL `goto fail;` incident:
  **whenever a conditional-compilation edit removes or comments out code inside a
  braceless `if`/`else`/`for`/`while`, check what statement the compiler will bind
  the block to *after* the edit, not before.** Adding explicit braces is the fix and
  costs nothing.

- **`df56f62` — Move performance-investigation docs into `docs/`.** Pure
  reorganization, no content change: relocated `PERFORMANCE_PLAN.md` and
  `VM_HANDOFF.md` next to this file, fixing the cross-references that move broke.

- **`f854cda` — Remove dead `rtw_phl_dump_mdl()` and its orphaned helpers.** The
  TODO from the `ebab27f` entry above, resolved: actually deleted, along with
  `_get_evt_str()`/`_get_mdl_str()`, the two `static` helpers that existed only to
  feed its debug print. See item 4 of "Avoiding false positives" above for the
  specific verification bar cleared before removing an extern-linkage symbol like
  this one — a plain repo grep alone isn't enough for this category, unlike the
  `static`-scoped cases this playbook mostly deals with.

- **`bfc0c51` — Implement `cfg80211_rtw_set_wiphy_params()` for real.** The
  dead-stub bug first surfaced in the `ebab27f` entry above, now actually fixed:
  replaced the `#if 0`'d-out copy-paste with a real implementation for
  `WIPHY_PARAM_FRAG_THRESHOLD`/`WIPHY_PARAM_RTS_THRESHOLD`, matching this driver's
  own existing WEXT handlers exactly (same bounds, same fields, already live
  elsewhere in the TX path — not fabricated logic). Frag threshold verified
  end-to-end on hardware. RTS threshold's driver-side code is correct but couldn't
  be verified the same way — traced via `strace` down to the raw netlink response
  and found this specific kernel (7.1.8-arch1) never persists the value regardless
  of what's set, apparently a kernel-core issue tied to a recent multi-radio wiphy
  rework, not a driver bug. Out of scope to chase further here, but worth knowing if
  this ever looks broken again on this box: check the kernel side before assuming
  the driver regressed.

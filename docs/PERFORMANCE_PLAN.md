# Performance Improvement Plan

Working notes for a staged performance pass on this driver, focused on the monitor-mode / scanning use case (wifite) rather than raw throughput, since that's what this repo has actually been used and debugged against so far. Grounded in direct observations from the NULL-deref crash investigation (see repo git history around `kernel-6-7-cleanup`), not a fresh full-codebase audit.

Ground rule carried over from that work: measure before changing, one change per commit, build-verify via WSL (`KSRC=/usr/src/linux-headers-7.0.0-29-generic KVER=7.0.0-29-generic`) plus a real smoke test on hardware before calling anything "done". Commit/push only on explicit go-ahead.

## Current status (2026-08-19) — read this first

Phase 0 and Phase 1 are **done and verified on hardware**. Phase 2 was investigated
thoroughly but the code path it originally named turned out not to be on wifite's hot
path at all — full trace and dead-end chasing in Phase 2's section below. Phase 3 is
untouched, still speculative-only per its original framing.

Net result of the whole investigation so far:
- **One real, verified win**: Phase 1's logging fix (`phl/phl_cmd_scan.c`), confirmed
  via a hardware before/after `dmesg` diff. Benefits NetworkManager/STA-mode scans
  specifically — wifite's own scanning was never confirmed to touch the fixed code at
  all, so treat the wifite-side benefit as unmeasured, not zero.
- **No confirmed win for wifite's own scan latency.** Two separate driver-side command
  mechanisms were traced and ruled out as the channel-set path
  (`phl_cmd_dispatch_engine.c`/`phl_cmd_dispatcher.c`, and separately
  `core/rtw_cmd.c`'s H2C command queue). The actual mechanism airodump-ng uses is
  confirmed at the netlink level (`NL80211_CMD_SET_WIPHY` + `WIPHY_FREQ`) but which
  kernel-internal function handles it past that point is unresolved — needs kernel
  source or kprobe/ftrace tracing to go further, neither attempted yet.
- **One real bug found as a side effect, unrelated to performance**:
  `cfg80211_rtw_set_wiphy_params()` is a registered cfg80211 callback whose entire
  body is `#if 0`'d-out dead code copy-pasted from an unrelated Intel driver — it
  silently does nothing and always reports success. See Phase 2's strace section for
  detail. Not fixed (would need real implementation logic, not just gating a print),
  not in scope of this performance pass, but worth its own attention separately.
- No regressions, no crashes, across the entire investigation (module build/swap,
  monitor-mode smoke tests, and every scan run).

Nothing further is recommended here without new evidence, a new use case, or explicit
direction — see each phase's own Status line for what would justify resuming it.

## Phase 0 — Baseline (do first, no code changes)

Can't claim a gain without a number. Must run on the actual Proxmox VM with the real dongle attached — WSL only builds, it has no radio.

- [x] Time for one full channel-scan cycle (wifite start → cycle complete), several runs for variance.
- [x] CPU% during 60s of active scanning (`top` / `mpstat`).
- [ ] Optional: `perf record` / `trace-cmd` during a scan — skipped, neither tool is
      installed on the VM and installing one is a system change not worth making just
      for this. Revisit if Phase 2 needs finer-grained data than dmesg timestamps give.

**Status:** Done 2026-08-19. Full run log/methodology in
[PHASE0_PROGRESS.md](../PHASE0_PROGRESS.md). Headline numbers:

- **Driver-reported full-spectrum scan cycle (39 channels, 2.4+5GHz): ~5.0s.** Three
  independent samples from `dmesg` (`scan_complete_cb` self-timed): 5050ms, 4952ms,
  5092ms (avg 5031ms). This is the number Phase 1's logging-gate target
  (`phl_cmd_scan.c`) directly touches.
- **CPU during ~90s of active monitor-mode scanning: 47.5% avg / 74.4% peak**,
  system-wide on this VM's 4 vCPUs (`top`, 1s samples). Virtualized CPU — treat as
  directional, not a hardware-accurate figure.
- No kernel panics, oops, or errors of any kind across the whole session (driver
  swap, `--syscheck` monitor-mode smoke test, and the full ~90s scan). The two
  previously-fixed NULL-deref crash patterns did not recur under the exact
  operation category that used to trigger them.

**Important nuance that reshapes Phase 1's expected payoff:** the three scan events
above came from `NetworkManager`'s own periodic background scan on the (disconnected)
managed-mode interface — confirmed by irregular ~43s/~63s gaps between them consistent
with NM's poll interval, not wifite. Wifite's `--kill` flag did **not** actually stop
NetworkManager/wpa_supplicant (same PIDs seen running before and after). Separately,
wifite's own monitor-mode channel-hopping (what `wifite`/airodump-ng actually does
while scanning for targets) produced **zero matching dmesg lines** — it likely never
goes through the `phl_cmd_scan.c` cfg80211-scan path at all, since raw monitor-mode
hopping is just repeated channel-set calls, not a scan request. So: Phase 1's proposed
fix will measurably help NetworkManager/STA-mode scans (real, ~5s, and per the earlier
dmesg dump, on the order of 15-20 log lines per channel × 39 channels per cycle), but
it likely does **not** touch wifite's own scan-loop latency, which is the thing this
repo's primary use case actually cares about.

**Follow-up (2026-08-19): real wifite hop-cycle timing, attempted.** Ran the same
scoped, self-bounding wifite command again (`timeout --signal=INT 90 wifite -i
wls27u1 --kill --no-tui --daemon`), this time piping output through a per-line
epoch-timestamp prefix instead of relying on dmesg (dmesg can no longer see this at
all now that Phase 1 gated the relevant `PHL_INFO` prints off by default — this
approach doesn't depend on driver debug output at all). Full log:
`PHASE0_PROGRESS.md`'s corresponding section has the exact command; raw log was
`/tmp/.../scratchpad/wifite_measurement.log` (session-scoped, not preserved in-repo).

Observed timeline of when each distinct channel's APs first appeared in wifite's own
target table, measured from its internal scan-phase start (`[00:00]`):
- **t=0s:** channel 36 only (2 APs) — visible from the very first tick.
- **t=+44s:** first new channels appear (1, 6).
- **t=+49s to +55s:** five more channels appear in quick succession (11, 10, 56, 100,
  then 128) — six new channels revealed within an ~11s window.
- **t=+55s to end of run (~86s):** zero new channels or targets — final ~31s produced
  no further discoveries at all, just repeated re-listing of the same 13 targets with
  updated signal strength.

Read with real caution, not as a settled number: this was inferred from *when an AP
became visible*, not from directly polling the interface's actual tuned channel
(`iw dev ... info`) concurrently. Two different explanations fit equally well: (a) the
radio genuinely dwelled on channel 36 for ~44s before hopping elsewhere, or (b) it was
hopping the whole time through a long channel list and channel 36 simply happened to
be the only *occupied* channel encountered early, with the others only having visible
APs once the sweep reached them later. This run cannot distinguish the two — that
would need a concurrent `iw dev wls27u1 info` poll, not yet done.

**Correction (2026-08-19), ground-truth measurement:** the AP-visibility-timing
inference above was wrong, and direct measurement overrides it. Ran a concurrent
`iw dev wls27u1 info` poll (0.2s interval) alongside the same wifite command. Real
result: the interface hops continuously through channels 1,7,13,2,8,3,9,4,10,5,11,6,12
(all thirteen 2.4GHz channels, in airodump-ng's classic interleaved hop order) for the
entire ~84s the scan ran, at **~4.2s per full 13-channel cycle** (17 consecutive
cycles measured, individual cycle times 3.96–4.53s) — **~0.32s average dwell per
channel**. That is a real, sustained, fast hot loop, not the bursty/mostly-idle
pattern the previous indirect measurement suggested.

However, this does **not** straightforwardly reopen Phase 2 as originally scoped.
Phase 0's dmesg evidence (see above) found wifite's hopping produced **zero** matching
`MSG_EVT_SWCH_START`/`MSG_EVT_SWCH_DONE` dmesg lines even *before* Phase 1 gated those
prints off, i.e. while they were still unconditionally firing. If this fast hopping
went through `phl_cmd_scan.c`'s async dispatch path (the thing Phase 2 targeted), those
prints should have appeared hundreds of times over an 84s run at this rate — they
appeared zero times. That's reasonably strong evidence monitor-mode channel hopping
uses a **different, more direct** channel-set path than the cfg80211-scan-request
dispatcher Phase 2 was scoped around — plausibly a synchronous ops callback straight
into the HAL, bypassing `phl_disp_eng_send_msg()` entirely.

Net: there **is** a confirmed real hot loop in this driver during monitor-mode
scanning (~0.32s/channel, continuous) — but Phase 2 as written targets the wrong code.
If wifite-side gains are still wanted, the honest next step is finding *which* code
path actually handles the monitor-interface channel-set call (likely a `cfg80211_ops`
callback or direct HAL register write, not `phl_cmd_scan.c`'s message dispatcher) —
not resuming Phase 2 as scoped.

One more loose end, not resolved: the final target table from this run listed a few
5GHz APs (channels 36, 56, 128) that the channel poll never saw the radio tuned to
during the ~84s hopping window (only 2.4GHz channels 1–13 appeared, aside from a
leftover channel-36 reading before wifite's own hopping took over). Ruled out a stale
on-disk cache as the explanation (`~/.wifite/` doesn't exist on this box). Most likely
a brief 5GHz touch shorter than the 0.2s poll resolution could catch, but that's a
guess, not a verified explanation — flagging honestly rather than asserting it.

## Phase 1 — Logging overhead (low risk, do this first)

- [x] `phl/phl_cmd_scan.c:32` — `#define DBG_SCAN_CHAN_DUMP` is unconditional despite the name. Gates:
  - `_cmd_estimated_swch_seq()` — dumps the whole channel list.
  - A `PHL_INFO` formatted print on every `MSG_EVT_SWCH_START` (~line 997).
  - Gate both behind a real debug/verbose knob instead of always-on.
- [x] Scoped follow-up pass (not a full-codebase sweep) over `phl_cmd_dispatch_engine.c` and `phl_cmd_dispatcher.c` for the same always-on-logging-on-a-hot-path shape. **Checked, no fix needed** — these files don't have the problem. Traced the actual hot loop end to end (`dispr_thread_loop_hdl` → `is_msg_canceled`/`msg_dispatch` → `dispr_send_msg`, i.e. every step reachable from processing one dispatched message): all of it consistently uses `PHL_TRACE(COMP_PHL_CMDDISP, ...)`, and `COMP_PHL_CMDDISP` is the one bit `phl_debug.c` leaves commented out of the default `phl_log_components` mask — off by default already, some calls even gated an extra level higher at `_PHL_DEBUG_`. `phl_cmd_dispatch_engine.c` has only 3 log calls total: two are one-time thread enter/exit prints (not hot-path), one (`rtw_phl_dump_mdl`) is dead code with zero callers anywhere in the tree. The one inconsistent call found (`dispr_add_token_req`, plain `COMP_PHL_DBG`) fires once per scan/request submission, not per-channel or per-message — not worth touching for a hot-path-noise pass.

Risk: about as low as it gets in a kernel driver — removing/gating a log line can't introduce a NULL-deref. Build-verify + smoke test is sufficient.

**Status:** Done 2026-08-19, both items closed. Full trace/reasoning in
[PHASE0_PROGRESS.md](../PHASE0_PROGRESS.md)'s Phase 1 section. Summary:

Investigation found the plan's two named call-sites were real but a small fraction of
the actual noise — `phl_log_level`/`phl_log_components` default to on
(`phl_debug.c`), so every plain `PHL_INFO(...)` in the driver prints by default, not
just the ones inside `DBG_SCAN_CHAN_DUMP`. Found 4 more always-on, per-channel
`PHL_INFO` calls in the same handler with no `#ifdef` at all, and folded all of them
under the same `DBG_SCAN_CHAN_DUMP` guard (now off by default) rather than a half-fix.
One of the four required adding explicit braces to avoid a dangling-`if`/fallthrough
hazard that ifdef'ing it naively would have introduced — caught before building.

Verified on hardware, not just compiled: rebuilt, reloaded on the real dongle,
`--syscheck -v` monitor-mode test still PASS, then triggered a real scan and diffed
`dmesg` against a Phase-0-era capture of the identical 5-channel span — the 4 newly-
gated line patterns now produce zero hits (previously every channel), and total line
volume for that span dropped ~150→112 (~25%, likely understated — see progress log
for the exact comparison). No panics, no errors, across build, reload, and scan.

The dispatch_engine/dispatcher follow-up pass turned up nothing to fix — see that
checklist item above for the trace. No code change there, no rebuild/retest needed.

## Phase 2 — Dispatch / queue hot path (moderate risk — gate on Phase 0 numbers)

Only worth touching if Phase 0 profiling actually points here instead of at radio/firmware timing.

- [x] Async message round-trips (`SWCH_START` → `SWCH_DONE` → `LISTEN_STATE_EXPIRE`), each a full queue + thread-wake cycle via `phl_disp_eng_send_msg()`. Check whether this is a measurable share of channel-switch latency. **Ruled out, not "checked and found cheap" — this code path is never reached at all** during wifite's monitor-mode hopping (confirmed via instrumentation + strace, see the "revised" section below). Not a live question for this use case.
- [x] `pq_push`/`pq_pop` primitive queue complexity — not checked yet, unknown if O(1) or O(n) per call. Cheap to check, only matters if channel lists are long. **Moot for the same reason** — this queue belongs to the dispatcher that's confirmed not on wifite's hot path. Not worth checking its complexity in isolation.

Same file family as this session's crash bugs (stale pointers across async boundaries) — any change here gets the same rigor: trace every dereference, WSL build-verify, one change at a time.

**Status:** not started — revised assessment after ground-truth measurement
(2026-08-19). Superseded an earlier (wrong) reading of indirect data that suggested
wifite hops slowly/rarely. Direct `iw dev` polling during a real run showed
continuous 2.4GHz hopping at ~0.32s/channel average — a real, sustained hot loop, not
a rare/bursty one. So Phase 2's *premise* ("is there a hot loop during wifite
scanning?") turned out true. But its *target* looks wrong: Phase 0's dmesg evidence
(wifite hopping produced zero `MSG_EVT_SWCH_START`/`SWCH_DONE` lines even when those
prints were unconditionally on, pre-Phase-1) points to monitor-mode channel-set going
through a different, more direct path than `phl_cmd_scan.c`'s async dispatcher that
Phase 2 named. Recommend: don't resume Phase 2 as scoped. If wifite-side gains are
still wanted, first identify which code path actually handles the monitor-interface
channel-set call (trace from the cfg80211 `set_channel`-equivalent callback down),
then re-scope a new phase around whatever that turns out to be — that's a tracing
task, not a resumption of this one.

## Phase 2, revised: the real channel-set path (traced 2026-08-19)

Full call chain for what actually runs on every monitor-mode channel hop, traced
source-to-source (not guessed) and cross-checked against this build's actual active
config (`CONFIG_CMD_DISP` unconditional in `include/drv_conf.h:805`, `CONFIG_PHL_DFS`
in `phl/phl_config.h:388`, `DBG_CONFIG_CMD_DISP` — the one flag that could redirect
this — commented out, confirmed off):

1. `cfg80211_rtw_set_monitor_channel()` — `os_dep/linux/ioctl_cfg80211.c:6108`, the
   registered `cfg80211_ops.set_monitor_channel` callback, entry point from userspace.
2. → `rtw_set_chbw_cmd()` — `core/rtw_cmd.c:1393`. Allocates a `cmd_obj`, enqueues it
   on **`core/rtw_cmd.c`'s own H2C command queue** (`rtw_enqueue_cmd`) — a completely
   separate mechanism from `phl`'s dispatcher. Called with `RTW_CMDF_WAIT_ACK`: blocks
   the calling thread on `rtw_sctx_wait()` (10s timeout ceiling) until a dedicated cmd
   thread picks it up and signals completion.
3. → (cmd thread) `rtw_set_chbw_hdl()` — `core/rtw_mlme_ext.c:13215`.
4. → `set_bch_bwmode()` — `core/rtw_wlan_util.c:485` (thin wrapper).
5. → `rtw_hw_set_ch_bw()` — `core/rtw_phl.c:1756`. Takes a **global per-device mutex**
   (`dvobj->setch_mutex`) around the whole call — serializes every channel-set against
   every other one. Sets `cmd_type = PHL_CMD_DIRECTLY` (the `DBG_CONFIG_CMD_DISP`
   branch that could change this is compiled out, confirmed above).
6. → `rtw_phl_cmd_set_ch_bw()` — `phl/phl_chan.c:316`. **This is the key finding**:
   with `cmd_type == PHL_CMD_DIRECTLY`, it calls `phl_set_ch_bw()` synchronously,
   inline, and returns — `phl_cmd_enqueue()`/`MSG_EVT_SWCH_START` (the async
   dispatcher message Phase 2 originally targeted) is on the *other* branch, never
   reached here. This is exactly why Phase 0 saw zero matching dmesg lines: that
   message type simply never fires for monitor-mode channel-set, regardless of
   logging level.
7. → `phl_set_ch_bw()` — `phl/phl_chan.c:62`. Optional DFS radar-detection
   setup/teardown around the call (`CONFIG_PHL_DFS` active in this build — cost not
   yet assessed), then `rtw_hal_set_ch_bw()` into the chip-specific HAL layer
   (register writes / firmware H2C — not traced further, same "chip-specific magic
   numbers" territory Phase 3 already flagged as not worth casually touching).

**Conclusion:** there are two distinct queueing mechanisms in this driver —
`phl`'s async dispatcher (`phl_cmd_dispatch_engine.c`/`phl_cmd_dispatcher.c`, what
Phase 2 originally targeted, confirmed **not** in this path) and `core/rtw_cmd.c`'s
own separate H2C command queue (what's **actually** in this path, on every single
hop, ~0.32s apart, continuously, for the whole scan). If dispatch/queue overhead is
worth chasing at all, the correctly-scoped target is `core/rtw_cmd.c`'s cmd-queue +
thread-wake + `sctx_wait` + `setch_mutex` machinery specifically for `CMD_SET_CHANNEL`
— not anything in `phl_cmd_dispatch_engine.c`/`phl_cmd_dispatcher.c`. Not measured
yet — this is a trace, not a timing. A real "Phase 2 v2" would mean instrumenting
this specific chain (e.g. timestamp at `rtw_set_chbw_cmd()` entry and at `sctx`
signal) to see whether the queue/mutex/thread-wake overhead is a meaningful fraction
of the ~0.32s/channel budget, or negligible next to the actual HAL/radio work in step
7 — genuinely unknown at this point, not yet measured either way.

**Status:** traced, then instrumented, then the trace's own premise fell apart —
honest dead end for now, not a measured result. Added gated timing prints
(`DBG_CHANSET_TIMING`, off by default) at the two points identified above
(`rtw_set_chbw_cmd()` total round-trip, `rtw_set_chbw_hdl()` handler work time),
rebuilt, reloaded, re-ran the same wifite measurement. Zero `[CHANSET_TIMING]` lines
appeared. Ruled out a logging/build problem first (confirmed `RTW_INFO` is live in
this build, confirmed the new strings are actually in the compiled `.ko`) before
concluding the real issue: **`cfg80211_rtw_set_monitor_channel()` itself is never
called** during wifite's hopping — checked its own pre-existing, unconditional log
line, zero matches. Also checked the legacy Wireless-Extensions path
(`rtw_wx_set_freq()`, a separate direct-call route bypassing the H2C queue entirely)
— also zero matches. Cross-checked the low-level `rtw_hal_set_ch_bw` print (fires
from any caller): its dmesg volume matches two complete NM background scans, not
airodump-ng's ~20-cycles-over-84s pattern.

So: **neither driver entry point this investigation had found so far was actually
what airodump-ng uses to change wls27u1's channel.**

**strace follow-up (2026-08-19), now that strace is installed:** traced the whole
`wifite`+`airodump-ng` process tree (`strace -f`, since airodump-ng runs as a child
process). Found the real mechanism precisely: airodump-ng sends
`NL80211_CMD_SET_WIPHY` (**not** `NL80211_CMD_SET_CHANNEL`) over a generic-netlink
socket, 339-342 times per run, carrying `NL80211_ATTR_WIPHY_FREQ` — decoded the raw
bytes to confirm (2412 MHz, then 2442 MHz = channels 1, then 7, matching airodump-ng's
known hop order exactly) — targeting ifindex 6, confirmed to be `wls27u1`. Ruled out
legacy Wireless Extensions entirely (zero `SIOCSIWFREQ` ioctls, only one one-time
`SIOCGIWFREQ` status read). Also ruled out a debugfs/sysfs file-based mechanism (a
second strace pass added `write`/`openat` to the filter — no writes to any `/sys/` or
`/proc/` path; the only high-volume `write()`s turned out to be airodump-ng's own
internal IPC between its subprocesses, unrelated to the kernel interface).

`NL80211_CMD_SET_WIPHY` maps to this driver's `.set_wiphy_params` callback
(`cfg80211_rtw_set_wiphy_params`, `os_dep/linux/ioctl_cfg80211.c:3226`) — which turned
out to be **an unimplemented stub**: its real body is entirely `#if 0`'d out, looks
copy-pasted from an unrelated Intel iwm driver template (references `iwm_priv`,
`iwm_umac_set_config_fix` — types/functions that don't exist anywhere in this driver),
and just prints its own name and unconditionally returns success. But even that
stub's own unconditional log line never appeared in dmesg — so even this isn't being
reached. Also checked `.remain_on_channel` as one more candidate — also silent.
Checked whether the SET_WIPHY calls even succeed: airodump-ng sets `NLM_F_ACK` but
essentially never reads the response (4 `recvmsg` calls total across ~340 sends) —
fire-and-forget, doesn't check the result either way.

**Where this leaves things:** the exact kernel-to-driver dispatch path for this
specific request remains genuinely unresolved from this repo's source alone. Four
plausible entry points checked, all confirmed silent. Resolving further needs kernel
source for `net/wireless/nl80211.c` (not present locally — `/usr/src/linux` has
headers only, no full source tree) or kprobe/ftrace-based kernel tracing — a
different technique not yet tried. Flagging rather than guessing further or fetching
external kernel source without asking first.

**What doesn't change, and is if anything now on firmer ground:** original Phase 2
(`phl_cmd_dispatch_engine.c`/`phl_cmd_dispatcher.c`) was already ruled out. Now
`core/rtw_cmd.c`'s H2C command queue is *also* ruled out — the `DBG_CHANSET_TIMING`
instrumentation never fired, consistent with these strace findings
(`rtw_set_chbw_cmd`/`rtw_set_chbw_hdl` are simply never reached by wifite's hopping
either). No confirmed queue/dispatch overhead exists on this hot path anywhere this
investigation has looked, across two independent driver-side command mechanisms and
one full syscall-level trace. The `DBG_CHANSET_TIMING` instrumentation is harmless
and left in place (gated off by default).

## Phase 3 — HAL/register layer (speculative — don't start here)

`hal_g6/phy/bb`, `hal_g6/phy/rf` — actual radio throughput lives here (TX/RX ring sizing, USB transfer batching, firmware timing). Highest ceiling, least forgiving: chip-specific magic numbers, no way to logically derive correctness, only faithful transcription. Only worth scoping if Phase 0 says throughput — not scan latency — is the actual goal.

**Status:** not started.

## Expectation going in

Phase 1 is close to free money — near-zero risk, unknown-but-positive magnitude. Phase 2 is a real maybe, entirely gated on whether a profile shows dispatch overhead next to radio timing. Phase 3 is probably where the real ceiling is, and probably not worth it for a single out-of-tree vendor driver.

**Update (2026-08-19, final for this session):** Phase 1 delivered as expected (real,
verified, low-risk win for NM/STA-mode scans; unclear/unmeasured effect on wifite
itself, but still strictly positive). Phase 2 turned out to have a correct premise (a
real ~0.32s/channel hot loop does exist during wifite scanning) but its named target
was wrong twice over — neither `phl`'s dispatcher nor `core/rtw_cmd.c`'s own H2C
queue is ever reached by wifite's hopping, confirmed by instrumentation and then by
strace. The actual dispatch mechanism (`NL80211_CMD_SET_WIPHY` → somewhere past this
driver's stubbed `.set_wiphy_params` callback) is unresolved past the netlink layer —
would need kernel source or kprobe tracing to go further, not attempted. See the
"Current status" section at the top of this file for the full summary. Phase 3
remains speculative-only, unchanged from the original framing.

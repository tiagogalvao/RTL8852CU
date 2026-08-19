# Performance Improvement Plan

Working notes for a staged performance pass on this driver, focused on the monitor-mode / scanning use case (wifite) rather than raw throughput, since that's what this repo has actually been used and debugged against so far. Grounded in direct observations from the NULL-deref crash investigation (see repo git history around `kernel-6-7-cleanup`), not a fresh full-codebase audit.

Ground rule carried over from that work: measure before changing, one change per commit, build-verify via WSL (`KSRC=/usr/src/linux-headers-7.0.0-29-generic KVER=7.0.0-29-generic`) plus a real smoke test on hardware before calling anything "done". Commit/push only on explicit go-ahead.

## Phase 0 — Baseline (do first, no code changes)

Can't claim a gain without a number. Must run on the actual Proxmox VM with the real dongle attached — WSL only builds, it has no radio.

- [x] Time for one full channel-scan cycle (wifite start → cycle complete), several runs for variance.
- [x] CPU% during 60s of active scanning (`top` / `mpstat`).
- [ ] Optional: `perf record` / `trace-cmd` during a scan — skipped, neither tool is
      installed on the VM and installing one is a system change not worth making just
      for this. Revisit if Phase 2 needs finer-grained data than dmesg timestamps give.

**Status:** Done 2026-08-19. Full run log/methodology in
[PHASE0_PROGRESS.md](PHASE0_PROGRESS.md). Headline numbers:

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
repo's primary use case actually cares about. Getting a true wifite-cycle number would
mean instrumenting airodump-ng's channel-hop timing directly (e.g. polling `iw dev
wls27u1 info` on an interval, or checking its configured hop rate) — not yet done, flag
as a follow-up if Phase 1's real-world impact on wifite itself needs verifying.

## Phase 1 — Logging overhead (low risk, do this first)

- [x] `phl/phl_cmd_scan.c:32` — `#define DBG_SCAN_CHAN_DUMP` is unconditional despite the name. Gates:
  - `_cmd_estimated_swch_seq()` — dumps the whole channel list.
  - A `PHL_INFO` formatted print on every `MSG_EVT_SWCH_START` (~line 997).
  - Gate both behind a real debug/verbose knob instead of always-on.
- [x] Scoped follow-up pass (not a full-codebase sweep) over `phl_cmd_dispatch_engine.c` and `phl_cmd_dispatcher.c` for the same always-on-logging-on-a-hot-path shape. **Checked, no fix needed** — these files don't have the problem. Traced the actual hot loop end to end (`dispr_thread_loop_hdl` → `is_msg_canceled`/`msg_dispatch` → `dispr_send_msg`, i.e. every step reachable from processing one dispatched message): all of it consistently uses `PHL_TRACE(COMP_PHL_CMDDISP, ...)`, and `COMP_PHL_CMDDISP` is the one bit `phl_debug.c` leaves commented out of the default `phl_log_components` mask — off by default already, some calls even gated an extra level higher at `_PHL_DEBUG_`. `phl_cmd_dispatch_engine.c` has only 3 log calls total: two are one-time thread enter/exit prints (not hot-path), one (`rtw_phl_dump_mdl`) is dead code with zero callers anywhere in the tree. The one inconsistent call found (`dispr_add_token_req`, plain `COMP_PHL_DBG`) fires once per scan/request submission, not per-channel or per-message — not worth touching for a hot-path-noise pass.

Risk: about as low as it gets in a kernel driver — removing/gating a log line can't introduce a NULL-deref. Build-verify + smoke test is sufficient.

**Status:** Done 2026-08-19, both items closed. Full trace/reasoning in
[PHASE0_PROGRESS.md](PHASE0_PROGRESS.md)'s Phase 1 section. Summary:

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

- [ ] Async message round-trips (`SWCH_START` → `SWCH_DONE` → `LISTEN_STATE_EXPIRE`), each a full queue + thread-wake cycle via `phl_disp_eng_send_msg()`. Check whether this is a measurable share of channel-switch latency.
- [ ] `pq_push`/`pq_pop` primitive queue complexity — not checked yet, unknown if O(1) or O(n) per call. Cheap to check, only matters if channel lists are long.

Same file family as this session's crash bugs (stale pointers across async boundaries) — any change here gets the same rigor: trace every dereference, WSL build-verify, one change at a time.

**Status:** not started.

## Phase 3 — HAL/register layer (speculative — don't start here)

`hal_g6/phy/bb`, `hal_g6/phy/rf` — actual radio throughput lives here (TX/RX ring sizing, USB transfer batching, firmware timing). Highest ceiling, least forgiving: chip-specific magic numbers, no way to logically derive correctness, only faithful transcription. Only worth scoping if Phase 0 says throughput — not scan latency — is the actual goal.

**Status:** not started.

## Expectation going in

Phase 1 is close to free money — near-zero risk, unknown-but-positive magnitude. Phase 2 is a real maybe, entirely gated on whether a profile shows dispatch overhead next to radio timing. Phase 3 is probably where the real ceiling is, and probably not worth it for a single out-of-tree vendor driver.

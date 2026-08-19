# Performance Improvement Plan

Working notes for a staged performance pass on this driver, focused on the monitor-mode / scanning use case (wifite) rather than raw throughput, since that's what this repo has actually been used and debugged against so far. Grounded in direct observations from the NULL-deref crash investigation (see repo git history around `kernel-6-7-cleanup`), not a fresh full-codebase audit.

Ground rule carried over from that work: measure before changing, one change per commit, build-verify via WSL (`KSRC=/usr/src/linux-headers-7.0.0-29-generic KVER=7.0.0-29-generic`) plus a real smoke test on hardware before calling anything "done". Commit/push only on explicit go-ahead.

## Phase 0 — Baseline (do first, no code changes)

Can't claim a gain without a number. Must run on the actual Proxmox VM with the real dongle attached — WSL only builds, it has no radio.

- [ ] Time for one full channel-scan cycle (wifite start → cycle complete), several runs for variance.
- [ ] CPU% during 60s of active scanning (`top` / `mpstat`).
- [ ] Optional: `perf record` / `trace-cmd` during a scan, to see where time actually goes instead of guessing.

**Status:** not started.

## Phase 1 — Logging overhead (low risk, do this first)

- [ ] `phl/phl_cmd_scan.c:32` — `#define DBG_SCAN_CHAN_DUMP` is unconditional despite the name. Gates:
  - `_cmd_estimated_swch_seq()` — dumps the whole channel list.
  - A `PHL_INFO` formatted print on every `MSG_EVT_SWCH_START` (~line 997).
  - Gate both behind a real debug/verbose knob instead of always-on.
- [ ] Scoped follow-up pass (not a full-codebase sweep) over `phl_cmd_dispatch_engine.c` and `phl_cmd_dispatcher.c` for the same always-on-logging-on-a-hot-path shape.

Risk: about as low as it gets in a kernel driver — removing/gating a log line can't introduce a NULL-deref. Build-verify + smoke test is sufficient.

**Status:** not started.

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

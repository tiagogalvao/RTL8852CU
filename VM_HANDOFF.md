# VM Handoff — Context for Claude Code Running On This Box

This file exists because Claude Code sessions don't sync across machines — a fresh
session here has no memory of the Windows-side conversation that produced this repo
state. Read this once, then it can be deleted or left alone; it's a snapshot, not a
living doc (that's [PERFORMANCE_PLAN.md](PERFORMANCE_PLAN.md)).

## What's already true about this repo, as of this snapshot

- Branch: `main`, up to date with `origin/main`.
- `origin` is an internal GitLab at `http://10.0.0.198/oss-drivers/rtl-8852-cu.git`.
- Recently merged into `main`: 6GHz AP LPI support (`rtw_6g_ap` module param, opt-in,
  bypasses regulatory restriction — user is in Europe, LPI-without-AFC is legal there),
  and a `kernel-6-7-cleanup` branch (dropped dead pre-6.0 kernel compat `#ifdef`s,
  standardized to 6 build threads).
- Also recently merged: fixes for **two rounds of real kernel panics**, both hit while
  running `wifite` in monitor mode on this exact VM:
  1. Unguarded NULL derefs of `adapter_link` in monitor-mode radiotap/channel-def code
     (`core/rtw_wlan_util.c`, `core/monitor/rtw_radiotap.c`) — reachable only because
     `CONFIG_WIFI_MONITOR` code paths were newly exercised, previously dead.
  2. Unguarded NULL derefs of `sctrl->scan_ch` (`phl/phl_cmd_scan.c`) and
     `disp_eng->dispatcher[i]` (`phl/phl_cmd_dispatch_engine.c`) — both are pointers
     legitimately nulled during scan/dispatcher teardown, but dereferenced unguarded in
     handlers reached via *asynchronous* message dispatch (`phl_disp_eng_send_msg()`),
     so a message queued before teardown could still be handled after the pointer went
     NULL. Root-caused with **no crash backtrace ever recovered** — see below.
- Both fixes are confirmed by the user as resolved in real use ("No kernel issues so
  far").

**If you hit a new crash while working on this**: this VM's crash logging is
unreliable. `journalctl` does not survive a hard panic (journald can't fsync before
the CPU halts), `/sys/fs/pstore` was empty/unconfigured last checked, and the
`drm_panic` QR-code fallback has been seen corrupted at the source (proven via
independent decode, not a scanning issue). If persistent journal storage and a
pstore backend aren't already configured, that's a cheap first step. The technique
that actually worked without a backtrace: compare the log tail against a known-good
cycle's repeating log lines to find exactly which line stopped appearing, then read
the corresponding source. Don't re-try journald/pstore variants more than once each —
if both come back empty, the data is gone, move to log-pattern comparison or serial
console capture instead.

**Recommended but not yet done**: capture the guest's serial console to a host-side
file via Proxmox (`args: -serial file:/path/to/log` in
`/etc/pve/qemu-server/<VMID>.conf`, needs a full VM stop/start not just reboot) plus
`console=ttyS0,115200n8` on the guest's kernel command line. This is the actual fix
for "no backtrace survives a panic" — worth doing before more invasive perf changes
that could risk a new crash class.

## The task: performance investigation

Full staged plan is in [PERFORMANCE_PLAN.md](PERFORMANCE_PLAN.md) — read that for the
phase breakdown, risk levels, and status checkboxes. Short version: this driver's
primary real-world use here is monitor mode + `wifite` (scanning), not throughput, so
the plan targets scan-cycle latency and CPU overhead first, raw Mbps last.

**Why this has to run on this VM and not the Windows dev box**: the Windows side only
has a WSL Ubuntu environment for *compiling* the module against real kernel headers —
it has no radio hardware, can't run wifite, can't profile anything real. This VM has
the actual `rtl8852cu` dongle attached (USB ID `0bda:c832`) and is the only place
Phase 0 baseline numbers can come from.

**Immediate next step is Phase 0** (nothing has been measured yet, all phases in the
plan are gated on this): with the dongle attached and the driver loaded,
- Time a full wifite channel-scan cycle, several runs.
- Capture CPU% during ~60s of active scanning (`top` / `mpstat`).
- Optionally `perf record` or `trace-cmd` during a scan for a real profile instead of
  guessing from source reading.

Building here should be simpler than the Windows side — no WSL, no `KSRC=`/`KVER=`
override needed, just a native `make` against this box's own running kernel headers.
The Windows-side WSL build gotchas (default distro, `/tmp` non-persistence, git
autocrlf mismatches) are Windows-specific and don't apply here — ignore that whole
category of problem.

## How this user likes to work (carried over, not repo-specific but relevant)

- Investigate and edit freely; only `git commit` / `git push` on explicit
  instruction, even when a change is fully verified and ready. Don't finalize a
  merge or push just because it's correct — ask first.
- Verify with a real build (and here, a real hardware smoke test) before calling
  anything done — compiling clean is necessary but not sufficient, especially for
  anything mechanical/bulk (past incident: an automated codemod compiled fine but
  silently broke interface registration; caught only by diffing preprocessor output,
  not by review).
- One change at a time where possible, so a regression or a gain is attributable to
  a specific commit.

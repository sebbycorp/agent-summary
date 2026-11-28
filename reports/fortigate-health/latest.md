# fortigate-health - 2026-11-28

**Verdict: HEALTHY** — all resource counters are far below the 80% attention threshold; no metric exceeded 40% in the last 24 hours.

- Device: fw-maniak-hq — FortiGate 80F, FortiOS v7.4.11 build 2878, VDOM `root`, serial FGT80FTK22061709
- Sample time: 2026-11-28 14:00:08 UTC (09:00:08 EST, America/Toronto)
- Sources: read-only `fg_system_status` + `fg_resource_usage` (monitor/performance API). No configuration changes made.

## Resource usage (fg_resource_usage)

| Metric | Current | 1-min avg | 1-hour | 24-hour | Status |
|---|---|---|---|---|---|
| CPU usage (all 8 cores) | 0% | 0% (max 18%) | avg 0%, max 14% | avg 0%, max 20% | ✅ OK |
| Memory usage | 39% | 38% | avg 38%, max 39% | avg 37%, max 40% (min 32%) | ✅ OK |
| Memory used / total | 1.42 GiB / 3.63 GiB (1,521,020,928 / 3,897,774,080 bytes) | — | — | — | ✅ OK |
| Memory free / freeable | 1.85 GiB (51%) / 0.36 GiB (10%) | — | — | — | ✅ OK |
| Disk usage | 0% | 0% | 0% (max 0) | 0% (max 0) | ✅ OK (no local log disk) |
| Sessions (IPv4) | 1,034 | avg 1,024 (max 1,043) | avg 1,148, max 1,793 | avg 1,052, max 1,981 (min 607) | ✅ OK |
| Sessions (IPv6) | 10 | avg 9 (max 10) | avg 11, max 20 | avg 10, max 23 | ✅ OK |
| Session setup rate (IPv4) | 0 /sec | avg 6 /sec (max 18) | avg 6 /sec, max 66 | avg 4 /sec, max 135 | ✅ OK |
| Session setup rate (IPv6) | 0 /sec | avg 0 (max 4) | avg 0, max 5 | avg 0, max 8 | ✅ OK |
| NPU-offloaded sessions | 368 | avg 359 (max 368) | avg 374, max 508 | avg 367, max 780 | ✅ OK |
| NPU-offloaded sessions (IPv6) | 0 | 0 | 0 | 0 | ✅ OK |
| NTurbo sessions | 25 | avg 25 (max 27) | avg 38, max 147 | avg 22, max 263 | ✅ OK |
| NTurbo sessions (IPv6) | 0 | 0 | 0 | 0 | ✅ OK |
| Disk log rate | 0 /sec | 0 | 0 | 0 | ✅ OK |
| FortiAnalyzer log rate | 0 /sec | 0 | 0 | 0 | ✅ OK (no FAZ target) |
| FortiCloud log rate | 25 /sec | avg 20 (max 34) | avg 17, max 55 | avg 14, max 123 | ✅ OK (logging to FortiCloud) |

## Threshold review (>80%)

- **Nothing above 80%.** Highest reading of any counter in the last 24 h: memory 40% (still ~2.2 GiB free + freeable), CPU 20% peak, sessions 1,981.
- CPU is effectively idle (0% across all 8 cores right now; 100% idle per core), with only brief spikes to 14–20%.
- Memory is stable in the 32–40% band — no upward drift, so no leak indication.
- Disk: 0% across all windows and `log_disk_status: not_available` — expected on the 80F (no local log disk); logs go to FortiCloud, and the FortiCloud log rate is flowing (avg ~14–20 events/sec, peak 123/sec).
- Session load is modest and well within the 80F's capacity; IPv6 usage is minimal (10 sessions).

## Notes / observations

- ~36% of sessions are hardware-accelerated (368 NPU offload + 25 NTurbo out of 1,034).
- Setup rate is bursty but low (avg 4–6 new sessions/sec, 24 h peak 135/sec) — normal home-lab traffic pattern.
- No action required. Continue the daily check; flag if memory holds above 80%, CPU sustained above 80%, or the FortiCloud log rate drops to 0 (which would indicate a logging/connectivity problem rather than a load problem).

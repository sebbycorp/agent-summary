# fortigate-health - 2026-11-29

**Verdict: HEALTHY** — no counter is above the 80% attention threshold; the worst reading in the last 24 hours is memory at 39%.

- Device: fw-maniak-hq — FortiGate 80F, FortiOS v7.4.11 build 2878, VDOM `root`, serial FGT80FTK22061709
- Sample time: 2026-11-29 14:00:11 UTC (09:00:11 EST, America/Toronto)
- Sources: read-only `fg_system_status` + `fg_resource_usage` (monitor/performance API). No configuration changes made.

## Resource usage (fg_resource_usage)

| Metric | Current | 1-min avg (max) | 1-hour avg (max) | 24-hour avg (max) | Status |
|---|---|---|---|---|---|
| CPU usage (all 8 cores) | 0% | 0% (max 4%) | 0% (max 8%) | 0% (max 19%, min 0%) | ✅ OK |
| Memory usage | 38% | 38% (max 38%) | 38% (max 39%) | 38% (max 39%, min 38%) | ✅ OK |
| Memory used / total | 1.41 GiB / 3.63 GiB (1,518,686,208 / 3,897,774,080 bytes) | — | — | — | ✅ OK |
| Memory free / freeable | 1.85 GiB (51%) / 0.36 GiB (10%) | — | — | — | ✅ OK |
| Disk usage | 0% | 0% (max 0) | 0% (max 0) | 0% (max 0) | ✅ OK (no local log disk) |
| Sessions (IPv4) | 1,034 | avg 1,010 (max 1,035, min 992) | avg 1,129 (max 1,519, min 867) | avg 1,052 (max 1,722, min 580) | ✅ OK |
| Sessions (IPv6) | 11 | avg 11 (max 15) | avg 12 (max 19) | avg 11 (max 23, min 3) | ✅ OK |
| Session setup rate (IPv4) | 6 /sec | avg 6 (max 13) | avg 5 (max 47) | avg 4 (max 86) | ✅ OK |
| Session setup rate (IPv6) | 0 /sec | avg 0 (max 0) | avg 0 (max 0) | avg 0 (max 8) | ✅ OK |
| NPU-offloaded sessions | 362 | avg 353 (max 362) | avg 399 (max 750) | avg 363 (max 831, min 246) | ✅ OK |
| NPU-offloaded sessions (IPv6) | 0 | 0 | 0 | 0 | ✅ OK |
| NTurbo sessions | 27 | avg 29 (max 39) | avg 33 (max 76) | avg 31 (max 174, min 11) | ✅ OK |
| NTurbo sessions (IPv6) | 0 | 0 | 0 | 0 | ✅ OK |
| Disk log rate | 0 /sec | 0 | 0 | 0 | ✅ OK |
| FortiAnalyzer log rate | 0 /sec | 0 | 0 | 0 | ✅ OK (no FAZ target) |
| FortiCloud log rate | 20 /sec | avg 18 (max 26) | avg 16 (max 45) | avg 15 (max 131, min 4) | ✅ OK (logging to FortiCloud) |

## Threshold review (>80%)

- **Nothing above 80%.** The highest value on any counter in the last 24 h is memory at 39%; CPU peaked at 19% and sessions peaked at 1,722.
- CPU is effectively idle right now: 0% aggregate, per-core idle 97–100% (only cores 5–7 show 1–2% user/system). No sustained load in any window.
- Memory is flat in the 38–39% band across 1 minute → 24 hours — no upward drift, so no leak indication. ~1.85 GiB free plus 0.36 GiB freeable.
- Disk: 0% in every window and `log_disk_status: not_available` — expected on the 80F (no local log disk). Logging is going to FortiCloud, and that log rate is actively flowing (avg ~15/sec, 24 h peak 131/sec).
- Session load (1,034 IPv4 + 11 IPv6) and setup rate (avg 4–6/sec, peak 86/sec) are modest and well within the 80F's capacity.

## Notes / observations

- Roughly 38% of sessions are hardware-accelerated (362 NPU offload + 27 NTurbo out of 1,034 IPv4 sessions); IPv6 is CPU-forwarded (NPU/NTurbo IPv6 = 0) but trivial in volume.
- IPv6 usage is minimal and bursty (11 sessions now, 24 h peak 23, setup rate peak 8/sec) — no sign of IPv6 scan/flood activity.
- No action required. Continue the daily check; escalate if memory holds above 80%, CPU is sustained above 80%, sessions approach the platform limit, or the FortiCloud log rate falls to 0 (which would signal a logging/connectivity problem rather than a load problem).

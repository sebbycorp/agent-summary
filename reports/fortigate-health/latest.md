# fortigate-health - 2026-12-09

Verdict: **HEALTHY** — all monitored counters are well below the 80% threshold; nothing to flag.

- Generated: 2026-12-09 09:00 EST (America/Toronto) — 2026-12-09 14:00:05 UTC sample window end
- Device: `fw-maniak-hq` — FortiGate 80F (model 80F), FortiOS **v7.4.11 build 2878**, vdom `root`, serial FGT80FTK22061709
- Sources: `fg_resource_usage` (monitor/resource_usage_data) + `fg_system_status` (read-only)
- Notes: `log_disk_status: not_available` on this platform, so local disk usage/log rate read 0.

| Metric | Current | 24 h context (max / avg) | Flag (>80%) |
|---|---|---|---|
| CPU usage | **0 %** (all 8 cores idle; user 0 / system 0 / iowait 0) | max 20 %, avg ~0 % (12 h max 18 %) | OK |
| Memory usage | **33 %** — 1.21 GiB used / 3.63 GiB total (1,299,578,880 / 3,897,774,080 B); 2.05 GiB free, 0.37 GiB freeable | max 34 %, avg 33 % | OK |
| Disk usage | **0 %** | max 0 % (no local disk logging: `not_available`) | OK |
| Sessions (IPv4) | **739** | max 3,263 / avg 792 | OK |
| Sessions (IPv6) | **18** | max 21 / avg 10 | OK |
| Sessions (NPU offloaded) | 259 (v6: 0) | max 2,796 / avg 341 | OK |
| Sessions (NTurbo) | 3 (v6: 0) | max 5 / avg 3 | OK |
| Session setup rate (IPv4) | **6 /s** (1-min avg 4, peak 12) | max 196 /s / avg 2 /s | OK |
| Session setup rate (IPv6) | 0 /s | max 8 /s / avg 0 | OK |
| Log rate — FortiCloud | **12 msg/s** (avg ~10) | max 96 /s / avg 9 /s | OK |
| Log rate — local disk / FortiAnalyzer / FAZ-cloud | 0 /s each | max 0 | OK |

## Details / observations

- **CPU**: instantaneous 0 % with 8/8 cores reporting 100 % idle. Busiest observed sample in the last 24 h was 20 %; 30-min and 1-hour peaks were 10 %. No sustained load.
- **Memory**: stable at 33 % across the whole 24 h window (33–34 %). Used 1,299,578,880 B of 3,897,774,080 B; even counting non-reclaimable memory (total minus freeable) the effective pressure is ~37 %.
- **Disk**: 0 % with no local log disk (`log_disk_status: not_available`, disk_lograte 0). Logging is going to FortiCloud only.
- **Sessions**: 739 IPv4 + 18 IPv6 = 757 total, with 259 hardware-offloaded in the NPU and 3 in NTurbo. Recent 30-min average ~806, with a 24 h spike to 3,263 — nowhere near the 80F capacity envelope.
- **Setup rate**: 6 new sessions/s at sample time (1-min avg 4/s, peak 12/s); 24 h peak 196/s is the historical worst case and is transient.
- **Log rates**: FortiCloud streaming steadily at ~10–12 msg/s (24 h peak 96 msg/s); local-disk, FortiAnalyzer and FAZ-cloud rates all zero.

No counters at or above 80 %, therefore no items flagged. No changes were made to the firewall — this check used read-only APIs only.

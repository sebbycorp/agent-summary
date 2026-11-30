# fortigate-health - 2026-11-30

**Verdict: HEALTHY** — every resource counter is far below the 80% threshold (CPU 0%, memory 38%, disk 0%); nothing to flag.

## Device context

| Field | Value |
| --- | --- |
| Hostname | fw-maniak-hq |
| Model | FortiGate 80F (FGT80F) |
| Serial | FGT80FTK22061709 |
| FortiOS | v7.4.11 build 2878 |
| VDOM | root |
| Sample time | 2026-11-30 09:00:05 EST (America/Toronto) / 14:00:05 UTC |
| Sources | `fg_system_status`, `fg_resource_usage` (read-only) |

## Resource usage

| Metric | Current | 24 h min / avg / max | Above 80%? |
| --- | --- | --- | --- |
| CPU (all cores) | 0% (user 0 / sys 0 / iowait 0, 8 cores all idle) | 0 / 0 / 19% | No |
| Memory | 38% — 1,449 MiB used / 3,717 MiB total (free 1,895 MiB, freeable 373 MiB) | 38 / 38 / 40% | No |
| Disk | 0% (`log_disk_status: not_available` — no local log disk) | 0 / 0 / 0% | No |
| Sessions (IPv4) | 947 | 440 / 831 / 2,110 | n/a (count) |
| Sessions (IPv6) | 18 | 3 / 9 / 22 | n/a (count) |
| NPU-offloaded sessions (v4 / v6) | 554 / 0 | 224 / 365 / 946 (v4) | n/a (count) |
| NTurbo sessions (v4 / v6) | 35 / 0 | 11 / 22 / 285 | n/a (count) |
| Session setup rate (IPv4) | 12 sessions/s | 0 / 3 / 127 | n/a (rate) |
| Session setup rate (IPv6) | 0 sessions/s | 0 / 0 / 7 | n/a (rate) |
| FortiCloud log rate | 6 logs/s | 2 / 11 / 103 | n/a (rate) |
| Local disk log rate | 0 logs/s | 0 / 0 / 0 | n/a (rate) |
| FortiAnalyzer log rate | 0 logs/s | 0 / 0 / 0 | n/a (rate) |
| FortiAnalyzer→cloud log rate | 0 logs/s | 0 / 0 / 0 | n/a (rate) |

## Notes

- CPU headroom is essentially unlimited right now: 0% instantaneous on all 8 cores, 24 h peak only 19%.
- Memory is stable at 38% (30 min range 38–39%, 24 h peak 40%) — no leak trend.
- Session table is modest and mostly NPU-offloaded (554 of 947 IPv4 sessions), so CPU stays free.
- Setup-rate spike of 127/s earlier in the 24 h window was transient; current rate is 12/s.
- Log forwarding to FortiCloud is active (avg ~11 logs/s); local disk and FortiAnalyzer log rates are 0, consistent with `log_disk_status: not_available`.
- No counter at or above 80% — no items flagged. No changes were made to the firewall (read-only check).

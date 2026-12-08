# fortigate-health - 2026-12-08

**Verdict: HEALTHY** — every counter returned by `fg_resource_usage` is far below the 80% alert threshold (CPU 0%, memory 33%, disk 0%); nothing to flag.

- Device: fw-maniak-hq — FortiGate 80F, FortiOS v7.4.11 build 2878, VDOM root, serial FGT80FTK22061709
- Sample time: 2026-12-08 09:00:05 America/Toronto (EST / 14:00:05 UTC)
- Sources: read-only `fg_system_status` + `fg_resource_usage` (monitor API). No configuration was changed.

## Resource usage (current values)

| Metric | Current | 1-min avg / max | 1-hour avg / max | 24-hour avg / max | >80%? |
|---|---|---|---|---|---|
| CPU usage | 0% (all 8 cores idle 100%) | 0% / 0% | 0% / 9% | 0% / 21% | No |
| Memory usage | 33% — 1.21 GiB used of 3.63 GiB (33.40%) | 33% / 33% | 33% / 33% | 35% / 40% | No |
| Disk usage | 0% | 0% / 0% | 0% / 0% | 0% / 0% | No |
| Sessions (IPv4) | 831 | 767 / 833 | 697 / 918 | 831 / 2,459 | n/a |
| Sessions (IPv6) | 4 | 9 / 12 | 9 / 19 | 9 / 22 | n/a |
| Session setup rate (IPv4) | 1 cps | 4 / 25 | 2 / 25 | 2 / 152 | n/a |
| Session setup rate (IPv6) | 0 cps | 0 / 0 | 0 / 5 | 0 / 8 | n/a |
| NPU-offloaded sessions | 402 (IPv6: 0) | 381 / 405 | 344 / 417 | 393 / 2,055 | n/a |
| NTurbo sessions | 5 (IPv6: 0) | 5 / 5 | 5 / 5 | 11 / 101 | n/a |
| FortiCloud log rate | 6 logs/s | 10 / 19 | 9 / 30 | 10 / 92 | n/a |
| Local disk log rate | 0 logs/s | 0 / 0 | 0 / 0 | 0 / 0 | n/a |
| FortiAnalyzer log rate | 0 logs/s | 0 / 0 | 0 / 0 | 0 / 0 | n/a |
| FortiAnalyzer-to-Cloud log rate | 0 logs/s | 0 / 0 | 0 / 0 | 0 / 0 | n/a |

Memory detail (from `fg_system_status`): total 3,897,774,080 B (3.63 GiB), used 1,301,934,080 B (1.21 GiB), free 2,200,428,544 B (2.05 GiB), freeable 395,411,456 B (0.37 GiB).
CPU detail: 8 cores, each reporting user 0 / system 0 / nice 0 / iowait 0 / idle 100%; aggregate user 0 / system 0 / idle 100%.

## Flags (>80%)

- **None.** No counter exceeded 80% at sample time, nor anywhere in the 1-min -> 24-hour history returned by the tool. Highest values seen in the last 24 hours: memory 40%, CPU 21% — both well under threshold.

## Notes / observations (informational, not alerts)

- CPU is effectively idle (0% current; 24-hour peak 21% on a single 10-second sample), consistent with heavy hardware offload — 402 of 831 IPv4 sessions are NPU-offloaded and 5 are NTurbo-accelerated, so the control processor is only handling new/connection-setup traffic.
- Memory sits at 33% now and has only ranged 33-40% across the whole 24-hour window (avg 35%) — flat, no upward drift, so no leak trend. ~2.05 GiB free plus 0.37 GiB freeable leaves ample headroom.
- Disk reads 0% and `fg_system_status` reports `log_disk_status: not_available`; `disk_lograte` and `faz_lograte` are both 0 while `forticloud_lograte` sustains ~9-10 logs/s, so logging is going to FortiCloud rather than a local disk or FortiAnalyzer — the flat local-disk counter is expected, not a fault.
- Load is near baseline: 831 sessions / 1 cps against a 24-hour average of 831 sessions / 2 cps. The 10-minute window was the busiest recent stretch (peak 833 sessions, 25 cps peak in 1-min samples); the 24-hour burst peaked at 2,459 sessions, 152 cps and an NPU-session spike of 2,055 — still comfortably within 80F capacity.
- Read-only check: no addresses, policies, routes, VPN, or DHCP state was modified, and no write tool was used.

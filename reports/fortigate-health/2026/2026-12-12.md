# fortigate-health - 2026-12-12

**Verdict: HEALTHY** — every sampled resource counter is far below the 80% alert threshold; nothing to flag.

- Sample taken: 2026-12-12 14:00:05 UTC (09:00 America/Toronto)
- Source: read-only FortiOS REST calls `fg_system_status` + `fg_resource_usage` (no changes made to the firewall)

## Device

| Field | Value |
| --- | --- |
| Hostname | fw-maniak-hq |
| Model | FortiGate 80F (FGT80F) |
| Serial | FGT80FTK22061709 |
| FortiOS | v7.4.11 build 2878 |
| VDOM | root |
| Log disk status | not_available (no local disk logging; logs go to FortiCloud) |

## Resource usage (live / current)

| Metric | Current | Notes |
| --- | --- | --- |
| CPU % (all cores) | 0% | user 0 / system 0 / iowait 0 / idle 100 |
| CPU per-core peak | 1% (core 5) | cores 1-4, 6-8 at 0% |
| Memory % | 33% | used 1,306,763,264 B (1.22 GiB) / total 3,897,774,080 B (3.63 GiB) |
| Memory free | 2,194,141,184 B (2.04 GiB) | plus 396,869,632 B (0.37 GiB) freeable |
| Disk % | 0% | no local log disk reported (`log_disk_status: not_available`) |
| Sessions (IPv4) | 852 | 1-min window: min 835 / max 896 / avg 863 |
| Sessions (IPv6) | 12 | 1-min window: min 11 / max 18 / avg 13 |
| NPU-offloaded sessions | 364 | 1-min window: min 359 / max 374 / avg 365 |
| NPU IPv6 sessions | 0 | — |
| NTurbo sessions | 0 | — |
| Session setup rate (IPv4) | 4 sess/sec | 1-min window: min 0 / max 32 / avg 6 |
| Session setup rate (IPv6) | 0 sess/sec | — |
| Disk log rate | 0 msg/sec | — |
| FortiAnalyzer log rate | 0 msg/sec | — |
| FortiCloud log rate | 18 msg/sec | 1-min window: min 9 / max 21 / avg 13 |
| FortiAnalyzer-cloud log rate | 0 msg/sec | — |

## Trend context (24-hour window)

| Metric | Min | Max | Avg |
| --- | --- | --- | --- |
| CPU % | 0 | 18 | 0 |
| Memory % | 33 | 34 | 33 |
| Sessions (IPv4) | 445 | 2,252 | 847 |
| Setup rate (IPv4) | 0 | 169 | 3 |
| FortiCloud log rate | 3 | 87 | 11 |

## Threshold check (>80% = flagged)

| Metric | Value | Status |
| --- | --- | --- |
| CPU | 0% | OK |
| Memory | 33% | OK |
| Disk | 0% | OK |
| Sessions / setup rate | 852 / 4 sess/sec | OK (no percentage limit breached) |

**No counter exceeded 80%. No action required.**

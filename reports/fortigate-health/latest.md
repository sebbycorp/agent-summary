# fortigate-health - 2026-12-07

**Verdict: HEALTHY** — every sampled resource is far below the 80% alert threshold (CPU 0%, memory 39%, disk 0%); nothing to flag.

- Device: fw-maniak-hq — FortiGate 80F, FortiOS v7.4.11 build 2878, VDOM root, serial FGT80FTK22061709
- Sample time: 2026-12-07 09:00:05 America/Toronto (EST / 14:00:05 UTC)
- Sources: read-only `fg_system_status` + `fg_resource_usage` (monitor API). No configuration was changed.

## Resource usage (current values)

| Metric | Current | 1-min avg / max | 1-hour avg / max | 24-hour avg / max | >80%? |
|---|---|---|---|---|---|
| CPU usage | 0% (all 8 cores idle 100%) | 0% / 0% | 0% / 9% | 0% / 19% | No |
| Memory usage | 39% — 1.42 GiB used of 3.63 GiB (39.25%) | 39% / 39% | 39% / 39% | 39% / 40% | No |
| Disk usage | 0% | 0% / 0% | 0% / 0% | 0% / 0% | No |
| Sessions (IPv4) | 1,087 | 1,067 / 1,091 | 1,123 / 1,610 | 1,043 / 2,764 | n/a |
| Sessions (IPv6) | 12 | 10 / 13 | 10 / 21 | 10 / 22 | n/a |
| Session setup rate (IPv4) | 17 cps | 6 / 17 | 5 / 63 | 4 / 123 | n/a |
| Session setup rate (IPv6) | 0 cps | 0 / 0 | 0 / 5 | 0 / 8 | n/a |
| NPU-offloaded sessions | 405 (IPv6: 0) | 374 / 405 | 395 / 622 | 384 / 2,104 | n/a |
| NTurbo sessions | 28 (IPv6: 0) | 27 / 29 | 22 / 39 | 24 / 244 | n/a |
| FortiCloud log rate | 17 logs/s | 15 / 25 | 15 / 57 | 14 / 181 | n/a |
| Local disk log rate | 0 logs/s | 0 / 0 | 0 / 0 | 0 / 0 | n/a |
| FortiAnalyzer log rate | 0 logs/s | 0 / 0 | 0 / 0 | 0 / 0 | n/a |
| FortiAnalyzer→Cloud log rate | 0 logs/s | 0 / 0 | 0 / 0 | 0 / 0 | n/a |

Memory detail (from `fg_system_status`): total 3,897,774,080 B (3.63 GiB), used 1,529,958,400 B (1.42 GiB), free 1,973,321,728 B (1.84 GiB), freeable 394,493,952 B (0.37 GiB).
CPU detail: 8 cores, each reporting user 0 / system 0 / nice 0 / iowait 0 / idle 100%.

## Flags (>80%)

- **None.** No counter exceeded 80% at sample time, nor anywhere in the 1-min → 24-hour history returned by the tool.

## Notes / observations (informational, not alerts)

- CPU is effectively idle (0% current; 24-hour peak 19% on a single 10-second sample), consistent with heavy hardware offload — 405 of 1,087 IPv4 sessions are NPU-offloaded and 28 are NTurbo-accelerated, so the CP is only touching new/control-path traffic.
- Memory is pinned at 39–40% across the entire 24-hour window (avg 39%, max 40%) — flat, no upward drift, so no leak trend. ~1.84 GiB free plus 0.37 GiB freeable leaves plenty of headroom.
- Disk reads 0% and `fg_system_status` reports `log_disk_status: not_available`; `disk_lograte` is 0 while `forticloud_lograte` sustains ~14–15 logs/s, so logging is going to FortiCloud rather than a local disk — the flat local-disk counter is expected, not a fault.
- Busiest recent stretch was the 10-minute window (peak 1,610 sessions at 39 cps); the 24-hour burst peaked at 2,764 sessions / 123 cps and an NPU-session spike of 2,104 — still well within 80F capacity. Current load (1,087 sessions, 17 cps) is near the historical baseline of ~1,043.
- Read-only check: no addresses, policies, routes, VPN, or DHCP state were read-modified or written.

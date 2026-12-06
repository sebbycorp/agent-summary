# fortigate-health - 2026-12-06

**Verdict: HEALTHY** — all sampled resources well under the 80% alert threshold; nothing to flag.

- Device: fw-maniak-hq — FortiGate 80F, FortiOS v7.4.11 build 2878, VDOM root, serial FGT80FTK22061709
- Sample time: 2026-12-06 09:00:08 America/Toronto (EST / 14:00:08 UTC)
- Sources: read-only `fg_system_status` + `fg_resource_usage` (monitor API). No configuration was changed.

## Resource usage (current values)

| Metric | Current | 1-min avg / max | 1-hour max | 24-hour avg / max | >80%? |
|---|---|---|---|---|---|
| CPU usage | 0% (all 8 cores idle 100%) | 0% / 0% | 10% | 0% / 18% | No |
| Memory usage | 39% — 1.42 GiB used of 3.63 GiB (39.14%) | 39% / 39% | 39% | 38% / 40% | No |
| Disk usage | 0% | 0% / 0% | 0% | 0% / 0% | No |
| Sessions (IPv4) | 1,040 | 1,041 / 1,053 | 1,426 | 1,067 / 2,529 | n/a |
| Sessions (IPv6) | 11 | 16 / 18 | 18 | 9 / 22 | n/a |
| Session setup rate (IPv4) | 4 cps | 6 / 12 | 39 | 4 / 127 | n/a |
| Session setup rate (IPv6) | 0 cps | 0 / 1 | 6 | 0 / 6 | n/a |
| NPU-offloaded sessions | 468 (IPv6: 0) | 483 / 490 | 551 | 393 / 1,759 | n/a |
| NTurbo sessions | 14 (IPv6: 0) | 14 / 14 | 24 | 18 / 111 | n/a |
| FortiCloud log rate | 17 logs/s | 14 / 21 | 36 | 13 / 110 | n/a |
| Local disk log rate | 0 logs/s | 0 / 0 | 0 | 0 / 0 | n/a |
| FortiAnalyzer log rate | 0 logs/s | 0 / 0 | 0 | 0 / 0 | n/a |
| FortiAnalyzer→Cloud log rate | 0 logs/s | 0 / 0 | 0 | 0 / 0 | n/a |

Memory detail: total 3,897,774,080 B (3.63 GiB), used 1,525,649,408 B (1.42 GiB), free 1,978,073,088 B (1.84 GiB), freeable 394,051,584 B (0.37 GiB).

## Flags (>80%)

- **None.** No counter exceeded 80% at sample time or anywhere in the 24-hour history returned by the tool.

## Notes / observations (informational, not alerts)

- CPU is effectively idle (0% current, 24-hour peak 18%); traffic is largely hardware-offloaded — 468 of 1,040 IPv4 sessions are NPU-offloaded and 14 are NTurbo-accelerated.
- Memory is stable at 38–40% across the whole 24-hour window, so no leak trend.
- Disk reads 0% and `fg_system_status` reports `log_disk_status: not_available`; logging is going to FortiCloud (forticloud_lograte ~13–14 logs/s sustained) rather than a local disk, so the local disk counter is expected to stay flat.
- Peak session burst in the last 24 h was 2,529 sessions at a peak setup rate of 127 cps — still comfortably inside the 80F's capacity; current load (~1,040 sessions, 4 cps) is typical baseline.
- Read-only check: no addresses, policies, routes, VPN, or DHCP state were modified.

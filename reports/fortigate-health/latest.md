# fortigate-health - 2026-12-04

**Verdict: HEALTHY** — every counter returned by `fg_resource_usage` is far below the 80% alert threshold; nothing to flag.

## Device

| Field | Value |
| --- | --- |
| Hostname | fw-maniak-hq |
| Model | FortiGate 80F (FGT80F) |
| Serial | FGT80FTK22061709 |
| FortiOS | v7.4.11 build 2878 |
| VDOM | root |
| Sample time | 2026-12-04 09:00:05 America/Toronto (14:00:05 UTC) |
| Sources | `fg_system_status`, `fg_resource_usage`, `fg_log_state` (read-only) |

## Resource usage (current)

| Metric | Current | vs. 80% threshold |
| --- | --- | --- |
| CPU usage | 0% (all 8 cores 100% idle; user 0 / system 0 / iowait 0) | OK |
| Memory usage | 39% — 1,525,653,504 / 3,897,774,080 bytes (1.42 GiB / 3.63 GiB) | OK |
| Memory free / freeable | 1,979,035,648 B (1.84 GiB) free / 393,084,928 B (374 MiB) freeable | OK |
| Disk usage | 0% reported by `fg_resource_usage`; `fg_system_status` reports `log_disk_status: not_available` (no usable local log disk) | OK / see note |
| Sessions (IPv4) | 1,191 | OK |
| Sessions (IPv6) | 11 | OK |
| Session setup rate | 10 /sec (IPv4), 0 /sec (IPv6) | OK |
| NPU-offloaded sessions | 654 (IPv4), 0 (IPv6) | OK |
| NTurbo sessions | 32 (IPv4), 0 (IPv6) | OK |
| Log rate — local disk | 0 /sec | OK |
| Log rate — FortiAnalyzer | 0 /sec | OK |
| Log rate — FortiCloud | 19 /sec | OK |
| Log rate — FortiAnalyzer cloud | 0 /sec | OK |

## Historical context (from `fg_resource_usage`)

| Metric | 1-min avg / max | 1-hour avg / max | 24-hour avg / max |
| --- | --- | --- | --- |
| CPU % | 0 / 0 | 0 / 21 | 0 / 21 |
| Memory % | 39 / 39 | 38 / 39 | 38 / 40 |
| Disk % | 0 / 0 | 0 / 0 | 0 / 0 |
| Sessions (IPv4) | 1,096 / 1,191 | 971 / 1,393 | 973 / 2,402 |
| Sessions (IPv6) | 12 / 19 | 11 / 19 | 10 / 21 |
| Setup rate (IPv4) | 8 / 26 | 4 / 105 | 3 / 105 |
| Setup rate (IPv6) | 0 / 0 | 0 / 6 | 0 / 7 |
| NPU sessions (IPv4) | 563 / 654 | 505 / 746 | 433 / 1,658 |
| NTurbo sessions (IPv4) | 23 / 32 | 22 / 69 | 20 / 69 |
| FortiCloud log rate | 18 / 56 | 12 / 56 | 11 / 56 |

## Findings

- **CPU — OK.** 0% right now, all 8 cores idle, and the worst reading in the last 24 hours was only 21%. No forward-path, scan, or inspection pressure.
- **Memory — OK.** Steady at 38–40% (24-hour peak 40%); no upward drift or leak signature. ~2.2 GiB remains free or freeable out of 3.63 GiB.
- **Disk — informational only.** The API returns disk 0% and `log_disk_status: not_available`, and the local disk log rate is 0/sec: logging is going to FortiCloud (11–19 /sec), not to a local disk. Treat the disk % as *not observable* rather than as a clean reading.
- **Sessions — OK.** 1,191 IPv4 sessions versus a 24-hour peak of 2,402 — currently under half of the daily high. ~55% (654) are NPU-offloaded and 32 are NTurbo-accelerated, which is why CPU stays flat.
- **Setup rate — OK.** 10 /sec current versus a 24-hour peak of 105 /sec; no flood-like or sweep behaviour.
- **IPv6 — OK.** Negligible but stable volume (11 sessions, 0 /sec setup, 24-hour peak 21 sessions / 7 /sec).
- **Log delivery — OK.** FortiCloud is the active log sink at 19 /sec (24-hour peak 56 /sec); FortiCloud log storage shows 0 of a 500,000,000-byte quota used. Local-disk and FortiAnalyzer rates are 0 as expected (both disabled).
- **No counter exceeded 80%.** No action required.

## Notes / caveats

- Read-only check: no configuration, policy, address, VIP, route, VPN, or DHCP object was created, modified, enabled, or disabled.
- All figures are taken verbatim from the tool responses above; nothing was inferred or estimated.
- Disk utilisation is not truly observable from these endpoints — if disk health must be covered by this daily check, a source that exposes the local log disk is needed (currently `not_available`).

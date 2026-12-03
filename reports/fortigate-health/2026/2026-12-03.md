# fortigate-health - 2026-12-03

**Verdict: HEALTHY** — all reported resource counters are far below the 80% alert threshold; nothing to flag.

## Device

| Field | Value |
| --- | --- |
| Hostname | fw-maniak-hq |
| Model | FortiGate 80F (FGT80F) |
| Serial | FGT80FTK22061709 |
| FortiOS | v7.4.11 build 2878 |
| VDOM | root |
| Sample time | 2026-12-03 09:00:06 America/Toronto (14:00:06 UTC) |
| Sources | `fg_system_status`, `fg_resource_usage` (read-only) |

## Resource usage (current)

| Metric | Current | vs. 80% threshold |
| --- | --- | --- |
| CPU usage | 0% (all 8 cores ~100% idle; one core at 1% user) | OK |
| Memory usage | 39% — 1,524,408,320 / 3,897,774,080 bytes (1.42 GiB / 3.63 GiB) | OK |
| Memory free / freeable | 1,980,772,352 B (1.84 GiB) free / 392,593,408 B (374 MiB) freeable | OK |
| Disk usage | 0% reported by `fg_resource_usage`; `fg_system_status` reports `log_disk_status: not_available` (no usable local log disk) | OK / see note |
| Sessions (IPv4) | 1,195 | OK |
| Sessions (IPv6) | 9 | OK |
| Session setup rate | 11 /sec (IPv4), 0 /sec (IPv6) | OK |
| NPU-offloaded sessions | 578 (IPv4), 0 (IPv6) | OK |
| NTurbo sessions | 26 (IPv4), 0 (IPv6) | OK |
| Log rate — local disk | 0 /sec | OK |
| Log rate — FortiAnalyzer | 0 /sec | OK |
| Log rate — FortiCloud | 11 /sec | OK |
| Log rate — FortiAnalyzer cloud | 0 /sec | OK |

## Historical context (from `fg_resource_usage`)

| Metric | 1-min avg / max | 1-hour avg / max | 24-hour avg / max |
| --- | --- | --- | --- |
| CPU % | 0 / 0 | 0 / 5 | 0 / 17 |
| Memory % | 39 / 39 | 39 / 39 | 38 / 40 |
| Disk % | 0 / 0 | 0 / 0 | 0 / 0 |
| Sessions (IPv4) | 1,177 / 1,223 | 1,088 / 1,695 | 1,051 / 2,973 |
| Sessions (IPv6) | 9 / 10 | 10 / 19 | 10 / 22 |
| Setup rate (IPv4) | 9 / 22 | 5 / 67 | 4 / 166 |
| Setup rate (IPv6) | 0 / 1 | 0 / 8 | 0 / 8 |
| NPU sessions (IPv4) | 583 / 603 | 518 / 831 | 478 / 2,264 |
| NTurbo sessions (IPv4) | 25 / 27 | 20 / 41 | 19 / 86 |
| FortiCloud log rate | 16 / 35 | 12 / 44 | 12 / 74 |

## Findings

- **CPU — OK.** Flatlined at 0% now; worst case in the last 24 hours was 17%. No sign of forward-path or scanning pressure.
- **Memory — OK.** Steady at 38–40% all day (peak 40%). No upward drift, no leak signature; ~2.2 GiB still free or freeable.
- **Disk — informational only.** The API returns disk 0% and `log_disk_status: not_available`, and the local disk log rate is 0/sec: logging is going to FortiCloud (11–16 /sec), not to a local disk. This is a reporting gap on the disk row, not a disk-pressure condition — treat the disk % as not applicable rather than as a clean reading.
- **Sessions — OK.** 1,195 IPv4 sessions against a 24-hour peak of 2,973; ~49% of those (578) are NPU-offloaded and 26 are NTurbo-accelerated, so CPU load stays minimal.
- **Setup rate — OK.** 11 /sec current vs. a 24-hour peak of 166 /sec; no flood-like behaviour.
- **IPv6 — OK.** Negligible volume (9 sessions, 0 /sec setup) but present and stable.
- **No counter exceeded 80%.** No action required.

## Notes / caveats

- Read-only check: no configuration, policy, address, route, VPN, or DHCP object was created, modified, enabled, or disabled.
- All figures above are taken verbatim from the two tool responses; nothing was inferred or estimated.
- Disk utilisation is not truly observable here — if disk health needs to be covered by this daily check, it requires a source that exposes the local log disk (currently `not_available`).

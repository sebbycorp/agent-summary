# fortigate-health - 2026-12-05

**Verdict: HEALTHY** - no resource counter exceeded 80%; all metrics well within normal home-lab range.

- Device: **fw-maniak-hq** / FortiGate 80F (FGT80F), serial FGT80FTK22061709
- FortiOS **v7.4.11 build 2878**, VDOM `root`
- Sample time: 2026-12-05 09:00 EST (14:00:05 UTC) - source: `fg_system_status` + `fg_resource_usage`

## Resource usage (live)

| Metric | Current | 1-min avg | 24-h max | 24-h min | 24-h avg | Status |
| --- | --- | --- | --- | --- | --- | --- |
| CPU (all 8 cores) | 0% (100% idle) | 0% | 20% | 0% | 0% | OK |
| Memory | 39% (1.42 GiB / 3.63 GiB) | 39% | 40% | 39% | 39% | OK |
| Disk | n/a - `log_disk_status: not_available` | n/a | n/a | n/a | n/a | Not reported |
| Sessions (IPv4) | 1,216 | 1,185 | 1,915 | 648 | 1,039 | OK |
| Sessions (IPv6) | 17 | 12 | 22 | 3 | 9 | OK |
| Session setup rate (IPv4) | 23 new/s | 6 new/s | 132 new/s | 0 | 3 new/s | OK |
| Session setup rate (IPv6) | 0 new/s | 0 new/s | 7 new/s | 0 | 0 new/s | OK |
| NPU-offloaded sessions (v4) | 488 | 479 | 840 | 295 | 454 | OK |
| NPU-offloaded sessions (v6) | 0 | 0 | 0 | 0 | 0 | OK |
| NTurbo-accelerated sessions (v4) | 27 | 26 | 184 | 12 | 20 | OK |
| NTurbo-accelerated sessions (v6) | 0 | 0 | 0 | 0 | 0 | OK |
| Disk log rate | 0 msg/s | 0 | 0 | 0 | 0 | OK |
| FortiAnalyzer log rate | 0 msg/s | 0 | 0 | 0 | 0 | OK |
| FortiCloud log rate | 12 msg/s | 14 | 97 | 3 | 12 | OK |
| FortiAnalyzer-to-cloud log rate | 0 msg/s | 0 | 0 | 0 | 0 | OK |

## Memory detail

| Field | Bytes | GiB |
| --- | --- | --- |
| Total | 3,897,774,080 | 3.63 |
| Used | 1,526,046,720 | 1.42 |
| Free | 1,978,200,064 | 1.84 |
| Freeable (cache/buffers) | 393,527,296 | 0.37 |

## Flags (>80%)

- None. No CPU, memory, session, or setup-rate counter is anywhere near the 80% threshold.

## Notes / caveats

- **Disk usage could not be assessed**: the API returned `log_disk_status: not_available` and disk usage of 0% across all windows - expected on an 80F (no local disk). Logging is going to FortiCloud (`forticloud_lograte` averaging ~12-14 msg/s), and local disk/FortiAnalyzer log rates are 0.
- CPU peaked at only 20% over the trailing 24 h; current reading is fully idle on all 8 cores.
- Memory is remarkably flat (39-40% for the entire 24 h window) - no leak trend.
- Session count (1,216) is trending up over the last 10 minutes (943 -> 1,216) but remains below the 24-h peak of 1,915; normal diurnal traffic.
- ~40% of sessions (488 of 1,216) are NPU-hardware offloaded; 27 are NTurbo-accelerated.
- This check was **read-only** - no configuration was created, modified, or removed.

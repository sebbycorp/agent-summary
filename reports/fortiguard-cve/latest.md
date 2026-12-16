# fortiguard-cve - 2026-12-16
review: recent FortiOS PSIRT advisories exist; fw-maniak-hq runs FortiOS 7.4.11 and at least 3 advisories in the last 30 days affect 7.4.x, including one that explicitly affects 7.4.0-7.4.12.

- Firewall: fw-maniak-hq
- Model: FortiGate 80F
- Serial: FGT80FTK22061709
- Running FortiOS: v7.4.11 build 2878
- Window reviewed: last 30 days
- Sources: FortiGuard PSIRT RSS and Outbreak Alerts RSS fetched in this run

| date | advisory id / alert | CVE ids | product | affects 7.4.11? | link |
|---|---|---|---|---|---|
| 2026-12-09 | FG-IR-26-288 | CVE-2026-142392 | FortiOS SSL-VPN | yes | https://fortiguard.fortinet.com/psirt/FG-IR-26-288 |
| 2026-12-09 | FG-IR-26-287 | CVE-2026-142391 | FortiOS SSL-VPN portal | yes | https://fortiguard.fortinet.com/psirt/FG-IR-26-287 |
| 2026-12-09 | FG-IR-26-289 | CVE-2026-144390 | FortiOS / CAPWAP | yes | https://fortiguard.fortinet.com/psirt/FG-IR-26-289 |

Notes:
- FG-IR-26-288 CSAF states known affected: FortiOS >=7.4.0 and <=7.4.12; known not affected includes 7.4.13.
- FG-IR-26-287 CSAF states known affected: FortiOS 7.4 all versions; fixed release for 7.4 is not specified in the feed, so 7.4.11 is treated as affected.
- FG-IR-26-289 CSAF states known affected: FortiOS 7.4 all versions; fixed release for 7.4 is not specified in the feed, so 7.4.11 is treated as affected.
- Other PSIRT items in the last 30 days fetched in this session concerned other Fortinet products, not FortiOS/FortiGate/FortiAP/FortiProxy on this firewall.
- No Outbreak Alert items in the last 30 days mentioning Fortinet products relevant to FortiOS/FortiGate/FortiAP/FortiProxy were present in the fetched RSS feed.

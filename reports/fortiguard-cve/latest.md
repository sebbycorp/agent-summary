# fortiguard-cve - 2026-12-17
Review: 4 FortiOS PSIRT advisories in the last 30 days concern FortiGate/FortiOS; 1 affects FortiOS 7.4.11, 1 does not, and 2 require checking the full advisory because the feed/CSAF excerpt does not state the exact 7.4 fixed version.

- Firewall: fw-maniak-hq
- Model: FortiGate 80F
- FortiOS: v7.4.11 build 2878
- Window reviewed: last 30 days
- Feeds: PSIRT RSS and Outbreak Alerts RSS fetched successfully

| Date | Advisory ID / Alert | CVE ID(s) | Product | Affects 7.4.11? | Link |
|---|---|---|---|---|---|
| 2026-12-09 | FG-IR-26-291 | CVE-2026-149133 | FortiOS | no | https://fortiguard.fortinet.com/psirt/FG-IR-26-291 |
| 2026-12-09 | FG-IR-26-289 | CVE-2026-144390 | FortiOS | check advisory | https://fortiguard.fortinet.com/psirt/FG-IR-26-289 |
| 2026-12-09 | FG-IR-26-288 | CVE-2026-142392 | FortiOS SSL-VPN | yes | https://fortiguard.fortinet.com/psirt/FG-IR-26-288 |
| 2026-12-09 | FG-IR-26-287 | CVE-2026-142391 | FortiOS Web-Mode SSL-VPN | check advisory | https://fortiguard.fortinet.com/psirt/FG-IR-26-287 |

Notes:
- FG-IR-26-291 CSAF says FortiOS 7.4 is "Not Applicable".
- FG-IR-26-288 CSAF explicitly lists affected range `FortiOS >=7.4.0|<=7.4.12`; 7.4.11 is affected. Fix listed: upgrade to 7.4.13 or above.
- FG-IR-26-289 and FG-IR-26-287 are FortiOS advisories within the last 30 days, but the RSS/quick CSAF inspection did not expose an exact 7.4 affected range in the fetched text, so they are marked `check advisory` per instruction.
- No Outbreak Alert items in the last 30 days were about Fortinet products / FortiOS / FortiGate / FortiAP.

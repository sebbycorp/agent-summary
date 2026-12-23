# fortiguard-cve - 2026-12-23
review: FortiOS 7.4.11 is affected by multiple FortiOS PSIRT advisories published in the last 30 days; no Fortinet product outbreak alerts were listed in the last 30 days.

- Firewall: fw-maniak-hq (FortiGate 80F)
- FortiOS: v7.4.11 build 2878
- Window reviewed: last 30 days ending 2026-12-23 (America/Toronto)
- Feeds fetched successfully: PSIRT advisories RSS, Outbreak Alerts RSS

| Date | Advisory ID / Alert | CVE ID(s) | Product | Affects 7.4.11? | Link |
|---|---|---|---|---|---|
| 2026-12-14 | FG-IR-26-297 | CVE-2026-123158 | check advisory | check | https://fortiguard.fortinet.com/psirt/FG-IR-26-297 |
| 2026-12-09 | FG-IR-26-288 | CVE-2026-142392 | FortiOS SSL-VPN | yes | https://fortiguard.fortinet.com/psirt/FG-IR-26-288 |
| 2026-12-09 | FG-IR-26-289 | CVE-2026-144390 | FortiOS / CAPWAP | yes | https://fortiguard.fortinet.com/psirt/FG-IR-26-289 |
| 2026-12-09 | FG-IR-26-291 | CVE-2026-149133 | FortiOS / IKEd | no | https://fortiguard.fortinet.com/psirt/FG-IR-26-291 |
| 2026-12-09 | FG-IR-26-287 | CVE-2026-142391 | FortiOS SSL-VPN portal | yes | https://fortiguard.fortinet.com/psirt/FG-IR-26-287 |

Notes:
- FG-IR-26-288 explicitly affects FortiOS 7.4.0 through 7.4.12; 7.4.13 is listed fixed.
- FG-IR-26-289 lists "FortiOS 7.4 all versions" as affected; no fixed 7.4 release is listed yet, so 7.4.11 is affected.
- FG-IR-26-291 lists FortiOS 7.4 all versions as not affected.
- FG-IR-26-287 lists "FortiOS 7.4 all versions" as affected; no fixed 7.4 release is listed yet, so 7.4.11 is affected.
- FG-IR-26-297 appeared in the PSIRT feed within the last 30 days, but the feed excerpt available in-session did not expose affected-version details for FortiOS/FortiGate/FortiAP/FortiProxy SSL-VPN; advisory should be checked directly.
- Other PSIRT items in the last 30 days were for FortiManager/FortiAnalyzer/FortiWeb/FortiMail/FortiNDR/FortiRecorder/FortiVoice rather than FortiOS/FortiGate/FortiAP/FortiProxy SSL-VPN, so they are excluded from the table per scope.
- No Outbreak Alert feed items in the last 30 days mentioned Fortinet products.

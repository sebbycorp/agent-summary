# fortiguard-cve - 2026-12-15
Review/action needed: fw-maniak-hq is running FortiOS 7.4.11, and 7 recent FortiGuard PSIRT advisories in the last 30 days affect FortiOS 7.4.11; no Fortinet-specific outbreak alerts were listed in the last 30 days.

Managed firewall: **fw-maniak-hq**  
Model: **FortiGate 80F**  
Serial: **FGT80FTK22061709**  
Running version: **FortiOS v7.4.11 build 2878**

| Date | Advisory ID / alert | CVE IDs | Product | Affects 7.4.11? | Link |
|---|---|---|---|---|---|
| 2026-12-14 | FG-IR-26-297 | CVE-2026-123158 | Not FortiOS/FortiGate/FortiAP/FortiProxy SSL-VPN in feed snippet | check advisory | https://fortiguard.fortinet.com/psirt/FG-IR-26-297 |
| 2026-12-10 | FG-IR-26-290 | CVE-2026-147577 | FortiGate / FortiProxy | no | https://fortiguard.fortinet.com/psirt/FG-IR-26-290 |
| 2026-12-10 | FG-IR-26-289 | CVE-2026-144390 | FortiOS / FortiGate / FortiProxy (CAPWAP) | yes | https://fortiguard.fortinet.com/psirt/FG-IR-26-289 |
| 2026-12-10 | FG-IR-26-288 | CVE-2026-142392 | FortiOS / FortiGate / FortiProxy SSL-VPN | yes | https://fortiguard.fortinet.com/psirt/FG-IR-26-288 |
| 2026-12-10 | FG-IR-26-287 | CVE-2026-142391 | FortiOS / FortiGate / FortiProxy SSL-VPN | yes | https://fortiguard.fortinet.com/psirt/FG-IR-26-287 |
| 2026-12-10 | FG-IR-26-295 | CVE-2026-149137 | FortiGate / FortiProxy | yes | https://fortiguard.fortinet.com/psirt/FG-IR-26-295 |
| 2026-12-10 | FG-IR-26-293 | CVE-2026-149135 | FortiGate / FortiProxy | yes | https://fortiguard.fortinet.com/psirt/FG-IR-26-293 |
| 2026-12-10 | FG-IR-26-292 | CVE-2026-149134 | FortiGate / FortiProxy | no | https://fortiguard.fortinet.com/psirt/FG-IR-26-292 |
| 2026-12-10 | FG-IR-26-291 | CVE-2026-149133 | FortiOS / FortiGate / FortiProxy | no | https://fortiguard.fortinet.com/psirt/FG-IR-26-291 |
| 2026-12-10 | FG-IR-26-282 | CVE-2026-142385 | FortiGate / FortiProxy | no | https://fortiguard.fortinet.com/psirt/FG-IR-26-282 |
| 2026-12-09 | FG-IR-26-280 | CVE-2026-142383 | FortiGate / FortiProxy | yes | https://fortiguard.fortinet.com/psirt/FG-IR-26-280 |

Notes:
- FortiOS 7.4.11 is explicitly affected by: FG-IR-26-280, FG-IR-26-287, FG-IR-26-288, FG-IR-26-289, FG-IR-26-293, FG-IR-26-295.
- FG-IR-26-290 and FG-IR-26-292 explicitly say FortiGate/FortiProxy 7.4 are not affected.
- FG-IR-26-291 explicitly says FortiOS 7.4 is not affected.
- FG-IR-26-282 affects FortiOS 7.4.0 through 7.4.7, so 7.4.11 is not affected.
- The PSIRT RSS feed provides very little inline detail; affected-version decisions above were checked against the linked advisory pages fetched in this session.
- No outbreak alerts in the last 30 days mentioned Fortinet products.

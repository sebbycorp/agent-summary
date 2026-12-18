# fortiguard-cve - 2026-12-18
Review needed: 1 recent Fortinet PSIRT advisory is relevant to FortiGate-class infrastructure, but it affects FortiWeb, not this firewall; no recent FortiOS/FortiGate/FortiAP/FortiProxy SSL-VPN exposure for FortiOS 7.4.11 was found in the fetched feeds.

Device: **fw-maniak-hq**  
Model: **FortiGate 80F**  
FortiOS: **v7.4.11 build 2878**

| date | advisory id / alert | CVE ids | product | affects 7.4.11? | link |
|---|---|---|---|---|---|
| 2026-12-09 | FG-IR-26-280 | CVE-2026-142383 | FortiWeb GUI | no | https://fortiguard.fortinet.com/psirt/FG-IR-26-280 |
| 2026-12-09 | FG-IR-26-297 | CVE-2026-123158 | OpenSSH / Fortinet products confirmed NOT impacted incl. FortiOS, FortiAP, FortiProxy | no | https://fortiguard.fortinet.com/psirt/FG-IR-26-297 |

Notes:
- Feeds fetched successfully this run: PSIRT `https://filestore.fortinet.com/fortiguard/rss/ir.xml` and Outbreak Alerts `https://filestore.fortinet.com/fortiguard/rss/outbreakalert.xml`.
- Last-30-days filter applied.
- No Outbreak Alert items in the last 30 days were about Fortinet products.
- FG-IR-26-280 affects FortiWeb 7.4.10 through 7.4.13, not FortiOS/FortiGate 7.4.11.
- FG-IR-26-297 explicitly lists FortiOS, FortiAP, and FortiProxy as confirmed **not impacted**.

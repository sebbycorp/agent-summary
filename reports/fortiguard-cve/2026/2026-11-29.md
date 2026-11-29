# fortiguard-cve - 2026-11-29

**VERDICT: ACTION NEEDED — FortiOS 7.4.11 build 2878 on fw-maniak-hq is inside the affected range of 4 FortiOS advisories (3 CRITICAL, incl. CVE-2026-126259 CVSS 9.0). Fixed release is 7.4.13; no 7.4.12 exists. Plan an upgrade.**

## Target

| Field | Value |
|---|---|
| Hostname | fw-maniak-hq |
| Model | FortiGate 80F (FGT80F) |
| Serial | FGT80FTK22061709 |
| FortiOS | **v7.4.11 build 2878** |
| vDOM checked | root |
| Check date | 2026-11-29 (America/Toronto) |
| 30-day window | 2026-10-30 → 2026-11-29 |

## Feeds fetched this session

| Feed | URL | Status |
|---|---|---|
| PSIRT IR advisories | https://filestore.fortinet.com/fortiguard/rss/ir.xml | OK (50 items) |
| Outbreak Alerts | https://filestore.fortinet.com/fortiguard/rss/outbreakalert.xml | OK (20 items) |
| CSAF detail JSON | https://filestore.fortinet.com/fortiguard/psirt/csaf_*.json | OK (9 files pulled for version ranges) |

Both feeds were reachable. Affected/not-affected calls below are taken from the CSAF `product_status.known_affected` and `remediations` fields, not inferred.

## PSIRT advisories in window affecting FortiOS / FortiGate

Six FortiOS advisories published in the window. Four of them list a FortiOS 7.4 affected range that 7.4.11 must be compared against; the remaining two explicitly exclude 7.4.

| Date (pub → rev) | Advisory | CVE | Product | Affects 7.4.11? | Link |
|---|---|---|---|---|---|
| 2026-11-10 → 2026-11-16 | FG-IR-26-273 — Missing authentication for critical function in HA (CVSS 9.0 CRITICAL) | CVE-2026-126259 | FortiOS | **YES** — affected `>=7.4.0\|<=7.4.12`, fixed **7.4.13** | https://fortiguard.fortinet.com/psirt/FG-IR-26-273 |
| 2026-11-10 → 2026-11-13 | FG-IR-26-268 — Numeric truncation error in bgp daemon (CVSS 9.6 CRITICAL) | CVE-2026-126254 | FortiOS, FortiSASE | **YES** — affected `>=7.4.0\|<=7.4.12`, fixed **7.4.13** | https://fortiguard.fortinet.com/psirt/FG-IR-26-268 |
| 2026-11-10 → 2026-11-10 | FG-IR-26-267 — Authentication bypass by primary weakness in ospf daemon (CVSS 9.3 CRITICAL) | CVE-2026-126253 | FortiOS, FortiSASE | **YES** — affected `>=7.4.0\|<=7.4.12`, fixed **7.4.13** | https://fortiguard.fortinet.com/psirt/FG-IR-26-267 |
| 2026-11-10 → 2026-11-10 | FG-IR-26-269 — Path traversal in sshd, auth bypass via crafted credentials (CVSS 7.4 HIGH) | CVE-2026-126255 | FortiOS, FortiSASE, FortiPAM | **YES** — affected `>=7.4.0\|<=7.4.12`, fixed **7.4.13** | https://fortiguard.fortinet.com/psirt/FG-IR-26-269 |
| 2026-11-10 → 2026-11-12 | FG-IR-26-193 — SSL-VPN improper certificate validation, MITM on portal↔backend channel (CVSS 7.7 HIGH) | CVE-2026-121528 | FortiOS SSL-VPN | **NO** — affected `>=7.4.0\|<=7.4.9`; fixed at **7.4.10**, so 7.4.11 is past the fix | https://fortiguard.fortinet.com/psirt/FG-IR-26-193 |
| 2026-11-10 → 2026-11-10 | FG-IR-26-195 — Broken access control in RADIUS admin two-factor (CVSS 5.9 MEDIUM) | CVE-2026-121530 | FortiOS | **NO** — CSAF lists FortiOS 7.4 "all versions" as not affected; remediation "FortiOS 7.4: Not Applicable" | https://fortiguard.fortinet.com/psirt/FG-IR-26-195 |

## FortiGate-relevant advisories on *other* products (not FortiOS — review only)

These appear in the feed as FortiGate-adjacent (privilege escalation **onto managed FortiGates**, FortiGate-management FGFM protocol, RADIUS used by FortiGates) but the vulnerable software is FortiManager/FortiAnalyzer, so FortiOS 7.4.11 is not itself the vulnerable component.

| Date (pub → rev) | Advisory | CVE | Product | Affects 7.4.11? | Link |
|---|---|---|---|---|---|
| 2026-11-10 → 2026-11-24 | FG-IR-26-225 — Template engine injection; low-priv Device Manager admin gains super admin **on managed FortiGates** (CVSS 8.4 HIGH) | CVE-2026-126180 | FortiManager, FortiManager Cloud | **NO** (no FortiOS in CSAF product tree) — verify FortiManager is ≥ 7.4.12 | https://fortiguard.fortinet.com/psirt/FG-IR-26-225 |
| 2026-11-10 → 2026-11-10 | FG-IR-26-275 — FGFM elevation before registration password verified; unauth code exec via crafted FGFM packets (CVSS 9.0 CRITICAL) | CVE-2026-126261 | FortiManager | **NO** (FortiManager-only per CSAF) — verify FortiManager ≥ 7.4.6 / 8.0.1; protect the FGFM port | https://fortiguard.fortinet.com/psirt/FG-IR-26-275 |
| 2026-11-10 → 2026-11-24 | FG-IR-26-247 — Improper certificate validation in RADIUS (CVSS 7.5 HIGH) | not stated in feed — check advisory | FortiAnalyzer/Cloud, FortiManager/Cloud, FortiSASE Sovereign | **NO** (FortiOS not listed) — check advisory if this FortiGate authenticates admins via RADIUS to those hosts | https://fortiguard.fortinet.com/psirt/FG-IR-26-247 |

## Outbreak Alerts in window

Only two alerts fall inside the 30-day window; **neither names FortiOS, FortiGate, FortiAP or FortiProxy**, so no Fortinet-product exposure is claimed by the feed.

| Date | Alert | CVE | Product | Affects 7.4.11? | Link |
|---|---|---|---|---|---|
| 2026-11-19 | PHP2Shell Remote Code Execution Vulnerabilities | not stated in feed | PHP application runtimes (no Fortinet product named) | **NO** | https://fortiguard.fortinet.com/outbreak-alert/php2shell |
| 2026-11-18 | Refrigeration Control Systems Attack | not stated in feed | Danfoss / Copeland / Dixell refrigeration controllers (no Fortinet product named) | **NO** | https://fortiguard.fortinet.com/outbreak-alert/refrigeration-control-systems-attack |

## FortiAP

**No FortiAP item in either feed this window** — the string "FortiAP" does not appear in any of the 50 IR items or 20 Outbreak Alerts fetched today. The managed FortiAPs' firmware version was not supplied with this task's context and no read-only tool exposes it, so it was not matched. Re-check the FortiAP firmware (e.g. FP231F v7.4.x) against PSIRT whenever a FortiAP advisory does publish.

## Coverage notes

- 50 IR items fetched; 46 carry pubDate 2026-11-10, plus 2026-11-18, 2026-11-20, 2026-11-02 and 2026-10-26 items — all within the 30-day window by publication or latest revision.
- 7 of the 50 IR items name FortiOS / FortiGate / FortiProxy / FortiAP in their description (FG-IR-26-273, -268, -267, -269, -193, -195 and -225). FG-IR-26-275 (FGFM, the FortiGate management protocol) and FG-IR-26-247 (RADIUS, used for FortiGate admin authentication) are additionally listed above because they bear on this FortiGate even though their description text does not name FortiOS. The remaining 41 target FortiManager, FortiAnalyzer, FortiMail, FortiAuthenticator, FortiVoice/FortiRecorder, FortiSASE, FortiPAM, or third-party stacks (Oracle Java, NGINX, Node.js, Linux kernel) and do not apply to a FortiGate 80F.
- The RSS `description` text carries no CVE ids for the FortiOS items and no version ranges at all — CVE ids and the affected/fixed ranges above were read from the paired CSAF JSON on filestore.fortinet.com. FG-IR-26-247's CVE is not exposed in the RSS and is marked "check advisory" rather than guessed.

## Recommended actions

1. **Upgrade FortiOS 7.4.11 → 7.4.13.** No 7.4.12 exists; 7.4.11 is not a fixed release. This clears FG-IR-26-273, FG-IR-26-268, FG-IR-26-267 and FG-IR-26-269 in one step.
2. **Until patched, enable FGCP/FGSP authentication.** FG-IR-26-273 is exploitable only by an attacker adjacent to the HA segment. On affected versions the vendor mitigation is `config system ha` → `set password`, `set encryption enable`, `set authentication enable`; add `config system standalone-cluster` / `config system autoscale` PSK secrets if those features are in use. Confirm whether HA/FGSP/autoscale is enabled on this unit.
3. **IPS virtual patch for FG-IR-26-273.** FortiGuard publishes virtual patch `FG-VD-61445.0day.` in FMWP db update 26.082 — verify the IPS engine/signature database on the 80F is at or past that update.
4. **Reduce exposure of the three CRITICALs.** FG-IR-26-268 (bgpd) and FG-IR-26-267 (ospfd) require a configured BGP/OSPF peer or a position on that routing adjacency network; if this 80F runs dynamic routing, restrict peering to trusted neighbours and apply prefix filtering. FG-IR-26-269 targets the FortiOS SSH daemon and is reachable by unauthenticated attackers — disable SSH admin access if it is not required, otherwise limit it to trusted administrative source addresses.
5. **FortiManager hygiene.** FG-IR-26-225 lets a low-privileged Device Manager admin take super admin on managed FortiGates, and FG-IR-26-275 is a CRITICAL unauthenticated FGFM issue. If this 80F is centrally managed, confirm FortiManager is ≥ 7.4.12 and that the FGFM port (541) is not reachable from untrusted networks.
6. SSL-VPN posture is acceptable for now: FG-IR-26-193 was fixed at 7.4.10 and 7.4.11 is past it. Note the 7.4 line always enforces the remote-HTTPS certificate check, so no config change is pending there.

---

*Generated read-only by fortigate_cve_watch. All rows sourced from ir.xml, outbreakalert.xml and the paired CSAF JSON fetched during this run; no advisory or CVE id was invented. No configuration was read beyond `system status`, and nothing on the firewall was changed.*

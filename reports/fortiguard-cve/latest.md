# fortiguard-cve - 2026-12-07

**Verdict: ACTION NEEDED** — fw-maniak-hq runs FortiOS **v7.4.11 (build 2878)**, which is inside the affected range (7.4.0 – 7.4.12) of four FortiOS advisories published in the last 30 days, three of them CVSS ≥ 9.0. Upgrade to **FortiOS 7.4.13 or above**.

## Device under review

| Field | Value |
|---|---|
| Hostname | fw-maniak-hq |
| Model | FortiGate 80F (FGT80F) |
| Serial | FGT80FTK22061709 |
| FortiOS | v7.4.11, build 2878 |
| VDOM | root |
| Load at check time | CPU 0% user / 0% system (100% idle, 8 cores), mem 1.53 GB used of 3.90 GB |
| Managed FortiAPs | No FortiAP firmware context supplied for this device — FortiAP-specific advisories marked `check advisory` |

Feeds read this run (both reachable, fetched 2026-12-07 14:30 UTC):
- PSIRT IR advisories — `https://filestore.fortinet.com/fortiguard/rss/ir.xml` (50 items, lastBuildDate Mon, 07 Dec 2026 14:15:09 +0000)
- Outbreak Alerts — `https://filestore.fortinet.com/fortiguard/rss/outbreakalert.xml` (20 items; corresponds to https://fortiguard.fortinet.com/outbreak-alert)

Affected-version cells below were taken from the **advisory pages themselves** (the RSS description does not carry version ranges), not invented.

## FortiOS / FortiGate / FortiAP advisories — last 30 days

| Date (pub) | Advisory | CVE id | Product | CVSSv3 | Affects 7.4.11? | Link |
|---|---|---|---|---|---|---|
| 2026-11-10 (rev 11-16) | FG-IR-26-273 — Unauthenticated adjacent command execution via HA (missing auth for critical function, CWE-306) | CVE-2026-126259 | FortiOS (HA FGSP + standalone-config-sync / autoscale; FGCP HA clusters also affected) | 9.0 | **YES** — 7.4.0 through 7.4.12, fix 7.4.13 | https://fortiguard.fortinet.com/psirt/FG-IR-26-273 |
| 2026-11-10 (rev 11-13) | FG-IR-26-268 — Numeric truncation in bgpd (CWE-197) | CVE-2026-126254 | FortiOS / FortiSASE (bgp daemon) | 9.6 | **YES** — 7.4.0 through 7.4.12, fix 7.4.13 | https://fortiguard.fortinet.com/psirt/FG-IR-26-268 |
| 2026-11-10 | FG-IR-26-267 — Authentication bypass by primary weakness in ospfd (CWE-305) | CVE-2026-126253 | FortiOS / FortiSASE (ospf daemon) | 9.3 | **YES** — 7.4.0 through 7.4.12, fix 7.4.13 | https://fortiguard.fortinet.com/psirt/FG-IR-26-267 |
| 2026-11-10 | FG-IR-26-269 — Path traversal in sshd → unauthenticated auth bypass (CWE-24) | CVE-2026-126255 | FortiOS / FortiSASE / FortiPAM (ssh daemon) | 7.4 | **YES** — 7.4.0 through 7.4.12, fix 7.4.13 | https://fortiguard.fortinet.com/psirt/FG-IR-26-269 |
| 2026-11-10 (rev 11-12) | FG-IR-26-193 — SSL-VPN improper certificate validation (CWE-295), MITM between SSLVPN portal and backend site | CVE-2026-121528 | FortiOS SSL-VPN | 7.7 | **NO** — affected 7.4.0 through 7.4.9, fixed in 7.4.10 (we run 7.4.11) | https://fortiguard.fortinet.com/psirt/FG-IR-26-193 |
| 2026-11-10 | FG-IR-26-195 — Improper authentication in Remote RADIUS admin two-factor (CWE-287) | CVE-2026-121530 | FortiOS admin TFA (RADIUS) | 5.9 | **NO** — advisory lists FortiOS 7.4 as "Not affected" (only 7.6.0–7.6.6 affected) | https://fortiguard.fortinet.com/psirt/FG-IR-26-195 |
| 2026-10-13 (rev **2026-12-04**, inside window) | FG-IR-26-182 — Double free in signal handler of newcli daemon (CWE-415) | CVE-2026-106175 | FortiOS, FortiProxy, FortiSwitch (local authenticated CLI) | 2.1 | **YES** — advisory lists "FortiOS 7.4 all versions" → migrate to a fixed release | https://fortiguard.fortinet.com/psirt/FG-IR-26-182 |
| 2026-11-10 (rev 11-24) | FG-IR-26-225 — Template-engine injection in FortiManager → low-priv Device Manager admin gains **super admin on managed FortiGates** (CWE-1336) | CVE-2026-126180 | FortiManager / FortiManager Cloud (FortiOS is the escalation target, not the vulnerable product) | 8.4 | NO for FortiOS itself — **check advisory** if fw-maniak-hq is managed by FortiManager (affected FortiManager 7.4.0–7.4.11, fix 7.4.12) | https://fortiguard.fortinet.com/psirt/FG-IR-26-225 |

Note: pubDate for the 2026-11-10 batch is the initial publication; several of these were revised in late Nov / early Dec 2026 and are still in the live feed today.

## Third-party / shared-component advisories naming FortiOS, FortiGate, FortiAP, FortiProxy

| Date (pub) | Advisory | CVE ids | Product focus | CVSSv3 | Affects 7.4.11? | Link |
|---|---|---|---|---|---|---|
| 2026-11-20 (rev 11-26) | FG-IR-26-279 — NGINX vulnerabilities (third-party GUI library) | CVE-2026-123007, 123633, 121810, 123634, 113425, 118899, 120967, 120993, 125283, 123640 | NGINX OSS in Fortinet GUI | 8.1 | **NO** — advisory "Products confirmed NOT impacted" list includes **FortiOS, FortiAP, FortiAP-U, FortiProxy**, FortiGate Cloud, FortiSwitch | https://fortiguard.fortinet.com/psirt/FG-IR-26-279 |
| 2026-11-18 (rev 12-02) | FG-IR-26-278 — Java4Shell (Oracle Java SE / GraalVM compiler) | CVE-2026-114938 | Oracle Java SE | 8.1 | **NO** for FortiOS — FortiOS and FortiProxy are in "confirmed NOT impacted"; **check advisory**: **FortiAP / FortiAP-U are still on the "Products Under Investigation" list** | https://fortiguard.fortinet.com/psirt/FG-IR-26-278 |
| 2026-11-02 (rev 11-24) | FG-IR-26-188 — Linux kernel RCE (ipv4 inet_opt/ireq_opt UAF) | CVE-2026-98432 | Linux kernel as shipped in Fortinet firmware | 9.8 | **NO** — advisory states "Exploit confirmed NOT practically feasible on products: FortiOS"; FortiGate/FortiAP appear in the impacted-triage list → re-check at next run | https://fortiguard.fortinet.com/psirt/FG-IR-26-188 |
| 2026-10-26 (rev 11-10 / 11-19) | FG-IR-26-187 — Node2Shell CVEs (Node.js) | CVE-2026-105482, 105483, 106069, 111497, 105481, 106072, 106074, 106070, 106071, 106073 | Node.js | 9.8 | **NO** — "Products confirmed NOT impacted" includes **FortiOS, FortiAP, FortiAP-U, FortiProxy**, FortiGate Cloud | https://fortiguard.fortinet.com/psirt/FG-IR-26-187 |
| 2026-11-10 | FG-IR-26-275 — Improper authorization in FortiManager FGFM (unauth code/command exec via crafted FGFM packets to the FGFM port) | (no CVE id listed in feed/advisory) | FortiManager 8.0 / 7.6 / 7.4 / 7.2 (FGFM = FortiManager↔FortiGate protocol) | 9.0 | NO for FortiOS — FortiOS not listed as an affected product; **check advisory** if this FortiGate is in scope of a FortiManager domain | https://fortiguard.fortinet.com/psirt/FG-IR-26-275 |

## Outbreak Alerts — last 30 days

No Outbreak Alert in the last 30 days concerns Fortinet products. The feed contains **zero** mentions of FortiOS / FortiGate / FortiAP / FortiProxy in any item, so nothing here creates exposure for this FortiGate. For the record, the three items inside the 30-day window are all third-party:

| Date | Alert | CVE | Product | Affects 7.4.11? | Link |
|---|---|---|---|---|---|
| 2026-12-01 | React2Shell Remote Code Execution | (none listed in feed) | React Server Components / Next.js | no (not a Fortinet product) | https://fortiguard.fortinet.com/outbreak-alert/react2shell-rce |
| 2026-11-19 | PHP2Shell Remote Code Execution Vulnerabilities | (none listed in feed) | PHP applications | no (not a Fortinet product) | https://fortiguard.fortinet.com/outbreak-alert/php2shell |
| 2026-11-18 | Refrigeration Control Systems Attack | (none listed in feed) | Danfoss / Copeland / Dixell refrigeration controllers | no (not a Fortinet product) | https://fortiguard.fortinet.com/outbreak-alert/refrigeration-control-systems-attack |

Other notable items outside the 30-day window (informational only): Node2Shell RCE (2026-10-27, CVE-2026-111497) and the PAN-OS GlobalProtect auth bypass alert (2026-07-21, CVE-2026-0257) — Node.js / competitor products, no Fortinet impact.

## Recommended actions (in order)

1. **Plan an upgrade of fw-maniak-hq from 7.4.11 to 7.4.13 or above** — this closes FG-IR-26-273 (9.0), FG-IR-26-268 (9.6), FG-IR-26-267 (9.3), FG-IR-26-269 (7.4) and FG-IR-26-182 (2.1) in one step. Use the Fortinet upgrade tool: https://docs.fortinet.com/upgrade-tool
2. Until the upgrade, mitigate FG-IR-26-273 if HA/autoscale is in use (per advisory): `config system ha` → `set password <secret>`, `set encryption enable`, `set authentication enable`; for standalone-config-sync with FGSP peers also `config system standalone-cluster` → `set encryption enable`, `set psksecret <secret>`; for autoscale `config system autoscale` → `set psksecret <secret>`. A virtual patch "FG-VD-61445.0day." is available in **FMWP db update 26.082** — confirm the FortiGuard anti-exploit/IPS signature DB on this unit is current.
3. Verify BGP/OSPF exposure: FG-IR-26-268 requires a *configured iBGP neighbour* and FG-IR-26-267 an unauthenticated OSPF attacker — if this edge FW runs no BGP/OSPF, immediate risk from those two is lower, but the upgrade still applies.
4. Confirm the FortiOS SSL-VPN cert-validation fix is genuinely in the running build: FG-IR-26-193 is fixed from 7.4.10, so 7.4.11 should be covered — spot-check `config vpn ssl settings` / `remote-https-cert-check` behaviour and keep SSL-VPN portal exposure minimal.
5. If fw-maniak-hq is managed by FortiManager, check that FortiManager is at 7.4.12+ (FG-IR-26-225 / CVE-2026-126180, 8.4) and that FGFM-port access is restricted (FG-IR-26-275, 9.0).
6. FortiAP follow-up: no FortiAP firmware version was supplied for this device. FG-IR-26-278 (Java4Shell, 8.1) still lists **FortiAP / FortiAP-U as "under investigation"** — re-check that advisory at the next daily run and confirm managed FortiAP firmware (e.g. FP231F v7.4.x) once known.

*Generated read-only by fortiguard-cve_watch on 2026-12-07 (America/Toronto). No changes were made to the firewall — status tools only. Every row above was sourced from the two feeds fetched in this session.*

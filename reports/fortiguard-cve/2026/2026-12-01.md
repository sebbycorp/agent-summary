# fortiguard-cve - 2026-12-01

**VERDICT: ACTION NEEDED — FortiOS v7.4.11 (build 2878) on fw-maniak-hq is inside the affected range `>=7.4.0|<=7.4.12` of four FortiOS advisories published 2026-11-10, three of them CRITICAL (highest CVSS 9.6). The single vendor fix for all four is FortiOS 7.4.13. No Outbreak Alert in the window names a Fortinet product; no FortiAP or FortiProxy item exists in either feed.**

## Target

| Field | Value |
|---|---|
| Hostname | fw-maniak-hq |
| Model | FortiGate 80F (FGT80F) |
| Serial | FGT80FTK22061709 |
| FortiOS | **v7.4.11 build 2878** |
| vDOM checked | root |
| Check date | 2026-12-01 (America/Toronto) |
| 30-day window | 2026-11-01 → 2026-12-01 |
| Health at check time | CPU ~100% idle (8 cores), mem 1.52 GB used of 3.90 GB — no incident symptoms |

## Feeds fetched in this run

| Feed | URL | Status |
|---|---|---|
| PSIRT IR advisories (RSS) | https://filestore.fortinet.com/fortiguard/rss/ir.xml | OK — 50 items |
| Outbreak Alerts (RSS behind https://fortiguard.fortinet.com/outbreak-alert) | https://filestore.fortinet.com/fortiguard/rss/outbreakalert.xml | OK — 20 items |
| Paired CSAF detail JSON | https://filestore.fortinet.com/fortiguard/psirt/csaf_*.json | OK — all 50 files retrieved |

Both feeds were reachable; nothing was skipped. The RSS `description` text carries no version ranges, so every affected/fixed verdict below was read from the paired CSAF JSON (`product_status.known_affected` / `known_not_affected`, `product_version_range`, `remediations`, `scores`) downloaded in this session — nothing was inferred or recalled.

## 1. PSIRT advisories in window that name FortiOS / FortiGate — 7.4.11 assessment

| Date (pub → rev) | Advisory id / summary | CVE id | Product | Affects 7.4.11? | Link |
|---|---|---|---|---|---|
| 2026-11-10 → 2026-11-11 | FG-IR-26-268 — Numeric truncation error in the FortiOS/FortiSASE **bgp daemon**; a configured iBGP neighbour can send malicious/malformed attributes to all connected routers (CVSS 9.6 CRITICAL, `AV:N/AC:L/PR:L/UI:N/S:C/C:N/I:H/A:H/E:F`) | CVE-2026-126254 | FortiOS, FortiSASE | **YES** — CSAF affected `FortiOS >=7.4.0\|<=7.4.12`; `known_not_affected` starts at `FortiOS-7.4.13`; fix "FortiOS 7.4: Upgrade to 7.4.13 or above" | https://fortiguard.fortinet.com/psirt/FG-IR-26-268 |
| 2026-11-10 → 2026-11-10 | FG-IR-26-267 — Authentication bypass by primary weakness in the FortiOS/FortiSASE **ospf daemon**; unauthenticated attacker broadcasts LSAs via a crafted request (CVSS 9.3 CRITICAL, `AV:A`, PoC:E:P) | CVE-2026-126253 | FortiOS, FortiSASE | **YES** — affected `FortiOS >=7.4.0\|<=7.4.12`; fix **7.4.13** | https://fortiguard.fortinet.com/psirt/FG-IR-26-267 |
| 2026-11-10 → 2026-11-16 | FG-IR-26-273 — Missing authentication for critical function via **HA**: unauthenticated attacker with HA FGSP + standalone-config-sync, or autoscale (and FGCP HA too) executes commands as super admin via crafted HA packets (CVSS 9.0 CRITICAL, `AV:N/AC:L/PR:N`) | CVE-2026-126259 | FortiOS | **YES** — affected `FortiOS >=7.4.0\|<=7.4.12` (also 7.0 all versions, 7.2 ≤7.2.13, 7.6 ≤7.6.7, 8.0.0); fix **7.4.13** | https://fortiguard.fortinet.com/psirt/FG-IR-26-273 |
| 2026-11-10 → 2026-11-10 | FG-IR-26-269 — Path traversal [CWE-24] in the FortiOS/FortiSASE/FortiPAM **ssh daemon**; unauthenticated attacker bypasses authentication with specially crafted credentials (CVSS 7.4 HIGH, `AV:N/AC:H/PR:N`, impact = Authentication bypass in Multiple Products). CSAF note: "The product is impacted only if GPC OS Login is enabled." | CVE-2026-126255 | FortiOS, FortiSASE, FortiPAM | **YES** — affected `FortiOS >=7.4.0\|<=7.4.12`; fix **7.4.13** (scoped: only if GPC OS Login is enabled — verify on box) | https://fortiguard.fortinet.com/psirt/FG-IR-26-269 |
| 2026-11-10 → 2026-11-12 | FG-IR-26-193 — **SSL-VPN** improper certificate validation; remote unauthenticated MITM on the channel between the SSL-VPN web portal and the backend destination website (CVSS 7.7 HIGH) | CVE-2026-121528 | FortiOS SSL-VPN | **NO** — CSAF affected range stops at `FortiOS >=7.4.0\|<=7.4.9` (fixed in 7.4.10); 7.4.11 is above the fix | https://fortiguard.fortinet.com/psirt/FG-IR-26-193 |
| 2026-11-10 → 2026-11-10 | FG-IR-26-195 — Broken access control in FortiOS **Remote RADIUS-type admin TFA**; a ≥read-only authenticated user can log into the GUI with an invalid token when the RADIUS server sends an extra "Access-Challenge" (CVSS 5.9 MEDIUM) | CVE-2026-121530 | FortiOS | **NO** — CSAF affected only `FortiOS >=7.6.0\|<=7.6.6`; `known_not_affected` includes "FortiOS/ 7.4 all versions", remediation says "FortiOS 7.4: Not Applicable" | https://fortiguard.fortinet.com/psirt/FG-IR-26-195 |

## 2. In-window advisories that hit this FortiGate indirectly (FortiManager / FGFM / RADIUS)

The vulnerable software in these is **not** FortiOS, so 7.4.11 is not the affected component — but each one either escalates privileges **onto managed FortiGates** or abuses the FortiGate-management plane, so they are a "review" item for this site.

| Date (pub → rev) | Advisory id / summary | CVE id | Product | Affects 7.4.11? | Link |
|---|---|---|---|---|---|
| 2026-11-10 → 2026-11-24 | FG-IR-26-225 — Template-engine injection [CWE-1336]: a low-privileged Device Manager admin obtains **super admin on managed FortiGates** by injecting malicious commands (CVSS 8.4 HIGH) | CVE-2026-126180 | FortiManager, FortiManager Cloud | **NO** for FortiOS (FortiOS absent from the CSAF tree). FortiManager affected `>=7.4.0\|<=7.4.11` → if this 80F is centrally managed, verify FortiManager ≥ 7.4.12 | https://fortiguard.fortinet.com/psirt/FG-IR-26-225 |
| 2026-11-10 → 2026-11-10 | FG-IR-26-275 — FGFM elevation before the registration password is verified; an unauthenticated attacker able to reach the FGFM port runs code/commands via crafted FGFM packets (CVSS 9.0 CRITICAL) | CVE-2026-126261 | FortiManager | **NO** for FortiOS (FortiManager-only in CSAF, affected `>=7.4.0\|<=7.4.5`, fix 7.4.6). **Check advisory** on the FortiManager, and confirm FGFM/TCP 541 is unreachable from untrusted networks | https://fortiguard.fortinet.com/psirt/FG-IR-26-275 |
| 2026-11-10 → 2026-11-24 | FG-IR-26-247 — Improper certificate validation in the RADIUS protocol; a MITM attacker impersonates the RADIUS server via a rogue server (CVSS 7.5 HIGH) | CVE-2026-126232 | FortiSASE Sovereign, FortiManager(+Cloud), FortiAnalyzer(+Cloud) | **NO** for FortiOS (not listed in CSAF). **Check advisory** if admin/user authentication on this FortiGate is delegated to those hosts over RADIUS | https://fortiguard.fortinet.com/psirt/FG-IR-26-247 |

## 3. Outbreak Alerts in window (2026-11-01 → 2026-12-01)

Two of the 20 alerts fall inside the window. **Neither names FortiOS, FortiGate, FortiAP or FortiProxy** — the words "FortiAP"/"FortiProxy" appear 0 times in either feed today — so the feed claims no Fortinet-product exposure.

| Date | Alert | CVE id(s) | Product | Affects 7.4.11? | Link |
|---|---|---|---|---|---|
| 2026-11-19 | PHP2Shell Remote Code Execution Vulnerabilities — arbitrary code execution inside the PHP application process | not stated in the feed — check alert page | PHP application runtimes (no Fortinet product named) | **NO** | https://fortiguard.fortinet.com/outbreak-alert/php2shell |
| 2026-11-18 | Refrigeration Control Systems Attack — internet-exposed refrigeration managers/temperature controllers abused via vulns, auth weaknesses, insecure config | not stated in the feed — check alert page | Danfoss AK-SM/AK-SC, Copeland XWEB, Dixell XWEB and similar (no Fortinet product named) | **NO** | https://fortiguard.fortinet.com/outbreak-alert/refrigeration-control-systems-attack |

Just outside the 30-day window but still live in the feed: **Node2Shell Remote Code Execution** (2026-10-27, CVE-2026-111497 — out-of-bounds write in the Brotli decoder used by Node.js, https://fortiguard.fortinet.com/outbreak-alert/node2shell). It also names no Fortinet product.

## 4. Third-party / stack advisories in window that do not apply to this FortiGate

The remaining in-window IR items are FortiManager-, FortiAnalyzer-, FortiMail-, FortiAuthenticator-, FortiVoice/FortiRecorder-only, or third-party-component advisories whose CSAF product tree lists no Fortinet product at all.

| Date | Advisory | CVE id(s) | Product | Affects 7.4.11? | Link |
|---|---|---|---|---|---|
| 2026-11-20 | FG-IR-26-279 — NGINX vulnerabilities (10 CVEs; fixed by NGINX OSS 1.30.7 stable / 1.31.9 mainline; advisory states no Fortinet product uses NGINX Plus) | CVE-2026-123007, -123633, -121810, -123634, -113425, -118899, -120967, -120993, -125283, -123640 | NGINX OSS | **NO** — empty Fortinet product tree in CSAF | https://fortiguard.fortinet.com/psirt/FG-IR-26-279 |
| 2026-11-18 | FG-IR-26-278 — Java4Shell, Oracle Java SE / GraalVM compiler takeover (CVSS 8.1) | CVE-2026-114938 | Oracle Java SE / GraalVM | **NO** — empty Fortinet product tree in CSAF | https://fortiguard.fortinet.com/psirt/FG-IR-26-278 |
| 2026-11-02 | FG-IR-26-188 — Linux kernel RCE, IPv4 `inet_opt`/`ireq_opt` use-after-free in `tcp_v4_syn_recv_sock()`/SYNACK path (CVSS 9.8) | CVE-2026-98432 | Linux kernel — **the advisory text does not name any Fortinet product** | **check advisory** — cannot be matched to FortiOS 7.4.11 from the feed text; CSAF product tree is empty | https://fortiguard.fortinet.com/psirt/FG-IR-26-188 |
| 2026-10-26 | FG-IR-26-187 — "Node2Shell CVEs", Node.js/Brotli set (CVSS 9.8) | CVE-2026-105482, -105483, -106069, -111497, -105481, -106072, -106074, -106070, -106071, -106073 | Node.js 22.x / 24.x / 26.x | **NO** — empty Fortinet product tree in CSAF (pubDate also outside the 30-day window) | https://fortiguard.fortinet.com/psirt/FG-IR-26-187 |

## 5. FortiAP / FortiProxy

**No FortiAP and no FortiProxy item exists in either feed for this window.** Case-insensitive grep for "fortiap" and "fortiproxy" returns 0 hits across the 50 IR items and 20 Outbreak Alerts fetched in this run, so there is nothing to match against the managed FortiAPs' FortiAP firmware (FP231F v7.4.x, as noted in the user context). The FortiAP firmware build is not exposed by the read-only tools available to this agent and was not supplied in this run, so no FortiAP version comparison was performed — re-check once a FortiAP advisory does publish.

## Recommended actions (read-only analysis — nothing was changed on the firewall)

1. **Upgrade FortiOS 7.4.11 → 7.4.13.** One release clears all four confirmed exposures: FG-IR-26-268 (9.6), FG-IR-26-267 (9.3), FG-IR-26-273 (9.0), FG-IR-26-269 (7.4). There is no fixed 7.4.12 — the CSAF ranges end at `<=7.4.12` and the vendor remediation is "Upgrade to 7.4.13 or above".
2. **FG-IR-26-273 (HA) interim hardening** until the upgrade: CSAF additional-info guidance for affected versions is `config system ha` → `set password <secret>`, `set encryption enable`, `set authentication enable`; plus `config system standalone-cluster` → `set encryption enable` / `set psksecret <secret>` when standalone-config-sync runs with FGSP peers, and `config system autoscale` → `set psksecret <secret>`. Confirm whether FGSP/standalone-config-sync/autoscale (or FGCP HA) is enabled on this 80F — all vectors require adjacency to the HA L2 segment.
3. **IPS virtual patch for FG-IR-26-273:** CSAF lists virtual patch `FG-VD-61445.0day.` available in FortiGuard FMWP db update **26.082**. Verify the IPS/extended signature database on the 80F is at or beyond that update and that the relevant action is not monitor-only.
4. **Routing daemons:** FG-IR-26-268 requires a configured iBGP neighbour and FG-IR-26-267 requires a position on the OSPF adjacency segment. If this 80F runs dynamic routing, pin peers to explicit local addresses, restrict neighbour ranges and filter the adjacency segment; if it does not run BGP/OSPF, these are mitigated by configuration.
5. **SSH (FG-IR-26-269):** CSAF scopes exposure to "impacted only if GPC OS Login is enabled" — check the GCP/GPC OS-login integration and FortiCloudSSO admin settings, and keep administrative SSH restricted to trusted management source addresses regardless.
6. **No action for FG-IR-26-193 and FG-IR-26-195** — 7.4.11 is above the SSL-VPN certificate-validation fix (7.4.10), and FortiOS 7.4 is explicitly "Not Applicable" for the RADIUS-TFA issue. If a Remote RADIUS-type admin account is nevertheless in use, the vendor workaround (delete that admin account) is free.
7. **FortiManager side:** if fw-maniak-hq is centrally managed, confirm FortiManager ≥ 7.4.12 (FG-IR-26-225 lets a low-privilege Device Manager admin gain super admin on managed FortiGates), verify the FGFM registration password posture / FGFM port reachability (FG-IR-26-275, CVSS 9.0 unauthenticated), and check RADIUS certificate validation on FortiManager/FortiAnalyzer (FG-IR-26-247).

---

*Generated read-only by fortigate_cve_watch. Facts come from `fg_system_status` (model/version/build/serial/CPU/mem) plus the two FortiGuard RSS feeds and their 50 paired CSAF JSON files fetched during this session. No advisory id, CVE id, CVSS score, version range or link was invented; where the feeds do not state something it is marked "check advisory" or "not stated in the feed". Only system status was read from the firewall — no configuration was read and no change was made.*

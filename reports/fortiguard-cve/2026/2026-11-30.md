# fortiguard-cve - 2026-11-30

**VERDICT: ACTION NEEDED — FortiOS v7.4.11 build 2878 on fw-maniak-hq sits inside the affected range (`>=7.4.0|<=7.4.12`) of four FortiOS advisories, three of them CRITICAL (highest CVSS 9.6). Vendor fix for all four is FortiOS 7.4.13; plan an upgrade.**

## Target

| Field | Value |
|---|---|
| Hostname | fw-maniak-hq |
| Model | FortiGate 80F (FGT80F) |
| Serial | FGT80FTK22061709 |
| FortiOS | **v7.4.11 build 2878** |
| vDOM checked | root |
| Check date | 2026-11-30 (America/Toronto) |
| 30-day window | 2026-10-31 → 2026-11-30 |
| Health at check time | CPU ~100% idle, mem ~1.5 GB used of 3.9 GB — no active incident symptoms |

## Feeds fetched in this run

| Feed | URL | Status |
|---|---|---|
| PSIRT IR advisories (RSS) | https://filestore.fortinet.com/fortiguard/rss/ir.xml | OK — 50 items |
| Outbreak Alerts (RSS behind https://fortiguard.fortinet.com/outbreak-alert) | https://filestore.fortinet.com/fortiguard/rss/outbreakalert.xml | OK — 20 items |
| Paired CSAF detail JSON | https://filestore.fortinet.com/fortiguard/psirt/csaf_*.json | OK — all 50 files retrieved |

Both feeds were reachable; no feed was skipped. The RSS `description` text carries no version ranges, so every affected/fixed call below was read from the paired CSAF JSON (`product_status.known_affected`, `product_version_range`, `remediations`) downloaded in this session — nothing was inferred.

## 1. PSIRT advisories in window that name FortiOS / FortiGate — 7.4.11 assessment

| Date (pub → rev) | Advisory id / summary | CVE id(s) | Product | Affects 7.4.11? | Link |
|---|---|---|---|---|---|
| 2026-11-10 → 2026-11-11 | FG-IR-26-273 — Missing authentication for critical function in FortiOS HA; unauthenticated attacker on the HA/FGSP/autoscale segment executes commands as super admin (CVSS 9.0 CRITICAL, AV:N/C:H/I:H/A:H) | CVE-2026-126259 | FortiOS | **YES** — affected `FortiOS >=7.4.0|<=7.4.12`; fix "FortiOS 7.4: Upgrade to 7.4.13 or above" | https://fortiguard.fortinet.com/psirt/FG-IR-26-273 |
| 2026-11-10 → 2026-11-13 | FG-IR-26-268 — Numeric truncation error in the bgp daemon; a configured iBGP neighbour can send malformed attributes to all connected routers → DoS (CVSS 9.6 CRITICAL, AV:N/E:F) | CVE-2026-126254 | FortiOS, FortiSASE | **YES** — affected `FortiOS >=7.4.0|<=7.4.12`; fix **7.4.13** | https://fortiguard.fortinet.com/psirt/FG-IR-26-268 |
| 2026-11-10 → 2026-11-10 | FG-IR-26-267 — Authentication bypass by primary weakness in the ospf daemon; unauthenticated attacker can broadcast LSAs (CVSS 9.3 CRITICAL, AV:A, exploit code PoC:E:P) | CVE-2026-126253 | FortiOS, FortiSASE | **YES** — affected `FortiOS >=7.4.0|<=7.4.12`; fix **7.4.13** | https://fortiguard.fortinet.com/psirt/FG-IR-26-267 |
| 2026-11-10 → 2026-11-12 | FG-IR-26-269 — Path traversal in the ssh daemon / improper neutralisation of output used by a downstream component; unauthenticated attacker bypasses authentication with specially crafted credentials (CVSS 7.4 HIGH). CSAF note: "The product is impacted only if GPC OS Login is enabled." | CVE-2026-126255 | FortiOS, FortiSASE, FortiPAM | **YES** — affected `FortiOS >=7.4.0|<=7.4.12`; fix **7.4.13** (only if GPC OS Login is enabled — verify) | https://fortiguard.fortinet.com/psirt/FG-IR-26-269 |
| 2026-11-10 → 2026-11-11 | FG-IR-26-193 — SSL-VPN improper certificate validation; remote unauthenticated MITM on the channel between the SSL-VPN web portal and the backend destination site (CVSS 7.7 HIGH) | CVE-2026-121528 | FortiOS SSL-VPN | **NO** — CSAF affected range is `FortiOS >=7.4.0|<=7.4.9` (fixed at 7.4.10), and 7.4.11 is above it | https://fortiguard.fortinet.com/psirt/FG-IR-26-193 |
| 2026-11-10 → 2026-11-10 | FG-IR-26-195 — Broken access control in FortiOS Remote RADIUS-type admin two-factor (TFA); read-only admin can log into the GUI with an invalid token when the RADIUS server returns an extra Access-Challenge (CVSS 5.9 MEDIUM) | CVE-2026-121530 | FortiOS | **NO** — CSAF `known_not_affected` includes "FortiOS 7.4 all versions"; remediation states "FortiOS 7.4: Not Applicable" (fix is 7.6.7+) | https://fortiguard.fortinet.com/psirt/FG-IR-26-195 |

## 2. FortiGate-relevant advisories in window whose vulnerable component is *not* FortiOS (review, no FortiOS exposure)

These target FortiManager/FortiAnalyzer but bear on this FortiGate because they escalate privileges **onto managed FortiGates** or abuse the FortiGate-management FGFM protocol. The vulnerable software is not FortiOS, so 7.4.11 is not the affected component.

| Date (pub → rev) | Advisory id / summary | CVE id(s) | Product | Affects 7.4.11? | Link |
|---|---|---|---|---|---|
| 2026-11-10 → 2026-11-24 | FG-IR-26-225 — Template-engine injection: low-privileged Device Manager admin obtains super admin **on managed FortiGates** via injected commands (CVSS 8.4 HIGH) | CVE-2026-126180 | FortiManager, FortiManager Cloud | **NO** for FortiOS (FortiOS absent from CSAF tree). FortiManager affected `>=7.4.0|<=7.4.11` → if this 80F is centrally managed, check FortiManager is ≥ 7.4.12 | https://fortiguard.fortinet.com/psirt/FG-IR-26-225 |
| 2026-11-10 → 2026-11-10 | FG-IR-26-275 — FGFM elevation before registration password is verified; unauthenticated attacker able to reach the FGFM port executes code/commands via crafted FGFM packets (CVSS 9.0 CRITICAL, AV:N/PR:N) | CVE-2026-126261 | FortiManager | **NO** for FortiOS (FortiManager-only in CSAF) — check FortiManager version and confirm FGFM/TCP 541 is not reachable from untrusted networks | https://fortiguard.fortinet.com/psirt/FG-IR-26-275 |
| 2026-11-10 → 2026-11-24 | FG-IR-26-247 — Improper certificate validation in the RADIUS protocol; MITM attacker impersonates the RADIUS server via a rogue server (CVSS 7.5 HIGH) | CVE-2026-126232 | FortiSASE Sovereign, FortiManager, FortiManager Cloud, FortiAnalyzer, FortiAnalyzer Cloud | **NO** for FortiOS (not listed in CSAF). **Check advisory** if this FortiGate authenticates admins or users to those hosts over PEAP/TLS RADIUS | https://fortiguard.fortinet.com/psirt/FG-IR-26-247 |

## 3. Outbreak Alerts in window

Two alerts fall inside the 30-day window. **Neither names FortiOS, FortiGate, FortiAP or FortiProxy**, so no Fortinet-product exposure is claimed by the feed.

| Date | Alert | CVE id(s) | Product | Affects 7.4.11? | Link |
|---|---|---|---|---|---|
| 2026-11-19 | PHP2Shell Remote Code Execution Vulnerabilities | not stated in feed — check alert page | PHP application runtimes (no Fortinet product named) | **NO** | https://fortiguard.fortinet.com/outbreak-alert/php2shell |
| 2026-11-18 | Refrigeration Control Systems Attack | not stated in feed — check alert page | Danfoss AK-SM/AK-SC, Copeland XWEB, Dixell XWEB and other temperature controllers (no Fortinet product named) | **NO** | https://fortiguard.fortinet.com/outbreak-alert/refrigeration-control-systems-attack |

Just outside the window but still un-patched in the feed: Node2Shell Remote Code Execution (2026-10-27, CVE-2026-111497 Brotli/Node.js, https://fortiguard.fortinet.com/outbreak-alert/node2shell) — also names no Fortinet product.

## 4. Third-party / stack advisories in window that do not apply to this FortiGate

For completeness, the other 41 IR items published in the window are FortiManager-, FortiAnalyzer-, FortiMail-, FortiAuthenticator-, FortiVoice/FortiRecorder- or third-party-stack advisories, plus four "third-party component" advisories that list no Fortinet product in their CSAF product tree. Representative rows:

| Date | Advisory | CVE id(s) | Product | Affects 7.4.11? | Link |
|---|---|---|---|---|---|
| 2026-11-20 | FG-IR-26-279 — NGINX vulnerabilities (10 CVEs; NGINX OSS 1.31.0–1.31.8 etc.; fixed by NGINX OSS 1.30.7 / 1.31.9) | CVE-2026-123007, -123633, -121810, -123634, -113425, -118899, -120967, -120993, -125283, -123640 | NGINX OSS (advisory states no Fortinet product uses NGINX Plus) | **NO** — no Fortinet product in CSAF tree | https://fortiguard.fortinet.com/psirt/FG-IR-26-279 |
| 2026-11-18 | FG-IR-26-278 — Java4Shell, Oracle Java SE / GraalVM compiler flaw (CVSS 8.1) | CVE-2026-114938 | Oracle Java SE / GraalVM | **NO** — no Fortinet product in CSAF tree | https://fortiguard.fortinet.com/psirt/FG-IR-26-278 |
| 2026-11-02 | FG-IR-26-188 — Linux kernel RCE, IPv4 inet_opt/ireq_opt UAF (CVSS 9.8) | CVE-2026-98432 | Linux kernel (advisory does not name a Fortinet product) | **check advisory** — cannot be matched to FortiOS from feed text; no Fortinet product in the CSAF tree | https://fortiguard.fortinet.com/psirt/FG-IR-26-188 |
| 2026-10-26 | FG-IR-26-187 — Node2Shell, Node.js/Brotli CVE set (CVSS 9.8) | CVE-2026-105482, -105483, -106069, -111497, -105481, -106072, -106074, -106070, -106071, -106073 | Node.js 22.x/24.x/26.x | **NO** — no Fortinet product in CSAF tree | https://fortiguard.fortinet.com/psirt/FG-IR-26-187 |

## 5. FortiAP / FortiProxy

**No FortiAP or FortiProxy item exists in either feed for this window.** The strings "FortiAP" and "FortiProxy" appear zero times across the 50 IR items and 20 Outbreak Alerts fetched in this run, so there is nothing to match against the managed FortiAPs' FortiAP firmware (e.g. FP231F v7.4.x). The FortiAP firmware version was not supplied in this task's context and no read-only tool exposes it, so no FortiAP comparison was performed — re-check once a FortiAP advisory does publish.

## Recommended actions (read-only analysis; nothing was changed on the firewall)

1. **Upgrade FortiOS 7.4.11 → 7.4.13.** One release clears all four exposures: FG-IR-26-273 (9.0), FG-IR-26-268 (9.6), FG-IR-26-267 (9.3), FG-IR-26-269 (7.4). Note there is no 7.4.12 shipping fix — the CSAF ranges end at `<=7.4.12` and the remediation says "Upgrade to 7.4.13 or above".
2. **FG-IR-26-273 interim mitigation (HA):** vendor guidance for affected versions is `config system ha` → `set password <secret>`, `set encryption enable`, `set authentication enable`; add `config system standalone-cluster` → `set encryption enable` / `set psksecret` and `config system autoscale` → `set psksecret` if standalone-config-sync or autoscale is in use. Confirm whether HA/FGSP/autoscale is enabled on this 80F — exploitation requires adjacency to the HA L2 segment.
3. **IPS virtual patch for FG-IR-26-273:** CSAF lists virtual patch `FG-VD-61445.0day.` in FortiGuard FMWP db update 26.082 — verify the IPS/extended-signature database on the 80F is at or beyond that update, and that the IPS action is deny (not only monitor).
4. **Reduce reachability of the routing-daemon CVEs:** FG-IR-26-268 (bgpd) needs a configured iBGP peer and FG-IR-26-267 (ospfd) needs a position on the OSPF adjacency segment. If this 80F runs dynamic routing, pin peers to explicit local addresses, restrict neighbour ranges and filter; otherwise these are mitigated by topology.
5. **SSH daemon (FG-IR-26-269):** CSAF scopes the exposure to "impacted only if GPC OS Login is enabled" — check `config system admin` / FortiPam/FortiCloudSSO GCP OS-login integration. Keep administrative SSH restricted to trusted management source addresses regardless.
6. **No action for FG-IR-26-193 and FG-IR-26-195** — FortiOS 7.4.11 is above the SSL-VPN fix (7.4.10) and 7.4 is explicitly "Not Applicable" for the RADIUS-TFA issue. If a Remote RADIUS-type admin account is nevertheless in use, the vendor workaround (delete that admin account) costs nothing.
7. **FortiManager side:** if fw-maniak-hq is centrally managed, confirm FortiManager ≥ 7.4.12 (FG-IR-26-225 lets a low-priv Device Manager admin take super admin on managed FortiGates) and that the FGFM port is not reachable from untrusted networks (FG-IR-26-275, CVSS 9.0 unauthenticated).

---

*Generated read-only by fortigate_cve_watch. Facts: `fg_system_status` (model/version/build/serial) plus the two FortiGuard RSS feeds and their 50 paired CSAF JSON files fetched during this run. No advisory id, CVE id, CVSS score or version range was invented; where the feeds do not state something it is marked "check advisory" or "not stated in feed". Only system status was read from the firewall — no configuration was read and no change was made.*

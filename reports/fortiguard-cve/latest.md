# fortiguard-cve - 2026-12-12

**Verdict: ACTION NEEDED** — the running build FortiOS **v7.4.11 (build 2878)** on **fw-maniak-hq** (FortiGate 80F) is listed as affected by **7** in-scope FortiOS/FortiProxy advisories from the last 30 days: 4 are fixed only in **FortiOS 7.4.13** (HA/FGSP auth bypass CVSS 9.0, BGP 9.6, OSPF 9.3, SSL-VPN DoS 5.9) and 3 list "FortiOS 7.4 all versions" with the remediation "migrate to a fixed release" (CAPWAP, SSL-VPN web-mode session hijack, newcli double free). Plan an upgrade to 7.4.13+ and apply the vendor virtual patches meanwhile. No Outbreak Alert in the window targets Fortinet products.

## Asset under watch (read via read-only status tools)

| Item | Value |
| --- | --- |
| Hostname / model | fw-maniak-hq / FortiGate 80F (FGT80F), serial FGT80FTK22061709 |
| FortiOS | **v7.4.11, build 2878** (VDOM root) |
| Managed FortiAPs | FortiAP firmware (e.g. FP231F v7.4.x) — exact AP build is not exposed by the read-only status API, so it was not verified; no FortiAP-named advisory appeared in either feed today (AP-relevant item: FG-IR-26-289 CAPWAP) |
| Load at check time | CPU 0% user / 0% system (100% idle, 8 cores); memory 1.31 GB of 3.90 GB (33%); sessions 644 IPv4 + 17 IPv6 (24 h peak 2252) |

## Feeds fetched this run (both reachable)

- PSIRT IR advisories: `https://filestore.fortinet.com/fortiguard/rss/ir.xml` — 50 items, `lastBuildDate Sat, 12 Dec 2026 14:15:12 +0000`
- Outbreak Alerts (the `https://fortiguard.fortinet.com/outbreak-alert` page): `https://filestore.fortinet.com/fortiguard/rss/outbreakalert.xml` — 20 items, `lastBuildDate Sat, 12 Dec 2026 14:15:11 +0000`
- Per-advisory CSAF product trees: `https://filestore.fortinet.com/fortiguard/psirt/csaf_*_fg-ir-*.json` (50 files pulled) — used to resolve exact affected version ranges

Window: **2026-11-12 → 2026-12-12**. Some FortiOS rows carry RSS `pubDate` 2026-11-10 (31 days) but were *revised* inside the window and remain the current in-scope FortiOS 7.4 advisories, so they are kept with the revised date shown.

## FortiOS / FortiGate / FortiAP / FortiProxy items (last 30 days)

"Affects 7.4.11?" decided from each advisory's CSAF `known_affected` / `known_not_affected` list plus its remediation field.

| Date (pub / revised) | Advisory | CVE | Product | Affects 7.4.11? | Link |
| --- | --- | --- | --- | --- | --- |
| 2026-11-10 / rev 2026-11-11 | FG-IR-26-273 — Missing authentication for a critical function; unauthenticated **adjacent** attacker with HA FGSP + standalone-config-sync (or autoscale) executes commands as super admin via crafted HA packets. CVSS 9.0 CRITICAL | CVE-2026-126259 | FortiOS | **YES** — `>=7.4.0 <=7.4.12`; fix **7.4.13+**. Virtual patch FG-VD-61445.0day (FMWP 26.082); set HA/FGSP/autoscale psk + encryption + authentication | https://fortiguard.fortinet.com/psirt/FG-IR-26-273 |
| 2026-11-10 / rev 2026-11-13 | FG-IR-26-268 — Numeric truncation error in the BGP daemon; a configured iBGP neighbour can send malformed attributes to all connected routers. CVSS 9.6 CRITICAL | CVE-2026-126254 | FortiOS, FortiSASE | **YES** — `>=7.4.0 <=7.4.12`; fix **7.4.13+** (exploitable only if BGP/iBGP is configured) | https://fortiguard.fortinet.com/psirt/FG-IR-26-268 |
| 2026-11-10 / rev 2026-11-10 | FG-IR-26-267 — Authentication bypass by primary weakness in the OSPF daemon; unauthenticated attacker broadcasts LSA. CVSS 9.3 CRITICAL | CVE-2026-126253 | FortiOS, FortiSASE | **YES** — `>=7.4.0 <=7.4.12`; fix **7.4.13+** (exploitable only if OSPF is configured) | https://fortiguard.fortinet.com/psirt/FG-IR-26-267 |
| 2026-12-09 | FG-IR-26-288 — Excessive iteration in FortiOS SSL-VPN **FTP-proxy response parsing** → DoS (victim must visit an attacker-owned FTP server). CVSS 5.9 | CVE-2026-142392 | FortiOS (SSL VPN) | **YES** — `>=7.4.0 <=7.4.12`; fix **7.4.13+** | https://fortiguard.fortinet.com/psirt/FG-IR-26-288 |
| 2026-12-09 | FG-IR-26-289 — Multiple out-of-bound writes in the **CAPWAP daemon** → unauthenticated crash via crafted UDP packets. CVSS 5.0 | CVE-2026-144390 | FortiOS (CAPWAP / FortiAP controller) | **YES** — CSAF `known_affected` = "FortiOS 7.4 all versions"; 7.4 remediation = "Migrate to a fixed release" (no 7.4 build named). Virtual patch FG-VD-61660.0day (FMWP 26.088); disable `wireless-controller` / fabric allowaccess if no APs served | https://fortiguard.fortinet.com/psirt/FG-IR-26-289 |
| 2026-12-09 | FG-IR-26-287 — Session hijacking via **Global Scope Override in SSL VPN Portal JavaScript** (web mode). CVSS 4.9 | CVE-2026-142391 | FortiOS (Web-Mode SSL VPN) | **YES** — "FortiOS 7.4 all versions"; 7.4 remediation = "Migrate to a fixed release". Virtual patch FG-VD-10009644.0day (FMWP 26.082); disable SSL VPN web mode if unused | https://fortiguard.fortinet.com/psirt/FG-IR-26-287 |
| 2026-10-13 / rev **2026-12-04** | FG-IR-26-182 — Double free in a signal handler → local authenticated attacker crashes `newcli` via crafted CLI commands. CVSS 2.1 LOW | CVE-2026-106175 | FortiOS, **FortiProxy**, FortiSwitch | **YES** (low severity, requires local authenticated CLI) — "FortiOS 7.4 all versions"; 7.4 remediation = "Migrate to a fixed release" | https://fortiguard.fortinet.com/psirt/FG-IR-26-182 |
| 2026-12-09 | FG-IR-26-291 — Missing release of memory after effective lifetime in `iked` → DoS via TCP if IKE-over-TLS is enabled (off by default). CVSS 7.5 | CVE-2026-149133 | FortiOS | **NO** — affected only 8.0.0–8.0.3; CSAF puts FortiOS 7.4 in `known_not_affected` ("7.4: Not Applicable") | https://fortiguard.fortinet.com/psirt/FG-IR-26-291 |
| 2026-11-10 / rev 2026-11-12 | FG-IR-26-193 — Improper certificate validation in FortiOS SSLVPN → MITM between the SSL-VPN web portal and the backend site. CVSS 7.7 | CVE-2026-121528 | FortiOS (SSL VPN) | **NO** — affected `>=7.4.0 <=7.4.9`; already fixed in 7.4.10 and we run 7.4.11 | https://fortiguard.fortinet.com/psirt/FG-IR-26-193 |
| 2026-11-10 / rev 2026-11-10 | FG-IR-26-195 — Broken access control in FortiOS remote-RADIUS admin two-factor (TFA) auth. CVSS 5.9 | CVE-2026-121530 | FortiOS (admin TFA) | **NO** — affected only 7.6.0–7.6.6; CSAF says "FortiOS 7.4: Not Applicable" | https://fortiguard.fortinet.com/psirt/FG-IR-26-195 |
| 2026-12-09 | FG-IR-26-280 — "Path confusion vulnerability in GUI": unauthenticated path traversal → auth bypass and admin requests. CVSS 9.8 | CVE-2026-142383 | **FortiWeb** per CSAF (8.0.2–8.0.5, 7.6.5–7.6.9, 7.4.10–7.4.12, 7.2.12) | **NO** for this FortiGate — the RSS title says only "in the GUI", so treat as **check advisory** to confirm it is FortiWeb-only | https://fortiguard.fortinet.com/psirt/FG-IR-26-280 |
| 2026-11-10 / rev 2026-11-24 | FG-IR-26-225 — Template-engine injection: a low-privileged FortiManager Device Manager admin obtains **super-admin on managed FortiGates** via injected commands. CVSS 8.4 | CVE-2026-126180 | FortiManager / FortiManager Cloud (impact on managed FortiGates) | **NO** on the gate itself / **check advisory** — no FortiGate-side fix; relevant only if fw-maniak-hq is centrally managed by an unpatched FortiManager (fix = FortiManager release in the advisory) | https://fortiguard.fortinet.com/psirt/FG-IR-26-225 |

**FortiAP:** the 50-item IR feed contains **zero** "FortiAP" and zero "FortiProxy SSL-VPN" advisories in the window (FortiProxy appears only in FG-IR-26-182 above). The only access-point-relevant item is the FortiGate CAPWAP daemon issue FG-IR-26-289.

## Third-party component advisories revised in the window — **check advisory**

Their CSAF files publish an **empty product tree**, so the feed does not state which Fortinet products (if any) ship the vulnerable component:

| Date (pub / rev) | Advisory | CVE(s) | Product as stated in the feed | Affects 7.4.11? | Link |
| --- | --- | --- | --- | --- | --- |
| 2026-11-18 / rev 2026-12-08 | FG-IR-26-278 "Java4Shell". CVSS 8.1 | CVE-2026-114938 | Oracle Java SE / GraalVM (compiler) | **check advisory** | https://fortiguard.fortinet.com/psirt/FG-IR-26-278 |
| 2026-11-20 / rev 2026-11-26 | FG-IR-26-279 "NGINX vulnerabilities". CVSS 8.1 | CVE-2026-123007, -123633, -121810, -123634, -113425, -118899, -120967, -120993, -125283, -123640 | NGINX OSS (fixed in 1.30.7 / 1.31.9); feed states "None of Fortinet products use NGINX Plus" | **check advisory** | https://fortiguard.fortinet.com/psirt/FG-IR-26-279 |
| 2026-11-02 / rev 2026-11-24 | FG-IR-26-188 "Linux kernel RCE". CVSS 9.8 | CVE-2026-98432 | Linux kernel IPv4/TCP (`inet_opt` / `ireq_opt` RCU use-after-free) | **check advisory** | https://fortiguard.fortinet.com/psirt/FG-IR-26-188 |
| 2026-10-26 / rev 2026-11-19 | FG-IR-26-187 "Node2Shell CVEs". CVSS 9.8 | CVE-2026-105482, -105483, -106069, -111497, -105481, -106072, -106074, -106070, -106071, -106073 | Node.js 22.x / 24.x / 26.x | **check advisory** (published outside the 30-day window; revision inside) | https://fortiguard.fortinet.com/psirt/FG-IR-26-187 |
| 2026-08-12 / rev 2026-12-09 | FG-IR-26-163 "HTTP/2 Bomb". CVSS 5.8 | CVE-2026-49975 | Apache HTTP Server 2.4.17–2.4.67; CSAF lists only FortiAnalyzer / FortiManager | **NO** for this FortiGate (FortiOS not listed); virtual patch "...CVE-2026-49975.HTTP2.Bomb.DoS." in FMWP 26.082 | https://fortiguard.fortinet.com/psirt/FG-IR-26-163 |
| 2025-03-11 / rev 2026-11-18 | FG-IR-25-122 "Pre-authentication DoS in OpenSSH". CVSS 5.7 | CVE-2025-26466 | OpenSSH; CSAF lists FortiADC, FortiAnalyzer, FortiManager, FortiSwitch, FortiWeb, FortiVoice etc. — **no FortiOS** | **NO** | https://fortiguard.fortinet.com/psirt/FG-IR-25-122 |

## Outbreak Alerts (last 30 days) — none target Fortinet products

| Date | Alert | CVE | Target product | Affects 7.4.11? | Link |
| --- | --- | --- | --- | --- | --- |
| 2026-12-11 | NemesIIS (pre-auth RCE, **actively exploited**) | CVE-2026-142748 | Microsoft IIS / classic ASP.NET on .NET Framework | No (non-Fortinet) — IPS/hardening relevance for protected servers | https://fortiguard.fortinet.com/outbreak-alert/nemesiis |
| 2026-12-01 | React2Shell Remote Code Execution | not stated in feed | React Server Components / Flight protocol, incl. some Next.js versions | No (non-Fortinet) | https://fortiguard.fortinet.com/outbreak-alert/react2shell-rce |
| 2026-11-19 | PHP2Shell Remote Code Execution Vulnerabilities | not stated in feed | PHP application runtimes | No (non-Fortinet) | https://fortiguard.fortinet.com/outbreak-alert/php2shell |
| 2026-11-18 | Refrigeration Control Systems Attack | not stated in feed | Danfoss AK-SM/AK-SC, Copeland XWEB, Dixell XWEB, other OT temperature controllers | No (non-Fortinet) | https://fortiguard.fortinet.com/outbreak-alert/refrigeration-control-systems-attack |

Older alerts about edge/SSL-VPN devices are outside the 30-day window and concern competitor products (Node2Shell 2026-10-27, PAN-OS GlobalProtect auth bypass 2026-07-21, Cisco ASA/FTD RCE 2026-04-27, Citrix NetScaler memory overread 2026-05-28).

## Adjacent risk (management plane — FortiOS is not an affected product)

- **FG-IR-26-290** (2026-12-09, CVSS 9.6, CVE-2026-147577) — FortiManager/FortiAnalyzer improper authentication in the administrative interface, **found exploited in the wild**. IOCs in the feed: IPs `166.88.100.226`, `13.193.195.208`, `96.126.191.254`, `107.149.105.246`; added file `/tmp/a_auth_keys.bak` (check with `diagnose system filesystem list tmp`). https://fortiguard.fortinet.com/psirt/FG-IR-26-290
- **FG-IR-26-295** (2026-12-09, CVSS 9.8, CVE-2026-149137) — path traversal in `clusterd`, unauthenticated RCE on FortiManager/FortiAnalyzer (+ Cloud). https://fortiguard.fortinet.com/psirt/FG-IR-26-295
- **FG-IR-26-294** (2026-12-09, 8.3, CVE-2026-149136), **FG-IR-26-293** (2026-12-09, 8.2, CVE-2026-149135), **FG-IR-26-292** (2026-12-09, 7.5, CVE-2026-149134) — FortiManager / FortiAnalyzer (+ Cloud).
- **FG-IR-26-281** (2026-12-10, 7.7, CVE-2026-142384) and **FG-IR-26-282** (2026-12-09, 7.3, CVE-2026-142385) — FortiMail, FortiVoice, FortiRecorder, FortiNDR.
- **FG-IR-26-283/-284/-285/-286** (2026-12-09, CVE-2026-142386, -142387, -142388, -142389, -142390) — FortiSIEM.
- **FG-IR-26-296** (2026-12-09, 9.1, CVE-2026-149138) — FortiAuthenticator weak password recovery.

## Recommended actions (owner: firewall admin — this run is read-only, nothing was changed)

1. **Plan FortiOS 7.4.11 → latest 7.4.x (7.4.13 or above)** to close FG-IR-26-273 (9.0), FG-IR-26-267 (9.3), FG-IR-26-268 (9.6) and FG-IR-26-288 (5.9). Confirm 7.4.13 GA + 80F image support and IPS/AV package compatibility, and read the release notes, before scheduling.
2. **FG-IR-26-289 (CAPWAP) and FG-IR-26-287 (SSL-VPN web mode) have no fixed 7.4 release** ("Migrate to a fixed release"). Until then keep **FortiGuard IPS current and in block mode** so the vendor virtual patches apply (FG-VD-61660.0day / FMWP 26.088 and FG-VD-10009644.0day / FMWP 26.082); if no FortiAPs are served, disable the wireless-controller / CAPWAP `allowaccess` on untrusted interfaces; if web-mode/agentless VPN is unused, disable it.
3. FG-IR-26-182 needs a **local authenticated** CLI user (CVSS 2.1) — keep admin accounts and the CLI surface tightly restricted; no urgent action.
4. Verify whether BGP (`config router bgp`) and OSPF (`config router ospf`) are configured — if not, FG-IR-26-268 / FG-IR-26-267 are not exploitable on this box. Same for HA FGSP / standalone-config-sync / autoscale (FG-IR-26-273): keep the HA segment trusted-only and enable HA password + encryption + authentication. Restrict TCP/4500 and the IKE TLS port via local-in policy if IKE-over-TLS is ever enabled (FG-IR-26-291 is not applicable but the hardening is cheap).
5. Confirm the exact managed-FortiAP firmware build (e.g. FP231F v7.4.x) and re-check it against FortiAP PSIRT advisories once a fixed branch is chosen — the read-only status API does not expose AP builds.
6. If this gate is registered to a FortiManager, patch FortiManager/FortiAnalyzer for FG-IR-26-290 (exploited in the wild), FG-IR-26-295 and FG-IR-26-225, and hunt the FG-IR-26-290 IOCs.

---
*Generated 2026-12-12 (America/Toronto) by fortigate_cve_watch — read-only; no firewall configuration was read beyond system/resource status and nothing was modified. Every row above comes from `ir.xml` and `outbreakalert.xml` fetched during this run, and affected-range verdicts come from the matching CSAF JSON per advisory. No advisory or CVE id was invented or taken from memory.*

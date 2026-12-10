# fortiguard-cve - 2026-12-10

**Verdict: ACTION NEEDED** — FortiOS 7.4.11 (build 2878) on **fw-maniak-hq** is listed as *affected* by 6 FortiOS PSIRT advisories published in the last 30 days, three of them CVSS >= 9.0 (HA/FGSP auth bypass, BGP, OSPF). Vendor fix for the fixable ones is **FortiOS 7.4.13 or above**; two 7.4 items have no 7.4 fix branch (virtual patch / migrate to a fixed release).

## Asset under watch

| Item | Value |
| --- | --- |
| Hostname / model | fw-maniak-hq / FortiGate 80F (FGT80FTK22061709) |
| FortiOS | v7.4.11, build 2878 |
| Managed FortiAPs | FortiAP firmware (e.g. FP231F v7.4.x) — exact AP build not exposed by the read-only status API; verify on the FortiGate (see FG-IR-26-289 CAPWAP note) |
| Load at check time | CPU 0% user / 0% system (100% idle, 8 cores); memory ~1.31 GB used of 3.90 GB |

Feeds fetched this run (both reachable):
- PSIRT advisories: `https://filestore.fortinet.com/fortiguard/rss/ir.xml` (50 items, lastBuildDate Thu, 10 Dec 2026 14:15:12 +0000)
- Outbreak Alerts: `https://filestore.fortinet.com/fortiguard/rss/outbreakalert.xml` (20 items, lastBuildDate Thu, 10 Dec 2026 14:15:11 +0000)
- Per-advisory CSAF product trees: `https://filestore.fortinet.com/fortiguard/psirt/csaf_*.json` (used to resolve exact affected version ranges)

Window: 2026-11-10 → 2026-12-10 (last 30 days).

## FortiOS / FortiGate / FortiAP / FortiProxy items (last 30 days)

| Date | Advisory | CVE | Product | Affects 7.4.11? | Link |
| --- | --- | --- | --- | --- | --- |
| 2026-12-09 | FG-IR-26-273 — Missing authentication for critical function in FortiOS (HA FGSP + standalone-config-sync / autoscale → super admin via crafted HA packets), CVSS 9.0 | CVE-2026-126259 | FortiOS | **YES** (7.4.0–7.4.12; fix 7.4.13+) | https://fortiguard.fortinet.com/psirt/FG-IR-26-273 |
| 2026-11-10 | FG-IR-26-268 — Numeric truncation error in FortiOS/FortiSASE BGP daemon (malformed attributes from a configured iBGP neighbour), CVSS 9.6 | CVE-2026-126254 | FortiOS, FortiSASE | **YES** (7.4.0–7.4.12; fix 7.4.13+) — only if BGP/iBGP is configured | https://fortiguard.fortinet.com/psirt/FG-IR-26-268 |
| 2026-11-10 | FG-IR-26-267 — Authentication bypass by primary weakness in FortiOS/FortiSASE OSPF daemon (unauth attacker broadcasts LSA), CVSS 9.3 | CVE-2026-126253 | FortiOS, FortiSASE | **YES** (7.4.0–7.4.12; fix 7.4.13+) — only if OSPF is configured | https://fortiguard.fortinet.com/psirt/FG-IR-26-267 |
| 2026-12-09 | FG-IR-26-289 — Out-of-bound write in FortiOS CAPWAP daemon (unauth crash via crafted UDP packets) — **AP-adjacent: this is the FortiGate CAPWAP service used by managed FortiAPs**, CVSS 5.0 | CVE-2026-144390 | FortiOS (CAPWAP / FortiAP controller) | **YES** ("FortiOS 7.4 all versions"; no 7.4 fixed release — migrate to a fixed branch) | https://fortiguard.fortinet.com/psirt/FG-IR-26-289 |
| 2026-12-09 | FG-IR-26-288 — Excessive iteration in FortiOS SSL VPN FTP-proxy response parsing → DoS, CVSS 5.9 | CVE-2026-142392 | FortiOS (SSL VPN) | **YES** (7.4.0–7.4.12; fix 7.4.13+) | https://fortiguard.fortinet.com/psirt/FG-IR-26-288 |
| 2026-12-09 | FG-IR-26-287 — Improperly implemented security check: session hijack via global-scope override in SSL VPN Portal JavaScript (web mode), CVSS 4.9 | CVE-2026-142391 | FortiOS (Web-Mode SSL VPN) | **YES** ("FortiOS 7.4 all versions"; no 7.4 fixed release — migrate to a fixed branch) | https://fortiguard.fortinet.com/psirt/FG-IR-26-287 |
| 2026-11-10 | FG-IR-26-225 — Template-engine injection in FortiManager; low-priv Device Manager admin can gain super-admin on **managed FortiGates** by injecting commands, CVSS 8.4 | CVE-2026-126180 | FortiManager / FortiManager Cloud (impact on managed FortiGate) | **Check advisory** — no FortiGate-side fix; only relevant if fw-maniak-hq is centrally managed by FortiManager 7.4.0–7.4.11 (fix = FortiManager 7.4.12) | https://fortiguard.fortinet.com/psirt/FG-IR-26-225 |
| 2026-11-18 | FG-IR-26-278 — "Java4Shell" advisory (Oracle Java SE / GraalVM compiler), CVSS 8.1 | CVE-2026-114938 | third-party (CSAF product tree empty — no Fortinet product listed) | **Check advisory** — feed text lists only Oracle Java SE/GraalVM versions; no FortiOS range stated | https://fortiguard.fortinet.com/psirt/FG-IR-26-278 |
| 2026-11-20 | FG-IR-26-279 — "NGINX vulnerabilities" advisory, CVSS 8.1 | CVE-2026-123007, CVE-2026-123633, CVE-2026-121810, CVE-2026-123634, CVE-2026-113425, CVE-2026-118899, CVE-2026-120967, CVE-2026-120993, CVE-2026-125283, CVE-2026-123640 | NGINX OSS (CSAF product tree empty; feed states "None of Fortinet products use NGINX Plus") | **Check advisory** — feed does not state a FortiOS range | https://fortiguard.fortinet.com/psirt/FG-IR-26-279 |
| 2026-11-10 | FG-IR-26-193 — Improper certificate validation in FortiOS SSL VPN (MITM between SSL VPN web portal and backend site), CVSS 7.7 | CVE-2026-121528 | FortiOS (SSL VPN) | **NO** — affected 7.4.0–7.4.9; fixed in 7.4.10, we run 7.4.11 | https://fortiguard.fortinet.com/psirt/FG-IR-26-193 |
| 2026-11-10 | FG-IR-26-195 — Broken access control in FortiOS remote-RADIUS admin two-factor (TFA) auth, CVSS 5.9 | CVE-2026-121530 | FortiOS (admin TFA) | **NO** — affected only 7.6.0–7.6.6; CSAF lists FortiOS 7.4 "Not Applicable" | https://fortiguard.fortinet.com/psirt/FG-IR-26-195 |
| 2026-12-09 | FG-IR-26-291 — Missing release of memory after effective lifetime in `iked` (DoS via TCP when IKE-over-TLS enabled), CVSS 7.5 | CVE-2026-149133 | FortiOS | **NO** — affected only 8.0.0–8.0.3; CSAF lists FortiOS 7.4 in `known_not_affected` | https://fortiguard.fortinet.com/psirt/FG-IR-26-291 |

No FortiAP (e.g. FP231F) or FortiProxy SSL-VPN advisories appeared in the PSIRT feed during the window — the 50-item feed contains zero "FortiAP" and zero "FortiProxy" mentions. The only access-point-relevant item is the FortiGate CAPWAP daemon issue FG-IR-26-289 above.

## Outbreak Alerts (last 30 days) — none target Fortinet products

Checked the four alerts published in the window; none concern FortiOS/FortiGate/FortiAP/FortiProxy, so no FortiGate-specific action is implied:

| Date | Alert | CVE | Target product | Affects 7.4.11? | Link |
| --- | --- | --- | --- | --- | --- |
| 2026-12-09 | NemesIIS (pre-auth RCE actively exploited) | CVE-2026-142748 | Microsoft IIS / classic ASP.NET on .NET Framework | No (non-Fortinet) — hardening relevant for protected servers | https://fortiguard.fortinet.com/outbreak-alert/nemesiis |
| 2026-12-01 | React2Shell Remote Code Execution | not stated in feed | React Server Components / Flight protocol, incl. some Next.js versions | No (non-Fortinet) | https://fortiguard.fortinet.com/outbreak-alert/react2shell-rce |
| 2026-11-19 | PHP2Shell Remote Code Execution Vulnerabilities | not stated in feed | PHP application runtimes | No (non-Fortinet) | https://fortiguard.fortinet.com/outbreak-alert/php2shell |
| 2026-11-18 | Refrigeration Control Systems Attack | not stated in feed | Danfoss AK-SM/AK-SC, Copeland XWEB, Dixell XWEB, other OT temp controllers | No (non-Fortinet) | https://fortiguard.fortinet.com/outbreak-alert/refrigeration-control-systems-attack |

## Adjacent risk worth knowing (not FortiOS, excluded from the table above)

Also excluded after checking its CSAF product tree: **FG-IR-26-280** (2026-12-09, CVSS 9.8, CVE-2026-142383, "Path confusion vulnerability in GUI" — unauthenticated path traversal → admin). The feed wording says only "in the GUI", but the CSAF lists the product as **FortiWeb** (8.0.2–8.0.5, 7.6.5–7.6.9, 7.4.10–7.4.12, 7.2.12), not FortiOS, so it does not apply to this FortiGate.

FG-IR-26-290 (2026-12-09, CVSS 9.6, CVE-2026-147577, FortiManager/FortiAnalyzer improper authentication) is **reported as exploited in the wild** with published IOCs (IPs 166.88.100.226, 13.193.195.208, 96.126.191.254, 107.149.105.246; added file `/tmp/a_auth_keys.bak`). It does not list FortiOS as an affected product, but if fw-maniak-hq is registered to a FortiManager, patch that FortiManager (https://fortiguard.fortinet.com/psirt/FG-IR-26-290).

## Recommended actions (owner: firewall admin — this run is read-only, nothing was changed)

1. **Plan FortiOS 7.4.11 → 7.4.13+** to close FG-IR-26-273 (9.0), FG-IR-26-267 (9.3), FG-IR-26-268 (9.6) and FG-IR-26-288 (5.9).
2. **FG-IR-26-289 / FG-IR-26-287 have no 7.4 fixed release** ("Migrate to a fixed release" in the CSAF remediation). Until then, per the advisories: enable the FMWP virtual patches **FG-VD-61660.0day** (FMWP db 26.088) and **FG-VD-10009644.0day** (FMWP db 26.082); for CAPWAP also disable fabric `allowaccess` on interfaces and disable `wireless-controller` under `config system global` if no FortiAPs are served; for SSL VPN, disable web mode / agentless VPN if unused.
3. Confirm whether BGP (`config router bgp`) and OSPF (`config router ospf`) are in use — if not, FG-IR-26-268 / FG-IR-26-267 are not exploitable on this box.
4. If HA FGSP / standalone-config-sync / autoscale is used, apply the HA password + encryption + authentication and PSK settings recommended in FG-IR-26-273, and keep the HA segment trusted-only.
5. Confirm the exact managed-FortiAP firmware build and check FG-IR-26-289 against it once a fixed branch is chosen.

*Sources: Fortinet FortiGuard PSIRT RSS (`ir.xml`) and Outbreak Alert RSS (`outbreakalert.xml`) fetched 2026-12-10 14:30 UTC, plus the CSAF JSON companion for each FG-IR cited. No advisories or CVE IDs were inferred — every row above comes from those fetched feeds.*

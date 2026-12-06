# fortiguard-cve - 2026-12-06

**Verdict: ACTION NEEDED** - four current FortiOS PSIRT advisories list FortiOS 7.4.0 through 7.4.12 as affected, which covers our running build v7.4.11 (three of them CRITICAL). Upgrade 7.4.11 -> 7.4.13 at the next maintenance window; one LOW-severity item (FG-IR-26-182) still has no fixed 7.4 release.

## Device under review

| Item | Value |
|---|---|
| Hostname | fw-maniak-hq |
| Model | FortiGate 80F (FGT80F), serial FGT80FTK22061709 |
| FortiOS | v7.4.11 build 2878 |
| VDOM checked | root |
| Load at check time | CPU 0% user / 100% idle, mem 1.53 GB used of 3.90 GB |

Feeds fetched in this run (both reachable):
- PSIRT IR advisories: `https://filestore.fortinet.com/fortiguard/rss/ir.xml` (50 items, feed built 2026-12-06 14:15 UTC)
- Outbreak Alerts: `https://filestore.fortinet.com/fortiguard/rss/outbreakalert.xml` (20 items)
- Per-advisory CSAF JSON from `https://filestore.fortinet.com/fortiguard/psirt/...` for every item, used to confirm the exact `known_affected` version ranges rather than guessing.

## FortiOS / FortiGate / FortiProxy items, last 30 days (2026-11-06 .. 2026-12-06)

"Affects 7.4.11?" is read from the advisory's own affected-version ranges.

| Date (published / last revised) | Advisory | CVE id(s) | Product | Affects 7.4.11? | Link |
|---|---|---|---|---|---|
| 2026-11-10 / 2026-11-11 | FG-IR-26-273 - Unauthenticated adjacent command execution via HA (CVSS 9.0 CRITICAL) | CVE-2026-126259 | FortiOS (HA FGSP + standalone-config-sync, autoscale; FGCP clusters also affected) | **YES** - FortiOS >=7.4.0 <=7.4.12, fixed in 7.4.13 | https://fortiguard.fortinet.com/psirt/FG-IR-26-273 |
| 2026-11-10 / 2026-11-10 | FG-IR-26-267 - Authentication bypass by primary weakness, ospfd (CVSS 9.3 CRITICAL) | CVE-2026-126253 | FortiOS, FortiSASE | **YES** - FortiOS >=7.4.0 <=7.4.12, fixed in 7.4.13 | https://fortiguard.fortinet.com/psirt/FG-IR-26-267 |
| 2026-11-10 / 2026-11-10 | FG-IR-26-268 - Numeric truncation error, bgpd (CVSS 9.6 CRITICAL) | CVE-2026-126254 | FortiOS, FortiSASE | **YES** - FortiOS >=7.4.0 <=7.4.12, fixed in 7.4.13 | https://fortiguard.fortinet.com/psirt/FG-IR-26-268 |
| 2026-11-10 / 2026-11-12 | FG-IR-26-269 - Path traversal in ssh daemon, auth bypass via crafted credentials (CVSS 7.4 HIGH) | CVE-2026-126255 | FortiOS, FortiPAM, FortiSASE | **YES** - FortiOS >=7.4.0 <=7.4.12, fixed in 7.4.13 | https://fortiguard.fortinet.com/psirt/FG-IR-26-269 |
| 2026-10-13 / 2026-12-04 (revised inside the window) | FG-IR-26-182 - Double free in signal handler, newcli daemon (CVSS 2.1 LOW) | CVE-2026-106175 | FortiOS, FortiProxy, FortiSwitch | **YES** - "FortiOS 7.4 all versions"; 7.4 remediation is "migrate to a fixed release" (no fixed 7.4 GA listed) | https://fortiguard.fortinet.com/psirt/FG-IR-26-182 |
| 2026-11-11 / 2026-11-11 | FG-IR-26-193 - SSLVPN improper certificate validation (CVSS 7.7 HIGH) | CVE-2026-121528 | FortiOS SSL-VPN (MITM on portal-to-backend channel) | **NO** - affected FortiOS >=7.4.0 <=7.4.9, fixed in 7.4.10; 7.4.11 is already past the fix | https://fortiguard.fortinet.com/psirt/FG-IR-26-193 |
| 2026-11-10 / 2026-11-10 | FG-IR-26-195 - Broken access control in Remote RADIUS admin TFA (CVSS 5.9 MEDIUM) | CVE-2026-121530 | FortiOS admin GUI / RADIUS two-factor | **NO** - CSAF marks FortiOS 7.4 "Not Applicable" (affected 7.6.0-7.6.6 only) | https://fortiguard.fortinet.com/psirt/FG-IR-26-195 |
| 2026-11-10 / 2026-11-11 | FG-IR-26-225 - Server-Side Template Injection in FortiManager, yields super admin on managed FortiGates (CVSS 8.4 HIGH) | CVE-2026-126180 | FortiManager / FortiManager Cloud >=7.4.0 <=7.4.11 | **CHECK ADVISORY** - not a FortiOS bug, but impact lands on managed FortiGates like this one if a vulnerable FortiManager manages it | https://fortiguard.fortinet.com/psirt/FG-IR-26-225 |
| 2026-11-10 / 2026-11-10 | FG-IR-26-275 - FGFM elevation before registration password is verified (CVSS 9.0 CRITICAL) | CVE-2026-126261 | FortiManager >=7.4.0 <=7.4.5 | **CHECK ADVISORY** - FortiManager product; relevant because this FortiGate speaks FGFM to its FortiManager | https://fortiguard.fortinet.com/psirt/FG-IR-26-275 |
| 2026-11-02 / 2026-11-18 (revised inside the window) | FG-IR-26-188 - Linux kernel RCE (CVSS 9.8) | CVE-2026-98432 | upstream Linux TCP/ip_options use-after-free | **CHECK ADVISORY** - CSAF product tree is empty in the feed; confirm on the page whether FortiOS 7.4 is listed | https://fortiguard.fortinet.com/psirt/FG-IR-26-188 |
| 2026-11-20 / 2026-11-24 | FG-IR-26-279 - NGINX vulnerabilities (CVSS 8.1) | CVE-2026-123007, CVE-2026-123633, CVE-2026-121810, CVE-2026-123634, CVE-2026-113425, CVE-2026-118899, CVE-2026-120967, CVE-2026-120993, CVE-2026-125283, CVE-2026-123640 | NGINX OSS (bundled component) | **CHECK ADVISORY** - CSAF product tree empty; feed text only states no Fortinet product uses NGINX Plus | https://fortiguard.fortinet.com/psirt/FG-IR-26-279 |
| 2026-11-18 / 2026-11-30 | FG-IR-26-278 - Java4Shell (CVSS 8.1) | CVE-2026-114938 | Oracle Java SE / GraalVM (third-party) | **CHECK ADVISORY** - CSAF product tree empty; description is purely the Oracle advisory | https://fortiguard.fortinet.com/psirt/FG-IR-26-278 |
| 2026-10-26 / 2026-11-18 (revised inside the window) | FG-IR-26-187 - Node2Shell (CVSS 9.8) | CVE-2026-111497, CVE-2026-105482, CVE-2026-105483, CVE-2026-106069, CVE-2026-105481, CVE-2026-106072, CVE-2026-106074, CVE-2026-106070, CVE-2026-106071, CVE-2026-106073 | Node.js 22.x/24.x/26.x + Brotli decoder (third-party) | **CHECK ADVISORY** - CSAF product tree empty; no FortiOS range published in the feed | https://fortiguard.fortinet.com/psirt/FG-IR-26-187 |

## Outbreak Alerts, last 30 days

No Outbreak Alert published in the window concerns Fortinet products (no FortiOS / FortiGate / FortiAP / FortiProxy mentions anywhere in that feed). All three in-window alerts target third-party software, so mitigation here is FortiGuard IPS/WTI coverage, not a FortiGate patch:

| Date | Alert | CVE id(s) | Product | Affects 7.4.11? | Link |
|---|---|---|---|---|---|
| 2026-12-01 | React2Shell Remote Code Execution | none listed (RSC/Flight deserialisation) | React Server Components / Next.js | No | https://fortiguard.fortinet.com/outbreak-alert/react2shell-rce |
| 2026-11-19 | PHP2Shell Remote Code Execution Vulnerabilities | none listed | PHP applications | No | https://fortiguard.fortinet.com/outbreak-alert/php2shell |
| 2026-11-18 | Refrigeration Control Systems Attack | none listed (auth weakness / insecure config) | Danfoss AK-SM/AK-SC, Copeland & Dixell XWEB | No | https://fortiguard.fortinet.com/outbreak-alert/refrigeration-control-systems-attack |

Just outside the 30-day window but tied to FG-IR-26-187 (revised inside it): Node2Shell Outbreak Alert, 2026-10-27, CVE-2026-111497 - https://fortiguard.fortinet.com/outbreak-alert/node2shell

## FortiAP

No FortiAP / FortiAP-firmware advisory appeared in either feed during this session - the IR feed contains zero FortiAP mentions, and the Outbreak Alert feed contains none either. No FortiAP firmware version was supplied in this run's context, so there was nothing to match for the managed APs (e.g. FP231F v7.4.x).

## Recommended actions (read-only report - nothing was changed on the firewall)

1. Plan a 7.4.11 -> 7.4.13 upgrade: that single upgrade closes FG-IR-26-273, FG-IR-26-267, FG-IR-26-268 and FG-IR-26-269 (3 CRITICAL + 1 HIGH).
2. Until then, FG-IR-26-273 has a published virtual patch - confirm the FortiGuard IPS/FW (FMWP) database is at package 26.082 or later so virtual patch "FG-VD-61445.0day" is installed.
3. Confirm whether HA FGSP + standalone-config-sync or autoscale is in use on this box (that is the unauthenticated super-admin path in FG-IR-26-273) and keep the HA/FGSP L2 segment trusted-only.
4. Restrict administrative SSH (FG-IR-26-269) plus the HA/FGSP and FGFM/TCP 541 surfaces to trusted management networks.
5. Verify the FortiManager managing this FortiGate is on a fixed release for FG-IR-26-225 and FG-IR-26-275 - exploitation of those escalates privileges on the managed FortiGate.
6. Track FG-IR-26-182 - FortiOS 7.4 currently has no fixed release listed (only FortiOS 8.0 and upcoming 7.6.10 are marked not affected); low risk, local authenticated CLI only.
7. Review the four "check advisory" rows directly on the PSIRT pages, since their CSAF product trees were empty in the feed.

---
Generated automatically by the read-only `fortigate_cve_watch` agent. Sources fetched in-session on 2026-12-06: FortiGuard IR RSS, FortiGuard Outbreak Alert RSS, and FortiGuard PSIRT CSAF JSON for every listed advisory.

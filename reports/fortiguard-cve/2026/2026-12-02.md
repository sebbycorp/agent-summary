# fortiguard-cve - 2026-12-02

**Verdict: ACTION NEEDED** - FortiOS 7.4.11 build 2878 on **fw-maniak-hq** (FGT80F, serial FGT80FTK22061709) is inside the affected range (`7.4.0 through 7.4.12`) of four Fortinet PSIRT advisories published 2026-11-10, three of them CVSS >= 9.0. Fixed release for the 7.4 branch is **7.4.13**.

## Asset under watch

| Item | Value | Source |
|---|---|---|
| Hostname | fw-maniak-hq | fg_system_status |
| Model | FortiGate 80F (FGT80F) | fg_system_status |
| Serial | FGT80FTK22061709 | fg_system_status |
| FortiOS | **v7.4.11 build 2878** | fg_system_status |
| VDOM | root | fg_system_status |
| Load | CPU ~100% idle, mem ~1.52 GB / 3.90 GB used | fg_system_status |
| FortiAP firmware | n/a - no FortiAP models/versions were provided in the run context, and the PSIRT feed published zero FortiAP / FortiWiFi / FortiProxy items today, so no FortiAP exposure could be assessed | ir.xml |

## PSIRT advisories from the last 30 days (2026-11-02 to 2026-12-02) naming FortiOS / FortiGate / FortiAP / FortiProxy

| Date (pub) | Advisory id | CVE ids | Product | Affects 7.4.11? | Link |
|---|---|---|---|---|---|
| 2026-11-10 (rev 11-16) | FG-IR-26-273 - Unauthenticated adjacent command execution via HA, CVSS 9.0 | CVE-2026-126259 | FortiOS (HA FGSP + standalone-config-sync / autoscale) | **yes** - 7.4.0-7.4.12 affected, fixed in 7.4.13 | https://fortiguard.fortinet.com/psirt/FG-IR-26-273 |
| 2026-11-10 (rev 11-13) | FG-IR-26-268 - Numeric truncation error in bgp daemon, CVSS 9.6 | CVE-2026-126254 | FortiOS, FortiSASE | **yes** - 7.4.0-7.4.12 affected, fixed in 7.4.13 | https://fortiguard.fortinet.com/psirt/FG-IR-26-268 |
| 2026-11-10 | FG-IR-26-267 - Authentication bypass by primary weakness in ospf daemon, CVSS 9.3 | CVE-2026-126253 | FortiOS, FortiSASE | **yes** - 7.4.0-7.4.12 affected, fixed in 7.4.13 | https://fortiguard.fortinet.com/psirt/FG-IR-26-267 |
| 2026-11-10 | FG-IR-26-269 - Path traversal (CWE-24) in sshd, auth bypass via crafted credentials, CVSS 7.4 | CVE-2026-126255 | FortiOS, FortiSASE, FortiPAM | **yes** - 7.4.0-7.4.12 affected, fixed in 7.4.13 | https://fortiguard.fortinet.com/psirt/FG-IR-26-269 |
| 2026-11-10 (rev 11-12) | FG-IR-26-193 - SSLVPN improper certificate validation (SSL-VPN web portal to backend MITM), CVSS 7.7 | CVE-2026-121528 | FortiOS SSL-VPN | **no** - 7.4 affected only through 7.4.9, fixed in 7.4.10; 7.4.11 is patched | https://fortiguard.fortinet.com/psirt/FG-IR-26-193 |
| 2026-11-10 | FG-IR-26-195 - Broken access control in Remote RADIUS admin two-factor auth, CVSS 5.9 | CVE-2026-121530 | FortiOS (admin RADIUS TFA) | **no** - advisory lists 7.6.0-7.6.6 only; FortiOS 7.4 explicitly "Not affected" | https://fortiguard.fortinet.com/psirt/FG-IR-26-195 |
| 2026-11-10 | FG-IR-26-225 - Template-engine injection (CWE-1336), low-priv Device Manager admin gains super admin on managed FortiGates, CVSS 8.4 | CVE-2026-126180 | FortiManager / FortiManager Cloud (victim: managed FortiGate) | check advisory - FortiGate is the victim; exposure depends on whether fw-maniak-hq is FortiManager-managed (FortiManager 7.4.0-7.4.11 affected) | https://fortiguard.fortinet.com/psirt/FG-IR-26-225 |
| 2026-11-10 | FG-IR-26-275 - FGFM improper authorization, code/command execution before registration password verified, CVSS 9.0 | CVE-2026-126261 | FortiManager FGFM (FGFM port reachable from managed FortiGates) | check advisory - no FortiOS version listed; relevant only if the FGFM port is reachable from untrusted networks | https://fortiguard.fortinet.com/psirt/FG-IR-26-275 |

Determination basis: the RSS description names the product but not the version range, so each 7.4 verdict was read from the advisory's own "Version Affected / Solution" table plus the CVRF `Known Affected` product list (`FortiOS-7.4.0` ... `FortiOS-7.4.12` for the four "yes" rows; no `FortiOS-7.4.x` product IDs at all in FG-IR-26-195).

## Outbreak Alerts in the last 30 days - Fortinet-related

**None.** The Outbreak Alerts feed (fetched 2026-12-02) contains no Fortinet-product alert inside the window. The three alerts published in the window are all third-party software/hardware, listed for awareness only; none affects FortiOS 7.4.11:

| Date | Alert | CVE ids | Product | Affects 7.4.11? | Link |
|---|---|---|---|---|---|
| 2026-12-01 | React2Shell Remote Code Execution | not stated in feed | React Server Components / Next.js (Flight protocol) | no - not a Fortinet product | https://fortiguard.fortinet.com/outbreak-alert/react2shell-rce |
| 2026-11-19 | PHP2Shell Remote Code Execution Vulnerabilities | not stated in feed | PHP applications | no - not a Fortinet product | https://fortiguard.fortinet.com/outbreak-alert/php2shell |
| 2026-11-18 | Refrigeration Control Systems Attack | not stated in feed | Danfoss AK-SM / AK-SC, Copeland XWEB, Dixell XWEB ICS | no - not a Fortinet product | https://fortiguard.fortinet.com/outbreak-alert/refrigeration-control-systems-attack |

(Next most recent alert, "Node2Shell Remote Code Execution" dated 2026-10-27, falls outside the 30-day window.)

## Feed items excluded (not applicable to this FortiGate)

The IR feed's 50 items include a large 2026-11-10 batch whose text names other products only (FortiManager, FortiAnalyzer / FortiAnalyzer Cloud, FortiMail, FortiAuthenticator, FortiSASE-only or third-party components), e.g. FG-IR-26-247, FG-IR-26-246, FG-IR-26-221, FG-IR-26-271, FG-IR-26-235/208/204/211/228/244, FG-IR-26-232/223/230/227/237/199/236/205/250/239/218/249/220/198/197/241/196/233/256/216/266/255/224/210, plus third-party/component advisories FG-IR-26-278 (Java4Shell, CVE-2026-114938), FG-IR-26-279 (NGINX OSS, CVE-2026-123007 / 123633 / 121810 / 123634 / 113425 / 118899 / 120967 / 120993 / 125283 / 123640), FG-IR-26-188 (Linux kernel RCE, CVE-2026-98432) and FG-IR-26-187 (Node2Shell, CVE-2026-105482 / 105483 / 106069 / 111497 / 105481 / 106072 / 106074 / 106070 / 106071 / 106073). Zero feed items mention FortiAP, FortiWiFi, FortiProxy or FortiClient.

## Recommended follow-up (this agent is read-only - nothing was changed on the firewall)

1. Plan an upgrade of fw-maniak-hq from **7.4.11 to 7.4.13** (or later; use https://docs.fortinet.com/upgrade-tool). This clears FG-IR-26-267, -268, -269 and -273 in one step.
2. Until patched, harden HA per FG-IR-26-273 guidance: `config system ha` -> `set password <secret>`, `set encryption enable`, `set authentication enable`; for standalone-config-sync with FGSP peers also `config system standalone-cluster` -> `set encryption enable`, `set psksecret <secret>`; for autoscale `config system autoscale` -> `set psksecret <secret>`. A Fortinet virtual patch ("FG-VD-61445.0day.", FMWP db update 26.082) exists for this CVE - confirm the IPS/FGFM security signature package is current.
3. Limit exposure of BGP peers (FG-IR-26-268), OSPF neighbours (FG-IR-26-267) and the SSH admin listener (FG-IR-26-269) to trusted networks only.
4. If fw-maniak-hq is FortiManager-managed, patch FortiManager (FG-IR-26-225, FG-IR-26-275) and restrict FGFM (tcp/541) reachability.
5. SSL-VPN portal certificate validation (FG-IR-26-193) and admin RADIUS 2FA (FG-IR-26-195) need no action on 7.4.11.

## Feed fetch log (this session, BusyBox wget - no curl available)

| Feed | URL | Result |
|---|---|---|
| FortiGuard IR / PSIRT advisories | https://filestore.fortinet.com/fortiguard/rss/ir.xml | OK - 50 items, lastBuildDate Wed, 02 Dec 2026 14:15:09 +0000 |
| Outbreak Alerts | https://filestore.fortinet.com/fortiguard/rss/outbreakalert.xml | OK - 20 items |
| Per-advisory CVRF documents | https://fortiguard.fortinet.com/psirt/cvrf/FG-IR-26-... | OK (9 advisories fetched) |
| Advisory pages (affected-version tables) | https://fortiguard.fortinet.com/psirt/FG-IR-26-... | OK (11 advisories fetched) |

Both feeds were reachable; nothing failed except the PSIRT index page https://fortiguard.fortinet.com/psirt/ (HTTP 403 from this sandbox), which is why coverage is limited to the 50 items the IR feed publishes. All in-window items (2026-10-26 to 2026-12-01) are represented.

*Generated read-only by fortigate_cve_watch on 2026-12-02. No configuration commands were issued to the firewall; every row above comes from the feeds fetched in this session.*

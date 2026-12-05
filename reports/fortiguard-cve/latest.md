# fortiguard-cve - 2026-12-05

**Verdict: ACTION NEEDED** — FortiOS 7.4.11 (build 2878) on fw-maniak-hq sits inside the `>=7.4.0 | <=7.4.12` affected range of four high/critical FortiOS advisories published 2026-11-10 (all fixed in FortiOS 7.4.13), plus one low-severity FortiOS 7.4 advisory revised 2026-12-04. Plan an upgrade to FortiOS 7.4.13; no active-exploit Outbreak Alert currently names a Fortinet product.

## Device under watch (read-only facts)

| Field | Value |
|---|---|
| Hostname | fw-maniak-hq |
| Model / serial | FortiGate 80F (`FGT80F`), serial `FGT80FTK22061709` |
| FortiOS | **v7.4.11 build 2878**, vdom `root` |
| FortiAP firmware | Not reported by the read-only status tools, so no FortiAP model/version could be verified. Neither feed published any FortiAP / FortiAP-firmware item today (`fortiap` = 0 matches across all 50 IR items and all 50 CSAF documents), so nothing to action on the AP side. |
| Resource snapshot at check time | CPU ~0-1% (idle >=98%), memory 39%, sessions ~1,110 (v4) / 9 (v6), setup rate ~5/s - no distress signals that would suggest exploitation in progress |

## Feeds fetched this session

| Feed | URL | Result |
|---|---|---|
| PSIRT IR advisories (RSS) | `https://filestore.fortinet.com/fortiguard/rss/ir.xml` | OK - 50 items, feed lastBuildDate Sat, 05 Dec 2026 14:15:09 +0000 |
| Outbreak Alerts (RSS behind the `fortiguard.fortinet.com/outbreak-alert` page) | `https://filestore.fortinet.com/fortiguard/rss/outbreakalert.xml` | OK - 12 items |
| Per-advisory CSAF documents (all 50) | `https://filestore.fortinet.com/fortiguard/psirt/csaf_*_<id>.json` | OK - used to read exact `known_affected` / `known_not_affected` version ranges and vendor fixes |
| Outbreak-alert web page | `https://fortiguard.fortinet.com/outbreak-alert` | OK (HTML fetched; the RSS above is the same page's feed) |

Window applied: **2026-11-05 -> 2026-12-05** (last 30 days), by RSS `pubDate` and by CSAF `current_release_date`, so a 2026-11-10 batch (in window) plus advisories first published slightly earlier but revised inside the window (FG-IR-26-182 revised 2026-12-04; FG-IR-26-187 revised 2026-11-18/19).

## FortiOS / FortiGate / FortiAP items in the last 30 days

| Date (pub) | Advisory / alert | CVE id(s) | Product | Affects 7.4.11? | Link |
|---|---|---|---|---|---|
| 2026-11-10 | FG-IR-26-273 - Unauthenticated adjacent command execution via HA (CVSS 9.0; missing auth for critical function, CWE-306) | CVE-2026-126259 | FortiOS (7.4.0-7.4.12, 7.6.0-7.6.7, 8.0.0, 7.2.0-7.2.13, 7.0 all) | **yes** - CSAF `known_affected: FortiOS >=7.4.0\|<=7.4.12`; fixed in 7.4.13 | https://fortiguard.fortinet.com/psirt/FG-IR-26-273 |
| 2026-11-10 | FG-IR-26-268 - Numeric truncation error in bgp daemon (CVSS 9.6) | CVE-2026-126254 | FortiOS, FortiSASE | **yes** - `FortiOS >=7.4.0\|<=7.4.12`; fixed in 7.4.13 | https://fortiguard.fortinet.com/psirt/FG-IR-26-268 |
| 2026-11-10 | FG-IR-26-267 - Authentication bypass by primary weakness in ospf daemon (CVSS 9.3) | CVE-2026-126253 | FortiOS, FortiSASE | **yes** - `FortiOS >=7.4.0\|<=7.4.12`; fixed in 7.4.13 | https://fortiguard.fortinet.com/psirt/FG-IR-26-267 |
| 2026-11-10 | FG-IR-26-269 - Path traversal in sshd, unauthenticated auth bypass (CVSS 7.4) | CVE-2026-126255 | FortiOS, FortiSASE, FortiPAM | **yes** - `FortiOS >=7.4.0\|<=7.4.12`; fixed in 7.4.13 | https://fortiguard.fortinet.com/psirt/FG-IR-26-269 |
| 2026-10-13 (revised 2026-12-04, in window) | FG-IR-26-182 - Double free in signal handler, `newcli` DoS via crafted CLI commands (CVSS 2.1, local + privileged) | CVE-2026-106175 | FortiOS, FortiProxy, FortiSwitch | **yes** - CSAF `known_affected: FortiOS 7.4 all versions`; vendor fix text is only "FortiOS 7.4: Migrate to a fixed release", so **check the advisory for the dated 7.4 fix** | https://fortiguard.fortinet.com/psirt/FG-IR-26-182 |
| 2026-11-10 (revised 2026-11-12) | FG-IR-26-193 - SSLVPN improper certificate validation -> MITM on SSL-VPN web portal and backend site (CVSS 7.7) | CVE-2026-121528 | FortiOS SSLVPN | **no** - affected `FortiOS >=7.4.0\|<=7.4.9`, fixed in 7.4.10; 7.4.11 is above the range | https://fortiguard.fortinet.com/psirt/FG-IR-26-193 |
| 2026-11-10 | FG-IR-26-195 - Broken access control in Remote RADIUS admin two-factor (TFA) (CVSS 5.9) | CVE-2026-121530 | FortiOS (affected only 7.6.0-7.6.6) | **no** - CSAF lists `FortiOS 7.4 all versions` under `known_not_affected`; remediation states "FortiOS 7.4: Not Applicable" | https://fortiguard.fortinet.com/psirt/FG-IR-26-195 |
| 2026-11-10 (revised 2026-11-11) | FG-IR-26-225 - SSTI in FortiManager allowing a Device Manager admin to gain super admin **on managed FortiGates** (CVSS 8.4) | CVE-2026-126180 | FortiManager / FortiManager Cloud (7.4.0-7.4.11; fix 7.4.12) | **check advisory** - the FortiGate itself is not the vulnerable component, but fw-maniak-hq is an attack target of this bug; if it is managed by FortiManager on 7.4.0-7.4.11, upgrade the manager to 7.4.12 | https://fortiguard.fortinet.com/psirt/FG-IR-26-225 |
| 2026-11-10 | FG-IR-26-275 - FGFM elevation before registration password verified (CVSS 9.0) | CVE-2026-126261 | FortiManager / FortiManager Cloud | **check advisory** - FortiGate is not listed as an affected product, but the FGFM path to a managed FortiGate is the exposure; verify only if this FortiGate is FortiManager-managed | https://fortiguard.fortinet.com/psirt/FG-IR-26-275 |

### Outbreak Alerts (last 30 days) - Fortinet relevance

No Outbreak Alert in the window names a Fortinet product (`fortios` / `fortigate` / `fortiap` / `fortiproxy` = 0 matches across the whole feed). Listed for completeness:

| Date | Alert | CVE id(s) | Product | Affects 7.4.11? | Link |
|---|---|---|---|---|---|
| 2026-12-01 | React2Shell Remote Code Execution | none stated in the feed item | React Server Components / Next.js (Flight protocol) | no - third-party app stack, not FortiOS | https://fortiguard.fortinet.com/outbreak-alert/react2shell-rce |
| 2026-11-19 | PHP2Shell Remote Code Execution Vulnerabilities | none stated in the feed item | PHP applications | no - not FortiOS | https://fortiguard.fortinet.com/outbreak-alert/php2shell |
| 2026-11-18 | Refrigeration Control Systems Attack | none stated in the feed item | Danfoss AK-SM/AK-SC, Copeland/Dixell XWEB | no - not FortiOS | https://fortiguard.fortinet.com/outbreak-alert/refrigeration-control-systems-attack |

### Also in the window - third-party component advisories whose CSAF product tree is empty

These were published by PSIRT in the window but their CSAF `product_tree` is empty (no explicit FortiOS/FortiGate/FortiAP/FortiProxy product list), so affected-version applicability **cannot be confirmed from the feed text** - treat as "check advisory":

| Date (pub) | Advisory | CVE id(s) | Product (per description) | Affects 7.4.11? | Link |
|---|---|---|---|---|---|
| 2026-11-18 (revised 2026-11-30) | FG-IR-26-278 - Java4Shell | CVE-2026-114938 | Oracle Java SE / GraalVM | check advisory | https://fortiguard.fortinet.com/psirt/FG-IR-26-278 |
| 2026-11-20 (revised 2026-11-24) | FG-IR-26-279 - NGINX vulnerabilities | CVE-2026-123007, CVE-2026-123633, CVE-2026-121810, CVE-2026-123634, CVE-2026-113425, CVE-2026-118899, CVE-2026-120967, CVE-2026-120993, CVE-2026-125283, CVE-2026-123640 | NGINX OSS (Fortinet states no Fortinet product uses NGINX Plus) | check advisory | https://fortiguard.fortinet.com/psirt/FG-IR-26-279 |
| 2026-11-02 (revised 2026-11-18) | FG-IR-26-188 - Linux kernel RCE | CVE-2026-98432 | Linux kernel (ipv4/tcp) | check advisory | https://fortiguard.fortinet.com/psirt/FG-IR-26-188 |
| 2026-10-26 (revised 2026-11-18/19) | FG-IR-26-187 - Node2Shell CVEs | CVE-2026-105482, CVE-2026-105483, CVE-2026-106069, CVE-2026-111497, CVE-2026-105481, CVE-2026-106072, CVE-2026-106074, CVE-2026-106070, CVE-2026-106071, CVE-2026-106073 | Node.js 22.x/24.x/26.x | check advisory | https://fortiguard.fortinet.com/psirt/FG-IR-26-187 |

The remaining 2026-11-10 PSIRT items are FortiManager / FortiAnalyzer / FortiManager Cloud / FortiAnalyzer Cloud / FortiMail / FortiAuthenticator / FortiSASE-only (FG-IR-26-190, -196, -197, -198, -199, -204, -205, -208, -211, -212, -216, -218, -220, -221, -223, -224, -227, -228, -229, -230, -232, -233, -235, -236, -237, -239, -241, -244, -246, -247, -249, -250, -255, -256, -258, -266) - none lists FortiOS, FortiGate, FortiAP or FortiProxy in its CSAF product tree, so they are **no** for this FortiGate.

## Recommended actions (for the operator - this agent made no changes)

1. **Upgrade fw-maniak-hq to FortiOS 7.4.13** - clears FG-IR-26-273 (CVSS 9.0), -267 (9.3), -268 (9.6), -269 (7.4) in one step; all four vendor_fix entries read "FortiOS 7.4: Upgrade to 7.4.13 or above".
2. Until then, mitigate the highest-risk ones: keep HA FGSP / `standalone-config-sync` / autoscale off unless required and restrict the HA unicast peer network (FG-IR-26-273); restrict BGP iBGP peers and OSPF neighbours to trusted addresses and disable OSPF/BGP on untrusted interfaces (FG-IR-26-268, -267); limit SSH admin access to trusted mgmt hosts/VPN (FG-IR-26-269).
3. Verify whether this FortiGate is FortiManager-managed; if so confirm FortiManager >= 7.4.12 (FG-IR-26-225) / >= 7.4.6-8.0.1 (FG-IR-26-275) and check FGFM reachability.
4. FG-IR-26-182 affects `FortiOS 7.4 all versions` with only "migrate to a fixed release" as guidance - open the advisory to confirm the fixed 7.4 build; impact is low (local privileged CLI DoS, CVSS 2.1).
5. Nothing to action on the SSL-VPN side for FG-IR-26-193 (fixed in 7.4.10) or FG-IR-26-195 (7.4 explicitly not affected).
6. No Fortinet-product Outbreak Alert in the window - keep IPS/APT signature and AV engine auto-update enabled so FortiGuard-side protections for the third-party items (React2Shell, PHP2Shell) stay current.

---
Generated read-only by `fortiguard_cve_watch` on 2026-12-05 (America/Toronto) from `ir.xml`, `outbreakalert.xml` and the per-advisory CSAF JSON documents listed above. Every row above is sourced from a feed fetched in this run; no advisory or CVE id was inferred.

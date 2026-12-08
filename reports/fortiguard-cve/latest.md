# fortiguard-cve - 2026-12-08

**Verdict: ACTION NEEDED** - fw-maniak-hq (FortiGate 80F) is running FortiOS **7.4.11**, which is inside the vulnerable range (7.4.0 through 7.4.12) of four FortiOS PSIRT advisories published 2026-11-10, including a CVSS 9.0 unauthenticated HA command-execution bug and two CVSS 9.3/9.6 routing-daemon bugs. Fortinet's fix is **FortiOS 7.4.13 or above**.

## Target device (read-only tool data)

| Field | Value |
|---|---|
| Hostname | fw-maniak-hq |
| Model | FortiGate 80F (FGT80F) |
| Serial | FGT80FTK22061709 |
| FortiOS | v7.4.11 build 2878 |
| VDOM | root |
| CPU / Memory (sampled) | ~100% idle / 33% used |

**FortiAP firmware:** not assessable in this run. The read-only status tools expose only the FortiGate; no FortiAP firmware version (e.g. FP231F v7.4.x) was supplied in the run context, so FortiAP items are marked *check advisory* rather than yes/no.

## Feeds checked

| Feed | URL | Status | Items parsed |
|---|---|---|---|
| PSIRT IR advisories | https://filestore.fortinet.com/fortiguard/rss/ir.xml | OK (HTTP 200, 50 KB) | 50 |
| Outbreak Alerts | https://filestore.fortinet.com/fortiguard/rss/outbreakalert.xml | OK (HTTP 200, 18 KB) | 20 |

Window applied: last 30 days = **2026-11-08 -> 2026-12-08**. Each advisory's "Version / Affected / Solution" table was fetched from its fortiguard.fortinet.com PSIRT page in this session; no advisory or CVE id below is taken from memory.

## FortiOS / FortiGate / FortiAP / FortiProxy items in the last 30 days

| Date | Advisory / Alert | CVE id(s) | Product | Affects 7.4.11? | Link |
|---|---|---|---|---|---|
| 2026-11-10 (upd. 11-16) | FG-IR-26-273 - Missing authentication for critical function, HA | CVE-2026-126259 | FortiOS (HA FGSP + standalone-config-sync / autoscale) | **YES** - 7.4.0 through 7.4.12, fix 7.4.13 | https://fortiguard.fortinet.com/psirt/FG-IR-26-273 |
| 2026-11-10 (upd. 11-13) | FG-IR-26-268 - Numeric truncation error in bgp daemon (CVSS 9.6) | CVE-2026-126254 | FortiOS, FortiSASE | **YES** - 7.4.0 through 7.4.12, fix 7.4.13 | https://fortiguard.fortinet.com/psirt/FG-IR-26-268 |
| 2026-11-10 | FG-IR-26-267 - Authentication bypass by primary weakness in ospf daemon (CVSS 9.3) | CVE-2026-126253 | FortiOS, FortiSASE | **YES** - 7.4.0 through 7.4.12, fix 7.4.13 | https://fortiguard.fortinet.com/psirt/FG-IR-26-267 |
| 2026-11-10 | FG-IR-26-269 - Path traversal in ssh daemon, auth bypass via crafted credentials (CVSS 7.4) | CVE-2026-126255 | FortiOS, FortiSASE, FortiPAM | **YES** - 7.4.0 through 7.4.12, fix 7.4.13 | https://fortiguard.fortinet.com/psirt/FG-IR-26-269 |
| 2026-10-13 (**revised 2026-12-04**) | FG-IR-26-182 - Double free in signal handler, newcli daemon (CVSS 2.1) | CVE-2026-106175 | FortiOS, FortiProxy, FortiSwitch | **YES** - "FortiOS 7.4 all versions", migrate to fixed release; local authenticated attacker only | https://fortiguard.fortinet.com/psirt/FG-IR-26-182 |
| 2026-11-10 (upd. 11-12) | FG-IR-26-193 - SSL-VPN improper certificate validation, MITM on portal-to-backend channel (CVSS 7.7) | CVE-2026-121528 | FortiOS SSL-VPN | **NO** - affected 7.4.0 through 7.4.9; fixed in 7.4.10, so 7.4.11 is not affected | https://fortiguard.fortinet.com/psirt/FG-IR-26-193 |
| 2026-11-10 | FG-IR-26-195 - Improper authentication in Remote RADIUS admin TFA (CVSS 5.9) | CVE-2026-121530 | FortiOS (admin RADIUS TFA) | **NO** - advisory lists FortiOS 7.4 as "Not affected" (7.6.0-7.6.6 only) | https://fortiguard.fortinet.com/psirt/FG-IR-26-195 |
| 2026-11-10 (upd. 11-24) | FG-IR-26-225 - Template-engine injection; Device Manager admin gains super admin on **managed FortiGates** (CVSS 8.4) | CVE-2026-126180 | FortiManager / FortiManager Cloud (impacts managed FortiGate) | **CHECK** - FortiOS not in the table; affected FortiManager 7.4.0-7.4.11. Relevant only if this FortiGate is managed by a FortiManager | https://fortiguard.fortinet.com/psirt/FG-IR-26-225 |
| 2026-11-10 | FG-IR-26-275 - Improper authorization in FGFM before registration password verified (CVSS 9.0) | CVE-2026-126261 | FortiManager (FGFM port) | **NO** for FortiOS (FortiManager-only table, fix 7.4.6) - **CHECK** if FortiGate FGFM port is reachable | https://fortiguard.fortinet.com/psirt/FG-IR-26-275 |
| 2026-11-20 (upd. 11-26) | FG-IR-26-279 - NGINX OSS vulnerabilities (10 CVEs) | CVE-2026-123007, -123633, -121810, -123634, -113425, -118899, -120967, -120993, -125283, -123640 | NGINX OSS (third-party) | **NO** - FortiOS, FortiAP and FortiProxy are on Fortinet's "confirmed NOT impacted" list | https://fortiguard.fortinet.com/psirt/FG-IR-26-279 |
| 2026-11-18 (upd. 12-02) | FG-IR-26-278 - Java4Shell, Oracle Java SE / GraalVM (CVSS 8.1) | CVE-2026-114938 | Oracle Java SE (third-party) | **NO** for FortiOS (confirmed not impacted); **CHECK** for FortiAP - FortiAP/FortiAP-U listed as still under investigation, and the FortiAP firmware version of this estate is unknown | https://fortiguard.fortinet.com/psirt/FG-IR-26-278 |
| 2026-11-02 (upd. 11-24) | FG-IR-26-188 - Linux kernel RCE, ipv4 inet_opt/ireq_opt UAF (CVSS 9.8) | CVE-2026-98432 | Linux kernel (third-party) | **NO** - advisory states exploit "confirmed NOT practically feasible" on FortiOS; virtual patch `Linux.Kernel.tcp_v4_syn_recv_sock.Use.After.Free.` in FMWP db 26.113 | https://fortiguard.fortinet.com/psirt/FG-IR-26-188 |
| 2026-10-26 (upd. 11-19, revision in window) | FG-IR-26-187 - Node2Shell CVEs (CVSS 9.8) | CVE-2026-105482, -105483, -106069, -111497, -105481, -106072, -106074, -106070, -106071, -106073 | Node.js (third-party) | **NO** - FortiOS, FortiAP, FortiAP-U and FortiProxy all "confirmed NOT impacted" | https://fortiguard.fortinet.com/psirt/FG-IR-26-187 |

## Outbreak Alerts in the window

**No Outbreak Alert in the last 30 days concerns Fortinet products.** All three in-window alerts target third-party/OT platforms; none of the fetched RSS descriptions or alert pages mention FortiOS, FortiGate, FortiAP or FortiProxy. Listed for awareness only:

| Date | Alert | CVE id(s) | Product area | Affects 7.4.11? | Link |
|---|---|---|---|---|---|
| 2026-12-01 | React2Shell Remote Code Execution | none stated in feed | React Server Components / Flight protocol, Next.js | No (not a Fortinet product) | https://fortiguard.fortinet.com/outbreak-alert/react2shell-rce |
| 2026-11-19 | PHP2Shell Remote Code Execution Vulnerabilities | none stated in feed | PHP application servers | No (not a Fortinet product) | https://fortiguard.fortinet.com/outbreak-alert/php2shell |
| 2026-11-18 | Refrigeration Control Systems Attack | none stated in feed | Danfoss AK-SM/AK-SC, Copeland/Dixell XWEB OT devices | No (not a Fortinet product) | https://fortiguard.fortinet.com/outbreak-alert/refrigeration-control-systems-attack |

## What is actually exposed on this box

1. **FG-IR-26-273 / CVE-2026-126259 (CVSS 9.0)** - unauthenticated attacker adjacent to the HA segment can run commands as super admin. Applies if HA FGSP + standalone-config-sync or autoscale is in use; FGCP clusters are also affected but need HA-L2 adjacency. Mitigations from the advisory: on fixed versions set `config system ha` `set password` / `set encryption enable` / `set authentication enable`; for standalone-cluster set `set encryption enable` + `set psksecret`; for autoscale `set psksecret`. Virtual patch **`FG-VD-61445.0day.`** is available in FMWP db update **26.082** as a stop-gap.
2. **FG-IR-26-268 / CVE-2026-126254 (CVSS 9.6)** and **FG-IR-26-267 / CVE-2026-126253 (CVSS 9.3)** - bgp/ospf daemon issues; exposure depends on whether BGP/OSPF neighbours are configured and reachable on this unit.
3. **FG-IR-26-269 / CVE-2026-126255 (CVSS 7.4)** - sshd path traversal allowing authentication bypass with crafted credentials; relevant if `set admin-ssh` / SSH admin access is enabled.
4. **FG-IR-26-182 / CVE-2026-106175 (CVSS 2.1)** - low-severity local CLI-only newcli crash; FortiOS 7.4 "all versions" affected, so it will remain open until a fixed 7.4 release is applied.

Already fixed in the running build: the SSL-VPN certificate-validation issue (FG-IR-26-193, fixed 7.4.10) and the RADIUS TFA issue (FG-IR-26-195, 7.4 not affected).

## Recommended action (for the change window - this run made no changes)

- Upgrade FortiOS **7.4.11 build 2878 -> 7.4.13 or above**, which clears FG-IR-26-273, -26-268, -26-267 and -26-269 in one step. Follow the recommended upgrade path (https://docs.fortinet.com/upgrade-tool).
- Until then, enable IPS **virtual patching** and confirm FMWP signature DB is at least **26.082** so virtual patch `FG-VD-61445.0day.` is loaded.
- Verify whether HA FGSP / standalone-config-sync / autoscale and BGP/OSPF neighbours are in use, and restrict SSH admin access - these determine real-world exposure for the four open items.
- If this FortiGate is managed by FortiManager, patch the FortiManager to 7.4.12+ (FG-IR-26-225) and confirm FGFM port reachability (FG-IR-26-275).

## Provenance / caveats

- Every advisory id, CVE id, version range and link above was read from the two FortiGuard RSS feeds fetched in this session, and each FortiOS-relevant advisory page was re-fetched from `fortiguard.fortinet.com/psirt/<ID>` to read its affected-version table verbatim.
- `pubDate` in the feeds is the *initial* publication date; FG-IR-26-182 (pub 2026-10-13), FG-IR-26-187 (2026-10-26) and FG-IR-26-188 (2026-11-02) were included because their advisory pages carry "Revised/Updated" timestamps inside the 30-day window (Dec 4, Nov 19, Nov 24 respectively).
- A probe of guessed `filestore.fortinet.com/fortios/...` paths returned HTTP 404, so the on-disk availability of a 7.4.13 image was **not** independently verified here - the 7.4.13 fix level comes from the advisory text itself.
- FortiAP firmware was not available to the read-only tools, so no FortiAP verdict could be rendered; items touching FortiAP are marked "check advisory".
- Both feeds were reachable; no feed failures to report.

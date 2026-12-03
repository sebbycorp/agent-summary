# fortiguard-cve - 2026-12-03

**Verdict: ACTION NEEDED — 4 FortiOS advisories published in the last 30 days (3 of them critical: CVSS 9.6 / 9.3 / 9.0) affect FortiOS 7.4.11 and are all fixed in 7.4.13; plan an upgrade of fw-maniak-hq to 7.4.13+.**

## Device facts (read-only, via fg_system_status)

| Field | Value |
|---|---|
| Hostname | fw-maniak-hq |
| Model | FortiGate 80F (FGT80F) |
| Serial | FGT80FTK22061709 |
| FortiOS | v7.4.11 (build 2878) |
| vDOM checked | root |
| Load at check time | CPU ~100% idle, memory ~1.5 GB / 3.9 GB used |
| FortiAP firmware | Not supplied in this run's context — no FortiAP/FP2xx advisories appeared in the feed window either |

Feeds fetched this session (both reachable, HTTP 200):
- `https://filestore.fortinet.com/fortiguard/rss/ir.xml` — PSIRT advisories, 50 items, feed built Thu 03 Dec 2026 14:15:09 +0000
- `https://filestore.fortinet.com/fortiguard/rss/outbreakalert.xml` — Outbreak Alerts, 20 items (page https://fortiguard.fortinet.com/outbreak-alert)

Window evaluated: 2026-11-03 → 2026-12-03 (last 30 days). The IR feed only reaches back to 2026-10-26, so the 30-day window is fully covered by the fetched data; items published before 2026-11-03 are flagged as outside-window below. Affected-version verdicts were taken from each advisory's CSAF JSON (`product_status.known_affected` / `known_not_affected`, fetched from filestore.fortinet.com), not guessed.

## FortiOS / FortiGate items in the last 30 days

| Date | Advisory id | CVE id(s) | Product (as stated) | CVSSv3 | Affects 7.4.11? | Link |
|---|---|---|---|---|---|---|
| 2026-11-10 | FG-IR-26-268 | CVE-2026-126254 | FortiOS + FortiSASE bgp daemon (Numeric Truncation Error, CWE-197) | 9.6 CRITICAL | **YES** — CSAF affected `FortiOS >=7.4.0 <=7.4.12`; fixed 7.4.13 | https://fortiguard.fortinet.com/psirt/FG-IR-26-268 |
| 2026-11-10 | FG-IR-26-267 | CVE-2026-126253 | FortiOS + FortiSASE ospf daemon (Authentication Bypass by Primary Weakness, CWE-305) | 9.3 CRITICAL | **YES** — CSAF affected `FortiOS >=7.4.0 <=7.4.12`; fixed 7.4.13 | https://fortiguard.fortinet.com/psirt/FG-IR-26-267 |
| 2026-11-10 | FG-IR-26-273 | CVE-2026-126259 | FortiOS HA / FGSP + standalone-config-sync / autoscale (Missing Authentication for Critical Function, CWE-306) | 9.0 CRITICAL | **YES** — CSAF affected `FortiOS >=7.4.0 <=7.4.12`; fixed 7.4.13 | https://fortiguard.fortinet.com/psirt/FG-IR-26-273 |
| 2026-11-10 | FG-IR-26-269 | CVE-2026-126255 | FortiOS + FortiSASE + FortiPAM ssh daemon (path traversal, unauth auth bypass via crafted credentials) | 7.4 HIGH | **YES** — CSAF affected `FortiOS >=7.4.0 <=7.4.12`; fixed 7.4.13 | https://fortiguard.fortinet.com/psirt/FG-IR-26-269 |
| 2026-11-10 | FG-IR-26-193 | CVE-2026-121528 | FortiOS SSL-VPN (Improper Certificate Validation, CWE-295 → MitM on SSL-VPN web portal ↔ backend) | 7.7 HIGH | **NO** — CSAF affected `FortiOS >=7.4.0 <=7.4.9`, fixed in FortiOS 7.4.10; we run 7.4.11 | https://fortiguard.fortinet.com/psirt/FG-IR-26-193 |
| 2026-11-10 | FG-IR-26-195 | CVE-2026-121530 | FortiOS Remote RADIUS admin two-factor (TFA) auth (Improper Authentication, CWE-287) | 5.9 MEDIUM | **NO** — CSAF affected only `FortiOS >=7.6.0 <=7.6.6`; remediation states "FortiOS 7.4: Not Applicable" | https://fortiguard.fortinet.com/psirt/FG-IR-26-195 |
| 2026-11-10 | FG-IR-26-225 | CVE-2026-126180 | FortiManager / FortiManager Cloud template engine — low-priv Device Manager admin can obtain **super admin on managed FortiGates** | 8.4 HIGH | **NO (indirect: check)** — CSAF lists only FortiManager / FortiManager Cloud, no FortiOS product entry. Relevant only if this FortiGate is managed by a FortiManager; then the FortiManager (7.4.0–7.4.11 affected, fix 7.4.12) is the exposure, not the FortiGate | https://fortiguard.fortinet.com/psirt/FG-IR-26-225 |

No FortiAP (FP1xx/FP2xx) or FortiProxy SSL-VPN advisories appeared in the feed during this window.

## Third-party component advisories in the window (no FortiOS product tree — check advisory)

| Date | Advisory id | CVE id(s) | Product | Affects 7.4.11? | Link |
|---|---|---|---|---|---|
| 2026-11-20 | FG-IR-26-279 | CVE-2026-123007, -123633, -121810, -123634, -113425, -118899 (high); -120967, -120993, -125283, -123640 (medium) | NGINX OSS only — advisory states fixed in NGINX OSS 1.30.7 stable / 1.31.9 mainline and "None of Fortinet products use NGINX Plus" | **check advisory** — CSAF `product_tree.branches` is empty (no FortiOS entry), so no FortiOS version list to match | https://fortiguard.fortinet.com/psirt/FG-IR-26-279 |
| 2026-11-02 | FG-IR-26-188 | CVE-2026-98432 (TCP/IPv4 inet_opt/ireq_opt UAF, CVSS 9.8) | Linux kernel RCE | **check advisory** — CSAF `product_tree.branches` empty; FortiOS uses a modified kernel, so confirm against the advisory page | https://fortiguard.fortinet.com/psirt/FG-IR-26-188 |
| 2026-10-26 (revised 2026-11-19) | FG-IR-26-187 | CVE-2026-105482, -105483, -106069, -111497 (high); -105481, -106072, -106074 (medium); -106070, -106071, -106073 (low) | Node.js ("Node2Shell"); -111497 is the Brotli decoder OOB write | **check advisory** — original publication is outside the 30-day window (rev. note 2026-11-19 is inside); CSAF product tree empty | https://fortiguard.fortinet.com/psirt/FG-IR-26-187 |

## Outbreak Alerts reviewed (last 30 days) — none are about Fortinet products

| Date | Alert | Product concerned | Relevance to fw-maniak-hq | Link |
|---|---|---|---|---|
| 2026-11-19 | PHP2Shell Remote Code Execution Vulnerabilities | PHP applications/servers (FortiGuard Labs monitoring note only) | No FortiOS/FortiGate/FortiAP/FortiProxy exposure stated | https://fortiguard.fortinet.com/outbreak-alert/php2shell |
| 2026-11-18 | Refrigeration Control Systems Attack | Danfoss AK-SM/AK-SC, Copeland/Dixell XWEB ICS | Not Fortinet — relevant only as IPS/segmentation guidance for reachable ICS | https://fortiguard.fortinet.com/outbreak-alert/refrigeration-control-systems-attack |
| 2026-10-27 | Node2Shell Remote Code Execution | Node.js / Brotli (CVE-2026-111497) | Not Fortinet; 37 days old (outside window, listed for context with FG-IR-26-187 above) | https://fortiguard.fortinet.com/outbreak-alert/node2shell |

All other alerts in the feed (Atlassian, GitLab, Orkes, QuickFox, WP2Shell, PAN-OS, Joomla, Ivanti, Langflow, HTTP/2 Bomb, NetScaler, Cisco ASA/FTD, SmarterMail, Iran-linked, Interlock, Annual Report 2025) are third-party or pre-window items and do not name FortiOS/FortiGate/FortiAP/FortiProxy.

## Recommended actions (human decides — this run is read-only, nothing was changed)

1. **Plan a maintenance window for FortiOS 7.4.11 → 7.4.13** — it clears all four affected FortiOS advisories at once (FG-IR-26-268 BGP 9.6, FG-IR-26-267 OSPF 9.3, FG-IR-26-273 HA 9.0, FG-IR-26-269 sshd 7.4).
2. **Interim mitigations until upgrade:**
   - FG-IR-26-273 (HA): keep the HA/FGSP L2 segment trusted and isolated; per the advisory, on fixed versions set `config system ha` `set password`/`set encryption enable`/`set authentication enable`, plus `config system standalone-cluster` and `config system autoscale` PSK settings if those features are used. A **virtual patch is available: `FG-VD-61445.0day.` in FMWP db update 26.082** — confirm the IPS/FortGuard signature package on this unit is at or past that update.
   - FG-IR-26-267/268 (OSPF/BGP): restrict BGP/OSPF peering to authenticated, trusted neighbours (set neighbour passwords), and make sure routing/control-plane access is not reachable from untrusted interfaces.
   - FG-IR-26-269 (sshd): if SSH admin is exposed, restrict `admin ssh` access to management IPs / out-of-band network.
3. If this FortiGate is enrolled in a FortiManager, patch the FortiManager to 7.4.12+ (FG-IR-26-225 / FG-IR-26-275 are FortiManager-side but grant super-admin on managed FortiGates / code execution on the FGFM port).
4. Confirm FortiAP firmware versions with the managed-FortiAP list before the next run — no FortiAP advisory appeared this window, but no firmware version was provided to compare against.

*Sources: Fortinet PSIRT CSAF JSON files for each FG-IR id above, fetched from https://filestore.fortinet.com/fortiguard/psirt/ during this run. Generated by fortigate_cve_watch, 2026-12-03 (read-only: no configuration changes were made).*

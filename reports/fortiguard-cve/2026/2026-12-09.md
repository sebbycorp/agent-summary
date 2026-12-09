# fortiguard-cve - 2026-12-09

**Verdict: ACTION NEEDED** — fw-maniak-hq (FortiGate 80F, FortiOS **v7.4.11 build 2878**) is listed as affected by **5** FortiOS PSIRT advisories published/revised in the last 30 days, including **3 CRITICAL** (CVSS 9.0–9.6). The fix for all of them is **FortiOS 7.4.13**; plan an upgrade window (no known exploited-in-the-wild alert for these in the Outbreak Alerts feed).

- Host: `fw-maniak-hq` / FGT80F / serial FGT80FTK22061709 / vdom `root`
- Running: FortiOS v7.4.11 build 2878
- Feed window checked: 2026-11-09 → 2026-12-09 (30 days, America/Toronto)
- Sources fetched this session (both reachable, HTTP 200):
  - PSIRT advisories RSS: `https://filestore.fortinet.com/fortiguard/rss/ir.xml` (50 items)
  - Outbreak Alerts RSS: `https://filestore.fortinet.com/fortiguard/rss/outbreakalert.xml` (21 items)
  - For each candidate advisory, the CSAF JSON linked from the RSS item (`https://filestore.fortinet.com/fortiguard/psirt/csaf_*.json`) was fetched to obtain the CVE id and the exact *known_affected* version ranges — the RSS `<description>` alone carries no CVE ids and no version ranges.
- Method note: "Affects 7.4.11?" is answered from the CSAF `product_status.known_affected` list only. `yes` = v7.4.11 falls inside an affected range; `no` = advisory explicitly lists FortiOS 7.4 as Not Applicable or fixed before 7.4.11; `check` = the FortiGate is only indirectly involved and the affected product is not FortiOS.
- Read-only run: only status reads were performed; no configuration or firmware change was made to the firewall.

## PSIRT advisories (last 30 days, FortiOS / FortiGate / FortiProxy / FortiAP)

| Date (pub → rev) | Advisory | CVE id | Product | Affects 7.4.11? | Link |
|---|---|---|---|---|---|
| 2026-11-10 → 2026-11-13 | FG-IR-26-268 — Numeric truncation error in bgpd | CVE-2026-126254 (CVSS 9.6 CRITICAL) | FortiOS (+ FortiSASE) | **yes** — affected `>=7.4.0 <=7.4.12` | https://fortiguard.fortinet.com/psirt/FG-IR-26-268 |
| 2026-11-10 → 2026-11-10 | FG-IR-26-267 — Auth bypass by primary weakness in ospfd | CVE-2026-126253 (9.3 CRITICAL) | FortiOS (+ FortiSASE) | **yes** — affected `>=7.4.0 <=7.4.12` | https://fortiguard.fortinet.com/psirt/FG-IR-26-267 |
| 2026-11-10 → 2026-11-16 | FG-IR-26-273 — Unauthenticated adjacent command execution via HA | CVE-2026-126259 (9.0 CRITICAL) | FortiOS | **yes** — affected `>=7.4.0 <=7.4.12` | https://fortiguard.fortinet.com/psirt/FG-IR-26-273 |
| 2026-11-10 → 2026-11-12 | FG-IR-26-269 — Path traversal in sshd → auth bypass | CVE-2026-126255 (7.4 HIGH) | FortiOS (+ FortiSASE, FortiPAM) | **yes** — affected `>=7.4.0 <=7.4.12` | https://fortiguard.fortinet.com/psirt/FG-IR-26-269 |
| 2026-10-13 → **2026-12-04** (revised in window) | FG-IR-26-182 — Double free in signal handler (newcli) | CVE-2026-106175 (2.1 LOW) | FortiOS, FortiProxy, FortiSwitch | **yes** — CSAF lists FortiOS "7.4 all versions"; no fixed 7.4 release ("migrate to a fixed release") | https://fortiguard.fortinet.com/psirt/FG-IR-26-182 |
| 2026-11-10 → 2026-11-12 | FG-IR-26-193 — SSLVPN improper certificate validation (MITM) | CVE-2026-121528 (7.7 HIGH) | FortiOS SSL-VPN | **no** — affected `>=7.4.0 <=7.4.9`, fixed in 7.4.10 | https://fortiguard.fortinet.com/psirt/FG-IR-26-193 |
| 2026-11-10 → 2026-11-10 | FG-IR-26-195 — Broken access control in admin RADIUS 2FA (TFA) | CVE-2026-121530 (5.9 MEDIUM) | FortiOS | **no** — FortiOS 7.4 / 7.2 / 8.0 Not Applicable; only 7.6.0–7.6.6 | https://fortiguard.fortinet.com/psirt/FG-IR-26-195 |
| 2026-11-10 → 2026-11-24 | FG-IR-26-225 — Template-engine injection in FortiManager → super admin on **managed FortiGates** | CVE-2026-126180 (8.4 HIGH) | FortiManager / FortiManager Cloud | **check advisory** — FortiOS itself is not the affected product; relevant only if fw-maniak-hq is managed by FortiManager ≤ 7.4.11 (fix 7.4.12) | https://fortiguard.fortinet.com/psirt/FG-IR-26-225 |

Other FortiOS/FortiGate-related rows: **none** — the remaining ~42 in-window advisories concern FortiManager, FortiAnalyzer, FortiMail, FortiAuthenticator, FortiSASE, FortiPAM or third-party components (Java4Shell FG-IR-26-278 / CVE-2026-114938, NGINX FG-IR-26-279 / CVE-2026-123007, Node2Shell FG-IR-26-187, Linux-kernel FG-IR-26-188 / CVE-2026-98432) and do not list FortiOS, FortiGate, FortiAP or FortiProxy in their affected products.

**FortiAP:** no FortiAP advisory appeared in the PSIRT feed in the last 30 days (no `FortiAP` affected-product entry at all in the 50 current items). The FortiAP firmware version was not supplied in this run's context and is not reported by the FortiGate status API, so AP firmware was **not** verified — send the FortiAP model/firmware (or grant FortiManager/AP access) for a FortiAP-side check.

## Outbreak Alerts (last 30 days)

No Fortinet-product Outbreak Alert in the window — nothing to escalate for FortiOS/FortiGate. For completeness, the three in-window alerts (all third-party / non-Fortinet targets, no FortiOS exposure):

| Date | Alert | CVE ids | Product | Affects 7.4.11? | Link |
|---|---|---|---|---|---|
| 2026-12-01 | React2Shell Remote Code Execution | none listed in feed | React Server Components / Next.js (3rd party) | no | https://fortiguard.fortinet.com/outbreak-alert/react2shell-rce |
| 2026-11-19 | PHP2Shell RCE vulnerabilities | none listed in feed | PHP applications (3rd party) | no | https://fortiguard.fortinet.com/outbreak-alert/php2shell |
| 2026-11-18 | Refrigeration Control Systems Attack | none listed in feed | Danfoss / Copeland / Dixell ICS (3rd party) | no | https://fortiguard.fortinet.com/outbreak-alert/refrigeration-control-systems-attack |

## Recommended actions (for the change window — not applied here)

1. **Upgrade FortiOS 7.4.11 → 7.4.13** — clears all four 7.4.x-range FortiOS advisories above (FG-IR-26-267, -268, -269, -273). Reboot required; 80F has headroom (CPU ~0 %, mem ~1.3 GB / 3.9 GB used at time of check).
2. **FG-IR-26-273 (HA command execution, CVSS 9.0)** — until patched, confirm whether HA FGSP / standalone-config-sync or autoscale is in use (attack precondition); keep the HA/FGSP management network strictly segmented. Fortinet publishes an IPS virtual patch: `FG-VD-61445.0day` in FortiGuard **FMWP db update 26.082** — verify IPS/IPS-signature auto-update is enabled so the virtual patch is active.
3. **FG-IR-26-268 / FG-IR-26-267 (bgpd / ospfd)** — highest severity; if BGP/OSPF is not configured on this unit, effective exposure is low, but do not rely on that as a long-term mitigation. Restrict BGP/OSPF peers to known neighbours and mgmt-plane access to trusted subnets.
4. **FG-IR-26-269 (sshd auth bypass)** — until patched, restrict SSH admin access (`set admin-ssh-*`, trusted-host / access-profile) and disable SSH admin login from WAN-facing interfaces.
5. **FG-IR-26-195** — if admin RADIUS TFA is configured, note the fix is in 7.6.7 (7.4 marked Not Applicable), so no action on 7.4.
6. **FG-IR-26-225** — if fw-maniak-hq is managed by FortiManager/FortiManager Cloud, patch FortiManager to 7.4.12+ independently of the FortiGate upgrade.
7. Re-run this check after the upgrade to confirm the 7.4.13 baseline, and provide FortiAP models/firmware so the AP side can be matched against future PSIRT items.

---
Generated by `fortiguard_cve_watch` (read-only). Every row above was taken verbatim from the feeds fetched in this session; no advisory or CVE id was inferred.

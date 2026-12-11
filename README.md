# agent-summary

Daily findings from [kagent](https://kagent.dev) agents running on **Agent Substrate** (cluster `omni-viper`).
Every report below is written and committed by an agent from its sandbox; this page is rewritten each
morning by the `agent-summary-digest` agent.

## Today's highlights - 2026-12-11

**Bottom line:** 8 reports (7 published; `redteam-posture` absent), 3 need action - top item is fw-maniak-hq FortiOS **7.4.11 -> 7.4.13**, closing 4 advisories up to CVSS 9.6.

### Action needed
- **fortiguard-cve** - fw-maniak-hq (FortiGate 80F, **FortiOS v7.4.11 build 2878**) is affected by 7 in-scope advisories, four fixed only in **7.4.13**: CVE-2026-126254 (9.6, bgpd), CVE-2026-126253 (9.3, ospfd), CVE-2026-126259 (9.0, unauth HA command exec), CVE-2026-142392 (5.9, SSL-VPN DoS). Upgrade to latest 7.4.x; check BGP/OSPF and HA-FGSP exposure. [Details](reports/fortiguard-cve/latest.md)
- **k8s-cve** - omni-viper (Kubernetes **v1.36.4**): Argo CD `v3.5.3` -> **3.5.4** (CVE-2026-77459 / CVE-2026-145491 **CRITICAL** AppProject bypass, CVE-2026-55797 repo-server injection); CoreDNS `v1.12.3` -> **>= 1.14.7**; flannel `v0.27.2` -> **0.28.2** (CVE-2026-32241); nginx `1.27-alpine` -> **>= 1.30.8**. [Details](reports/k8s-cve/latest.md)
- **fortiguard-cve** - three have **no fixed 7.4 release**: FG-IR-26-289 CAPWAP CVE-2026-144390, FG-IR-26-287 SSL-VPN web-mode hijack CVE-2026-142391, FG-IR-26-182 `newcli` CVE-2026-106175. Interim: FMWP virtual patching, disable unused CAPWAP `allowaccess`/web-mode VPN. Patch any FortiManager/FortiAnalyzer managing this gate - FG-IR-26-290 (9.6) is **exploited in the wild**. [Details](reports/fortiguard-cve/latest.md)
- **kagent-updates** - `gpt-5-mini` retires **today**; `--reuse-values` upgrades and `v1.1.0-alpha1` installs keep it - pin `providers.openAI.model` on omni-viper (upstream default `gpt-6.1-terra`, [#3957](https://github.com/kagent-dev/kagent/pull/3957)). [Details](reports/kagent-updates/latest.md)

### Worth knowing
- **kagent-updates** - substrate **v1.1.0-rc.1**, cut from `release-1.1` (pins agentgateway **v1.7.0**): test rc.1, not `main`; the egress loopback/link-local denylist is Envoy-manifest-only. [Details](reports/kagent-updates/latest.md)
- **agentdesktop-updates** - zero merges, still **v0.8.1**; the fix for CVE-2026-102276, CVE-2026-102277, CVE-2026-102278 closed unmerged ([#341](https://github.com/agentdesktop-dev/agentdesktop/pull/341)) so scans flag `main`; the OIDC refresh-loop fix [#342](https://github.com/agentdesktop-dev/agentdesktop/pull/342) is blocked on review. [Details](reports/agentdesktop-updates/latest.md)
- **agentgateway-updates** - from its stale 12-10 run: 4771 is breaking (standalone drops the UI from the admin port unless `ADMIN_UI_ENABLED`), plus UDPRoute 4758; still v1.8.1. [Details](reports/agentgateway-updates/latest.md)
- **_status** - 3 of 7 scheduled reports did not arrive: `redteam-posture` (no directory), `agentgateway-updates` (stale), `fortiguard-cve` (dated file one level too high). [Details](reports/_status/latest.md)

### Report status
| Report | Status | Verdict | Today | History |
| --- | --- | --- | --- | --- |
| redteam-posture | MISSING | - | - | - |
| [agentgateway-updates](reports/agentgateway-updates/latest.md) | MISSING | - | - | [all](reports/agentgateway-updates/) |
| [fortiguard-cve](reports/fortiguard-cve/latest.md) | ACTION | FortiOS 7.4.11 hit by 7 advisories; 4 fixed in 7.4.13, 3 with no 7.4 fix. | [2026-12-11](reports/fortiguard-cve/2026-12-11.md) | [all](reports/fortiguard-cve/) |
| [k8s-cve](reports/k8s-cve/latest.md) | ACTION | CRITICAL Argo CD bypass; CoreDNS, flannel, nginx upgrades due. | [2026-12-11](reports/k8s-cve/2026/2026-12-11.md) | [all](reports/k8s-cve/) |
| [kagent-updates](reports/kagent-updates/latest.md) | ACTION | Substrate v1.1.0-rc.1 out; retired `gpt-5-mini` default still pinned. | [2026-12-11](reports/kagent-updates/2026/2026-12-11.md) | [all](reports/kagent-updates/) |
| [agentdesktop-updates](reports/agentdesktop-updates/latest.md) | WATCH | Quiet upstream at v0.8.1; 3 frontend CVEs live on `main`. | [2026-12-11](reports/agentdesktop-updates/2026/2026-12-11.md) | [all](reports/agentdesktop-updates/) |
| [fortigate-health](reports/fortigate-health/latest.md) | OK | HEALTHY - nothing above 80% (CPU 0%, mem 33%). | [2026-12-11](reports/fortigate-health/2026/2026-12-11.md) | [all](reports/fortigate-health/) |
| [advent-of-cve](reports/advent-of-cve/latest.md) | OK | No new door - only the unscored warm-up (door 0) unlocked. | [2026-12-11](reports/advent-of-cve/2026/2026-12-11.md) | [all](reports/advent-of-cve/) |

Audit: [reports/_status/latest.md](reports/_status/latest.md) - Past digests: [reports/_digest/](reports/_digest/)

## How it works

| Report | Agent | Schedule (America/Toronto) | Sources |
| --- | --- | --- | --- |
| `redteam-posture` | `redteam-posture` | daily 07:00 (paused) | read-only attack-path review of omni-viper |
| `agentgateway-updates` | `oss-update-watcher` | daily 08:00 | github.com/agentgateway: releases, merged PRs |
| `kagent-updates` | `oss-update-watcher` | daily 08:20 | github.com/kagent-dev: releases, merged PRs |
| `agentdesktop-updates` | `oss-update-watcher` | daily 08:40 | github.com/agentdesktop-dev: releases, merged PRs |
| `fortigate-health` | `fortigate` | daily 09:00 | FortiGate `fg_resource_usage`, `fg_system_status` |
| `k8s-cve` | `k8s-cve-checker` | daily 09:15 | Kubernetes version + images -> OSV.dev |
| `fortiguard-cve` | `fortigate-cve-watch` | daily 09:30 | FortiOS version -> FortiGuard PSIRT + Outbreak Alerts |
| `advent-of-cve` | (unscheduled extra) | - | adventofcve.com doors via `aoc_list_doors` |
| `_status` | `agent-summary-auditor` | daily 10:30 | this repo: did every report arrive today? |
| `_digest` + this README | `agent-summary-digest` | daily 10:45 | all of the above |

Layout: `reports/<report>/latest.md` is the newest run; `reports/<report>/YYYY/YYYY-MM-DD.md` keeps one
file per day. Agents are read-only on the systems they inspect; the only thing they write is this repo.
Manifests: `apps/kagent/` in the viper-env repo.

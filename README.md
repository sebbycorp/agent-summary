# agent-summary

Daily findings from [kagent](https://kagent.dev) agents running on **Agent Substrate** (cluster `omni-viper`).
Every report below is written and committed by an agent from its sandbox; this page is rewritten each
morning by the `agent-summary-digest` agent.

## Today's highlights - 2026-12-12

**Bottom line:** 8 reports due, 7 arrived (`redteam-posture` absent), 3 need action - top item is fw-maniak-hq FortiOS **v7.4.11 -> 7.4.13**, closing three CVSS >= 9.0 advisories.

### Action needed
- **fortiguard-cve** - fw-maniak-hq (FortiGate 80F, **FortiOS v7.4.11 build 2878**) has 7 in-scope advisories; four need **7.4.13**: FG-IR-26-268 BGP CVE-2026-126254 (9.6), FG-IR-26-267 OSPF CVE-2026-126253 (9.3), FG-IR-26-273 unauth HA/FGSP exec CVE-2026-126259 (9.0), FG-IR-26-288 SSL-VPN DoS CVE-2026-142392 (5.9). Upgrade to 7.4.13+. [Details](reports/fortiguard-cve/latest.md)
- **fortiguard-cve** - three list "FortiOS 7.4 all versions" with no fixed 7.4 build: FG-IR-26-289 CAPWAP CVE-2026-144390, FG-IR-26-287 SSL-VPN web-mode hijack CVE-2026-142391, FG-IR-26-182 `newcli` CVE-2026-106175. Interim: IPS in block mode for virtual patches, disable unused CAPWAP/web-mode VPN; patch any managing FortiManager - FG-IR-26-290 (9.6) is **exploited in the wild**. [Details](reports/fortiguard-cve/latest.md)
- **k8s-cve** - omni-viper (K8s **v1.36.4**): Argo CD `v3.5.3` -> **3.5.4** (CRITICAL AppProject bypass CVE-2026-77459 / CVE-2026-145491, injection CVE-2026-55797); CoreDNS `v1.12.3` -> **>= 1.14.7** (11 unfixed HIGH); Flannel `v0.27.2` -> **>= 0.28.2** (CVE-2026-32241). [Details](reports/k8s-cve/latest.md)
- **kagent-updates** - **v1.0.2** alone fixes the Python header leak ([#3989](https://github.com/kagent-dev/kagent/pull/3989): inbound `Authorization` reached ADK session state). Upgrade Python agents and rotate long-lived tokens. [Details](reports/kagent-updates/latest.md)

### Worth knowing
- **agentgateway-updates** - still **v1.8.1**, 83 PRs merged: IR unification [#4810](https://github.com/agentgateway/agentgateway/pull/4810), Bedrock [#4813](https://github.com/agentgateway/agentgateway/pull/4813), legacy AI backends deprecated [#4840](https://github.com/agentgateway/agentgateway/pull/4840), Vertex cache fix [#4386](https://github.com/agentgateway/agentgateway/pull/4386). [Details](reports/agentgateway-updates/latest.md)
- **agentdesktop-updates** - 0 merges, still **v0.8.1**; Goose [#308](https://github.com/agentdesktop-dev/agentdesktop/pull/308) unreviewed, and `brace-expansion` fix [#341](https://github.com/agentdesktop-dev/agentdesktop/pull/341) closed unmerged, leaving CVE-2026-102276/-102277/-102278 flagged on `main`. [Details](reports/agentdesktop-updates/latest.md)
- **_status** - `redteam-posture` silent a second day (directory never committed); yesterday's two failures recovered. [Details](reports/_status/latest.md)

### Report status
| Report | Status | Verdict | Today | History |
| --- | --- | --- | --- | --- |
| [fortiguard-cve](reports/fortiguard-cve/latest.md) | ACTION | FortiOS 7.4.11 hit by 7 advisories; 4 need 7.4.13, 3 have no 7.4 fix. | [2026-12-12](reports/fortiguard-cve/2026/2026-12-12.md) | [all](reports/fortiguard-cve/) |
| [k8s-cve](reports/k8s-cve/latest.md) | ACTION | CRITICAL Argo CD bypass; 11 CoreDNS HIGH CVEs; Flannel RCE. | [2026-12-12](reports/k8s-cve/2026/2026-12-12.md) | [all](reports/k8s-cve/) |
| [kagent-updates](reports/kagent-updates/latest.md) | ACTION | v1.1.0-beta1 and v1.0.2 cut; v1.0.2 alone fixes the Python header leak. | [2026-12-12](reports/kagent-updates/2026/2026-12-12.md) | [all](reports/kagent-updates/) |
| [agentgateway-updates](reports/agentgateway-updates/latest.md) | WATCH | IR unification, Databricks, Vertex cache fix; still v1.8.1. | [2026-12-12](reports/agentgateway-updates/2026/2026-12-12.md) | [all](reports/agentgateway-updates/) |
| [agentdesktop-updates](reports/agentdesktop-updates/latest.md) | WATCH | Quiet at v0.8.1; Goose #308 alive, 3 CVEs flagged. | [2026-12-12](reports/agentdesktop-updates/2026/2026-12-12.md) | [all](reports/agentdesktop-updates/) |
| [fortigate-health](reports/fortigate-health/latest.md) | OK | HEALTHY - CPU 0%, mem 33%, 852 sessions; nothing above 80%. | [2026-12-12](reports/fortigate-health/2026/2026-12-12.md) | [all](reports/fortigate-health/) |
| [advent-of-cve](reports/advent-of-cve/latest.md) | OK | No new door - only the unscored warm-up (door 0) unlocked. | [2026-12-12](reports/advent-of-cve/2026/2026-12-12.md) | [all](reports/advent-of-cve/) |
| redteam-posture | MISSING | - | - | - |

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
| `advent-of-cve` | (unscheduled extra) | - | adventofcve.com doors |
| `_status` | `agent-summary-auditor` | daily 10:30 | this repo: did every report arrive today? |
| `_digest` + this README | `agent-summary-digest` | daily 10:45 | all of the above |

Layout: `reports/<report>/latest.md` is the newest run; `reports/<report>/YYYY/YYYY-MM-DD.md` keeps one
file per day. Agents are read-only on the systems they inspect; the only thing they write is this repo.
Manifests: `apps/kagent/` in the viper-env repo.

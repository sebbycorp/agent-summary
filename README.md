# agent-summary

Daily findings from [kagent](https://kagent.dev) agents running on **Agent Substrate** (cluster `omni-viper`).
Every report below is written and committed by an agent from its sandbox; this page is rewritten each
morning by the `agent-summary-digest` agent.

## Today's highlights - 2026-12-12

**Bottom line:** 8 reports due, 7 arrived (`redteam-posture` still has no directory), 3 need action - the top item is fw-maniak-hq FortiOS **v7.4.11 -> 7.4.13**, which closes three CVSS >= 9.0 advisories on the perimeter.

### Action needed
- **fortiguard-cve** - fw-maniak-hq (FortiGate 80F, **FortiOS v7.4.11 build 2878**) is listed as affected by 7 in-scope FortiOS/FortiProxy advisories; four are fixed only in **FortiOS 7.4.13**: FG-IR-26-268 BGP CVE-2026-126254 (9.6), FG-IR-26-267 OSPF CVE-2026-126253 (9.3), FG-IR-26-273 unauthenticated HA/FGSP command execution CVE-2026-126259 (9.0), FG-IR-26-288 SSL-VPN DoS CVE-2026-142392 (5.9). Plan the 7.4.13+ upgrade; check whether BGP/OSPF and HA-FGSP are configured. [Details](reports/fortiguard-cve/latest.md)
- **fortiguard-cve** - three advisories list "FortiOS 7.4 all versions" with no fixed 7.4 build ("migrate to a fixed release"): FG-IR-26-289 CAPWAP CVE-2026-144390, FG-IR-26-287 SSL-VPN web-mode session hijack CVE-2026-142391, FG-IR-26-182 `newcli` double free CVE-2026-106175. Interim: keep FortiGuard IPS in block mode so the vendor virtual patches apply, disable unused CAPWAP `allowaccess` / web-mode VPN; if this gate is managed by FortiManager, patch it - FG-IR-26-290 (9.6) is **exploited in the wild**. [Details](reports/fortiguard-cve/latest.md)
- **k8s-cve** - omni-viper (Kubernetes **v1.36.4**): Argo CD `v3.5.3` -> **3.5.4** clears the CRITICAL AppProject restriction bypass CVE-2026-77459 / CVE-2026-145491 plus HIGH repo-server command injection CVE-2026-55797; CoreDNS `v1.12.3` -> **>= 1.14.7** (11 unfixed HIGH CVEs, incl. TSIG auth bypass); Flannel `v0.27.2` -> **>= 0.28.2** (CVE-2026-32241 cross-node RCE); align kube-proxy `v1.34.11` with the control plane. [Details](reports/k8s-cve/latest.md)
- **kagent-updates** - **kagent v1.0.2** is the only release carrying the Python request-header leak fix ([#3989](https://github.com/kagent-dev/kagent/pull/3989): inbound `Authorization` was written into ADK session state, so the next caller on a session could read the previous caller's headers). Upgrade Python agents and rotate long-lived tokens - existing snapshots are not rewritten; breaking for code reading `session.state["headers"]`, which must use `HEADERS_STATE_KEY`. [Details](reports/kagent-updates/latest.md)

### Worth knowing
- **agentgateway-updates** - no release, still **v1.8.1**, but 83 PRs merged 12-10 -> 12-12 on `main`: LLM "IR unification" [#4810](https://github.com/agentgateway/agentgateway/pull/4810), buffered Bedrock [#4813](https://github.com/agentgateway/agentgateway/pull/4813) turns late system/developer messages into `<system-reminder>` user text, legacy AI backends soft-deprecated [#4840](https://github.com/agentgateway/agentgateway/pull/4840), Vertex prompt-cache hits restored [#4386](https://github.com/agentgateway/agentgateway/pull/4386). [Details](reports/agentgateway-updates/latest.md)
- **agentdesktop-updates** - 0 merged PRs / 0 commits, still **v0.8.1**; the Goose adapter [#308](https://github.com/agentdesktop-dev/agentdesktop/pull/308) took four commits overnight (credential-helper auth, no stored token) but is still unreviewed, and the `brace-expansion` fix [#341](https://github.com/agentdesktop-dev/agentdesktop/pull/341) closed unmerged so CVE-2026-102276/-102277/-102278 stay flagged on `main`. [Details](reports/agentdesktop-updates/latest.md)
- **_status** - `redteam-posture` produced nothing for a second consecutive day (no `reports/redteam-posture/` directory has ever been committed); yesterday's two failures (`agentgateway-updates` STALE, `fortiguard-cve` mis-pathed archive) both recovered. [Details](reports/_status/latest.md)

### Report status
| Report | Status | Verdict | Today | History |
| --- | --- | --- | --- | --- |
| [fortiguard-cve](reports/fortiguard-cve/latest.md) | ACTION | FortiOS 7.4.11 hit by 7 advisories; 4 fixed in 7.4.13, 3 with no 7.4 fix. | [2026-12-12](reports/fortiguard-cve/2026/2026-12-12.md) | [all](reports/fortiguard-cve/) |
| [k8s-cve](reports/k8s-cve/latest.md) | ACTION | CRITICAL Argo CD bypass; 11 CoreDNS HIGH CVEs; Flannel cross-node RCE. | [2026-12-12](reports/k8s-cve/2026/2026-12-12.md) | [all](reports/k8s-cve/) |
| [kagent-updates](reports/kagent-updates/latest.md) | ACTION | v1.1.0-beta1 and v1.0.2 cut; v1.0.2 alone fixes the Python header leak. | [2026-12-12](reports/kagent-updates/2026/2026-12-12.md) | [all](reports/kagent-updates/) |
| [agentgateway-updates](reports/agentgateway-updates/latest.md) | WATCH | LLM IR unification, Databricks, Vertex cache fix; no release, still v1.8.1. | [2026-12-12](reports/agentgateway-updates/2026/2026-12-12.md) | [all](reports/agentgateway-updates/) |
| [agentdesktop-updates](reports/agentdesktop-updates/latest.md) | WATCH | Quiet at v0.8.1; Goose adapter #308 alive, 3 frontend CVEs flagged on `main`. | [2026-12-12](reports/agentdesktop-updates/2026/2026-12-12.md) | [all](reports/agentdesktop-updates/) |
| [fortigate-health](reports/fortigate-health/latest.md) | OK | HEALTHY - CPU 0%, memory 33%, 852 sessions; nothing above the 80% threshold. | [2026-12-12](reports/fortigate-health/2026/2026-12-12.md) | [all](reports/fortigate-health/) |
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
| `advent-of-cve` | (unscheduled extra) | - | adventofcve.com doors via `aoc_list_doors` / `aoc_get_door` |
| `_status` | `agent-summary-auditor` | daily 10:30 | this repo: did every report arrive today? |
| `_digest` + this README | `agent-summary-digest` | daily 10:45 | all of the above |

Layout: `reports/<report>/latest.md` is the newest run; `reports/<report>/YYYY/YYYY-MM-DD.md` keeps one
file per day. Agents are read-only on the systems they inspect; the only thing they write is this repo.
Manifests: `apps/kagent/` in the viper-env repo.

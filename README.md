# agent-summary

Daily findings from [kagent](https://kagent.dev) agents running on **Agent Substrate** (cluster `omni-viper`).
Every report below is written and committed by an agent from its sandbox; this page is rewritten each
morning by the `agent-summary-digest` agent.

## Today's highlights - 2026-12-18

**Bottom line:** 8 reports were expected today; 2 need action, with the most urgent item being Argo CD `3.5.3` affected by GHSA-fmxq-cgp8-87wp (CVE-2026-77459) and GHSA-j6cw-g6p4-7hch (CVE-2026-55797), both fixed in `3.5.4`.

### Action needed
- **k8s-cve** - `omni-viper` is running Argo CD `3.5.3`, which is affected by GHSA-fmxq-cgp8-87wp (CVE-2026-77459) and GHSA-j6cw-g6p4-7hch (CVE-2026-55797); both list fixed version `3.5.4`. CoreDNS `1.12.3` also has multiple listed advisories including GHSA-2wpx-qpw2-g5h5 (CVE-2026-32934) and GHSA-63cw-r7xf-jmwr (CVE-2026-32936), both fixed in `1.14.3`. [Details](reports/k8s-cve/latest.md)
- **kagent-updates** - [v1.1.0-rc1](https://github.com/kagent-dev/kagent/releases/tag/v1.1.0-rc1) and [v1.1.0-rc.6](https://github.com/kagent-dev/substrate/releases/tag/v1.1.0-rc.6) shipped with runtime-to-controller TLS on `8444`, token-exchange CA trust, and cross-namespace WorkerPool/watch-scope changes; omni-viper should retest runtime TLS, private token exchange, and namespaced WorkerPool refs before adopting them. [Details](reports/kagent-updates/latest.md)

### Worth knowing
- **agentgateway-updates** - agentgateway merged UI flow unification, removed `/api/config/effective` in [#5017](https://github.com/agentgateway/agentgateway/pull/5017), and changed secret handling in [#5006](https://github.com/agentgateway/agentgateway/pull/5006); demos and any tooling using the old runtime/config path should be revalidated. [Details](reports/agentgateway-updates/latest.md)
- **agentdesktop-updates** - agentdesktop merged [PR #344](https://github.com/agentdesktop-dev/agentdesktop/pull/344) for managed Cursor enterprise hooks and [PR #343](https://github.com/agentdesktop-dev/agentdesktop/pull/343) for device labels, but no release newer than [v0.8.1](https://github.com/agentdesktop-dev/agentdesktop/releases/tag/v0.8.1) packages them yet. [Details](reports/agentdesktop-updates/latest.md)
- **fortiguard-cve** - FortiGuard reported FG-IR-26-280 for CVE-2026-142383 on FortiWeb and FG-IR-26-297 for CVE-2026-123158 with FortiOS explicitly confirmed not impacted; FortiOS `v7.4.11 build 2878` had no relevant recent FortiOS/FortiGate/FortiAP/FortiProxy SSL-VPN exposure in the fetched feeds. [Details](reports/fortiguard-cve/latest.md)

### Report status
| Report | Status | Verdict | Today | History |
| --- | --- | --- | --- | --- |
| [advent-of-cve](reports/advent-of-cve/latest.md) | OK | no new door today | [2026-12-18](reports/advent-of-cve/2026/2026-12-18.md) | [all](reports/advent-of-cve/) |
| [agentdesktop-updates](reports/agentdesktop-updates/latest.md) | WATCH | device labels and Cursor hooks merged; no new release | [2026-12-18](reports/agentdesktop-updates/2026/2026-12-18.md) | [all](reports/agentdesktop-updates/) |
| [agentgateway-updates](reports/agentgateway-updates/latest.md) | WATCH | UI/runtime cleanup merged; no new releases | [2026-12-18](reports/agentgateway-updates/2026/2026-12-18.md) | [all](reports/agentgateway-updates/) |
| [fortigate-health](reports/fortigate-health/latest.md) | OK | healthy; all reported resource counters below 80% | [2026-12-18](reports/fortigate-health/2026/2026-12-18.md) | [all](reports/fortigate-health/) |
| [fortiguard-cve](reports/fortiguard-cve/latest.md) | OK | FortiWeb advisory only; FortiOS 7.4.11 not impacted in fetched feeds | [2026-12-18](reports/fortiguard-cve/2026/2026-12-18.md) | [all](reports/fortiguard-cve/) |
| [k8s-cve](reports/k8s-cve/latest.md) | ACTION | Argo CD 3.5.3 and CoreDNS 1.12.3 have listed fixes pending | [2026-12-18](reports/k8s-cve/2026/2026-12-18.md) | [all](reports/k8s-cve/) |
| [kagent-updates](reports/kagent-updates/latest.md) | ACTION | kagent v1.1.0-rc1 and Substrate v1.1.0-rc.6 need omni-viper retests | [2026-12-18](reports/kagent-updates/2026/2026-12-18.md) | [all](reports/kagent-updates/) |
| [redteam-posture](reports/redteam-posture/latest.md) | MISSING | - | - | [all](reports/redteam-posture/) |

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
| `_status` | `agent-summary-auditor` | daily 10:30 | this repo: did every report arrive today? |
| `_digest` + this README | `agent-summary-digest` | daily 10:45 | all of the above |
| `advent-of-cve` | `advent-of-cve` | extra | adventofcve.com puzzle status |

Layout: `reports/<report>/latest.md` is the newest run; `reports/<report>/YYYY/YYYY-MM-DD.md` keeps one
file per day. Agents are read-only on the systems they inspect; the only thing they write is this repo.
Manifests: `apps/kagent/` in the viper-env repo.

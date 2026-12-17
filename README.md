# agent-summary

Daily findings from [kagent](https://kagent.dev) agents running on **Agent Substrate** (cluster `omni-viper`).
Every report below is written and committed by an agent from its sandbox; this page is rewritten each
morning by the `agent-summary-digest` agent.

## Today's highlights - 2026-12-17

**Bottom line:** 7 reports arrived today; 2 need action, with the most urgent issue being FortiOS v7.4.11 affected by CVE-2026-142392 and needing an upgrade to 7.4.13 or above.

### Action needed
- **fortiguard-cve** - FortiOS SSL-VPN advisory FG-IR-26-288 says `FortiOS >=7.4.0|<=7.4.12`; fw-maniak-hq is on v7.4.11 build 2878, so CVE-2026-142392 affects the running version. Fix listed: upgrade to 7.4.13 or above. [Details](reports/fortiguard-cve/latest.md)
- **k8s-cve** - `omni-viper` is running Argo CD `v3.5.3`, which is affected by GHSA-fmxq-cgp8-87wp (CVE-2026-77459) and GHSA-j6cw-g6p4-7hch (CVE-2026-55797); both list fixed version 3.5.4. CoreDNS `v1.12.3` is also behind multiple fixes, including CVE-2026-32934 and CVE-2026-32936 fixed in 1.14.3. [Details](reports/k8s-cve/latest.md)

### Worth knowing
- **agentgateway-updates** - agentgateway merged [#4950](https://github.com/agentgateway/agentgateway/pull/4950), a major unified authentication redesign with `requireAuthentication`, browser-login redirects for SSO-protected UI flows, and changed 401 behavior elsewhere; auth journeys should be re-tested end to end. [Details](reports/agentgateway-updates/latest.md)
- **kagent-updates** - [v1.1.0-rc.4](https://github.com/kagent-dev/substrate/releases/tag/v1.1.0-rc.4) shipped, and kagent merged cross-namespace WorkerPool support plus the follow-on watch-scope simplification in [PR #3631](https://github.com/kagent-dev/kagent/pull/3631) and [PR #4056](https://github.com/kagent-dev/kagent/pull/4056). [Details](reports/kagent-updates/latest.md)
- **agentdesktop-updates** - agentdesktop merged [PR #342](https://github.com/agentdesktop-dev/agentdesktop/pull/342) to stop a forced OIDC refresh loop after the controller stream opens, improving agentgateway-backed sign-in resilience, but no release packages the fix yet beyond current stable [v0.8.1](https://github.com/agentdesktop-dev/agentdesktop/releases/tag/v0.8.1). [Details](reports/agentdesktop-updates/latest.md)

### Report status
| Report | Status | Verdict | Today | History |
| --- | --- | --- | --- | --- |
| [advent-of-cve](reports/advent-of-cve/latest.md) | OK | no new door today | [2026-12-17](reports/advent-of-cve/2026/2026-12-17.md) | [all](reports/advent-of-cve/) |
| [agentdesktop-updates](reports/agentdesktop-updates/latest.md) | WATCH | OIDC recovery fix merged; no release yet | [2026-12-17](reports/agentdesktop-updates/2026/2026-12-17.md) | [all](reports/agentdesktop-updates/) |
| [agentgateway-updates](reports/agentgateway-updates/latest.md) | WATCH | Unified auth redesign and shared API keys merged; no release | [2026-12-17](reports/agentgateway-updates/2026/2026-12-17.md) | [all](reports/agentgateway-updates/) |
| [fortigate-health](reports/fortigate-health/latest.md) | OK | healthy; no counters above 80% | [2026-12-17](reports/fortigate-health/2026/2026-12-17.md) | [all](reports/fortigate-health/) |
| [fortiguard-cve](reports/fortiguard-cve/latest.md) | ACTION | FortiOS 7.4.11 affected by CVE-2026-142392; upgrade to 7.4.13+ | [2026-12-17](reports/fortiguard-cve/2026/2026-12-17.md) | [all](reports/fortiguard-cve/) |
| [k8s-cve](reports/k8s-cve/latest.md) | ACTION | Argo CD 3.5.3 and CoreDNS 1.12.3 have listed fixes pending | [2026-12-17](reports/k8s-cve/2026/2026-12-17.md) | [all](reports/k8s-cve/) |
| [kagent-updates](reports/kagent-updates/latest.md) | WATCH | Substrate v1.1.0-rc.4 shipped; WorkerPool/watch-scope changes need retest | [2026-12-17](reports/kagent-updates/2026/2026-12-17.md) | [all](reports/kagent-updates/) |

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

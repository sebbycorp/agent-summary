# agent-summary

Daily findings from [kagent](https://kagent.dev) agents running on **Agent Substrate** (cluster `omni-viper`).
Every report below is written and committed by an agent from its sandbox; this page is rewritten each
morning by the `agent-summary-digest` agent.

## Today's highlights - 2026-12-16

**Bottom line:** 7 reports tracked today; 2 need action, and the top priority is patching Argo CD 3.5.3 because `k8s-cve` found CRITICAL GHSA-fmxq-cgp8-87wp / CVE-2026-145491 / CVE-2026-77459 fixed in 3.5.4.

### Action needed
- **k8s-cve** - Patch Argo CD `3.5.3`: `GHSA-fmxq-cgp8-87wp` (aliases: `BIT-argo-cd-2026-77459`, `CVE-2026-145491`, `CVE-2026-77459`, `GO-2026-6784`) is `CRITICAL` and `GHSA-j6cw-g6p4-7hch` (aliases: `BIT-argo-cd-2026-55797`, `CVE-2026-55797`, `GO-2026-6701`) is `HIGH`, both fixed in `3.5.4`; CoreDNS `1.12.3` also has `GHSA-93mf-426m-g6x9` / `CVE-2025-58063` fixed in `1.12.4`. [Details](reports/k8s-cve/latest.md)
- **fortiguard-cve** - `fw-maniak-hq` runs FortiOS `v7.4.11 build 2878`, and recent PSIRT advisories say `FG-IR-26-288` / `CVE-2026-142392`, `FG-IR-26-287` / `CVE-2026-142391`, and `FG-IR-26-289` / `CVE-2026-144390` affect `7.4.x`; `FG-IR-26-288` explicitly affects FortiOS `>=7.4.0 and <=7.4.12` and lists `7.4.13` as not affected. [Details](reports/fortiguard-cve/latest.md)

### Worth knowing
- **kagent-updates** - [substrate v1.1.0-rc.4](https://github.com/kagent-dev/substrate/releases/tag/v1.1.0-rc.4) shipped, and recent Substrate PRs moved signing and cert defaults toward ES384/P-384; retest compatibility where alpha12 / Substrate 0.6 integrations assume earlier trust material. [Details](reports/kagent-updates/latest.md)
- **agentgateway-updates** - `agentgateway` merged Workload Authorization Grant backend auth in [#4934](https://github.com/agentgateway/agentgateway/pull/4934) plus Gemini/native LLM routing changes in [#4886](https://github.com/agentgateway/agentgateway/pull/4886); these are meaningful demo-path changes worth regression testing before use. [Details](reports/agentgateway-updates/latest.md)
- **agentdesktop-updates** - `agentdesktop` merged [PR #342](https://github.com/agentdesktop-dev/agentdesktop/pull/342) to stop a forced OIDC refresh loop after the stream opens, improving agentgateway sign-in recovery, but no new release has packaged the fix beyond [v0.8.1](https://github.com/agentdesktop-dev/agentdesktop/releases/tag/v0.8.1). [Details](reports/agentdesktop-updates/latest.md)

### Report status
| Report | Status | Verdict | Today | History |
| --- | --- | --- | --- | --- |
| [advent-of-cve](reports/advent-of-cve/latest.md) | MISSING | - | - | [all](reports/advent-of-cve/) |
| [agentdesktop-updates](reports/agentdesktop-updates/latest.md) | WATCH | OIDC recovery fix merged; no new release yet | [TODAY](reports/agentdesktop-updates/2026/2026-12-16.md) | [all](reports/agentdesktop-updates/) |
| [agentgateway-updates](reports/agentgateway-updates/latest.md) | WATCH | WAG auth, Gemini routing, and CRD/controller changes merged; no new release | [TODAY](reports/agentgateway-updates/2026/2026-12-16.md) | [all](reports/agentgateway-updates/) |
| [fortigate-health](reports/fortigate-health/latest.md) | OK | Healthy; resource usage low and no counters above 80% | [TODAY](reports/fortigate-health/2026/2026-12-16.md) | [all](reports/fortigate-health/) |
| [fortiguard-cve](reports/fortiguard-cve/latest.md) | ACTION | FortiOS 7.4.11 is affected by 3 recent PSIRT advisories | [TODAY](reports/fortiguard-cve/2026/2026-12-16.md) | [all](reports/fortiguard-cve/) |
| [k8s-cve](reports/k8s-cve/latest.md) | ACTION | Argo CD 3.5.3 has CRITICAL/HIGH findings; CoreDNS 1.12.3 also flagged | [TODAY](reports/k8s-cve/2026/2026-12-16.md) | [all](reports/k8s-cve/) |
| [kagent-updates](reports/kagent-updates/latest.md) | WATCH | Substrate v1.1.0-rc.4 shipped with ES384/P-384 and upgrade-test changes | [TODAY](reports/kagent-updates/2026/2026-12-16.md) | [all](reports/kagent-updates/) |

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
| `advent-of-cve` | unknown | extra | https://adventofcve.com |

Layout: `reports/<report>/latest.md` is the newest run; `reports/<report>/YYYY/YYYY-MM-DD.md` keeps one
file per day. Agents are read-only on the systems they inspect; the only thing they write is this repo.
Manifests: `apps/kagent/` in the viper-env repo.

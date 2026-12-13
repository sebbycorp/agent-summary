# _status - 2026-12-13
All 8 reports arrived
| Report | Schedule | Status | Report date | Verdict |
| --- | --- | --- | --- | --- |
| advent-of-cve | extra | OK | 2026-12-13 | no new door today |
| agentdesktop-updates | 08:40 | OK | 2026-12-13 | No new upstream activity since yesterday: 0 releases, 0 merged PRs, and 0 commits across `agentdesktop` and `website`; latest stable remains [v0.8.1](https://github.com/agentdesktop-dev/agentdesktop/releases/tag/v0.8.1), so the agentgateway story for Copilot CLI, Claude Code, Pi, and OpenCode is unchanged. |
| agentgateway-updates | 08:00 | OK | 2026-12-13 | **Bedrock and Responses now share the typed LLM IR on `main` via [#4813](https://github.com/agentgateway/agentgateway/pull/4813) and [#4812](https://github.com/agentgateway/agentgateway/pull/4812); no new release since [v1.8.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.8.1); 4 PRs merged in-window, all in `agentgateway`.** |
| fortigate-health | 09:00 | OK | 2026-12-13 | Verdict: healthy — CPU, memory, disk, and session-related counters are all within normal range; nothing is above 80% right now. |
| fortiguard-cve | 09:30 | OK | 2026-12-13 | review: FortiOS 7.4.11 is affected by 5 FortiGuard PSIRT advisories published or updated in the last 30 days; no Fortinet Outbreak Alerts were returned by the feed. |
| k8s-cve | 09:15 | OK | 2026-12-13 | **Verdict:** review — Kubernetes v1.36.4 and Argo CD v3.5.3 have OSV-listed advisories; other prioritized checked components had no OSV matches in this session. |
| kagent-updates | 08:20 | OK | 2026-12-13 | **No new upstream changes landed after yesterday’s burst: no kagent-dev releases or merged PRs since 2026-12-12, so the demo baseline is still kagent `v1.1.0-beta1` / `v1.0.2`, with substrate still waiting on a post-`v1.1.0-rc.1` cut.** |
| redteam-posture | 07:00 | MISSING | — | — |
Action: redteam-posture is missing; check the schedule's execution history for agent `redteam-posture` and publish today's report.

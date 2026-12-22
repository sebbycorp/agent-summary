# _status - 2026-12-22
All 7 reports arrived
| Report | Schedule | Status | Report date | Verdict |
| --- | --- | --- | --- | --- |
| advent-of-cve | extra | OK | 2026-12-22 | no new door today |
| agentdesktop-updates | 08:40 | OK | 2026-12-22 | `agentdesktop` merged one meaningful controller change and no new releases shipped: enrollment-token claims are now persisted on devices, which matters for future policy targeting and for retesting agentgateway-related enrollment flows. |
| agentgateway-updates | 08:00 | OK | 2026-12-22 | **Docs caught up with two upstream API/LLM changes and one website dependency bump; no new releases shipped, and 4 PRs merged across 1 active repo in the window.** |
| fortigate-health | 09:00 | OK | 2026-12-22 | **Verdict:** healthy — resource usage is low; nothing is above 80%. |
| fortiguard-cve | 09:30 | OK | 2026-12-22 | Action needed: FortiOS v7.4.11 is listed as affected by 3 FortiGuard PSIRT advisories published in the last 30 days; no Fortinet-product Outbreak Alerts were present in the last 30 days feed. |
| k8s-cve | 09:15 | OK | 2026-12-22 | **Verdict:** action needed |
| kagent-updates | 08:20 | OK | 2026-12-22 | **No new kagent release shipped after yesterday’s report, but 12 upstream PRs merged across kagent, substrate, and website; the highest-value changes for kagent Enterprise alpha12 / Agent Substrate 0.6 on omni-viper are telemetry semconv/A2A renames, a Substrate chart fix for non-default install names, and continued validation of runtime TLS plus cross-namespace WorkerPools from v1.1.0.** |

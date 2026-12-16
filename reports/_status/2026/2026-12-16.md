# _status - 2026-12-16
1 of 7 reports missing: advent-of-cve
| Report | Schedule | Status | Report date | Verdict |
| --- | --- | --- | --- | --- |
| advent-of-cve | extra | MISSING | 2026-12-15 | no new door today |
| agentdesktop-updates | 08:40 | OK | 2026-12-16 | agentdesktop merged a targeted OIDC recovery fix with direct impact on agentgateway sign-in stability; no new releases shipped, and `website` stayed idle. |
| agentgateway-updates | 08:00 | OK | 2026-12-16 | **agentgateway merged a substantial auth flow for Workload Authorization Grants, advanced Gemini/native LLM handling and CRD/controller changes, while `website` shipped docs and UX updates; no new releases landed in-window.** |
| fortigate-health | 09:00 | OK | 2026-12-16 | Verdict: healthy — resource usage is low, with no counters above 80%. |
| fortiguard-cve | 09:30 | OK | 2026-12-16 | review: recent FortiOS PSIRT advisories exist; fw-maniak-hq runs FortiOS 7.4.11 and at least 3 advisories in the last 30 days affect 7.4.x, including one that explicitly affects 7.4.0-7.4.12. |
| k8s-cve | 09:15 | OK | 2026-12-16 | **Verdict:** action needed |
| kagent-updates | 08:20 | OK | 2026-12-16 | **Substrate v1.1.0-rc.4 shipped with new P-384/ES384 crypto defaults and agentgateway upgrade coverage; kagent landed A2A dedupe plus streamed-artifact persistence changes, with EgressPolicy/API and egress/TLS changes still worth retesting on kagent Enterprise alpha12 / Agent Substrate 0.6 on omni-viper.** |
Action: advent-of-cve is missing today's file; check the schedule's execution history in the kagent UI.

# agentgateway-updates - 2026-12-17

**agentgateway landed a major unified authentication redesign plus shared API-key support, while WAG auth and docs/blog updates continue; no new releases shipped in-window.**

## Releases

None in window. Current latest stable: [agentgateway v1.8.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.8.1) (2026-12-01, fixes Flux deployment of the v1.8.0 CRD Helm chart). Current latest pre-release: [agentgateway v1.7.0-rc.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.7.0-rc.1) (2026-10-26). `website`, `community`, and `benchmarks` had no releases from tool results.

## Highlights

- `agentgateway` merged [Add new unified authentication configuration](https://github.com/agentgateway/agentgateway/pull/4950), a large auth model change that authenticates once at the gateway and lets UI/LLM/routes declare `requireAuthentication`; this matters for demos because SSO, JWT, and API-key stories are now more consistent across surfaces.
- The same [#4950](https://github.com/agentgateway/agentgateway/pull/4950) introduces browser-login redirects for SSO-protected UI flows and 401 behavior elsewhere, plus MCP OAuth discovery hints, so login/demo flows should be re-tested end to end.
- Shared credentials also advanced with [Add support for shared API Keys across modalities](https://github.com/agentgateway/agentgateway/pull/4980), adding top-level `apiKeys` that can be reused across LLM/UI/MCP-style child policies instead of being scoped piecemeal.
- Workload identity remains the other big theme: [auth: add workloadAuthorizationGrant backend auth for WAG](https://github.com/agentgateway/agentgateway/pull/4934) implements the Workload Authorization Grant draft with a two-leg token exchange, enabling a new upstream auth pattern to validate in platform demos.
- `website` published [Blog: agentgateway supports the Workload Authorization Grant (WAG)](https://github.com/agentgateway/website/pull/1813), which is useful collateral for explaining the new WAG flow during field demos.
- Documentation also added [PingFederate HTTP UI auth docs](https://github.com/agentgateway/website/pull/1814), relevant if you demo enterprise SSO and identity-provider integration.
- UI work continued with [new costs page](https://github.com/agentgateway/agentgateway/pull/5013), which may improve standalone cost/budget storytelling for customer walkthroughs.

## Merged PRs by repo

| Repo | PR | Title | Author | Merged date |
| --- | --- | --- | --- | --- |
| agentgateway | [#4950](https://github.com/agentgateway/agentgateway/pull/4950) | Add new unified authentication configuration | howardjohn | 2026-12-17 |
| agentgateway | [#5013](https://github.com/agentgateway/agentgateway/pull/5013) | ui: new costs page | howardjohn | 2026-12-17 |
| agentgateway | [#4984](https://github.com/agentgateway/agentgateway/pull/4984) | avoid applying budgets on non-LLM traffic | stevenctl | 2026-12-17 |
| agentgateway | [#4981](https://github.com/agentgateway/agentgateway/pull/4981) | llm: reorganise buffered LLM IR conversions by wire format and direction | markuskobler | 2026-12-16 |
| agentgateway | [#4980](https://github.com/agentgateway/agentgateway/pull/4980) | Add support for shared API Keys across modalities | howardjohn | 2026-12-16 |
| agentgateway | [#4997](https://github.com/agentgateway/agentgateway/pull/4997) | basicAuth: ignore comment lines in htpasswd | ymesika | 2026-12-16 |
| agentgateway | [#4998](https://github.com/agentgateway/agentgateway/pull/4998) | auth: accept numeric string expires_in in OAuth token response | ymesika | 2026-12-16 |
| agentgateway | [#4989](https://github.com/agentgateway/agentgateway/pull/4989) | Prefer oldest HTTPRoute and GRPCRoute on match ties | ymesika | 2026-12-16 |
| agentgateway | [#4982](https://github.com/agentgateway/agentgateway/pull/4982) | Preserve ephemeral listener ports across local config reloads | markuskobler | 2026-12-16 |
| agentgateway | [#4985](https://github.com/agentgateway/agentgateway/pull/4985) | controller: honor bedrock.endpointPreference on AgentgatewayModel | stevenctl | 2026-12-16 |
| agentgateway | [#4994](https://github.com/agentgateway/agentgateway/pull/4994) | fix(llm): share prompt guard regexes across requests | jt-lauradelmas | 2026-12-16 |
| agentgateway | [#4934](https://github.com/agentgateway/agentgateway/pull/4934) | auth: add workloadAuthorizationGrant backend auth for WAG | christian-posta | 2026-12-16 |
| website | [#1814](https://github.com/agentgateway/website/pull/1814) | Docs/pingfederate http UI auth | jamesilse | 2026-12-16 |
| website | [#1813](https://github.com/agentgateway/website/pull/1813) | Blog: agentgateway supports the Workload Authorization Grant (WAG) | christian-posta | 2026-12-16 |
| community | [#8](https://github.com/agentgateway/community/pull/8) | add iandvt to reviewers | iandvt | 2026-12-16 |
| agentgateway | +14 more | https://github.com/search?q=org%3Aagentgateway+is%3Apr+is%3Amerged+merged%3A%3E%3D2026-12-16&type=pullrequests |  |  |

## Watch list

- Re-test UI, LLM, and MCP auth journeys after [#4950](https://github.com/agentgateway/agentgateway/pull/4950); the new `requireAuthentication` model changes how access is declared and how unauthenticated users are handled.
- Validate multi-gateway and admin-API workflows around top-level shared keys after [#4980](https://github.com/agentgateway/agentgateway/pull/4980), especially if demos previously assumed service-specific API-key configuration.
- Keep exercising the WAG path from [#4934](https://github.com/agentgateway/agentgateway/pull/4934) with real workload credentials and upstream authorization servers before presenting it as a polished identity pattern.
- No newer RC appeared beyond [v1.7.0-rc.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.7.0-rc.1); release testing still centers on the current stable [v1.8.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.8.1).

# agentgateway-updates - 2026-12-18

**agentgateway focused on UI/demo polish and runtime cleanup after yesterday’s auth overhaul: 31 PRs merged across 2 repos, no new releases, with notable security-hardening and LLM performance work.**

## Releases

None in window. Current latest stable: [agentgateway v1.8.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.8.1) (2026-12-01, fixes Flux deployment of the v1.8.0 CRD Helm chart). Current latest pre-release: [agentgateway v1.7.0-rc.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.7.0-rc.1) (2026-10-26). `website`, `community`, and `benchmarks` had no releases from tool results.

## Highlights

- `agentgateway` merged [ui: unify the multi-step form flows](https://github.com/agentgateway/agentgateway/pull/5040), consolidating policy/setup workflows so demos should feel more consistent across auth, backend TLS, MCP auth, guardrails, OIDC, and rate-limit screens.
- The runtime/admin path is changing under the UI: [Remove effective config endpoint](https://github.com/agentgateway/agentgateway/pull/5017) drops `/api/config/effective` in favor of runtime summaries, so any tooling or demo scripts that depended on the old endpoint should be retested.
- Security/compliance posture improved with [Mount the managed session and OIDC cookie keys as files by default](https://github.com/agentgateway/agentgateway/pull/5006), avoiding Secret `env` injection patterns that many admission policies reject.
- LLM dataplane efficiency improved in [llm: reduce translation work and stream memory use](https://github.com/agentgateway/agentgateway/pull/5025), which matters for larger streamed demos and high-concurrency eval runs.
- Model and chat setup UX kept moving with [Save and test chat models with the UI session](https://github.com/agentgateway/agentgateway/pull/5032) and [ui: expose model setup hints and use them in the UI](https://github.com/agentgateway/agentgateway/pull/5026), making first-run demos easier.
- Auth-related UI cleanup continued immediately after the unified-auth change: [Remove the "Only allow this for MCP" checkbox](https://github.com/agentgateway/agentgateway/pull/5036) and [ui: hide basic auth validation mode on the Authentication page](https://github.com/agentgateway/agentgateway/pull/5034) indicate the product surface is being simplified around the new auth model.
- `website` updated reference docs through [#1818](https://github.com/agentgateway/website/pull/1818), plus several automated draft-doc merges, so docs may now reflect the fast-moving auth/runtime changes from the main repo.

## Merged PRs by repo

| Repo | PR | Title | Author | Merged date |
| --- | --- | --- | --- | --- |
| agentgateway | [#5040](https://github.com/agentgateway/agentgateway/pull/5040) | ui: unify the multi-step form flows | howardjohn | 2026-12-18 |
| agentgateway | [#5038](https://github.com/agentgateway/agentgateway/pull/5038) | Box more things to reduce per-connection heap overhead | howardjohn | 2026-12-18 |
| agentgateway | [#5032](https://github.com/agentgateway/agentgateway/pull/5032) | Save and test chat models with the UI session | howardjohn | 2026-12-17 |
| agentgateway | [#5026](https://github.com/agentgateway/agentgateway/pull/5026) | ui: expose model setup hints and use them in the UI | howardjohn | 2026-12-17 |
| agentgateway | [#5025](https://github.com/agentgateway/agentgateway/pull/5025) | llm: reduce translation work and stream memory use | markuskobler | 2026-12-17 |
| agentgateway | [#5017](https://github.com/agentgateway/agentgateway/pull/5017) | Remove effective config endpoint | howardjohn | 2026-12-17 |
| agentgateway | [#5006](https://github.com/agentgateway/agentgateway/pull/5006) | Mount the managed session and OIDC cookie keys as files by default | AlecGoncharow | 2026-12-17 |
| agentgateway | [#5036](https://github.com/agentgateway/agentgateway/pull/5036) | Remove the "Only allow this for MCP" checkbox | howardjohn | 2026-12-17 |
| agentgateway | [#5034](https://github.com/agentgateway/agentgateway/pull/5034) | ui: hide basic auth validation mode on the Authentication page | stevenctl | 2026-12-18 |
| agentgateway | [#5031](https://github.com/agentgateway/agentgateway/pull/5031) | Include llm.pathPrefix in same-origin URLs | howardjohn | 2026-12-17 |
| website | [#1818](https://github.com/agentgateway/website/pull/1818) | [Automated] Update reference docs (main) from agentgateway main | github-actions[bot] | 2026-12-17 |
| website | [#1613](https://github.com/agentgateway/website/pull/1613) | Keep only the blog RSS feeds; turn off git page dates | kristin-kronstain-brown | 2026-12-17 |
| website | +9 more | https://github.com/search?q=org%3Aagentgateway+is%3Apr+is%3Amerged+merged%3A%3E%3D2026-12-176type=pullrequests |  |  |
| agentgateway | +10 more | https://github.com/search?q=org%3Aagentgateway+is%3Apr+is%3Amerged+merged%3A%3E%3D2026-12-176type=pullrequests |  |  |

## Watch list

- Re-test any UI automation or demos that used `/api/config/effective` after [#5017](https://github.com/agentgateway/agentgateway/pull/5017); the runtime/config read path changed.
- Re-validate auth walkthroughs after the rapid follow-on UI cleanup in [#5040](https://github.com/agentgateway/agentgateway/pull/5040), [#5036](https://github.com/agentgateway/agentgateway/pull/5036), and [#5034](https://github.com/agentgateway/agentgateway/pull/5034).
- On hardened clusters, verify Helm/Kubernetes behavior with managed key files after [#5006](https://github.com/agentgateway/agentgateway/pull/5006), especially around session and OIDC bootstrapping.
- No newer RC appeared beyond [v1.7.0-rc.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.7.0-rc.1); field testing still centers on stable [v1.8.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.8.1).

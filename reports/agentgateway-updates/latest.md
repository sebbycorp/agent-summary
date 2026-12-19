# agentgateway-updates - 2026-12-19

**agentgateway shipped v1.9.0-alpha.1 and kept landing LLM translation work plus demo-facing UI/runtime changes: 27 PRs merged across 2 repos since the last report.**

## Releases

- `agentgateway` — [v1.9.0-alpha.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.9.0-alpha.1) — 2026-12-19 — pre-release with Chat Completions↔Responses/Messages IR work, OIDC/session key hardening, UI flow unification, and Substrate egress updates. Current latest stable: [v1.8.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.8.1). Current latest pre-release: [v1.9.0-alpha.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.9.0-alpha.1).
- `website` — None in window. No releases from tool results.
- `benchmarks` — None in window. No releases from tool results.
- `community` — None in window. No releases from tool results.

## Highlights

- New prerelease [v1.9.0-alpha.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.9.0-alpha.1) shipped, so field testing should shift from stable [v1.8.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.8.1) to the 1.9 line when validating upcoming demo flows.
- [#5062](https://github.com/agentgateway/agentgateway/pull/5062) adds Chat Completions clients → Responses backends through the IR, which broadens backend/provider compatibility for demos while preserving native Chat Completions when available.
- The same LLM translation theme continued across merged PRs [#5061](https://github.com/agentgateway/agentgateway/pull/5061), [#5054](https://github.com/agentgateway/agentgateway/pull/5054), [#5053](https://github.com/agentgateway/agentgateway/pull/5053), [#5052](https://github.com/agentgateway/agentgateway/pull/5052), [#5049](https://github.com/agentgateway/agentgateway/pull/5049), and [#4958](https://github.com/agentgateway/agentgateway/pull/4958): agentgateway is clearly tightening cross-API/model interoperability for streamed traffic.
- [#5059](https://github.com/agentgateway/agentgateway/pull/5059) exposes model prices and reasoning types in model metadata, which should help UI-driven demos explain cost/routing tradeoffs directly from the gateway.
- [#5040](https://github.com/agentgateway/agentgateway/pull/5040), [#5060](https://github.com/agentgateway/agentgateway/pull/5060), and [#5037](https://github.com/agentgateway/agentgateway/pull/5037) keep improving setup UX, especially around API keys and client onboarding.
- [#5017](https://github.com/agentgateway/agentgateway/pull/5017) removes `/api/config/effective`; any scripts, screenshots, or demo helpers that depended on that admin/runtime view should be rechecked.
- Security/compliance posture improved in [#5006](https://github.com/agentgateway/agentgateway/pull/5006): managed session and OIDC cookie keys mount as files by default instead of Secret env vars, which better fits hardened cluster policies.
- [#5035](https://github.com/agentgateway/agentgateway/pull/5035) lets Substrate actors reach the gateway’s own `llm` and `mcp` sections via the egress gateway, a meaningful integration change for agentic and internal-service demos.
- `website` merged ops/docs work such as [#1822](https://github.com/agentgateway/website/pull/1822) and [#1823](https://github.com/agentgateway/website/pull/1823), so reference material may now better match the rapidly changing 1.9-alpha behavior.

## Merged PRs by repo

| Repo | PR | Title | Author | Merged date |
| --- | --- | --- | --- | --- |
| agentgateway | [#5062](https://github.com/agentgateway/agentgateway/pull/5062) | llm: send Chat Completions requests to Responses backends through the IR | markuskobler | 2026-12-19 |
| agentgateway | [#5061](https://github.com/agentgateway/agentgateway/pull/5061) | llm: stream Messages replies to Responses clients through the IR | markuskobler | 2026-12-18 |
| agentgateway | [#5059](https://github.com/agentgateway/agentgateway/pull/5059) | llm: expose prices and reasoning types in models info | howardjohn | 2026-12-18 |
| agentgateway | [#5054](https://github.com/agentgateway/agentgateway/pull/5054) | llm: stream native Gemini replies to Chat Completions clients through the IR | markuskobler | 2026-12-18 |
| agentgateway | [#5053](https://github.com/agentgateway/agentgateway/pull/5053) | llm: stream Responses replies to Messages clients through the IR | markuskobler | 2026-12-18 |
| agentgateway | [#5052](https://github.com/agentgateway/agentgateway/pull/5052) | llm: stream Chat Completions replies to Responses clients | markuskobler | 2026-12-18 |
| agentgateway | [#5049](https://github.com/agentgateway/agentgateway/pull/5049) | llm: stream Chat Completions replies to Messages clients through the IR | markuskobler | 2026-12-18 |
| agentgateway | [#5040](https://github.com/agentgateway/agentgateway/pull/5040) | ui: unify the multi-step form flows | howardjohn | 2026-12-18 |
| agentgateway | [#5037](https://github.com/agentgateway/agentgateway/pull/5037) | ui: Revamp client setup page | howardjohn | 2026-12-18 |
| agentgateway | [#5035](https://github.com/agentgateway/agentgateway/pull/5035) | substrate: serve the llm and mcp sections to actors on the egress gateway | EItanya | 2026-12-18 |
| agentgateway | [#5017](https://github.com/agentgateway/agentgateway/pull/5017) | Remove effective config endpoint | howardjohn | 2026-12-17 |
| agentgateway | [#5006](https://github.com/agentgateway/agentgateway/pull/5006) | Mount the managed session and OIDC cookie keys as files by default | AlecGoncharow | 2026-12-17 |
| website | [#1823](https://github.com/agentgateway/website/pull/1823) | Bump docs-theme-extras to v0.9.1 | kristin-kronstain-brown | 2026-12-18 |
| website | [#1822](https://github.com/agentgateway/website/pull/1822) | Install Loki, Tempo, and Grafana from the grafana-community Helm repo | kristin-kronstain-brown | 2026-12-18 |
| website | +1 more | https://github.com/search?q=org%3Aagentgateway+is%3Apr+is%3Amerged+merged%3A%3E%3D2026-12-18&type=pullrequests |  |  |
| agentgateway | +11 more | https://github.com/search?q=org%3Aagentgateway+is%3Apr+is%3Amerged+merged%3A%3E%3D2026-12-18&type=pullrequests |  |  |

## Watch list

- Test the new prerelease [v1.9.0-alpha.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.9.0-alpha.1) on `omni-viper` before relying on it for demos; the release bundles a lot of still-moving LLM translation work.
- Re-test any tooling that called `/api/config/effective` after [#5017](https://github.com/agentgateway/agentgateway/pull/5017); the UI/runtime state path changed.
- Validate hardened-cluster installs after [#5006](https://github.com/agentgateway/agentgateway/pull/5006), especially OIDC/session bootstrap and policies that previously flagged Secret env injection.
- For Substrate demos, verify actor access boundaries after [#5035](https://github.com/agentgateway/agentgateway/pull/5035); access is authority-based and the PR notes separate listeners for `llm` and `mcp` remain important.
- Watch model metadata/UI assumptions after [#5059](https://github.com/agentgateway/agentgateway/pull/5059); pricing and reasoning data are now surfaced directly and may affect screenshots or expected API payloads.

# agentgateway-updates - 2026-12-24

**Agentgateway added customizable guardrail rejection bodies; no releases shipped in-window, and 1 PR merged across 1 repo.**

## Releases

- `agentgateway` — None in window. Current latest stable: [v1.8.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.8.1) (2026-12-01), a Flux/CRD chart fix release. Current latest pre-release: [v1.9.0-alpha.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.9.0-alpha.1) (2026-12-19), covering broad LLM/API work including Gemini and Vertex Interactions support.
- `website` — None in window.
- `community` — None in window.
- `benchmarks` — None in window.

## Highlights

- [agentgateway#5112](https://github.com/agentgateway/agentgateway/pull/5112) added `bodyExpression` for guardrail rejection bodies, letting operators return custom client-facing error payloads using the rejecting guardrail's output without relying on buffering-heavy transformations.
- That matters for demos because rejected requests can now return structured JSON or richer error bodies while preserving streaming behavior, especially for LLM traffic where transformation-based workarounds were problematic, per the PR description in [agentgateway#5112](https://github.com/agentgateway/agentgateway/pull/5112).
- No new release was published after the prior report; demo baselines remain the current stable [v1.8.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.8.1) or pre-release [v1.9.0-alpha.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.9.0-alpha.1).
- No merged PRs landed in `website`, `community`, or `benchmarks` during the window.

## Merged PRs by repo

| Repo | PR | Title | Author | Merged date |
| --- | --- | --- | --- | --- |
| agentgateway | [#5112](https://github.com/agentgateway/agentgateway/pull/5112) | guardrails: add bodyExpression for custom rejection bodies | marcogschmidt | 2026-12-23 |

## Watch list

- Test prompt-guard and webhook-guard demo flows against [agentgateway#5112](https://github.com/agentgateway/agentgateway/pull/5112), especially where clients expect structured JSON error responses.
- Validate that custom rejection bodies behave correctly on streamed LLM requests, since the stated goal of [agentgateway#5112](https://github.com/agentgateway/agentgateway/pull/5112) is to avoid buffering workarounds that broke streaming traffic.
- Keep tracking the unreleased gap between stable [v1.8.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.8.1) and pre-release [v1.9.0-alpha.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.9.0-alpha.1) for features that may matter in upcoming demos.

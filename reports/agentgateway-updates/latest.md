# agentgateway-updates - 2026-12-25

No releases shipped; agentgateway only merged 2 low-risk maintenance PRs in-window, with no obvious demo-impacting feature or API change.

## Releases

- `agentgateway` — None in window. Current latest stable: [v1.8.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.8.1) (2026-12-01), a Flux/CRD chart fix release. Current latest pre-release: [v1.9.0-alpha.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.9.0-alpha.1) (2026-12-19), covering broad LLM/API work including Gemini and Vertex Interactions support.
- `website` — None in window.
- `community` — None in window.
- `benchmarks` — None in window.

## Highlights

- No release was published after the prior report; demo baselines remain stable [v1.8.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.8.1) or the pre-release track [v1.9.0-alpha.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.9.0-alpha.1).
- [agentgateway#5120](https://github.com/agentgateway/agentgateway/pull/5120) reduces HBONE test flakiness by retrying when a picked stats port is stolen by a parallel test, which matters mainly for CI stability rather than product behavior.
- [agentgateway#5111](https://github.com/agentgateway/agentgateway/pull/5111) bumped `es-toolkit` to 1.54.0 in the UI dependency tree, a routine maintenance update without stated feature impact.
- No merged PRs landed in `website`, `community`, or `benchmarks` during the window.

## Merged PRs by repo

| Repo | PR | Title | Author | Merged date |
| --- | --- | --- | --- | --- |
| agentgateway | [#5120](https://github.com/agentgateway/agentgateway/pull/5120) | test: retry on stats port collision in hbone metrics test | marcogschmidt | 2026-12-24 |
| agentgateway | [#5111](https://github.com/agentgateway/agentgateway/pull/5111) | ui: bump es-toolkit to 1.54.0 | marcogschmidt | 2026-12-24 |

## Watch list

- Keep testing upcoming demo scenarios against pre-release [v1.9.0-alpha.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.9.0-alpha.1), since that remains the newest place where substantive LLM and API work has landed.
- No new CRD, API, deprecation, or security items surfaced in-window from merged PRs.

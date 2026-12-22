# agentgateway-updates - 2026-12-22

**Docs caught up with two upstream API/LLM changes and one website dependency bump; no new releases shipped, and 4 PRs merged across 1 active repo in the window.**

## Releases

- `agentgateway` — None in window. Current latest stable: [v1.8.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.8.1) (2026-12-01). Current latest pre-release: [v1.9.0-alpha.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.9.0-alpha.1) (2026-12-19), highlighting Gemini/Vertex Interactions API Detect routing plus broader LLM/API work. 
- `website` — None in window.
- `benchmarks` — None in window.
- `community` — None in window.

## Highlights

- No new releases landed in the window, so demo baselines remain stable [v1.8.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.8.1) and pre-release [v1.9.0-alpha.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.9.0-alpha.1).
- [website#1803](https://github.com/agentgateway/website/pull/1803) published docs for upstream [agentgateway#4762](https://github.com/agentgateway/agentgateway/pull/4762), clarifying that Gemini and Vertex Interactions API requests are treated as `Detect` traffic.
- That same docs PR notes Interactions API requests can use model routing and Detect metadata extraction, but request/response prompt guardrails and format conversion do not run there, which is important to validate in demos using Gemini or Vertex endpoints.
- [website#1780](https://github.com/agentgateway/website/pull/1780) documented upstream [agentgateway#4664](https://github.com/agentgateway/agentgateway/pull/4664): clients can send `If-Match` with a resource `revision` on single-resource config writes/deletes to avoid stale overwrites and get `412` on conflicts.
- For field engineers, the `If-Match` change matters when demoing UI or API-driven config edits in hybrid/database-backed setups, because concurrent updates now fail safely instead of silently clobbering newer state.
- [website#1820](https://github.com/agentgateway/website/pull/1820) refreshed reference docs from `agentgateway` main, so docs consumers should expect the latest API/reference surface to be reflected on the site.
- [website#1824](https://github.com/agentgateway/website/pull/1824) bumped `docs-theme-extras` to v0.9.2, a low-risk website dependency update.

## Merged PRs by repo

| Repo | PR | Title | Author | Merged date |
| --- | --- | --- | --- | --- |
| website | [#1803](https://github.com/agentgateway/website/pull/1803) | [Automated] Draft docs (agentgateway): llm: support Gemini and Vertex Interactions API via Detect | github-actions[bot] | 2026-12-21 |
| website | [#1780](https://github.com/agentgateway/website/pull/1780) | [Automated] Draft docs (agentgateway): prevent stale writes with If-Match | github-actions[bot] | 2026-12-21 |
| website | [#1820](https://github.com/agentgateway/website/pull/1820) | [Automated] Update reference docs (main) from agentgateway main | github-actions[bot] | 2026-12-21 |
| website | [#1824](https://github.com/agentgateway/website/pull/1824) | Bump docs-theme-extras to v0.9.2 | kristin-kronstain-brown | 2026-12-21 |

## Watch list

- Keep testing against pre-release [v1.9.0-alpha.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.9.0-alpha.1); it remains the newest upstream cut and includes the Interactions API work documented in [website#1803](https://github.com/agentgateway/website/pull/1803).
- Verify Gemini and Vertex `/interactions` demo flows with guardrail expectations: per [website#1803](https://github.com/agentgateway/website/pull/1803), those requests route as `Detect`, so prompt guards and format conversion do not apply there.
- Exercise concurrent config editing on omni-viper or similar demo setups that use stored resources: [website#1780](https://github.com/agentgateway/website/pull/1780) says `If-Match`/`revision` now protects single-resource writes and deletes with `412` conflict behavior.

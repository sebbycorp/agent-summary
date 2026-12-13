# agentgateway-updates - 2026-12-13

**Bedrock and Responses now share the typed LLM IR on `main` via [#4813](https://github.com/agentgateway/agentgateway/pull/4813) and [#4812](https://github.com/agentgateway/agentgateway/pull/4812); no new release since [v1.8.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.8.1); 4 PRs merged in-window, all in `agentgateway`.**

## Releases

None in window. Current latest stable: [agentgateway v1.8.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.8.1) (2026-12-01). Current latest pre-release: [agentgateway v1.7.0-rc.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.7.0-rc.1) (2026-10-26). `website`, `benchmarks`, and `community` had no releases from tool results.

## Highlights

- **Bedrock buffered traffic moved onto the typed IR** in [#4813](https://github.com/agentgateway/agentgateway/pull/4813), replacing the last legacy Bedrock request/reply path.
- **Behavior change to test:** [#4813](https://github.com/agentgateway/agentgateway/pull/4813) says any mid-conversation system/developer message becomes a `<system-reminder>` inside the user turn on Bedrock instead of being hoisted into Converse `system`.
- **Responses clients can now target Messages-only providers** via [#4812](https://github.com/agentgateway/agentgateway/pull/4812), broadening backend compatibility for Responses-based clients.
- **Attachment handling is stricter** in [#4812](https://github.com/agentgateway/agentgateway/pull/4812): PDFs stay base64 documents, plain text becomes text documents, and unsupported file types are rejected locally.
- **Anthropic buffered errors now preserve real categories** in [#4812](https://github.com/agentgateway/agentgateway/pull/4812) instead of flattening everything to `invalid_request_error`.
- The only other merged work in-window was [#4881](https://github.com/agentgateway/agentgateway/pull/4881) (golden coverage) and [#4875](https://github.com/agentgateway/agentgateway/pull/4875) (conformance speedups).

## Merged PRs by repo

| Repo | PR | Title | Author | Merged date |
| --- | --- | --- | --- | --- |
| agentgateway | [#4813](https://github.com/agentgateway/agentgateway/pull/4813) | llm-ir: translate buffered Bedrock traffic through the IR | markuskobler | 2026-12-12 |
| agentgateway | [#4812](https://github.com/agentgateway/agentgateway/pull/4812) | llm-ir: translate buffered Responses requests and replies for Messages providers | markuskobler | 2026-12-12 |
| agentgateway | [#4881](https://github.com/agentgateway/agentgateway/pull/4881) | llm-ir: Responses-to-Anthropic input-list golden test | markuskobler | 2026-12-12 |
| agentgateway | [#4875](https://github.com/agentgateway/agentgateway/pull/4875) | More conformance speed ups | howardjohn | 2026-12-12 |

## Watch list

- [#4813](https://github.com/agentgateway/agentgateway/pull/4813): re-test Bedrock demos that rely on late system/developer turns.
- [#4813](https://github.com/agentgateway/agentgateway/pull/4813): verify cached-prefix behavior and custom tool / refusal preservation after the IR cutover.
- [#4812](https://github.com/agentgateway/agentgateway/pull/4812): test Responses clients against Messages-only providers, especially attachments.
- No release in window: demo from `main` if you need these changes; latest shipped stable is still [v1.8.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.8.1).

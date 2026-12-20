# agentgateway-updates - 2026-12-20

**Quiet day upstream: no new releases landed after the last report, but agentgateway merged one important LLM-interop change and website docs caught up with model policy and guard behavior.**

## Releases

- `agentgateway` — None in window. Current latest stable: [v1.8.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.8.1). Current latest pre-release: [v1.9.0-alpha.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.9.0-alpha.1).
- `website` — None in window.
- `community` — None in window.
- `benchmarks` — None in window.

## Highlights

- No releases were published in the window, so the current demo baselines remain stable [v1.8.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.8.1) and pre-release [v1.9.0-alpha.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.9.0-alpha.1).
- [agentgateway#5062](https://github.com/agentgateway/agentgateway/pull/5062) is the key upstream change: Chat Completions requests can now reach Responses-only providers and models through the IR, which matters for demos that mix OpenAI-compatible clients with newer backend APIs.
- The same PR keeps native Chat Completions preferred when both APIs are available, reducing surprise for existing clients while broadening fallback/provider coverage in test environments.
- [agentgateway#5062](https://github.com/agentgateway/agentgateway/pull/5062) also preserves shared request fields like prompt caching, safety identifiers, and service tier, so cost/routing/security demo stories should behave more consistently across backend API styles.
- The PR explicitly rejects unsupported custom tools before the upstream request is sent in [agentgateway#5062](https://github.com/agentgateway/agentgateway/pull/5062), which is worth testing in client demos that exercise tool-calling edge cases.
- [website#1819](https://github.com/agentgateway/website/pull/1819) updated docs for model policies and guards, so field docs and screenshots may now better match the current 1.9-alpha behavior.

## Merged PRs by repo

| Repo | PR | Title | Author | Merged date |
| --- | --- | --- | --- | --- |
| agentgateway | [#5062](https://github.com/agentgateway/agentgateway/pull/5062) | llm: send Chat Completions requests to Responses backends through the IR | markuskobler | 2026-12-19 |
| website | [#1819](https://github.com/agentgateway/website/pull/1819) | doc updates for model policies and guards | artberger | 2026-12-19 |

## Watch list

- Keep testing against pre-release [v1.9.0-alpha.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.9.0-alpha.1); even without a new release in this window, [agentgateway#5062](https://github.com/agentgateway/agentgateway/pull/5062) expands client↔backend API translation behavior in a demo-visible way.
- Re-test Chat Completions clients against Responses-only backends after [agentgateway#5062](https://github.com/agentgateway/agentgateway/pull/5062), especially prompt caching, service-tier propagation, refusal formatting, and tool-calling behavior.
- Validate that custom-tool demo flows fail clearly before upstream dispatch after [agentgateway#5062](https://github.com/agentgateway/agentgateway/pull/5062); this is a likely edge case for interoperability demos on omni-viper.

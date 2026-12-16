# agentgateway-updates - 2026-12-16

**agentgateway merged a substantial auth flow for Workload Authorization Grants, advanced Gemini/native LLM handling and CRD/controller changes, while `website` shipped docs and UX updates; no new releases landed in-window.**

## Releases

None in window. Current latest stable: [agentgateway v1.8.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.8.1) (2026-12-01). Current latest pre-release: [agentgateway v1.7.0-rc.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.7.0-rc.1) (2026-10-26). `website`, `benchmarks`, and `community` had no releases from tool results.

## Highlights

- `agentgateway` added [workloadAuthorizationGrant backend auth for WAG](https://github.com/agentgateway/agentgateway/pull/4934), implementing a two-leg exchange around the Workload Authorization Grant draft so the gateway can exchange workload credentials for upstream access tokens; that is a meaningful new auth story to validate in platform demos.
- The same [#4934](https://github.com/agentgateway/agentgateway/pull/4934) explicitly does **not** fit existing `crossAppAccess` or `oauthTokenExchange` flows, which makes it a watch item for anyone demoing workload identity patterns or migration paths.
- Gemini routing changed materially in [send buffered Messages and Responses requests to native Gemini](https://github.com/agentgateway/agentgateway/pull/4886): buffered traffic now uses native `generateContent`, image URLs are translated to `fileData`, and some tool/error behaviors were aligned. That should be regression-tested for multimodal and tool-calling demos.
- LLM request validation tightened in [#4953](https://github.com/agentgateway/agentgateway/pull/4953): Responses requests that rely on OpenAI-stored state are now refused consistently instead of being silently stripped on non-OpenAI routes. This matters when showing cross-provider portability.
- Controller observability improved via [client-go REST metrics enablement](https://github.com/agentgateway/agentgateway/pull/4848), giving better Kubernetes API visibility for control-plane troubleshooting in demos.
- CRD generation changed in [#4976](https://github.com/agentgateway/agentgateway/pull/4976) to apply validation markers to list items, which could alter schema enforcement and is worth checking against existing sample resources.
- Model-source reconciliation now allows [provider policies and backend references](https://github.com/agentgateway/agentgateway/pull/4978), potentially expanding what generated config can wire up automatically in examples.
- `website` merged [GreptimeDB observability guides](https://github.com/agentgateway/website/pull/1609), [AI assistant install docs tweaks](https://github.com/agentgateway/website/pull/1811), and [version-tree build changes](https://github.com/agentgateway/website/pull/1810), useful when sharing observability setup and docs navigation live.

## Merged PRs by repo

| Repo | PR | Title | Author | Merged date |
| --- | --- | --- | --- | --- |
| agentgateway | [#4934](https://github.com/agentgateway/agentgateway/pull/4934) | auth: add workloadAuthorizationGrant backend auth for WAG | christian-posta | 2026-12-16 |
| agentgateway | [#4886](https://github.com/agentgateway/agentgateway/pull/4886) | llm: send buffered Messages and Responses requests to native Gemini | markuskobler | 2026-12-15 |
| agentgateway | [#4953](https://github.com/agentgateway/agentgateway/pull/4953) | llm: refuse Responses requests that point at OpenAI stored state | markuskobler | 2026-12-15 |
| agentgateway | [#4848](https://github.com/agentgateway/agentgateway/pull/4848) | controller: Enable client-go REST metrics in controller | dongjiang1989 | 2026-12-15 |
| agentgateway | [#4978](https://github.com/agentgateway/agentgateway/pull/4978) | controller: let model sources add provider policies and backend references | howardjohn | 2026-12-15 |
| agentgateway | [#4976](https://github.com/agentgateway/agentgateway/pull/4976) | crdgen: apply validation markers to list items | howardjohn | 2026-12-15 |
| agentgateway | [#4946](https://github.com/agentgateway/agentgateway/pull/4946) | Allow config writes to wait for reload | howardjohn | 2026-12-16 |
| agentgateway | [#4948](https://github.com/agentgateway/agentgateway/pull/4948) | Grant core | christian-posta | 2026-12-15 |
| agentgateway | [#4977](https://github.com/agentgateway/agentgateway/pull/4977) | ui: modernize all the forms | howardjohn | 2026-12-15 |
| website | [#1609](https://github.com/agentgateway/website/pull/1609) | docs: add GreptimeDB LLM observability integration guides | killme2008 | 2026-12-15 |
| website | [#1811](https://github.com/agentgateway/website/pull/1811) | AI assistant page: install skills with --project -y | kristin-kronstain-brown | 2026-12-15 |
| website | [#1810](https://github.com/agentgateway/website/pull/1810) | Stop building frozen version trees | kristin-kronstain-brown | 2026-12-15 |
| website | [#1812](https://github.com/agentgateway/website/pull/1812) | blog: don't show a post's image twice on its card | christian-posta | 2026-12-15 |
| agentgateway | +12 more | https://github.com/search?q=org%3Aagentgateway+is%3Apr+is%3Amerged+merged%3A%3E%3D2026-12-15&type=pullrequests |  |  |

## Watch list

- Test the new WAG flow from [#4934](https://github.com/agentgateway/agentgateway/pull/4934) against real workload identity providers before demoing it; the PR description calls out behavior that existing `crossAppAccess` and `oauthTokenExchange` paths do not cover.
- Re-run Gemini, multimodal, and tool-calling scenarios after [#4886](https://github.com/agentgateway/agentgateway/pull/4886), especially any demo that relies on buffered requests or remote image URLs.
- Verify clients do not depend on OpenAI-stored Responses state when routed elsewhere after [#4953](https://github.com/agentgateway/agentgateway/pull/4953); failing requests may now surface where behavior was previously silent.
- Check generated CRDs and sample manifests after [#4976](https://github.com/agentgateway/agentgateway/pull/4976) for tighter validation on list items.
- No newer release candidate appeared beyond [v1.7.0-rc.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.7.0-rc.1); release testing remains on the current published line.

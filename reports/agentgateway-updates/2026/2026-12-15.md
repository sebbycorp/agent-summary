# agentgateway-updates - 2026-12-15

**agentgateway landed a meaningful observability migration knob plus MCP hardening and UI/demo improvements; `website` also shipped new Elastic observability docs, with no new releases in-window.**

## Releases

None in window. Current latest stable: [agentgateway v1.8.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.8.1) (2026-12-01). Current latest pre-release: [agentgateway v1.7.0-rc.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.7.0-rc.1) (2026-10-26). `website`, `benchmarks`, and `community` had no releases from tool results.

## Highlights

- `agentgateway` added [`otelAttributeNames`](https://github.com/agentgateway/agentgateway/pull/4823) to let operators migrate OTel output from legacy field names to `agw.*` and semconv-aligned attributes without breaking dashboards immediately; this matters for demo environments that ship logs/spans to shared backends.
- The observability change in [#4823](https://github.com/agentgateway/agentgateway/pull/4823) explicitly supports phased migration modes (`legacy`, `duplicate`, `latest`), so field engineers can test newer telemetry naming before changing saved queries.
- MCP traffic handling was tightened in [`mcp: require single-valued MCP routing and session headers`](https://github.com/agentgateway/agentgateway/pull/4940), reducing ambiguity in repeated routing/session headers that could affect proxy behavior during demos.
- The UI gained an [MCP client setup page](https://github.com/agentgateway/agentgateway/pull/4773), which should make MCP onboarding easier in live walkthroughs and workshops.
- The UI also added [sparklines next to models](https://github.com/agentgateway/agentgateway/pull/4939), improving quick visual inspection of model activity in demos.
- `website` merged [Elastic standalone and Kubernetes observability guides](https://github.com/agentgateway/website/pull/1478), giving a concrete docs path for showing agentgateway with Elastic-based monitoring stacks.
- `website` also merged a [docs theme upgrade to Hextra v0.13](https://github.com/agentgateway/website/pull/1694), so expect minor doc UX changes when sharing docs live.
- Controller/runtime robustness also improved via [status message length bounding](https://github.com/agentgateway/agentgateway/pull/4932), [remote fetch TLS policy selection fixes](https://github.com/agentgateway/agentgateway/pull/4933), and [skip-on-marshal-failure xDS behavior](https://github.com/agentgateway/agentgateway/pull/4941).

## Merged PRs by repo

| Repo | PR | Title | Author | Merged date |
| --- | --- | --- | --- | --- |
| agentgateway | [#4823](https://github.com/agentgateway/agentgateway/pull/4823) | telemetry: add otelAttributeNames to switch OTel outputs to agw.* and semconv attribute names | krisztianfekete | 2026-12-14 |
| agentgateway | [#4940](https://github.com/agentgateway/agentgateway/pull/4940) | mcp: require single-valued MCP routing and session headers | howardjohn | 2026-12-14 |
| agentgateway | [#4773](https://github.com/agentgateway/agentgateway/pull/4773) | ui: add client setup page for mcp | howardjohn | 2026-12-14 |
| website | [#1478](https://github.com/agentgateway/website/pull/1478) | docs: add Elastic standalone and Kubernetes observability guides | haowu1234 | 2026-12-15 |
| website | [#1694](https://github.com/agentgateway/website/pull/1694) | Bump docs-theme-extras to v0.9.0 (Hextra v0.13) | kristin-kronstain-brown | 2026-12-14 |
| agentgateway | [#4939](https://github.com/agentgateway/agentgateway/pull/4939) | ui: show sparkline next to models | howardjohn | 2026-12-14 |
| agentgateway | [#4941](https://github.com/agentgateway/agentgateway/pull/4941) | krtxds: skip resources that fail to marshal | howardjohn | 2026-12-14 |
| agentgateway | [#4933](https://github.com/agentgateway/agentgateway/pull/4933) | controller: skip policies without backend.tls when resolving remote fetch TLS | howardjohn | 2026-12-14 |
| agentgateway | [#4932](https://github.com/agentgateway/agentgateway/pull/4932) | controller: bound status condition message length | howardjohn | 2026-12-14 |
| agentgateway | [#4937](https://github.com/agentgateway/agentgateway/pull/4937) | celx: build form.decode lists in linear time | howardjohn | 2026-12-14 |
| agentgateway | +27 more | https://github.com/search?q=org%3Aagentgateway+repo%3Aagentgateway+is%3Apr+is%3Amerged+merged%3A%3E%3D2026-12-14&type=pullrequests |  |  |

## Watch list

- Test `config.otelAttributeNames` from [#4823](https://github.com/agentgateway/agentgateway/pull/4823) on `omni-viper` before changing any observability dashboards or OTLP pipelines, especially if they key off legacy unnamespaced fields.
- Re-test MCP clients against the stricter header validation in [#4940](https://github.com/agentgateway/agentgateway/pull/4940), particularly anything that may duplicate `Mcp-Session-Id` or related routing headers through proxies.
- Exercise the new MCP setup UX from [#4773](https://github.com/agentgateway/agentgateway/pull/4773) in demos to confirm it matches current recommended agent/client flows.
- No newer release candidate appeared beyond [v1.7.0-rc.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.7.0-rc.1); shipped demo binaries remain on the same release line.

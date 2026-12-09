# agentgateway-updates - 2026-12-09

**The LLM IR landed: [4704](https://github.com/agentgateway/agentgateway/pull/4704) now routes Chat Completions ⇄ Messages through one shared model — and carries OpenAI `service_tier` ⇄ Anthropic `speed:"fast"` + fast-mode beta; [4762](https://github.com/agentgateway/agentgateway/pull/4762) adds Gemini/Vertex Interactions behind Detect; OTLP export controls [4748](https://github.com/agentgateway/agentgateway/pull/4748) closed the audit-log-loss bug. 15 PRs merged 12-08 across 2 repos (12 new since yesterday); no release — still v1.8.1.**

_Window: since the [12-08 digest](https://github.com/sebbycorp/agent-summary/blob/main/reports/agentgateway-updates/2026/2026-12-08.md), merged ≥ 12-08. `benchmarks`/`community` quiet._

## Releases

**None in window.** [v1.8.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.8.1) latest stable (12-01, unchanged), [v1.8.0](https://github.com/agentgateway/agentgateway/releases/tag/v1.8.0) (12-01), [v1.7.0](https://github.com/agentgateway/agentgateway/releases/tag/v1.7.0) (10-27), [v1.7.0-rc.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.7.0-rc.1) latest pre-release (10-26 — no 1.9 RC). Everything below is `main`-only: a demo on a released tag will *not* show fast-mode translation or OTLP retries.

## Highlights

- **One IR for Completions ⇄ Messages** — [4704](https://github.com/agentgateway/agentgateway/pull/4704) (`LLM`, ~5k lines) replaces two hand-written paths that had drifted, now bidirectional (`ir::completions::request::parse` + `ir::messages::request::render`, plus the reply pair). Every omission is recorded in a `Drops` log. Demo-visible rules: turn order preserved, **consecutive user turns merged into one Messages message**, forced tool choices Messages can't represent are **rejected**, and `strict`/custom/server tools plus OpenAI cache TTLs (`30m`/`12h`) are dropped with a reason. **Behavior change to verify:** empty `"tools": []` and the synthesized per-tool-result user messages are gone from upstream bodies.
- **Fast mode survives a format hop** (same PR) — OpenAI `priority`/`fast`/`ultrafast` ⇄ Messages `speed:"fast"`, with `anthropic-beta: fast-mode-2026-02-01` added where the destination allows it (Bedrock Converse carries it in `additionalModelRequestFields.anthropic_beta`); pricing uses the provider's reported tier. Vertex omits the unsupported beta but keeps `speed:"fast"`.
- **Detect reaches Gemini/Vertex Interactions** — [4762](https://github.com/agentgateway/agentgateway/pull/4762) (12 files, closes #2282): one listener can front those backends without pinning a format.
- **Claude Code against Vertex stopped breaking** — [4770](https://github.com/agentgateway/agentgateway/pull/4770): eight more Vertex-accepted `anthropic-beta` labels allowlisted (incl. `thinking-display-updates-2026-08-18`). Vertex rejects the *whole* request on one unknown value, so this is the gap between a working agent demo and a 400.
- **Access logs survive a collector blip** — [4748](https://github.com/agentgateway/agentgateway/pull/4748) (29 files) fixes #4730/#4566: `accessLog.otlp.retry.{maxRetries,initialDelay,maxDelay}`, `timeout`, `maxQueueSize` for HTTP *and* gRPC (retry loop honors `RetryInfo`), defaults unchanged. It closed community PR [4734](https://github.com/agentgateway/agentgateway/pull/4734) unmerged — yesterday's audit-log caveat is resolved on `main`.
- **TLS + Substrate** — [4747](https://github.com/agentgateway/agentgateway/pull/4747): generated certs (MITM, istio mTLS) default to **P-384**; [4760](https://github.com/agentgateway/agentgateway/pull/4760): a raw 403 from a Substrate token-exchange endpoint is now classified as an egress denial, OAuth/availability mappings preserved.
- **Catalog** — [4753](https://github.com/agentgateway/agentgateway/pull/4753): Bedrock gains `us.openai.gpt-5.4`/`gpt-5.5` (1.05M ctx, tiered), `zai.glm-5.4`, `jp.anthropic.claude-sonnet-5-5`, `cohere.embed-v4:0`; Azure gains GPT Image 2.6 Flare/Sunburst, deprecates the Phi-4 family and `claude-haiku-4-5`/`claude-opus-4-5`; DeepInfra adds Ling 3.2 Flash, Nemotron 3.5 Transcribe. Quote prices from this build.
- **Website** — [1752](https://github.com/agentgateway/website/pull/1752) wires the docs assistant to Cloudflare Turnstile (site key set; backend in `report` mode), [1753](https://github.com/agentgateway/website/pull/1753) moves the challenge into an in-dialog "One quick check" card instead of a corner widget over Ask AI — if the assistant 403s mid-demo, check that proof path first. [1750](https://github.com/agentgateway/website/pull/1750): community meeting now **Wed 1:00–1:30 PM ET**.

## Merged PRs by repo

| Repo | PR | Title | Author | Merged |
| --- | --- | --- | --- | --- |
| agentgateway | [4704](https://github.com/agentgateway/agentgateway/pull/4704) | llm: Chat Completions ⇄ Messages IR | markuskobler | 12-08 |
| agentgateway | [4748](https://github.com/agentgateway/agentgateway/pull/4748) | otlp: add export controls (#4730, #4566) | howardjohn | 12-08 |
| agentgateway | [4762](https://github.com/agentgateway/agentgateway/pull/4762) | llm: Gemini + Vertex Interactions via Detect | howardjohn | 12-08 |
| agentgateway | [4770](https://github.com/agentgateway/agentgateway/pull/4770) | llm: eight more Anthropic betas on Vertex | howardjohn | 12-08 |
| agentgateway | [4760](https://github.com/agentgateway/agentgateway/pull/4760) | substrate: classify token-endpoint 403s | keithmattix | 12-08 |
| agentgateway | [4747](https://github.com/agentgateway/agentgateway/pull/4747) | tls: default generated certs to P-384 | howardjohn | 12-08 |
| agentgateway | [4753](https://github.com/agentgateway/agentgateway/pull/4753) | Update model catalog | github-actions | 12-08 |
| agentgateway | [4759](https://github.com/agentgateway/agentgateway/pull/4759) | Bump go | howardjohn | 12-08 |
| website | [1753](https://github.com/agentgateway/website/pull/1753) | Docs assistant: Turnstile overlay | rinormaloku | 12-08 |
| website | [1752](https://github.com/agentgateway/website/pull/1752) | feat(chatbot): Turnstile browser proof | rinormaloku | 12-08 |
| website | [1750](https://github.com/agentgateway/website/pull/1750) | docs(community): meeting → Wednesday | iandvt | 12-08 |
| website | [1754](https://github.com/agentgateway/website/pull/1754) | Add empty snippet | Nadine2016 | 12-08 |

Also merged in this window but already covered on 12-08: [4746](https://github.com/agentgateway/agentgateway/pull/4746), [4739](https://github.com/agentgateway/agentgateway/pull/4739), [web 1751](https://github.com/agentgateway/website/pull/1751). Full window: [agentgateway](https://github.com/agentgateway/agentgateway/pulls?q=is%3Apr+is%3Amerged+merged%3A%3E%3D2026-12-08) 10, [website](https://github.com/agentgateway/website/pulls?q=is%3Apr+is%3Amerged+merged%3A%3E%3D2026-12-08) 5.

## Watch list

| Item | Why |
| --- | --- |
| [4704](https://github.com/agentgateway/agentgateway/pull/4704) follow-through | Streaming replies still bypass the IR; `TODO(mk)` for Messages `strict` tools, tool-result `is_error`, cache-TTL mapping (30m→5m / 12h→1h). Regression-test completions→Claude tool calling on omni-viper. |
| [4762](https://github.com/agentgateway/agentgateway/pull/4762) | Interactions API only via `Detect` — pin a format explicitly if a backend mis-detects; thinnest coverage of the new formats. |
| [4732](https://github.com/agentgateway/agentgateway/pull/4732) | CRD `AgentgatewayModel.spec.custom` → `CustomProvider` to name the real upstream model (behind a `virtualModel`, the synthetic `qwen--a` still goes upstream). Open, blocked. |
| [4741](https://github.com/agentgateway/agentgateway/pull/4741) | MCP multiplex: one target lacking a list method still fails the whole `tools/list`. Open, blocked. |
| [4721](https://github.com/agentgateway/agentgateway/pull/4721) | Substrate per-connection worker SPIFFE SAN verification — open, `clean`, active 12-08. |
| Release gap | Two heavy `main`-only trains since v1.8.1, no 1.9 RC — build from `main` if a demo needs fast-mode translation or OTLP retries. |

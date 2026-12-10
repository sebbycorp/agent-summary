# agentgateway-updates - 2026-12-10

**UDPRoute shipped — [4758](https://github.com/agentgateway/agentgateway/pull/4758) adds a real UDP data path plus Gateway API `UDPRoute` and a conformance profile; OIDC on Kubernetes closed #1411 ([4768](https://github.com/agentgateway/agentgateway/pull/4768), [4800](https://github.com/agentgateway/agentgateway/pull/4800), [4797](https://github.com/agentgateway/agentgateway/pull/4797)); and [4771](https://github.com/agentgateway/agentgateway/pull/4771) is breaking — standalone no longer serves the UI on the admin port. 37 PRs merged 12-09→12-10 (29 core, 8 website); no release, still v1.8.1.**

_Window: since the [12-09 digest](https://github.com/sebbycorp/agent-summary/blob/main/reports/agentgateway-updates/2026/2026-12-09.md), merged ≥ 12-09. `benchmarks`/`community` quiet._

## Releases

**None in window.** [v1.8.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.8.1) latest stable (12-01, unchanged), then [v1.8.0](https://github.com/agentgateway/agentgateway/releases/tag/v1.8.0) (12-01), [v1.7.0](https://github.com/agentgateway/agentgateway/releases/tag/v1.7.0) (10-27); latest pre-release still [v1.7.0-rc.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.7.0-rc.1) (10-26) — no 1.9 RC. Everything below is `main`-only.

## Highlights

- **UDP is first-class** — [4758](https://github.com/agentgateway/agentgateway/pull/4758): `UDPRoute` xDS resource + local `udpRoutes`; sessions keyed by client address (60 s idle, 8192/bind), network authz/ext_authz once per session, one access-log line and `protocol=udp` metrics, TCP/UDP sharing a port, controller status, `GATEWAY-UDP` conformance profile (#4675). New demos: DNS, syslog, OTLP-UDP.
- **OIDC on Kubernetes** — [4768](https://github.com/agentgateway/agentgateway/pull/4768), [4800](https://github.com/agentgateway/agentgateway/pull/4800) (discovery, #1411), [4797](https://github.com/agentgateway/agentgateway/pull/4797) (shared per-policy refresh cache, Google custom params, e2e) — the gap vs. standalone OIDC is closed.
- **Breaking: admin UI leaves the admin port in standalone** — [4771](https://github.com/agentgateway/agentgateway/pull/4771) adds `admin_ui_enabled`/`ADMIN_UI_ENABLED`, true by default only with an xDS address; standalone serves the admin router with empty assets and no "serving UI at …" log. `localhost:15000/ui` is gone unless you attach `ui.gateways` or set the flag.
- **Guardrail failures no longer read as "allowed"** — [4798](https://github.com/agentgateway/agentgateway/pull/4798): webhook/OpenAI guards ignored status codes, so a degraded 503 returning `{"action":{}}` approved traffic; non-2xx now defers to `failureMode`. Author-flagged breaking, docs lag. Also [4803](https://github.com/agentgateway/agentgateway/pull/4803) rejects an `azureContentSafety` guard with no check; [4801](https://github.com/agentgateway/agentgateway/pull/4801) reports invalid CEL in a virtual-model `when`.
- **MCP correctness** — [4780](https://github.com/agentgateway/agentgateway/pull/4780): authz deny → 403 (was 500/Internal), no SSE close after one deny; unknown tool → 400; upstream fault → 503. [4741](https://github.com/agentgateway/agentgateway/pull/4741) (yesterday's watch item): a multiplex target missing `tools/list`/`prompts/list`/`resources/list`/`resources/templates/list` yields an empty page, not a failed aggregate. [4723](https://github.com/agentgateway/agentgateway/pull/4723) stops stateless `notifications/initialized` fanning out upstream.
- **Silent stale config in hybrid Postgres mode** — [4172](https://github.com/agentgateway/agentgateway/pull/4172) (#4144): a half-open `LISTEN` connection blocked `try_recv` forever — no log, Ready probe healthy. Now 30 s idle → ping on a dedicated pool; dead listener ⇒ rebuild, re-`LISTEN`, forced reload.
- **Crashes and auth edges** — [4794](https://github.com/agentgateway/agentgateway/pull/4794) no longer panics on mismatched TLS cipher suites; [4796](https://github.com/agentgateway/agentgateway/pull/4796) (#4788) one connect timeout per pooled connection (no more 503↔504 flip); [4795](https://github.com/agentgateway/agentgateway/pull/4795) htpasswd first-entry-wins + CRLF-tolerant (breaking on duplicate entries); [4783](https://github.com/agentgateway/agentgateway/pull/4783) client aborts in body-based routing → 400 `DownstreamDisconnect`, not 404.
- **LLM follow-through** — [4743](https://github.com/agentgateway/agentgateway/pull/4743) standardizes the IR readers/writers (`into_ir()`/`from_ir()`; a failed/unfinished Responses reply is refused, not sent to a Messages client as finished); [4681](https://github.com/agentgateway/agentgateway/pull/4681) streamed translation at any chunk boundary; [4789](https://github.com/agentgateway/agentgateway/pull/4789) Copilot `finish_reason="error"` → `response.failed` so Codex retries.
- **Observability** — [4785](https://github.com/agentgateway/agentgateway/pull/4785) adds CEL `source.tls` (version, suite, key-share groups) to prove PQ `X25519_MLKEM768` adoption; [4756](https://github.com/agentgateway/agentgateway/pull/4756) fails the semconv live-check on new violations (36 allowlisted) and sends `gen_ai.request.encoding_formats` as an array.
- **Supply chain + catalog** — [4786](https://github.com/agentgateway/agentgateway/pull/4786) k8s.io security bumps; [4790](https://github.com/agentgateway/agentgateway/pull/4790) off yanked `pin-project-lite` 0.2.18 / `crypto-bigint` 0.7.5 / `serde` 1.0.229; [4799](https://github.com/agentgateway/agentgateway/pull/4799) `hyper-util` off a git dep; [4779](https://github.com/agentgateway/agentgateway/pull/4779) adds Bedrock `us.openai.gpt-5.4`/`gpt-5.5`, `zai.glm-5.4`, `jp.anthropic.claude-sonnet-5-5`, Nano Banana 3, Meta Muse Ember 1.1; Azure deprecates Phi-4 and `claude-haiku-4-5`/`claude-opus-4-5`.
- **Docs/UI** — [1758](https://github.com/agentgateway/website/pull/1758) mTLS fallback, CSRF, new "Network authorization" page; [1768](https://github.com/agentgateway/website/pull/1768) Strimzi Kafka via `TLSRoute` demo; [4772](https://github.com/agentgateway/agentgateway/pull/4772) URL override in the LLM/MCP playgrounds; [4764](https://github.com/agentgateway/agentgateway/pull/4764) nested-drawer back button + Multiple-listeners fix.

## Merged PRs by repo

| Repo | PR | Title | Author | Merged |
| --- | --- | --- | --- | --- |
| agentgateway | [4758](https://github.com/agentgateway/agentgateway/pull/4758) | udp: add UDPRoute support | howardjohn | 12-09 |
| agentgateway | [4771](https://github.com/agentgateway/agentgateway/pull/4771) | **(breaking)** admin: UI off the admin interface, standalone | howardjohn | 12-10 |
| agentgateway | [4768](https://github.com/agentgateway/agentgateway/pull/4768) | Add support for OIDC on Kubernetes | howardjohn | 12-09 |
| agentgateway | [4800](https://github.com/agentgateway/agentgateway/pull/4800) | oidc: discovery on Kubernetes (#1411) | howardjohn | 12-10 |
| agentgateway | [4797](https://github.com/agentgateway/agentgateway/pull/4797) | OIDC on Kubernetes follow-ups | howardjohn | 12-09 |
| agentgateway | [4798](https://github.com/agentgateway/agentgateway/pull/4798) | guardrails: error status is not a verdict | stevenctl | 12-09 |
| agentgateway | [4780](https://github.com/agentgateway/agentgateway/pull/4780) | mcp: error codes for denies, unknown tools, upstream faults | stevenctl | 12-09 |
| agentgateway | [4172](https://github.com/agentgateway/agentgateway/pull/4172) | config: keep hybrid Postgres LISTEN alive (#4144) | dongjiang1989 | 12-10 |
| agentgateway | [4741](https://github.com/agentgateway/agentgateway/pull/4741) | mcp: skip targets lacking a list method in multiplex | a5r0n | 12-09 |
| agentgateway | [4723](https://github.com/agentgateway/agentgateway/pull/4723) | mcp: no upstream fanout for stateless initialized | benjamin-di | 12-09 |
| agentgateway | [4794](https://github.com/agentgateway/agentgateway/pull/4794) | don't panic on mismatched TLS cipher suites | stevenctl | 12-09 |
| agentgateway | [4795](https://github.com/agentgateway/agentgateway/pull/4795) | basicAuth: htpasswd CRLF + duplicates | stevenctl | 12-09 |
| agentgateway | [4785](https://github.com/agentgateway/agentgateway/pull/4785) | TLS handshake info as CEL `source.tls` | jmunozro | 12-09 |
| agentgateway | [4756](https://github.com/agentgateway/agentgateway/pull/4756) | telemetry: semconv live-check; encoding_formats array | krisztianfekete | 12-09 |
| agentgateway | [4743](https://github.com/agentgateway/agentgateway/pull/4743) | llm: tidy the IR readers and writers | markuskobler | 12-09 |
| agentgateway | [4789](https://github.com/agentgateway/agentgateway/pull/4789) | llm: Copilot stream errors in Responses | howardjohn | 12-09 |
| agentgateway | [4796](https://github.com/agentgateway/agentgateway/pull/4796) | client: single connect timeout per connection (#4788) | howardjohn | 12-09 |
| agentgateway | [4779](https://github.com/agentgateway/agentgateway/pull/4779) | Update model catalog | github-actions | 12-09 |
| website | [1758](https://github.com/agentgateway/website/pull/1758) | mTLS fallback, CSRF, network authorization docs | kristin-kronstain-brown | 12-09 |
| website | [1768](https://github.com/agentgateway/website/pull/1768) | Blog: Strimzi Kafka with TLSRoute | hguerrero | 12-09 |

+11 more in [agentgateway](https://github.com/agentgateway/agentgateway/pulls?q=is%3Apr+is%3Amerged+merged%3A%3E%3D2026-12-09) (29 total: [4664](https://github.com/agentgateway/agentgateway/pull/4664) `If-Match`, [4783](https://github.com/agentgateway/agentgateway/pull/4783), [4764](https://github.com/agentgateway/agentgateway/pull/4764), [4803](https://github.com/agentgateway/agentgateway/pull/4803), [4801](https://github.com/agentgateway/agentgateway/pull/4801), [4681](https://github.com/agentgateway/agentgateway/pull/4681), [4772](https://github.com/agentgateway/agentgateway/pull/4772), [4786](https://github.com/agentgateway/agentgateway/pull/4786), [4790](https://github.com/agentgateway/agentgateway/pull/4790), [4799](https://github.com/agentgateway/agentgateway/pull/4799), [4792](https://github.com/agentgateway/agentgateway/pull/4792)); +6 in [website](https://github.com/agentgateway/website/pulls?q=is%3Apr+is%3Amerged+merged%3A%3E%3D2026-12-09) (8 total: [1763](https://github.com/agentgateway/website/pull/1763), [1769](https://github.com/agentgateway/website/pull/1769), [1766](https://github.com/agentgateway/website/pull/1766), [1764](https://github.com/agentgateway/website/pull/1764), [1765](https://github.com/agentgateway/website/pull/1765), [1747](https://github.com/agentgateway/website/pull/1747)).

## Watch list

| Item | Why |
| --- | --- |
| [4771](https://github.com/agentgateway/agentgateway/pull/4771) | **Breaks standalone UI demos** — `ADMIN_UI_ENABLED` defaults false without xDS; confirm on omni-viper that `ui.gateways` or the env var restores `/ui`; fix scripts grepping "serving UI at". |
| [4798](https://github.com/agentgateway/agentgateway/pull/4798) | Non-2xx guardrail replies obey `failureMode` — re-test the webhook-guard demo with a forced 503 first. |
| [4758](https://github.com/agentgateway/agentgateway/pull/4758) | Test TCP/UDP same-port bind, the 8192-session cap, `ProtocolConflict` on a second UDP listener. |
| [4785](https://github.com/agentgateway/agentgateway/pull/4785) | Put `source.tls` in an access-log policy to show TLS 1.3 vs 1.2 and PQ `X25519_MLKEM768` adoption. |
| [4756](https://github.com/agentgateway/agentgateway/pull/4756) | `gen_ai.request.encoding_formats` is an array in JSON logs — update parsers. |
| [4743](https://github.com/agentgateway/agentgateway/pull/4743) with [4704](https://github.com/agentgateway/agentgateway/pull/4704) | IR entry points renamed; streaming still bypasses the IR; `TODO(mk)` for Messages `strict`, `is_error`, cache TTLs. |
| Release gap | Three days of `main`-only trains since [v1.8.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.8.1) (IR, OTLP retries, UDPRoute, K8s OIDC) — build from `main`. |

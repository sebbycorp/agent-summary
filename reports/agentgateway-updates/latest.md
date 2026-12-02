# agentgateway-updates - 2026-12-02

**agentgateway v1.8.1 shipped 12-01 16:30Z** — the Flux/Helm CRD-chart install fix plus the three post-v1.8.0 patches that yesterday were still `main`-only — and the website `latest` reference docs were regenerated **from v1.8.1**, closing yesterday's "published docs still say 1.7" gap. On `main`: callout **retry policies**, Vertex embeddings hardening, Decisions history+PDFs on Gemini/SystemOne, and the agentgateway.dev 1.8 homepage redesign. 55 PRs merged.

_Window since the [2026-12-01 digest](https://github.com/search?q=org%3Aagentgateway+is%3Apr+is%3Amerged+merged%3A%3E%3D2026-12-01T12%3A00%3A00Z&type=pullrequests): 55 merged (~20 `agentgateway`, ~35 `website`); `community`/`benchmarks` quiet since Aug/Oct._

## Releases

| Repo | Tag | Date | Highlights |
| --- | --- | --- | --- |
| [agentgateway v1.8.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.8.1) | stable | 12-01 16:30Z | Flux CRD-chart fix + webhook/telemetry/api patches |
| [agentgateway v1.8.0](https://github.com/agentgateway/agentgateway/releases/tag/v1.8.0) | previous | 12-01 00:01Z | Bedrock native endpoints, MCP Skills, 5 advisories |
| [website v1.7.0](https://github.com/agentgateway/website/releases/tag/v1.7.0) | latest docs tag | 10-27 | no 1.8.x docs **release** tag yet |

v1.8.1 = [CRD-chart compact-JSON fix](https://github.com/agentgateway/agentgateway/pull/4617) + 3 patches ([v1.8.0...v1.8.1](https://github.com/agentgateway/agentgateway/compare/v1.8.0...v1.8.1)); `agentgateway`/`controller` images and all four charts @ v1.8.1.

## Highlights

- **Take v1.8.1, not v1.8.0, with Helm/Flux.** Under Flux's kustomize post-renderer the v1.8.0 CRD chart blew the 1 MiB release-Secret limit and could not install at all; [#4617](https://github.com/agentgateway/agentgateway/pull/4617) packages `files/crds` as compact JSON (1,170,920 → 941,416 bytes), guard-tested.
- **Guardrail/callout retries, new on `main`** ([#4544](https://github.com/agentgateway/agentgateway/pull/4544)): `policies.http.retry {attempts, backoff, codes, condition}` on promptGuard / ext_authz / webhook backends. Caveats to say out loud: the 10 s timeout is **shared across attempts** (timeouts are never retried), only HTTP callouts with a known-size body retry (gRPC ext_authz/ext_proc ignore it), and callout retries multiply with route retries.
- **`latest` docs match the code again** ([#1673](https://github.com/agentgateway/website/pull/1673), [#1671](https://github.com/agentgateway/website/pull/1671)): API/Helm/metrics/`agctl` reference regenerated from v1.8.1, plus the 1.8 release blog with a "before you upgrade" checklist. Yesterday's "demo from `main` only" caveat is retired.
- **agentgateway.dev homepage rebuilt** ([#1567](https://github.com/agentgateway/website/pull/1567)): embedded v1.8.0 live UI, new 8-step **MCP gateway tour** with a blocked-tool demo, recaptured screenshots, OS-aware install box.
- **Vertex embeddings and Decisions hardened:** [embedding batches](https://github.com/agentgateway/agentgateway/pull/4633) (+ detect and numeric enums), and OpenAI Decisions with history, tool calls, typed questions and PDFs now work against Gemini and SystemOne ([#4531](https://github.com/agentgateway/agentgateway/pull/4531)). Legacy `/v1/completions` is accepted, and a Responses request with custom-tool history to a Completions provider — previously rejected — now pairs call and output on `call_id` ([#4643](https://github.com/agentgateway/agentgateway/pull/4643)).
- **Hardening:** Helm is `restricted`-PSS-clean ([#4623](https://github.com/agentgateway/agentgateway/pull/4623) — `seccompProfile` was missing in all three charts), hyper moved to 1.6 with the header-read fix ([#4637](https://github.com/agentgateway/agentgateway/pull/4637)), and four CEL/MCP/UI fixes landed: guardrail metadata in response-phase CEL, a missed CEL body read, multipart `llm.requestModel`, and server-side playground endpoints ([#4634](https://github.com/agentgateway/agentgateway/pull/4634), [#4636](https://github.com/agentgateway/agentgateway/pull/4636), [#4613](https://github.com/agentgateway/agentgateway/pull/4613), [#4635](https://github.com/agentgateway/agentgateway/pull/4635)).
- **Doc corrections that bite live demos** ([#1655](https://github.com/agentgateway/website/pull/1655)): token caps must set `max_tokens` **and** `max_completion_tokens`; embeddings need `type: embeddings` else `400 missing field messages`; a bad `rawConfig` crashes **only the new pods** while the Gateway still reads `Programmed`; K8s prompt-guard curls move `/openai` → `/v1/chat/completions`; fail-closed guard returns `503` and regex masks requests too.

## Merged PRs by repo

| Repo | PR | Title | Author | Merged |
| --- | --- | --- | --- | --- |
| agentgateway | [#4617](https://github.com/agentgateway/agentgateway/pull/4617) | helm: package CRD chart with compact JSON CRDs | howardjohn | 12-01 15:39Z |
| agentgateway | [#4544](https://github.com/agentgateway/agentgateway/pull/4544) | Add retry policy for callouts | ymesika | 12-01 20:26Z |
| agentgateway | [#4531](https://github.com/agentgateway/agentgateway/pull/4531) | Decisions history, tool calls, PDFs on Gemini/SystemOne | markuskobler | 12-01 17:42Z |
| agentgateway | [#4643](https://github.com/agentgateway/agentgateway/pull/4643) | pair custom tool calls and outputs by `call_id` | markuskobler | 12-01 23:40Z |
| agentgateway | [#4633](https://github.com/agentgateway/agentgateway/pull/4633) | llm: vertex embedding batches support | howardjohn | 12-01 21:24Z |
| agentgateway | [#4638](https://github.com/agentgateway/agentgateway/pull/4638) | llm: support legacy completions API | howardjohn | 12-01 21:26Z |
| agentgateway | [#4637](https://github.com/agentgateway/agentgateway/pull/4637) | deps: move to hyper 1.6 | howardjohn | 12-01 21:25Z |
| agentgateway | [#4623](https://github.com/agentgateway/agentgateway/pull/4623) | helm: pass restricted pod security standard | henrichter | 12-01 22:12Z |
| agentgateway | [#4634](https://github.com/agentgateway/agentgateway/pull/4634) | mcp: guardrails metadata in response-phase CEL | stevenctl | 12-01 21:24Z |
| agentgateway | [#4635](https://github.com/agentgateway/agentgateway/pull/4635) | ui: playground endpoints server-side, per-kind config | howardjohn | 12-01 21:23Z |
| agentgateway | [#4641](https://github.com/agentgateway/agentgateway/pull/4641) | agctl: preserve extra config resource fields | howardjohn | 12-01 23:41Z |
| agentgateway | [#4593](https://github.com/agentgateway/agentgateway/pull/4593) | webhook guardrail replies via the LLM buffer limit | erentorlak | in v1.8.1 |
| website | [#1567](https://github.com/agentgateway/website/pull/1567) | Homepage redesign: 1.8 live UI, guided tours | sebbycorp | 12-02 03:25Z |
| website | [#1673](https://github.com/agentgateway/website/pull/1673) | reference docs (latest) regenerated from v1.8.1 | github-actions[bot] | 12-02 10:09Z |
| website | [#1671](https://github.com/agentgateway/website/pull/1671) | blog: agentgateway v1.8.1 release | sebbycorp | 12-01 22:30Z |
| website | [#1655](https://github.com/agentgateway/website/pull/1655) | budgets and prompt guards: local per-key limits, failures | kristin-kronstain-brown | 12-01 21:47Z |
| website | [#1658](https://github.com/agentgateway/website/pull/1658) | K8s idle timeouts, rawConfig failures, webhook TLS | kristin-kronstain-brown | 12-01 20:23Z |
| website | [#1669](https://github.com/agentgateway/website/pull/1669) | docs-theme-extras v0.6.1 (faster search) | kristin-kronstain-brown | 12-02 10:08Z |

`+37 more` (mostly the 12-01 docs gap-sweep and chores): [website merged](https://github.com/agentgateway/website/pulls?q=is%3Apr+is%3Amerged+merged%3A%3E%3D2026-12-01T13%3A00%3A00Z) · [agentgateway merged](https://github.com/agentgateway/agentgateway/pulls?q=is%3Apr+is%3Amerged+merged%3A%3E%3D2026-12-01T12%3A00%3A00Z). `community`, `benchmarks`: **none in window**.

## Watch list

| Item | Why |
| --- | --- |
| [#4645](https://github.com/agentgateway/agentgateway/pull/4645) | MCP multiplexing: big tool lists get truncated by clients; proposes serving large schemas via `schema://` — test a fat gateway on omni-viper. |
| [#4646](https://github.com/agentgateway/agentgateway/pull/4646) | ext_authz body read without buffering the primary request body; related [original-URL echo](https://github.com/agentgateway/agentgateway/pull/4631) fix for client-facing URLs. |
| [#4611](https://github.com/agentgateway/agentgateway/pull/4611) · [#4614](https://github.com/agentgateway/agentgateway/pull/4614) | Security-adjacent and open: stricter MCP path handling; quote untrusted values in the text access log. |
| [#4600](https://github.com/agentgateway/agentgateway/pull/4600) · [#4597](https://github.com/agentgateway/agentgateway/pull/4597) | Open **CRD** changes: Azure Content Safety `analyzeText.categoryThresholds`; notify MCP tool-list subscribers on route authz change — regenerate CRDs + schema. Also [CRD description shortening](https://github.com/agentgateway/agentgateway/pull/4618) (follow-on to the 1 MiB Secret limit) and [Vertex JSON-schema tools](https://github.com/agentgateway/agentgateway/pull/4612). |
| [#4603](https://github.com/agentgateway/agentgateway/pull/4603) | LLM conversion roadmap: Completions→Responses, plus [IR-based Messages↔Completions](https://github.com/agentgateway/agentgateway/pull/4642), [web_search_options/URL citations](https://github.com/agentgateway/agentgateway/pull/4622), [Gemini thought signatures](https://github.com/agentgateway/agentgateway/pull/4624). |
| [website#1675](https://github.com/agentgateway/website/pull/1675) | Says refused loopback CONNECT is **403** in 1.8 while the drafted page says 503 — verify before quoting a status code in a security talk. |
| [website#1679](https://github.com/agentgateway/website/pull/1679) | New Azure AI Foundry + Entra ID token-exchange guide; MCP guides moving to [Inspector 2.x](https://github.com/agentgateway/website/pull/1668) and a `HOST` fix for server-everything [2.4.0 on K8s](https://github.com/agentgateway/website/pull/1676). |
| [website releases](https://github.com/agentgateway/website/releases) | Still no 1.8.x docs **release tag** although `latest` content is v1.8.1 — cite `latest` URLs; third-party pins keep moving ([#1674](https://github.com/agentgateway/website/pull/1674)). |

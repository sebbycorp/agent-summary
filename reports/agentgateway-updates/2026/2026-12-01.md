# agentgateway-updates - 2026-12-01

**agentgateway v1.8.0 shipped at 12-01T00:01Z — Bedrock native endpoints, Decisions/SystemOne on Gemini/Azure/Copilot, MCP Skills + multi-endpoint config, response compression, and fixes for five security advisories — with four breaking changes that hit demos directly. The data plane unfroze (10 merges) and the docs wall came down (18 merges, incl. the first 1.8 reference refresh). `website` still has no v1.8.0 tag, so published `latest` docs describe 1.7.**

_Window since the 2026-11-30 digest: [merged:>=2026-11-30](https://github.com/search?q=org%3Aagentgateway+is%3Apr+is%3Amerged+merged%3A%3E%3D2026-11-30&type=pullrequests) → 32 merged, of which the 4 at 11-30T12:07–12:12Z were in yesterday's report → **28 new** (10 `agentgateway`, 18 `website`). `community`, `benchmarks`: nothing._

## Releases

| Repo | Tag | Date | Highlights |
| --- | --- | --- | --- |
| [agentgateway v1.8.0](https://github.com/agentgateway/agentgateway/releases/tag/v1.8.0) | stable | 12-01 00:01Z | Bedrock native endpoints, MCP Skills, compression, 5 advisories fixed |
| [agentgateway v1.7.0](https://github.com/agentgateway/agentgateway/releases/tag/v1.7.0) | previous stable | 10-27 | – |
| [website v1.7.0 "Docs for v1.7.0"](https://github.com/agentgateway/website/releases/tag/v1.7.0) | latest docs tag | 10-27 | **no 1.8 docs tag yet** |

- **v1.8.0 breaking:** (1) Bedrock chat goes to native Anthropic Messages / OpenAI endpoints, not Converse → IAM needs `bedrock:InvokeModel[WithResponseStream]` on the model; revert with `AGENTGATEWAY_BEDROCK_RUNTIME_CONVERSE=true`. (2) `agentgateway.user` prefers `jwt.email` → analytics history splits at the upgrade. (3) a model's `passthrough` again means *always* pass through. (4) retries buffer bodies up to `maxBufferSize` (2 MiB, 32 MiB LLM) → memory on retry-heavy routes.
- **v1.8.0 security:** cross-namespace backends without ReferenceGrant (GHSA-cmpv-28qp-fqjm), loopback/link-local skipped in CONNECT route mode (GHSA-8qfj-9cv9-8898), stateful MCP sessions retaining backend credentials across routes (GHSA-gghm-86rw-mm23), unbounded Prometheus labels (GHSA-jpww-24cc-55hq), h2c upgrade pasting route policies (GHSA-865q-jmwq-g7g3).
- **Worth demoing:** `/v1/models` `preferred_endpoints`; MCP Skills + standalone `mcp.endpoints`; `compression` policy; `frontendPolicies.http.normalize`; `config.dns.maxTtl`; `upstreamCalls` in access-log CEL; `agentgateway_requests_active`; mTLS cert/key/CA from files with hot reload; CEL `recurse()`; `config.fileAccess`; UI under a path prefix; CoreWeave + Nebius providers.

## Highlights

- **Three post-cut fixes are on `main` but not in the v1.8.0 images** — [#4593](https://github.com/agentgateway/agentgateway/pull/4593), [#4568](https://github.com/agentgateway/agentgateway/pull/4568), [#4560](https://github.com/agentgateway/agentgateway/pull/4560). Use `:latest-dev` if a lab needs the webhook fix.
- **Webhook guardrail fail-open hole closed** ([#4593](https://github.com/agentgateway/agentgateway/pull/4593)): a mask reply over the generic 2 MiB response limit made every mask fail — `failOpen` **forwarded unmasked content**. Reads now use max(response limit, 32 MiB LLM limit). Re-run the long-chat masking lab.
- **Prometheus label-cardinality fix** ([#4530](https://github.com/agentgateway/agentgateway/pull/4530)) bounds client-supplied labels — pairs with 1.8's "unbounded Prometheus labels" advisory.
- **Substrate egress landed** ([#4505](https://github.com/agentgateway/agentgateway/pull/4505)): atenet-aligned router semantics, SSRF protection on dynamically resolved backends, WebSocket egress upgrades, longest-prefix credential injection, RFC 8693 egress token exchange. Live Substrate lanes not yet run.
- **Behaviour to re-check in labs:** `mcpGuardrails` request phase now covers `tasks/get|update|cancel`; OpenAPI MCP schemas parse **at config load** (a bad `operationId` fails `--validate-only`); MCP CEL vars set on legacy SSE `POST /sse`; Messages→Responses now converts through a typed IR with recorded drops ([#4539](https://github.com/agentgateway/agentgateway/pull/4539)); DNS errors name host and cause ([#4591](https://github.com/agentgateway/agentgateway/pull/4591)).
- **Docs now match the code** ([website merged search](https://github.com/agentgateway/website/pulls?q=is%3Apr+is%3Amerged+merged%3A%3E%3D2026-11-30)): K8s MCP guardrails field is `backend.mcp.guardrails` (was `mcpGuardrails`); denied MCP `tools/call` returns HTTP 200 `isError: true`; `type: tokens` on a non-LLM route **never reaches the rate-limit server** — use `type: requests`; a `500` from ext-authz is a *decision*, not a failure; a network-authz rule that fails to evaluate denies nothing ([#1616](https://github.com/agentgateway/website/pull/1616), [#1619](https://github.com/agentgateway/website/pull/1619), [#1620](https://github.com/agentgateway/website/pull/1620), [#1625](https://github.com/agentgateway/website/pull/1625)).
- **Least-privilege Azure Foundry role documented** ([#1615](https://github.com/agentgateway/website/pull/1615)) — built-in `Foundry User` grants every data action; a `DataActions`-only custom role is given (Responses/embeddings not covered).
- **Doc pins jumped** ([#1623](https://github.com/agentgateway/website/pull/1623)): argo-cd 2.12→3.6, kube-prometheus-stack 81→93, loki 6→7, mcp-inspector 0.21→2.16, mongo 8→9, postgres→19, redis→8, llm-d→1.x. Pinned lab scripts will drift.

## Merged PRs by repo

| Repo | PR | Title | Author | Merged |
| --- | --- | --- | --- | --- |
| agentgateway | [#4568](https://github.com/agentgateway/agentgateway/pull/4568) | shutdown telemetry after the drain | rajatvig | 12-01 00:07Z |
| agentgateway | [#4560](https://github.com/agentgateway/agentgateway/pull/4560) | api: fix misleading conflict error message | howardjohn | 11-30 23:49Z |
| agentgateway | [#4593](https://github.com/agentgateway/agentgateway/pull/4593) | read webhook guardrail replies with the LLM buffer limit | erentorlak | 11-30 22:20Z |
| agentgateway | [#4530](https://github.com/agentgateway/agentgateway/pull/4530) | metrics: bound client supplied labels | howardjohn | 11-30 21:43Z |
| agentgateway | [#4505](https://github.com/agentgateway/agentgateway/pull/4505) | substrate: align router and egress behavior | keithmattix | 11-30 19:52Z |
| agentgateway | [#4591](https://github.com/agentgateway/agentgateway/pull/4591) | report hostname and cause for DNS failures | shubhamojha1 | 11-30 18:13Z |
| agentgateway | [#4595](https://github.com/agentgateway/agentgateway/pull/4595) | detect build profile with the newer cargo layout | erentorlak | 11-30 18:05Z |
| agentgateway | [#4539](https://github.com/agentgateway/agentgateway/pull/4539) | llm-ir: Messages → Responses via a typed model | markuskobler | 11-30 15:22Z |
| agentgateway | [#4563](https://github.com/agentgateway/agentgateway/pull/4563) | Update model catalog | github-actions[bot] | 11-30 16:24Z |
| agentgateway | [#4602](https://github.com/agentgateway/agentgateway/pull/4602) | cargo-weekly bump, 27 updates (jsonwebtoken 11→12) | dependabot[bot] | 11-30 18:06Z |
| website | [#1619](https://github.com/agentgateway/website/pull/1619) | listener mTLS/TLS versions, ext-authz failure mode, reload errors | kristin-kronstain-brown | 12-01 11:41Z |
| website | [#1648](https://github.com/agentgateway/website/pull/1648) · [#1647](https://github.com/agentgateway/website/pull/1647) | reference docs (latest @v1.7.0, main) | github-actions[bot] | 12-01 03:06Z |
| website | [#1620](https://github.com/agentgateway/website/pull/1620) | Decisions ⇄ SystemOne field conversion | kristin-kronstain-brown | 12-01 00:04Z |
| website | [#1616](https://github.com/agentgateway/website/pull/1616) | rate limits: descriptor fallbacks, limitOverride, token cost | kristin-kronstain-brown | 11-30 22:41Z |
| website | [#1644](https://github.com/agentgateway/website/pull/1644) | draft docs: JWT-email user identity (+2) | github-actions[bot] | 11-30 22:46Z |
| website | [#1636](https://github.com/agentgateway/website/pull/1636) · [#1640](https://github.com/agentgateway/website/pull/1640) | session rebuild · `/sse` MCP CEL | github-actions[bot] | 11-30 22:48Z |
| website | [#1634](https://github.com/agentgateway/website/pull/1634) · [#1627](https://github.com/agentgateway/website/pull/1627) | config-time OpenAPI parse · `tasks/*` guardrails | github-actions[bot] | 11-30 22:52Z |
| website | [#1628](https://github.com/agentgateway/website/pull/1628) · [#1642](https://github.com/agentgateway/website/pull/1642) | MCP skills multiplex · Gemini without `alt=sse` | github-actions[bot] | 11-30 22:55Z |
| website | [#1615](https://github.com/agentgateway/website/pull/1615) · [#1631](https://github.com/agentgateway/website/pull/1631) | least-privilege Azure Foundry role · stale budget writes | kristin-kronstain-brown · github-actions[bot] | 11-30 19:31Z |
| website | [#1623](https://github.com/agentgateway/website/pull/1623) · [#1624](https://github.com/agentgateway/website/pull/1624) · [#1625](https://github.com/agentgateway/website/pull/1625) · [#1646](https://github.com/agentgateway/website/pull/1646) | third-party bumps · doc-test fixes · auth/guardrail corrections · Bedrock prompt cache | github-actions[bot] · artberger | 11-30 15:54–17:02Z |

`community`, `benchmarks`: **none in window**.

## Watch list

| Item | Why |
| --- | --- |
| [v1.8.0](https://github.com/agentgateway/agentgateway/releases/tag/v1.8.0) | Cut over omni-viper: Bedrock IAM check, pin `standardAttributes.user`, `passthrough` semantics, retry buffer size. |
| [#4600](https://github.com/agentgateway/agentgateway/pull/4600) · [#4597](https://github.com/agentgateway/agentgateway/pull/4597) | Still-open **CRDs**: `analyzeText.categoryThresholds` (Azure Content Safety) and `notifyOnMcpAuthorizationChange`; regenerate CRDs + config schema. |
| [#4618](https://github.com/agentgateway/agentgateway/pull/4618) · [#4617](https://github.com/agentgateway/agentgateway/pull/4617) | **CRD** description shortening + Helm CRD chart with compact-JSON CRDs — retest `helm pull --untar`, `files/crds`. |
| [#4611](https://github.com/agentgateway/agentgateway/pull/4611) · [#4614](https://github.com/agentgateway/agentgateway/pull/4614) · [#4615](https://github.com/agentgateway/agentgateway/pull/4615) | Stricter MCP path handling; quote untrusted values in the text access log; `hyper-util` header-read fix — security-adjacent, watch nightly. |
| [#4603](https://github.com/agentgateway/agentgateway/pull/4603) · [#4622](https://github.com/agentgateway/agentgateway/pull/4622) · [#4624](https://github.com/agentgateway/agentgateway/pull/4624) | Chat Completions→Responses conversion; `web_search_options`/URL citations; Gemini thought signatures — LLM-conversion demos. |
| [website#1653–#1662](https://github.com/agentgateway/website/pulls?q=is%3Apr+is%3Aopen+created%3A%3E%3D2026-12-01) | Ten gap-sweep docs PRs opened 12-01 13:01Z — expect more field renames after the 1.8 docs cut. |
| [website releases](https://github.com/agentgateway/website/releases) | No `v1.8.0` docs tag: `latest` still 1.7, `main` carries the 1.8 drafts — demo from `main` URLs only. |

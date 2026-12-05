# agentgateway-updates - 2026-12-05

**No release since v1.8.1; `main` landed per-CEL-key `concurrencyLimit` ([#3350](https://github.com/agentgateway/agentgateway/pull/3350)) and SPIFFE cross-trust-domain federation ([#3325](https://github.com/agentgateway/agentgateway/pull/3325))**, plus opt-in MLKEM1024 ([#4677](https://github.com/agentgateway/agentgateway/pull/4677)), Vertex JSON-schema tools ([#4612](https://github.com/agentgateway/agentgateway/pull/4612)) and a Claude-Code-on-Bedrock fix ([#4330](https://github.com/agentgateway/agentgateway/pull/4330)). ~67 PRs merged (≈54 agentgateway / 13 website); most of yesterday's watch list landed.

_Window: since the [12-03 digest](https://github.com/sebbycorp/agent-summary/blob/main/reports/agentgateway-updates/2026/2026-12-03.md), merged ≥ 12-03 06:00Z ([search](https://github.com/search?q=org%3Aagentgateway+is%3Apr+is%3Amerged+merged%3A%3E%3D2026-12-03T06%3A00%3A00Z&type=pullrequests)). `community`/`benchmarks` quiet since Nov 27._

## Releases

| Repo | Tag | Date | Highlights |
| --- | --- | --- | --- |
| agentgateway | [v1.8.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.8.1) latest stable | 12-01 | Flux CRD-chart fix + 3 patches; unchanged |
| agentgateway | [v1.8.0](https://github.com/agentgateway/agentgateway/releases/tag/v1.8.0) | 12-01 | Bedrock native endpoints, MCP Skills, 5 advisories |
| agentgateway | [v1.7.0-rc.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.7.0-rc.1) latest RC | 10-26 | nothing cut for 1.9 |

**None published in the window.** `website` has no GitHub releases (API 404; newest tag `v2.2.0`) — cite `latest` doc URLs only.

## Highlights

- **`concurrencyLimit`, `main` only.** Caps in-flight requests per CEL key (`limit` + `key: jwt.sub + "/" + llm.requestModel`, `failOpen`/`failClosed`, 429 `reason=RateLimit`) — per caller/model, unlike bind-level `maxConcurrentRequests`; counters are per instance, so N replicas = N× cap. CRD `spec.traffic.rateLimit.concurrency`. [#3350](https://github.com/agentgateway/agentgateway/pull/3350)
- **Multi-trust-domain SPIFFE** — `AgentgatewayParameters.spec.spiffe.allowAdditionalTrustDomains` plus per-listener and per-backend domain lists ([#3325](https://github.com/agentgateway/agentgateway/pull/3325)).
- **Post-quantum, unreleased** — opt-in `MLKEM1024`/CNSA 2.0 ([#4677](https://github.com/agentgateway/agentgateway/pull/4677)) and P-384 keys for CA CSR/MITM leaf + xDS CA ([#4683](https://github.com/agentgateway/agentgateway/pull/4683)). Docs pulled ML-KEM-1024 from the PQ blog, "not in v1.8.1" ([#1691](https://github.com/agentgateway/website/pull/1691)) — say "in `main`, lands with 1.9".
- **Claude Code → Bedrock unblocked** — `thinking:{type:disabled}` translated per model via new tags `always_on_thinking`/`between_tools_thinking` ([#4330](https://github.com/agentgateway/agentgateway/pull/4330)); `anthropic-beta` allowlisted on native Messages ([#4666](https://github.com/agentgateway/agentgateway/pull/4666)).
- **Vertex tool schemas no longer lossy** — `parametersJsonSchema` replaces the OpenAPI-subset `parameters` ([#4612](https://github.com/agentgateway/agentgateway/pull/4612)).
- **Guardrails** — per-category Azure Content Safety `analyzeText.categoryThresholds`, exclusive with `severityThreshold`, new xDS field + CRD rule ([#4600](https://github.com/agentgateway/agentgateway/pull/4600)); guards skipped when scoped text is blank, fixing Model Armor 400→503 on tool-call-only replies ([#4524](https://github.com/agentgateway/agentgateway/pull/4524)); webhook guards take `policies`/`retry` ([#4693](https://github.com/agentgateway/agentgateway/pull/4693)).
- **Upgrade item: budgets follow the key id**, not the hash, so spend survives key regeneration ([#4284](https://github.com/agentgateway/agentgateway/pull/4284)). Keys without `agentgateway.dev/id` still reset on rotation; old replicas mid-roll may allow ~one extra budget.
- **Demo-ruining fixes** — refused 401/403 no longer RSTs away the response with an unread HTTP/1 body (the reverse-proxy 503, [#4667](https://github.com/agentgateway/agentgateway/pull/4667)); Azure OpenAI streams report `llm.responseModel`/`responseId`/`serviceTier` from the first chunk that has them ([#4661](https://github.com/agentgateway/agentgateway/pull/4661)); Gemini `thought_signature` survives streamed Responses tool loops ([#4624](https://github.com/agentgateway/agentgateway/pull/4624)).
- **MCP/OpenAPI** — derive tool names when `operationId` is absent ([#3922](https://github.com/agentgateway/agentgateway/pull/3922)); drop null query params, set `isError` on 4xx ([#3858](https://github.com/agentgateway/agentgateway/pull/3858)); reject `server/discover` on stdio/SSE ([#4453](https://github.com/agentgateway/agentgateway/pull/4453)); 404 when a session's pinned endpoint leaves the service ([#4710](https://github.com/agentgateway/agentgateway/pull/4710)); transport failures stay retryable ([#4699](https://github.com/agentgateway/agentgateway/pull/4699)).
- **Hygiene** — UI's last `/api/config/effective` call gone ([#4685](https://github.com/agentgateway/agentgateway/pull/4685)); dompurify 3.4.18 closes a `SAFE_FOR_TEMPLATES` bypass ([#4691](https://github.com/agentgateway/agentgateway/pull/4691)); CRD descriptions −7.5% raw for the Flux 1 MiB Secret limit ([#4618](https://github.com/agentgateway/agentgateway/pull/4618)); server-side API-key generation ([#4558](https://github.com/agentgateway/agentgateway/pull/4558)); Messages↔Completions via the IR ([#4642](https://github.com/agentgateway/agentgateway/pull/4642)).

## Merged PRs by repo

| Repo | PR | Title | Author | Merged |
| --- | --- | --- | --- | --- |
| agentgateway | [#3350](https://github.com/agentgateway/agentgateway/pull/3350) | limit in-flight per CEL key | ehfd | 12-04 |
| agentgateway | [#3325](https://github.com/agentgateway/agentgateway/pull/3325) | federated trust domains, SPIFFE | jaellio | 12-03 |
| agentgateway | [#4677](https://github.com/agentgateway/agentgateway/pull/4677) | tls: opt-in MLKEM1024 | howardjohn | 12-04 |
| agentgateway | [#4612](https://github.com/agentgateway/agentgateway/pull/4612) | vertex: JSON-schema parameters | howardjohn | 12-04 |
| agentgateway | [#4330](https://github.com/agentgateway/agentgateway/pull/4330) | Bedrock Claude disabled thinking | Quentin-M | 12-04 |
| agentgateway | [#4600](https://github.com/agentgateway/agentgateway/pull/4600) | per-category guardrail thresholds | dongjiang1989 | 12-04 |
| agentgateway | [#4524](https://github.com/agentgateway/agentgateway/pull/4524) | skip guardrails on blank text | mautini | 12-04 |
| agentgateway | [#4284](https://github.com/agentgateway/agentgateway/pull/4284) | budget keyed to id, not hash | GiacomoSpiotta | 12-04 |
| agentgateway | [#4667](https://github.com/agentgateway/agentgateway/pull/4667) | linger on close, HTTP/1 body | howardjohn | 12-04 |
| agentgateway | [#4525](https://github.com/agentgateway/agentgateway/pull/4525) | egress client certificates | Stevenjin8 | 12-05 |
| website | [1688](https://github.com/agentgateway/website/pull/1688) +[1689](https://github.com/agentgateway/website/pull/1689) +[1691](https://github.com/agentgateway/website/pull/1691) | PQ TLS blog and follow-ups | sebbycorp | 12-03 |
| website | [1698](https://github.com/agentgateway/website/pull/1698) +[1700](https://github.com/agentgateway/website/pull/1700) | blog: MCP tasks and skills | sebbycorp | 12-04 |
| website | [1668](https://github.com/agentgateway/website/pull/1668) +[1695](https://github.com/agentgateway/website/pull/1695) +[1539](https://github.com/agentgateway/website/pull/1539) | Inspector 2.x, PQ docs, archived docs | artberger, kristin-kronstain-brown | 12-03→04 |

`+~40 more`: [agentgateway merged](https://github.com/agentgateway/agentgateway/pulls?q=is%3Apr+is%3Amerged+merged%3A%3E%3D2026-12-03T06%3A00%3A00Z) · [website merged](https://github.com/agentgateway/website/pulls?q=is%3Apr+is%3Amerged+merged%3A%3E%3D2026-12-03T06%3A00%3A00Z) — incl. Bedrock local `count_tokens` [#4311](https://github.com/agentgateway/agentgateway/pull/4311), LiteLLM `model_group_alias` [#3055](https://github.com/agentgateway/agentgateway/pull/3055), ClusterTrustBundle CA refs [#4656](https://github.com/agentgateway/agentgateway/pull/4656), `DeploymentFailed` status [#4494](https://github.com/agentgateway/agentgateway/pull/4494).

## Watch list

| Item | Why |
| --- | --- |
| [#4716](https://github.com/agentgateway/agentgateway/pull/4716) · [#4712](https://github.com/agentgateway/agentgateway/pull/4712) · [#4709](https://github.com/agentgateway/agentgateway/pull/4709) | Open API/control-plane: `oauthTokenExchange` actor token from file/Secret; MCP selector honouring reference grants; bounded delegated route→gateway resolution. |
| [#4679](https://github.com/agentgateway/agentgateway/pull/4679) · [#4714](https://github.com/agentgateway/agentgateway/pull/4714) | Cache upstream `tools/list`; audit when a guardrail *tries* to mask a stream — both shift observable behaviour. |
| [#4603](https://github.com/agentgateway/agentgateway/pull/4603) · [#4622](https://github.com/agentgateway/agentgateway/pull/4622) · [#4690](https://github.com/agentgateway/agentgateway/pull/4690) · [#4704](https://github.com/agentgateway/agentgateway/pull/4704) | Conversion roadmap (Completions→Responses, `web_search_options`, Messages tool filtering, Completions↔Messages IR) — changes fidelity claims. |
| [#2276](https://github.com/agentgateway/agentgateway/pull/2276) | HTTP Message Signatures (RFC 9421) verification for agent auth — demo-worthy if merged. |
| [#4590](https://github.com/agentgateway/agentgateway/pull/4590) · [#4413](https://github.com/agentgateway/agentgateway/pull/4413) · [#4415](https://github.com/agentgateway/agentgateway/pull/4415) | LiteLLM importer filling in (Vertex creds, inbound keys, budgets) — migration pitch. |
| CRD + docs drift | [#4600](https://github.com/agentgateway/agentgateway/pull/4600) · [#4618](https://github.com/agentgateway/agentgateway/pull/4618) · [#4677](https://github.com/agentgateway/agentgateway/pull/4677) changed proto + CRD schema; reference-docs (main) [#1701](https://github.com/agentgateway/website/pull/1701) still open — install the current CRD on omni-viper before quoting fields. |

# agentgateway-updates - 2026-12-12

**LLM "IR unification" landed — Chat Completions ↔ Responses, buffered Bedrock and buffered Vertex Gemini now all translate through the typed IR ([#4810][p4810]); Databricks is a native provider ([#4860][p4860]); Vertex Anthropic prompt-cache misses fixed ([#4386][p4386]). No release — still v1.8.1; 83 PRs merged 12-10→12-12.**

_Window: since the [12-10 digest](https://github.com/sebbycorp/agent-summary/blob/main/reports/agentgateway-updates/2026/2026-12-10.md), merged ≥ 12-10 UTC. `benchmarks`/`community` quiet; most `website` PRs are the automated docs tracker._

## Releases

**None in window.** [v1.8.1][r181] latest stable (12-01, unchanged), then [v1.8.0][r180] (12-01), [v1.7.0][r170] (10-27); latest pre-release still [v1.7.0-rc.1][r17rc] (10-26) — no 1.9 RC. Everything below is `main`-only: demo off `main`/`latest-dev`, not v1.8.1.

## Highlights

- **One IR for every LLM pair** — [#4810][p4810] Chat Completions + Responses, both hand-written `openai_compat` translators deleted; [#4811][p4811] new Vertex `generateContent` writer/reader; [#4812][p4812] Responses clients reach Messages-only providers, attachments were base64 whatever the type (only PDFs valid), buffered Anthropic errors all claimed `invalid_request_error`; [#4813][p4813] buffered Bedrock Converse — **behaviour change**: a mid-conversation system/developer message becomes `<system-reminder>` text in the user turn for every client, and Responses `safety_identifier` → Anthropic `metadata.user_id`. Biggest regression-test surface this cycle; cleaner cross-API demos.
- **Vertex prompt caching missed ~half its reads** — [#4386][p4386]: Vertex is key-order sensitive, so `tools`, `system`, `messages` are serialized last in that order; reporter measured 74% → 92% cached input tokens, no full misses. Best cost story this week.
- **Databricks first-class** — provider [#4860][p4860], catalog [#4869][p4869], default scope off legacy `all-apis` [#4876][p4876], OAuth + inline/file/env picker [#4865][p4865].
- **Federated auth** — `oauthClientCredentials` backend auth [#4861][p4861]; OIDC `private_key_jwt` through local config, xDS and the `AgentgatewayPolicy` CRD [#4827][p4827]; CEL `jwtSign` claims with fail-closed `requiredClaims` [#4776][p4776].
- **Security/hardening** — Helm proxy chart escapes user input and validates rendered objects pre-apply [#4853][p4853]; zstd/Brotli decoder windows bounded (decompression-DoS class) [#4855][p4855]; file-based GCP `external_account` rejected [#4843][p4843]; yanked `ecdsa` 0.17.0 replaced, P-521 sign/verify bug [#4849][p4849]; `klauspost/compress` 1.20.2, GHSA-fpmh-frq8-7rj8 [#4850][p4850]; UI `dompurify` 3.5.0, CVE-2026-144292/140391 [#4824][p4824]; config writes authorized before `If-None-Match` — no 409-vs-403 existence oracle [#4841][p4841].
- **API/CRD** — crdgen adds min/max and `resource.Quantity` validation [#4859][p4859]; **legacy AI backends soft-deprecated** [#4840][p4840]; `Attached` on partially valid policies [#4804][p4804]; ext_authz sends all repeated-header values [#4854][p4854]; `rawPredict` prefers the path model [#4857][p4857].
- **Admin UI / docs** — model onboarding [#4806][p4806], routing preview [#4851][p4851], multi-round MCP playground [#4833][p4833], Monaco lazy-load 1736→895 KB gzip [#4765][p4765]; Windows install tab [#1774][w1774], 49 trace span attributes [#1773][w1773], Codex MCP guides [#1710][w1710], docs-assistant browser pass [#1767][w1767].

## Merged PRs by repo

| Repo | PR | Title | Author | Merged |
| --- | --- | --- | --- | --- |
| agentgateway | [#4810][p4810] | llm: translate Chat Completions and Responses via the IR | markuskobler | 12-10 |
| agentgateway | [#4813][p4813] | llm-ir: buffered Bedrock traffic through the IR | markuskobler | 12-12 |
| agentgateway | [#4812][p4812] | llm-ir: buffered Responses → Messages providers | markuskobler | 12-12 |
| agentgateway | [#4811][p4811] | Chat Completions + buffered Vertex Gemini via IR | markuskobler | 12-10 |
| agentgateway | [#4386][p4386] | fix(vertex): key order so prompt cache reads hit | nklmilojevic | 12-10 |
| agentgateway | [#4860][p4860] | llm: add databricks as a native provider | howardjohn | 12-11 |
| agentgateway | [#4861][p4861] | auth: oauthClientCredentials backend auth | howardjohn | 12-11 |
| agentgateway | [#4827][p4827] | oidc: private_key_jwt client authentication | howardjohn | 12-11 |
| agentgateway | [#4776][p4776] | auth: CEL expressions for jwtSign claim values | dongjiang1989 | 12-10 |
| agentgateway | [#4853][p4853] | deployer: harden proxy chart rendering | howardjohn | 12-11 |
| agentgateway | [#4855][p4855] | compression: bound decoder window sizes | howardjohn | 12-11 |
| agentgateway | [#4859][p4859] | api: tighten CRD integer and quantity validation | howardjohn | 12-11 |
| agentgateway | [#4840][p4840] | api: soft-deprecate the legacy AI backends | howardjohn | 12-11 |
| agentgateway | [#4843][p4843] | gcp: reject file based external_account | howardjohn | 12-11 |
| agentgateway | [#4849][p4849] | deps: ecdsa 0.17.1 (0.17.0 yanked, P-521 bug) | AlecGoncharow | 12-11 |
| agentgateway | [#4824][p4824] | fix(ui): bump dompurify to 3.5.0 (2 CVEs) | Charlesthebird | 12-10 |
| agentgateway | [#4765][p4765] | ui: lazy-load Monaco (1736→895 KB) | cjlg-soloio | 12-10 |
| agentgateway | [#4856][p4856] | controller: retry/CORS policies without Gateway API fields | howardjohn | 12-11 |
| website | [#1774][w1774] | docs: Windows tab on standalone binary install | sebbycorp | 12-10 |
| website | [#1773][w1773] | Add 49 new trace span attributes | github-actions | 12-10 |

+63 more — mostly CI/conformance speedups, model-catalog refreshes, admin-UI polish and ~16 automated docs PRs: [agentgateway][agsearch], [website][wsearch].

## Watch list

| Item | Why |
| --- | --- |
| [#4840][p4840] | Legacy AI backends soft-deprecated — move demo configs to `AgentgatewayModel`/`AgentgatewayBackend` before this hardens. |
| [#4813][p4813] | Late system/developer turns become `<system-reminder>` user text on Bedrock for all clients; 5 Bedrock goldens changed on purpose. |
| [#4810][p4810] | Hand-written translators deleted — re-test Responses→OpenAI-compat, Responses→Anthropic, Chat Completions→Vertex, custom tools, `tool_choice`. |
| [#4386][p4386] | Confirm `gen_ai.usage.cache_read.input_tokens` on a Vertex Claude route on omni-viper — the cost proof for the LLM demo. |
| [#4859][p4859] | Tighter CRD schemas can reject previously-applied manifests; re-apply AgentgatewayParameters/env manifests after the CRD refresh. |
| [#4853][p4853] | Render validation + `checksum/config` ⇒ every Gateway rolls once on upgrade; watch for rejected custom annotations/labels. |
| [#4771][p4771] | (12-10 carryover) Standalone UI still needs `ADMIN_UI_ENABLED` or `ui.gateways`; verify before a live demo. |
| No release since [v1.8.1][r181] | 11 days of `main`-only work (IR, Databricks, Vertex cache, hardening) — build from `main`. |

[p4386]: https://github.com/agentgateway/agentgateway/pull/4386
[p4765]: https://github.com/agentgateway/agentgateway/pull/4765
[p4771]: https://github.com/agentgateway/agentgateway/pull/4771
[p4776]: https://github.com/agentgateway/agentgateway/pull/4776
[p4804]: https://github.com/agentgateway/agentgateway/pull/4804
[p4806]: https://github.com/agentgateway/agentgateway/pull/4806
[p4810]: https://github.com/agentgateway/agentgateway/pull/4810
[p4811]: https://github.com/agentgateway/agentgateway/pull/4811
[p4812]: https://github.com/agentgateway/agentgateway/pull/4812
[p4813]: https://github.com/agentgateway/agentgateway/pull/4813
[p4824]: https://github.com/agentgateway/agentgateway/pull/4824
[p4827]: https://github.com/agentgateway/agentgateway/pull/4827
[p4833]: https://github.com/agentgateway/agentgateway/pull/4833
[p4840]: https://github.com/agentgateway/agentgateway/pull/4840
[p4841]: https://github.com/agentgateway/agentgateway/pull/4841
[p4843]: https://github.com/agentgateway/agentgateway/pull/4843
[p4849]: https://github.com/agentgateway/agentgateway/pull/4849
[p4850]: https://github.com/agentgateway/agentgateway/pull/4850
[p4851]: https://github.com/agentgateway/agentgateway/pull/4851
[p4853]: https://github.com/agentgateway/agentgateway/pull/4853
[p4854]: https://github.com/agentgateway/agentgateway/pull/4854
[p4855]: https://github.com/agentgateway/agentgateway/pull/4855
[p4856]: https://github.com/agentgateway/agentgateway/pull/4856
[p4857]: https://github.com/agentgateway/agentgateway/pull/4857
[p4859]: https://github.com/agentgateway/agentgateway/pull/4859
[p4860]: https://github.com/agentgateway/agentgateway/pull/4860
[p4861]: https://github.com/agentgateway/agentgateway/pull/4861
[p4865]: https://github.com/agentgateway/agentgateway/pull/4865
[p4869]: https://github.com/agentgateway/agentgateway/pull/4869
[p4876]: https://github.com/agentgateway/agentgateway/pull/4876
[w1710]: https://github.com/agentgateway/website/pull/1710
[w1767]: https://github.com/agentgateway/website/pull/1767
[w1773]: https://github.com/agentgateway/website/pull/1773
[w1774]: https://github.com/agentgateway/website/pull/1774
[r181]: https://github.com/agentgateway/agentgateway/releases/tag/v1.8.1
[r180]: https://github.com/agentgateway/agentgateway/releases/tag/v1.8.0
[r170]: https://github.com/agentgateway/agentgateway/releases/tag/v1.7.0
[r17rc]: https://github.com/agentgateway/agentgateway/releases/tag/v1.7.0-rc.1
[agsearch]: https://github.com/agentgateway/agentgateway/pulls?q=is%3Apr+is%3Amerged+merged%3A%3E%3D2026-12-10
[wsearch]: https://github.com/agentgateway/website/pulls?q=is%3Apr+is%3Amerged+merged%3A%3E%3D2026-12-10

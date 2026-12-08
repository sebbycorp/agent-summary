# agentgateway-updates - 2026-12-08

**Performance day upstream: two optimization trains landed back-to-back — [#4744](https://github.com/agentgateway/agentgateway/pull/4744) (+8–13% RPS) then [#4746](https://github.com/agentgateway/agentgateway/pull/4746) (−43% route-match cost at 500 routes) — plus MCP upstream list caching [#4679](https://github.com/agentgateway/agentgateway/pull/4679) and Substrate token-exchange credentials [#4676](https://github.com/agentgateway/agentgateway/pull/4676). 18 PRs merged across 2 repos; no new release — latest stable is still v1.8.1.**

_Window: since the [12-07 digest](https://github.com/sebbycorp/agent-summary/blob/main/reports/agentgateway-updates/2026/2026-12-07.md), merged ≥ 12-07 00:00Z ([org search](https://github.com/search?q=org%3Aagentgateway+is%3Apr+is%3Amerged+merged%3A%3E%3D2026-12-07&type=pullrequests)). `agentgateway` `main` moved from `1511b6f` to `cf3e023` ([deps: bump istio #4739](https://github.com/agentgateway/agentgateway/commit/cf3e0232bb75fbb7373667320c59c0f9a56ff754)); `website` pushed 12-08; `community`/`benchmarks` quiet._

## Releases

**None published in the window.**

| Repo | Tag | Date | Notes |
| --- | --- | --- | --- |
| agentgateway | [v1.8.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.8.1) latest stable | 12-01 | unchanged — every item below is `main`-only |
| agentgateway | [v1.8.0](https://github.com/agentgateway/agentgateway/releases/tag/v1.8.0) | 12-01 | contents summarised in the [12-07 digest](https://github.com/sebbycorp/agent-summary/blob/main/reports/agentgateway-updates/2026/2026-12-07.md) |
| agentgateway | [v1.7.0](https://github.com/agentgateway/agentgateway/releases/tag/v1.7.0) | 10-27 | previous stable |
| agentgateway | [v1.7.0-rc.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.7.0-rc.1) latest pre-release | 10-26 | no 1.8.x/1.9 RC cut — newest RC is 6 weeks stale |

`website`/`benchmarks`/`community` publish no GitHub releases — cite `latest` doc URLs only.

## Highlights

- **Route-heavy demos just got cheaper** — [#4746](https://github.com/agentgateway/agentgateway/pull/4746) (merged 12-08 00:05Z, `686dd6a`) stores the `Arc<Route>` in each route match instead of resolving a second map: **342k → 194k instructions (−43%), 74k → 110k RPS at 500 routes**; also evaluates the access-log filter *before* building log fields (−9.2% when logging is filtered out) and hashes GenAI/HTTP metric label sets once (`EncodeArc`, `Prehashed<T>`). Cite these numbers in perf conversations — they are measured, in-tree, and unreleased.
- **Baseline request path −8–13%** — [#4744](https://github.com/agentgateway/agentgateway/pull/4744) (merged 12-07 21:10Z, `8e49595`): skip `Cookie` parsing when no reserved cookie prefix is present (−5.3%, biggest single win), skip query-string parsing for routes without query matchers, clone headers only for upgrades, `Arc`-only `Client` clones. **Behavior change to test:** a `Cookie` header with no reserved cookies is now forwarded byte-for-byte; multiple `Cookie` headers are no longer merged into one.
- **MCP list caching** — [#4679](https://github.com/agentgateway/agentgateway/pull/4679) (12-07 19:06Z, `72fd3d2`): tools/prompts/resources/templates/skills list pages cached per target keyed by method+cursor, ahead of gateway policies. Server-marked public pages with positive `ttlMs` are shared globally; everything else only when the target sets `listCache` (new on `AgentgatewayBackend` MCP targets and standalone config); `list_changed` invalidates, `input_required` never cached. Kills the "every MCP client re-lists on every call" amplification in multi-server demos.
- **Substrate token exchange** — [#4676](https://github.com/agentgateway/agentgateway/pull/4676) (12-07 22:47Z, `722c4f1`) implements the AgentGateway side of agent-substrate/substrate#3334: final `CredentialHeader.token_exchange` contract, actor JWT subjects, repeated RFC 8693 parameters, endpoint-aware caching, policy-supplied token endpoints via the dynamic outbound path (SSRF protection retained), token endpoints trusted on system roots rather than the actor's backend.
- **Substrate crypto/contract drift closed** — P-384 keys for substrate [#4742](https://github.com/agentgateway/agentgateway/pull/4742) and API sync [#4745](https://github.com/agentgateway/agentgateway/pull/4745) (both 12-07, `2ccb7de`/`101c052`).
- **Config-propagation reliability** — [#4673](https://github.com/agentgateway/agentgateway/pull/4673) gives the xDS server istiod-style defaults: 30s/10s keepalives plus 30m max connection age (10s grace), tunable via `KGW_XDS_*`. Fixes "one stuck client holds a push slot → nobody gets config until controller restart".
- **LLM translation correctness** — [#4690](https://github.com/agentgateway/agentgateway/pull/4690) (label `LLM`): a Messages client now receives only tool calls whose arguments are a JSON object (Chat Completions encodes them as a string), including dropping token-limit-truncated calls; telemetry is captured from the raw provider reply pre-translation so a truncated reply still reports `max_tokens`.
- **Cost governance hook** — [#4557](https://github.com/agentgateway/agentgateway/pull/4557) exposes `llm.costStatus` (`exact`/`unpriced`/`missing`/`noCatalog`) to CEL and access logs → policies like "deny if no price data, allow if intentionally unpriced". New demo surface for budget/guardrail pitches.
- **MCP authorization tightening** — [#4712](https://github.com/agentgateway/agentgateway/pull/4712): the MCP selector now respects `ReferenceGrant` — cross-namespace MCP target selection no longer works without one.
- **Supply-chain/security refresh** — [#4735](https://github.com/agentgateway/agentgateway/pull/4735) bumps the cargo-weekly group (13 crates), notably `hickory-resolver` 0.26.3→0.26.4 (ships DNSSEC validation-bypass fixes GHSA-qgw4-m8xx-p695 / GHSA-r22c-jv85-9pj3 and more) and `jsonwebtoken` 11→12 (rejects empty HMAC keys, unknown critical extensions); plus istio bump [#4739](https://github.com/agentgateway/agentgateway/pull/4739).
- **Test hygiene win** — [#4731](https://github.com/agentgateway/agentgateway/pull/4731) extends `goleak.VerifyTestMain` to the remaining 25 controller packages and fixes real leaks (never-shut-down `nack.Publisher` event broadcaster, 24 nil stop channels); [#4726](https://github.com/agentgateway/agentgateway/pull/4726) skips the ClusterTrustBundle JWKS e2e on clusters < 1.37.
- **Model catalog refreshed** — [#4718](https://github.com/agentgateway/agentgateway/pull/4718): adds Qwen4 35B-A3B, TwelveLabs Pegasus 1.5, LiquidAI LFM3-1.7B, GLM-5.4, Fireworks GLM-5.3-Flash-US; corrects Grok 4.7 context (500k → 524288) and many rates — check any cost-routing slide against it.
- **New demo-ready security article** — [#1713](https://github.com/agentgateway/website/pull/1713) (christian-posta, 12-07): putting agentgateway in front of AWS IAM Credential Broker so the agent never holds the OAuth token/API key; two working patterns (session-tagged ABAC; agent signs, gateway sends via private VPC endpoint), config from `christian-posta/aws-credential-broker-agw`.
- **Reference docs re-generated for `main`** — [#1751](https://github.com/agentgateway/website/pull/1751) (12-08): API reference/kubespec widgets, both Helm charts, control+data-plane metrics and `agctl` reference. Note [#1701](https://github.com/agentgateway/website/pull/1701) merged 12-07 and was covered in the previous digest.

## Merged PRs by repo

| Repo | PR | Title | Author | Merged |
| --- | --- | --- | --- | --- |
| agentgateway | [#4746](https://github.com/agentgateway/agentgateway/pull/4746) | More performance optimizations | howardjohn | 12-08 |
| agentgateway | [#4739](https://github.com/agentgateway/agentgateway/pull/4739) | deps: bump istio | markuskobler | 12-08 |
| agentgateway | [#4676](https://github.com/agentgateway/agentgateway/pull/4676) | substrate: support token exchange credentials | keithmattix | 12-07 |
| agentgateway | [#4745](https://github.com/agentgateway/agentgateway/pull/4745) | Substrate API changes | Stevenjin8 | 12-07 |
| agentgateway | [#4742](https://github.com/agentgateway/agentgateway/pull/4742) | Use P384 keys for substrate | Stevenjin8 | 12-07 |
| agentgateway | [#4744](https://github.com/agentgateway/agentgateway/pull/4744) | Low hanging data plane performance optimizations | howardjohn | 12-07 |
| agentgateway | [#4679](https://github.com/agentgateway/agentgateway/pull/4679) | mcp: cache upstream list responses | howardjohn | 12-07 |
| agentgateway | [#4557](https://github.com/agentgateway/agentgateway/pull/4557) | feat(llm): expose cost catalog lookup status as llm.costStatus | jamesilse | 12-07 |
| agentgateway | [#4690](https://github.com/agentgateway/agentgateway/pull/4690) | llm: send a Messages client only tool calls it can run from Chat Completions | markuskobler | 12-07 |
| agentgateway | [#4712](https://github.com/agentgateway/agentgateway/pull/4712) | mcp selector: respect reference grant | howardjohn | 12-07 |
| agentgateway | [#4673](https://github.com/agentgateway/agentgateway/pull/4673) | xds: add keepalives and max connection age to the xDS server | ymesika | 12-07 |
| agentgateway | [#4731](https://github.com/agentgateway/agentgateway/pull/4731) | fix(leak): extend goleak to remaining controller packages, fix leaks | dongjiang1989 | 12-07 |
| agentgateway | [#4735](https://github.com/agentgateway/agentgateway/pull/4735) | build(deps): bump the cargo-weekly group with 13 updates | dependabot[bot] | 12-07 |
| agentgateway | [#4718](https://github.com/agentgateway/agentgateway/pull/4718) | Update model catalog | github-actions[bot] | 12-07 |
| agentgateway | [#4726](https://github.com/agentgateway/agentgateway/pull/4726) | test(e2e): skip ClusterTrustBundle JWKS test when API is not served | ymesika | 12-07 |
| website | [#1751](https://github.com/agentgateway/website/pull/1751) | [Automated] Update reference docs (main) | github-actions[bot] | 12-08 |
| website | [#1713](https://github.com/agentgateway/website/pull/1713) | Add blog: AWS IAM Credential Broker, without giving an agent the keys | christian-posta | 12-07 |
| website | [#1701](https://github.com/agentgateway/website/pull/1701) | [Automated] Update reference docs (main) | github-actions[bot] | 12-07 (covered 12-07) |

Total in window: 18 org-wide — [agentgateway search](https://github.com/agentgateway/agentgateway/pulls?q=is%3Apr+is%3Amerged+merged%3A%3E%3D2026-12-07T00%3A00%3A00Z) (15), [website search](https://github.com/agentgateway/website/pulls?q=is%3Apr+is%3Amerged+merged%3A%3E%3D2026-12-07T00%3A00%3A00Z) (3).

## Watch list

| Item | Why |
| --- | --- |
| [#4734](https://github.com/agentgateway/agentgateway/pull/4734) | CRD/xDS/Rust change: `accessLog.otlp.retry.{maxRetries,initialDelay,maxDelay}`, `timeout`, `maxQueueSize` (HTTP + gRPC, fixes #4730 — records drop after ~1s of collector outage). Open, `mergeable_state: dirty`, reviews requested from markuskobler/howardjohn. Answer to "can it be our audit log?" until this merges. |
| [#4732](https://github.com/agentgateway/agentgateway/pull/4732) | CRD change: `AgentgatewayModel.spec.custom` switches to `CustomProvider` so a custom provider can name the real upstream model (concrete models behind a `virtualModel` currently send the synthetic match name, e.g. `qwen--a`, upstream). Open, `mergeable_state: blocked`. Test virtual-model → custom-provider on omni-viper. |
| [#4721](https://github.com/agentgateway/agentgateway/pull/4721) | Substrate per-connection worker SPIFFE SAN verification on backend TLS — active 12-08; affects worker identity binding, session resumption and pool partitioning. |
| [#4741](https://github.com/agentgateway/agentgateway/pull/4741) | fix(mcp): skip targets that don't support a list method in multiplex mode (community, a5r0n, 12-08) — pairs with the new list cache; test a mixed MCP target pool. |
| [#4756](https://github.com/agentgateway/agentgateway/pull/4756) | Draft: telemetry fail live-check on new semconv violations (krisztianfekete, 12-08) — expect metric attribute naming churn in coming weeks. |
| [website #1752](https://github.com/agentgateway/website/pull/1752) | Chatbot browser proof via Cloudflare Turnstile (off until a site key is set) — could gate the public demo chatbot. |
| Release cadence | No RC cut since [v1.7.0-rc.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.7.0-rc.1) (10-26); everything above is `main`-only — say "lands with 1.9" and keep customer installs on [v1.8.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.8.1). |
| Docs backlog | ~40 open auto-generated draft-docs PRs ([#1702](https://github.com/agentgateway/website/pull/1702)–[#1749](https://github.com/agentgateway/website/pull/1749)) plus [#1709](https://github.com/agentgateway/website/pull/1709) release notes from the PR tracker — a new CRD field is usually undocumented in `latest` until those merge; verify before quoting fields on stage. |

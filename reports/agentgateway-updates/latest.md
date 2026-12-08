# agentgateway-updates - 2026-12-08

**Performance day upstream: two optimization trains landed back-to-back — [#4744](https://github.com/agentgateway/agentgateway/pull/4744) (+8–13% RPS) then [#4746](https://github.com/agentgateway/agentgateway/pull/4746) (−43% route-match cost at 500 routes) — plus MCP upstream list caching [#4679](https://github.com/agentgateway/agentgateway/pull/4679) and Substrate token exchange [#4676](https://github.com/agentgateway/agentgateway/pull/4676). 18 PRs merged across 2 repos; no new release — latest stable still v1.8.1.**

_Window: since the [12-07 digest](https://github.com/sebbycorp/agent-summary/blob/main/reports/agentgateway-updates/2026/2026-12-07.md), merged ≥ 12-07 ([org search](https://github.com/search?q=org%3Aagentgateway+is%3Apr+is%3Amerged+merged%3A%3E%3D2026-12-07&type=pullrequests)). `agentgateway` `main` moved `1511b6f` → `cf3e023` ([#4739](https://github.com/agentgateway/agentgateway/commit/cf3e0232bb75fbb7373667320c59c0f9a56ff754)); `community`/`benchmarks` quiet._

## Releases

**None published in the window.** Current: [v1.8.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.8.1) latest stable (12-01, unchanged — everything below is `main`-only), [v1.8.0](https://github.com/agentgateway/agentgateway/releases/tag/v1.8.0) (12-01), [v1.7.0](https://github.com/agentgateway/agentgateway/releases/tag/v1.7.0) (10-27), [v1.7.0-rc.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.7.0-rc.1) latest pre-release (10-26 — no 1.8.x/1.9 RC cut; newest RC 6 weeks stale). `website`/`benchmarks`/`community` publish no releases.

## Highlights

- **Route-heavy demos just got cheaper** — [#4746](https://github.com/agentgateway/agentgateway/pull/4746) (12-08, `686dd6a`) holds the `Arc<Route>` in each route match instead of a second map lookup: **342k → 194k instructions (−43%), 74k → 110k RPS at 500 routes**; also evaluates the access-log filter *before* building log fields (−9.2% when filtered out) and hashes GenAI/HTTP metric labels once (`EncodeArc`, `Prehashed<T>`). Measured, in-tree, unreleased numbers you can quote.
- **Baseline request path −8–13%** — [#4744](https://github.com/agentgateway/agentgateway/pull/4744) (12-07, `8e49595`): skip `Cookie` parsing when no reserved cookie prefix is present (−5.3%, biggest win), skip query parsing for routes without query matchers, clone headers only for upgrades, `Arc`-only `Client` clones. **Behavior change to test:** a `Cookie` header with no reserved cookies is now forwarded byte-for-byte; multiple `Cookie` headers are no longer merged.
- **MCP list caching** — [#4679](https://github.com/agentgateway/agentgateway/pull/4679) (12-07, `72fd3d2`): tools/prompts/resources/templates/skills pages cached per target by method+cursor, ahead of policies. Public pages with positive `ttlMs` shared globally; others only when the target sets new `listCache` (on `AgentgatewayBackend` MCP targets + standalone); `list_changed` invalidates, `input_required` never cached. Fixes the "every MCP client re-lists every call" amplification.
- **Substrate token exchange** — [#4676](https://github.com/agentgateway/agentgateway/pull/4676) (12-07, `722c4f1`): AgentGateway side of agent-substrate/substrate#3334 — final `CredentialHeader.token_exchange` contract, actor JWT subjects, repeated RFC 8693 params, endpoint-aware caching, policy-supplied token endpoints via the dynamic outbound path (SSRF protection kept), token endpoints trusted on system roots not the actor's backend. Plus P-384 keys [#4742](https://github.com/agentgateway/agentgateway/pull/4742) and API sync [#4745](https://github.com/agentgateway/agentgateway/pull/4745).
- **Config-propagation reliability** — [#4673](https://github.com/agentgateway/agentgateway/pull/4673): xDS server gets istiod-style 30s/10s keepalives + 30m max connection age (10s grace), `KGW_XDS_*` tunables. Fixes "one stuck client holds a push slot → nobody gets config until controller restart".
- **LLM translation correctness** — [#4690](https://github.com/agentgateway/agentgateway/pull/4690): a Messages client now gets only tool calls whose arguments are a JSON object (Chat Completions sends a string), dropping token-limit-truncated calls; telemetry taken from the raw provider reply so a truncated reply still reports `max_tokens`.
- **Cost governance hook** — [#4557](https://github.com/agentgateway/agentgateway/pull/4557): `llm.costStatus` (`exact`/`unpriced`/`missing`/`noCatalog`) visible to CEL + access logs → "deny if no price data, allow if intentionally unpriced". New budget/guardrail demo surface.
- **MCP authorization tightening** — [#4712](https://github.com/agentgateway/agentgateway/pull/4712): the MCP selector now respects `ReferenceGrant`; cross-namespace MCP target selection needs one.
- **Supply chain** — [#4735](https://github.com/agentgateway/agentgateway/pull/4735) bumps 13 crates, notably `hickory-resolver` 0.26.3→0.26.4 (DNSSEC validation-bypass fixes GHSA-qgw4-m8xx-p695, GHSA-r22c-jv85-9pj3, +6 advisories) and `jsonwebtoken` 11→12 (rejects empty HMAC keys / unknown critical extensions); istio bump [#4739](https://github.com/agentgateway/agentgateway/pull/4739).
- **Test hygiene** — [#4731](https://github.com/agentgateway/agentgateway/pull/4731) extends `goleak` to the remaining 25 controller packages and fixes real leaks (never-shut-down `nack.Publisher` broadcaster, 24 nil stop channels); [#4726](https://github.com/agentgateway/agentgateway/pull/4726) skips the ClusterTrustBundle JWKS e2e on clusters < 1.37.
- **Model catalog** — [#4718](https://github.com/agentgateway/agentgateway/pull/4718): adds Qwen4 35B-A3B, TwelveLabs Pegasus 1.5, LiquidAI LFM3-1.7B, GLM-5.4, Fireworks GLM-5.3-Flash-US; corrects Grok 4.7 context (500k → 524288) and many rates — re-check cost-routing slides.
- **Website** — new demo-ready security post [#1713](https://github.com/agentgateway/website/pull/1713) (christian-posta): agentgateway in front of AWS IAM Credential Broker so the agent never holds the OAuth token/API key (session-tagged ABAC; or agent signs and the gateway sends via a private VPC endpoint), config from `christian-posta/aws-credential-broker-agw`. Reference docs re-generated from `main` again — [#1751](https://github.com/agentgateway/website/pull/1751) (12-08): API ref/kubespec widgets, both Helm charts, metrics, `agctl`.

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
| agentgateway | [#4690](https://github.com/agentgateway/agentgateway/pull/4690) | llm: send a Messages client only tool calls it can run | markuskobler | 12-07 |
| agentgateway | [#4712](https://github.com/agentgateway/agentgateway/pull/4712) | mcp selector: respect reference grant | howardjohn | 12-07 |
| agentgateway | [#4673](https://github.com/agentgateway/agentgateway/pull/4673) | xds: keepalives and max connection age on the xDS server | ymesika | 12-07 |
| agentgateway | [#4731](https://github.com/agentgateway/agentgateway/pull/4731) | fix(leak): extend goleak to remaining controller packages | dongjiang1989 | 12-07 |
| agentgateway | [#4735](https://github.com/agentgateway/agentgateway/pull/4735) | build(deps): bump the cargo-weekly group with 13 updates | dependabot[bot] | 12-07 |
| agentgateway | [#4726](https://github.com/agentgateway/agentgateway/pull/4726) | test(e2e): skip ClusterTrustBundle JWKS test when API not served | ymesika | 12-07 |
| agentgateway | [#4718](https://github.com/agentgateway/agentgateway/pull/4718) | Update model catalog | github-actions[bot] | 12-07 |
| website | [#1751](https://github.com/agentgateway/website/pull/1751) | [Automated] Update reference docs (main) | github-actions[bot] | 12-08 |
| website | [#1713](https://github.com/agentgateway/website/pull/1713) | Add blog: AWS IAM Credential Broker | christian-posta | 12-07 |

18 merged org-wide; +1: website [#1701](https://github.com/agentgateway/website/pull/1701) (12-07, already covered in the 12-07 digest). Searches: [agentgateway](https://github.com/agentgateway/agentgateway/pulls?q=is%3Apr+is%3Amerged+merged%3A%3E%3D2026-12-07T00%3A00%3A00Z) (15), [website](https://github.com/agentgateway/website/pulls?q=is%3Apr+is%3Amerged+merged%3A%3E%3D2026-12-07T00%3A00%3A00Z) (3).

## Watch list

| Item | Why |
| --- | --- |
| [#4734](https://github.com/agentgateway/agentgateway/pull/4734) | CRD/xDS/Rust change: `accessLog.otlp.retry.{maxRetries,initialDelay,maxDelay}`, `timeout`, `maxQueueSize` (HTTP + gRPC; fixes #4730 — records drop after ~1s of collector outage). Open, `dirty`, reviews requested from markuskobler/howardjohn. Your answer to "can it be our audit log?" until it merges. |
| [#4732](https://github.com/agentgateway/agentgateway/pull/4732) | CRD change: `AgentgatewayModel.spec.custom` → `CustomProvider` so a custom provider can name the real upstream model (concrete models behind a `virtualModel` currently send the synthetic match name, e.g. `qwen--a`, upstream). Open, `blocked`. Test virtual-model → custom-provider on omni-viper. |
| [#4721](https://github.com/agentgateway/agentgateway/pull/4721) | Substrate per-connection worker SPIFFE SAN verification on backend TLS — active 12-08; worker identity binding, session resumption, pool partitioning. |
| [#4741](https://github.com/agentgateway/agentgateway/pull/4741) | fix(mcp): skip targets lacking a list method in multiplex mode (a5r0n, 12-08) — pairs with the new list cache; test a mixed MCP target pool. |
| [#4756](https://github.com/agentgateway/agentgateway/pull/4756) | Draft: telemetry fail live-check on new semconv violations (krisztianfekete, 12-08) — expect metric/attribute naming churn. |
| [website #1752](https://github.com/agentgateway/website/pull/1752) | Chatbot browser proof via Cloudflare Turnstile (off until a site key is set) — could gate the public demo chatbot. |
| Release cadence | No RC since [v1.7.0-rc.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.7.0-rc.1) (10-26); all of the above is `main`-only — say "lands with 1.9", keep installs on [v1.8.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.8.1). |
| Docs backlog | ~40 open auto-generated draft-docs PRs ([#1702](https://github.com/agentgateway/website/pull/1702)–[#1749](https://github.com/agentgateway/website/pull/1749)) plus [#1709](https://github.com/agentgateway/website/pull/1709) — a new CRD field is usually undocumented in `latest` until those merge; verify before quoting fields on stage. |

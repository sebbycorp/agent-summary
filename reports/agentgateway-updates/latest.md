# agentgateway-updates - 2026-12-08

**Performance day upstream: two optimization trains merged back-to-back — [4744](https://github.com/agentgateway/agentgateway/pull/4744) (+8–13% RPS) then [4746](https://github.com/agentgateway/agentgateway/pull/4746) (−43% route-match cost at 500 routes) — plus MCP list caching [4679](https://github.com/agentgateway/agentgateway/pull/4679) and Substrate token exchange [4676](https://github.com/agentgateway/agentgateway/pull/4676). 18 PRs merged across 2 repos; no new release — latest stable still v1.8.1.**

_Window: since the [12-07 digest](https://github.com/sebbycorp/agent-summary/blob/main/reports/agentgateway-updates/2026/2026-12-07.md), merged ≥ 12-07; `main` `1511b6f` → [`cf3e023`](https://github.com/agentgateway/agentgateway/commit/cf3e0232bb75fbb7373667320c59c0f9a56ff754); `community`/`benchmarks` quiet._

## Releases

**None in window.** [v1.8.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.8.1) latest stable (12-01, unchanged — all below is `main`-only), [v1.8.0](https://github.com/agentgateway/agentgateway/releases/tag/v1.8.0) (12-01), [v1.7.0](https://github.com/agentgateway/agentgateway/releases/tag/v1.7.0) (10-27), [v1.7.0-rc.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.7.0-rc.1) latest pre-release (10-26; no 1.9 RC yet). Other repos publish no releases.

## Highlights

- **Route-heavy demos got cheaper** — [4746](https://github.com/agentgateway/agentgateway/pull/4746) (`686dd6a`, 12-08) stores the `Arc<Route>` per route match (no second map lookup): **342k → 194k instructions (−43%), 74k → 110k RPS at 500 routes**; the access-log filter runs *before* log fields are built (−9.2% when filtered).
- **Baseline path −8–13%** — [4744](https://github.com/agentgateway/agentgateway/pull/4744) (`8e49595`): skip `Cookie` parsing when no reserved cookie prefix is present (−5.3%), skip query parsing when no route matches on query; headers cloned only for upgrades. **Test the behavior change:** a `Cookie` header with no reserved cookies now forwards byte-for-byte; multiple are no longer merged.
- **MCP list caching** — [4679](https://github.com/agentgateway/agentgateway/pull/4679) (`72fd3d2`): tools/prompts/resources/templates/skills pages cached per target by method+cursor ahead of policies; public pages with `ttlMs` shared globally, others only via new `listCache` on `AgentgatewayBackend` MCP targets; `list_changed` invalidates, `input_required` never cached.
- **Substrate token exchange** — [4676](https://github.com/agentgateway/agentgateway/pull/4676) (`722c4f1`): AgentGateway side of substrate#3334: `CredentialHeader.token_exchange`, actor JWT subjects, RFC 8693 params, endpoint-aware caching, policy token endpoints via the dynamic outbound path (SSRF kept), trusted on system roots. Plus P-384 keys [4742](https://github.com/agentgateway/agentgateway/pull/4742), API sync [4745](https://github.com/agentgateway/agentgateway/pull/4745).
- **Config propagation** — [4673](https://github.com/agentgateway/agentgateway/pull/4673): xDS server gets 30s/10s keepalives + 30m max connection age (`KGW_XDS_*`); fixes a stuck client holding a push slot until controller restart.
- **LLM correctness + policy hooks** — Messages clients get only tool calls whose arguments are a JSON object (truncated dropped); telemetry from the raw provider reply ([4690](https://github.com/agentgateway/agentgateway/pull/4690)); `llm.costStatus` exposed to CEL/access logs ([4557](https://github.com/agentgateway/agentgateway/pull/4557)); the MCP selector now respects `ReferenceGrant` ([4712](https://github.com/agentgateway/agentgateway/pull/4712)).
- **Supply chain + hygiene** — [4735](https://github.com/agentgateway/agentgateway/pull/4735): `hickory-resolver` 0.26.4 (DNSSEC validation-bypass fixes, incl. GHSA-qgw4-m8xx-p695) and `jsonwebtoken` 11→12 (empty HMAC keys rejected); istio bump [4739](https://github.com/agentgateway/agentgateway/pull/4739); goleak extended, real leaks fixed ([4731](https://github.com/agentgateway/agentgateway/pull/4731)); catalog adds Qwen4/Pegasus 1.5/LFM3/GLM-5.4, fixes Grok 4.7 context ([4718](https://github.com/agentgateway/agentgateway/pull/4718)).
- **Website** — [1713](https://github.com/agentgateway/website/pull/1713): agentgateway in front of AWS IAM Credential Broker so the agent never holds the OAuth token/API key (demo-ready); reference docs regenerated from `main` ([1751](https://github.com/agentgateway/website/pull/1751)).

## Merged PRs by repo

| Repo | PR | Title | Author | Merged |
| --- | --- | --- | --- | --- |
| agentgateway | [4746](https://github.com/agentgateway/agentgateway/pull/4746) | More performance optimizations | howardjohn | 12-08 |
| agentgateway | [4739](https://github.com/agentgateway/agentgateway/pull/4739) | deps: bump istio | markuskobler | 12-08 |
| agentgateway | [4676](https://github.com/agentgateway/agentgateway/pull/4676) | substrate: token exchange credentials | keithmattix | 12-07 |
| agentgateway | [4744](https://github.com/agentgateway/agentgateway/pull/4744) | Low hanging data plane perf optimizations | howardjohn | 12-07 |
| agentgateway | [4679](https://github.com/agentgateway/agentgateway/pull/4679) | mcp: cache upstream list responses | howardjohn | 12-07 |
| agentgateway | [4557](https://github.com/agentgateway/agentgateway/pull/4557) | feat(llm): expose llm.costStatus | jamesilse | 12-07 |
| agentgateway | [4690](https://github.com/agentgateway/agentgateway/pull/4690) | llm: only runnable tool calls to Messages | markuskobler | 12-07 |
| agentgateway | [4712](https://github.com/agentgateway/agentgateway/pull/4712) | mcp selector: respect reference grant | howardjohn | 12-07 |
| agentgateway | [4673](https://github.com/agentgateway/agentgateway/pull/4673) | xds: keepalives + max connection age | ymesika | 12-07 |
| agentgateway | [4742](https://github.com/agentgateway/agentgateway/pull/4742) | P384 keys for substrate (with [4745](https://github.com/agentgateway/agentgateway/pull/4745)) | Stevenjin8 | 12-07 |
| website | [1751](https://github.com/agentgateway/website/pull/1751) | Update reference docs (main) | github-actions | 12-08 |
| website | [1713](https://github.com/agentgateway/website/pull/1713) | Blog: AWS IAM Credential Broker | christian-posta | 12-07 |

+5 more: [deps 4735](https://github.com/agentgateway/agentgateway/pull/4735), [goleak 4731](https://github.com/agentgateway/agentgateway/pull/4731), [e2e skip 4726](https://github.com/agentgateway/agentgateway/pull/4726), [catalog 4718](https://github.com/agentgateway/agentgateway/pull/4718), [docs 1701](https://github.com/agentgateway/website/pull/1701) (covered 12-07) — [search](https://github.com/agentgateway/agentgateway/pulls?q=is%3Apr+is%3Amerged+merged%3A%3E%3D2026-12-07): AG 15, web 3.

## Watch list

| Item | Why |
| --- | --- |
| [4734](https://github.com/agentgateway/agentgateway/pull/4734) | New `accessLog.otlp.retry.*`/`timeout`/`maxQueueSize` (CRD→xDS→Rust, HTTP+gRPC; fixes #4730 — logs drop after ~1s of collector outage). Open, `dirty`; audit-log caveat until it merges. |
| [4732](https://github.com/agentgateway/agentgateway/pull/4732) | CRD: `AgentgatewayModel.spec.custom` → `CustomProvider` to name the real upstream model (behind a `virtualModel` the synthetic name, e.g. `qwen--a`, goes upstream today). Open, `blocked` — test on omni-viper. |
| [4721](https://github.com/agentgateway/agentgateway/pull/4721) | Substrate per-connection worker SPIFFE SAN verification (active 12-08) — identity binding, session resumption, pools. |
| [4741](https://github.com/agentgateway/agentgateway/pull/4741) | fix(mcp): skip targets lacking a list method in multiplex mode — test a mixed MCP pool. |
| [4756](https://github.com/agentgateway/agentgateway/pull/4756) · [web 1752](https://github.com/agentgateway/website/pull/1752) | Telemetry semconv fail-check (draft) → metric attribute churn; Turnstile proof could gate the demo chatbot. |
| Docs backlog | ~40 open auto-draft docs PRs ([1702](https://github.com/agentgateway/website/pull/1702)–[1749](https://github.com/agentgateway/website/pull/1749)) — new CRD fields stay undocumented in `latest`; verify before quoting on stage. |

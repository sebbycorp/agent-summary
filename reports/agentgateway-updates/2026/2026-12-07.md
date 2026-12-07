# agentgateway-updates - 2026-12-07

**Docs caught up to the code: the long-waited reference-docs refresh website [#1701](https://github.com/agentgateway/website/pull/1701) finally merged (12-07) — published CRD/Helm/metrics/`agctl` reference now reflects `main`. No merged PRs and no new commits in `agentgateway` itself; `main` is still `1511b6f` (egress client certs [#4525](https://github.com/agentgateway/agentgateway/pull/4525)), so 1.8.1 is unchanged and nothing new has shipped.**

_Window: since the [12-06 digest](https://github.com/sebbycorp/agent-summary/blob/main/reports/agentgateway-updates/2026/2026-12-06.md), merged ≥ 12-06 00:00Z ([org search](https://github.com/search?q=org%3Aagentgateway+is%3Apr+is%3Amerged+merged%3A%3E%3D2026-12-06T00%3A00%3A00Z&type=pullrequests)). Only `website` was pushed; `agentgateway` `main` has no commits since 12-05 (`community`/`benchmarks` quiet since 11-27)._

## Releases

**None published in the window.**

| Repo | Tag | Date | Highlights |
| --- | --- | --- | --- |
| agentgateway | [v1.8.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.8.1) latest stable | 12-01 | Flux CRD-chart fix + 3 patches; unchanged |
| agentgateway | [v1.8.0](https://github.com/agentgateway/agentgateway/releases/tag/v1.8.0) | 12-01 | Bedrock native endpoints, MCP Skills, 5 advisories |
| agentgateway | [v1.7.0-rc.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.7.0-rc.1) latest pre-release | 10-26 | nothing cut for 1.9; newest RC 6 weeks stale |

`website` publishes no GitHub releases — cite `latest` doc URLs only.

## Highlights

- **Reference docs are no longer stale** — [#1701](https://github.com/agentgateway/website/pull/1701) (opened 12-05, merged 12-07 12:36Z by `kristin-kronstain-brown`, +3035/−2713 over 7 files) regenerates the API reference and kubespec widgets, both Helm charts, control/data-plane metrics and the `agctl` reference from `main`. Yesterday's caveat is resolved: you can quote new CRD fields (`concurrencyLimit` [#3350](https://github.com/agentgateway/agentgateway/pull/3350), egress client certs [#4525](https://github.com/agentgateway/agentgateway/pull/4525), `recurse()` [#4365](https://github.com/agentgateway/agentgateway/pull/4365)) against agentgateway.dev again — still note they are `main`-only, i.e. "lands with 1.9".
- **Stay on `v1.8.1` for demos.** Everything since the 12-01 cut is `main`-only (MLKEM1024 [#4677](https://github.com/agentgateway/agentgateway/pull/4677), federated SPIFFE [#3325](https://github.com/agentgateway/agentgateway/pull/3325), egress client certs [#4525](https://github.com/agentgateway/agentgateway/pull/4525)); no 1.9 RC has been cut, so there is nothing pre-release to test-drive.
- **New API-surface PR to watch: `AgentgatewayModel.spec.custom.model`** — [#4732](https://github.com/agentgateway/agentgateway/pull/4732) (open 12-07, +63/−4, 5 files, CRD + Helm changed) changes the field type to `CustomProvider` so a custom provider can name the real upstream model. Today, concrete models reached via a `virtualModel` send the synthetic match name (e.g. `qwen--a`) upstream and providers reject it — a real gotcha if a demo routes through virtual models to a non-standard endpoint.
- **Audit-trail gap being fixed** — [#4734](https://github.com/agentgateway/agentgateway/pull/4734) (open 12-07, +1672/−689, 16 files, fixes [#4730](https://github.com/agentgateway/agentgateway/issues/4730)) makes OTLP access-log `retry`/`timeout`/`maxQueueSize` configurable; today records are dropped after ~1s of collector outage. Relevant whenever someone asks "can agentgateway be our compliance log?" — say "defaults drop on a short collector outage; configurable in `main`".
- **Still in review from yesterday, unchanged:** substrate per-connection worker SPIFFE SAN verification [#4721](https://github.com/agentgateway/agentgateway/pull/4721) and the stateless-MCP upstream-fanout fix [#4723](https://github.com/agentgateway/agentgateway/pull/4723) — both open, both affect demos (worker identity binding; upstream request counts / access-log inflation).
- **Analytics UI, community-driven** — [#4728](https://github.com/agentgateway/agentgateway/pull/4728) (open 12-06) surfaces input/output/prompt-cache tokens on the analytics page; nice-to-have for the cost/attribution demo once merged.
- **Docs pipeline working as intended** — the 12-06 auto-labelled PR-tracker drafts ([#1702](https://github.com/agentgateway/website/pull/1702)–[#1709](https://github.com/agentgateway/website/pull/1709)) are still open awaiting review, and a new human docs PR adds Codex MCP client guides ([#1710](https://github.com/agentgateway/website/pull/1710), 12-06).

## Merged PRs by repo

| Repo | PR | Title | Author | Merged |
| --- | --- | --- | --- | --- |
| website | [#1701](https://github.com/agentgateway/website/pull/1701) | [Automated] Update reference docs (main) | github-actions[bot] | 12-07 |

Total in window: 1 org-wide — [agentgateway search](https://github.com/agentgateway/agentgateway/pulls?q=is%3Apr+is%3Amerged+merged%3A%3E%3D2026-12-06T00%3A00%3A00Z) (0), [website search](https://github.com/agentgateway/website/pulls?q=is%3Apr+is%3Amerged+merged%3A%3E%3D2026-12-06T00%3A00%3A00Z) (1).

## Watch list

| Item | Why |
| --- | --- |
| [#4732](https://github.com/agentgateway/agentgateway/pull/4732) | CRD change: `AgentgatewayModel.spec.custom.model` override — test a virtual-model → custom-provider path on omni-viper; blocked state, `mergeable_state: blocked`. |
| [#4734](https://github.com/agentgateway/agentgateway/pull/4734) | New `accessLog.otlp.retry` / `timeout` / `maxQueueSize` fields (CRD → xDS → Rust, both HTTP and gRPC) — audit-log durability claim; CRD/API change worth installing. |
| [#4721](https://github.com/agentgateway/agentgateway/pull/4721) | Substrate per-connection worker SPIFFE SAN check on backend TLS; disables session resumption, partitions pools. Fixes #4720. |
| [#4723](https://github.com/agentgateway/agentgateway/pull/4723) | Stateless MCP: stop fanning `notifications/initialized` to every target — changes upstream request counts and access logs. |
| [#4728](https://github.com/agentgateway/agentgateway/pull/4728) | Analytics page token columns — UI-only, demo polish. |
| [#4172](https://github.com/agentgateway/agentgateway/pull/4172) · [#4673](https://github.com/agentgateway/agentgateway/pull/4673) | Hybrid Postgres LISTEN keepalive + xDS server keepalives/max connection age — both affect config-propagation and long-lived-connection claims. |
| [#4557](https://github.com/agentgateway/agentgateway/pull/4557) · [#4680](https://github.com/agentgateway/agentgateway/pull/4680) | `llm.costStatus` attribute + cost-based routing — new CEL/policy surface. |
| [#4454](https://github.com/agentgateway/agentgateway/pull/4454) | Per-target MCP `instructions` as `instructions://` resources — changes what MCP clients discover. |
| [#4726](https://github.com/agentgateway/agentgateway/pull/4726) · [#4731](https://github.com/agentgateway/agentgateway/pull/4731) | CI hygiene: CTB JWKS e2e skipped where the API isn't served; goleak extended across controller packages (found real leaks). |
| [#2276](https://github.com/agentgateway/agentgateway/pull/2276) | RFC 9421 HTTP Message Signatures for agent auth — still open, big demo upside. |

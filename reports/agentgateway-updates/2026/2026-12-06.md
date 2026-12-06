# agentgateway-updates - 2026-12-06

**Quiet weekend: no releases and only one new merged PR org-wide — website [#1697](https://github.com/agentgateway/website/pull/1697) (PR-tracker drafts now get labelled).** `agentgateway` `main` is unchanged since the 12-05 batch (`1511b6f` = egress client certs [#4525](https://github.com/agentgateway/agentgateway/pull/4525)); all movement today is in review, led by substrate per-connection SPIFFE SAN verification ([#4721](https://github.com/agentgateway/agentgateway/pull/4721)) and a stateless-MCP upstream-fanout fix ([#4723](https://github.com/agentgateway/agentgateway/pull/4723)).

_Window: since the [12-05 digest](https://github.com/sebbycorp/agent-summary/blob/main/reports/agentgateway-updates/2026/2026-12-05.md), merged ≥ 12-05 00:00Z ([search](https://github.com/agentgateway/agentgateway/pulls?q=is%3Apr+is%3Amerged+merged%3A%3E%3D2026-12-05T00%3A00%3A00Z)). Only `agentgateway` was pushed today; `community` and `benchmarks` quiet since 11-27._

## Releases

**None published in the window.**

| Repo | Tag | Date | Highlights |
| --- | --- | --- | --- |
| agentgateway | [v1.8.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.8.1) latest stable | 12-01 | Flux CRD-chart fix + 3 patches; unchanged |
| agentgateway | [v1.8.0](https://github.com/agentgateway/agentgateway/releases/tag/v1.8.0) | 12-01 | Bedrock native endpoints, MCP Skills, 5 advisories |
| agentgateway | [v1.7.0-rc.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.7.0-rc.1) latest pre-release | 10-26 | nothing cut for 1.9; newest RC 6 weeks stale |

`website` has no GitHub releases (API 404) — cite `latest` doc URLs only.

## Highlights

- **Still demo off `v1.8.1`** — last week's items (per-CEL-key `concurrencyLimit` [#3350](https://github.com/agentgateway/agentgateway/pull/3350), federated SPIFFE trust domains [#3325](https://github.com/agentgateway/agentgateway/pull/3325), opt-in MLKEM1024 [#4677](https://github.com/agentgateway/agentgateway/pull/4677)) remain `main`-only: say "in `main`, lands with 1.9".
- **Egress client certificates on `main`** ([#4525](https://github.com/agentgateway/agentgateway/pull/4525), merged 12-05, covered in the 12-05 digest) — mTLS to upstreams that require a client cert; its substrate follow-up [#4721](https://github.com/agentgateway/agentgateway/pull/4721) is the next piece.
- **Substrate worker identity, in review** — [#4721](https://github.com/agentgateway/agentgateway/pull/4721) adds per-connection SAN verification on `VersionedBackendTLS` to validate worker SPIFFE IDs, disabling TLS session resumption and partitioning connection pools by expected SANs (+1001/−96, 9 files). Pull into a branch on omni-viper if the agent-runtime demo needs per-worker binding.
- **MCP stateless path over-fans-out, in review** — [#4723](https://github.com/agentgateway/agentgateway/pull/4723): a client `notifications/initialized` currently builds upstream connections and broadcasts a synthetic `initialize` to *every* target, then forwards the notification again (test showed 6 upstream requests; fix short-circuits to `202 Accepted`, 0 upstream requests). Fixes noisy upstreams and access-log inflation in stateless MCP mode.
- **Docs tooling** — website [#1697](https://github.com/agentgateway/website/pull/1697) makes the PR-tracker workflow label its draft PRs (`pr-tracker`, `feedback`, `test`, `enhancement`, `bug`), only when the label already exists; unknown names go to a "Labels to add by hand" note. Expect auto-labelled doc drafts from now on.
- **Docs debt visible today** — the tracker opened a fresh draft-docs batch on 12-06 ([#1702](https://github.com/agentgateway/website/pull/1702)–[#1709](https://github.com/agentgateway/website/pull/1709): helm secrets-from-Secret, LiteLLM `model_group_alias`, MCP OpenAPI tool names, Bedrock local `count_tokens`, substrate router/egress alignment) while the reference-docs refresh [#1701](https://github.com/agentgateway/website/pull/1701) is **still open** — published CRD/API reference still lags `main`.
- **Cost telemetry, in review** — [#4557](https://github.com/agentgateway/agentgateway/pull/4557) / [#4680](https://github.com/agentgateway/agentgateway/pull/4680) expose cost-catalog lookup status as `llm.costStatus` and route on it; good for "why is this request free?" demos once merged.

## Merged PRs by repo

| Repo | PR | Title | Author | Merged |
| --- | --- | --- | --- | --- |
| website | [#1697](https://github.com/agentgateway/website/pull/1697) | label PR-tracker draft PRs | kristin-kronstain-brown | 12-05 |
| agentgateway | [#4525](https://github.com/agentgateway/agentgateway/pull/4525) | egress client certificates (substrate) | Stevenjin8 | 12-05 · reported 12-05 |
| agentgateway | [#4510](https://github.com/agentgateway/agentgateway/pull/4510) | UI: how to clear duplicate-model warning | jamesilse | 12-05 · reported 12-05 |

Total in window: 3 org-wide (2 already in the 12-05 digest) — [agentgateway search](https://github.com/agentgateway/agentgateway/pulls?q=is%3Apr+is%3Amerged+merged%3A%3E%3D2026-12-05T00%3A00%3A00Z).

## Watch list

| Item | Why |
| --- | --- |
| [#4721](https://github.com/agentgateway/agentgateway/pull/4721) | Substrate per-connection worker SPIFFE SAN check on backend TLS; disables session resumption + partitions pools. Fixes #4720; blocked — test on omni-viper. |
| [#4723](https://github.com/agentgateway/agentgateway/pull/4723) | Stateless MCP: stop fanning `notifications/initialized` to all targets — changes upstream request counts and access logs. |
| [#4172](https://github.com/agentgateway/agentgateway/pull/4172) | Hybrid Postgres LISTEN keepalive to bound config staleness — affects config-propagation latency claims. |
| [#4557](https://github.com/agentgateway/agentgateway/pull/4557) · [#4680](https://github.com/agentgateway/agentgateway/pull/4680) | New `llm.costStatus` attribute + cost-based routing — new CEL/policy surface. |
| [#4454](https://github.com/agentgateway/agentgateway/pull/4454) | Per-target MCP `instructions` exposed as `instructions://` resources — changes what MCP clients discover. |
| [#4726](https://github.com/agentgateway/agentgateway/pull/4726) · [#1701](https://github.com/agentgateway/website/pull/1701) | CTB JWKS e2e now skipped where the API isn't served; reference docs from `main` unmerged while CRD fields changed (#3350/#4600/#4677/#4525) — install the current CRD before quoting fields. |
| [#4716](https://github.com/agentgateway/agentgateway/pull/4716) · [#4712](https://github.com/agentgateway/agentgateway/pull/4712) · [#4709](https://github.com/agentgateway/agentgateway/pull/4709) · [#4679](https://github.com/agentgateway/agentgateway/pull/4679) · [#4714](https://github.com/agentgateway/agentgateway/pull/4714) | Carried over: actor token from file/Secret, MCP selector honouring ReferenceGrant, bounded delegated route resolution, upstream `tools/list` cache, guardrail mask-attempt audit. |
| [#2276](https://github.com/agentgateway/agentgateway/pull/2276) | RFC 9421 HTTP Message Signatures for agent auth — still open, big demo upside. |
| [#4590](https://github.com/agentgateway/agentgateway/pull/4590) · [#4413](https://github.com/agentgateway/agentgateway/pull/4413) · [#4415](https://github.com/agentgateway/agentgateway/pull/4415) | LiteLLM importer (Vertex creds, inbound keys, budgets/MCP grants) — migration pitch material. |
| [#4704](https://github.com/agentgateway/agentgateway/pull/4704) · [#4690](https://github.com/agentgateway/agentgateway/pull/4690) | Completions ↔ Messages IR + tool-call filtering — changes conversion-fidelity claims. |

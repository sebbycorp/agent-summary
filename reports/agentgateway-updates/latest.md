# agentgateway-updates - 2026-11-29

**Fourth straight day of zero merges and zero commits to `main` — HEAD still `134cbf02` (#4556, 11-24T23:22Z), so the demo build stays the 11-24 nightly; no releases (v1.7.0, Oct 27). Today is docs: 19 draft-docs PRs landed at once ([website#1626](https://github.com/agentgateway/website/pull/1626) … [#1644](https://github.com/agentgateway/website/pull/1644), 11-29T10:22Z) documenting the already-merged backlog, plus 4 new code PRs ([#4591](https://github.com/agentgateway/agentgateway/pull/4591), [#4593](https://github.com/agentgateway/agentgateway/pull/4593)–[#4595](https://github.com/agentgateway/agentgateway/pull/4595)).**

_Window since the 2026-11-28 digest: `merged:>=2026-11-28` → [0 merged PRs](https://github.com/search?q=org%3Aagentgateway+is%3Apr+is%3Amerged+merged%3A%3E%3D2026-11-28&type=pullrequests); `list_commits since=2026-11-28` → empty on agentgateway, website, benchmarks._

## Releases

**None published in window** — cut still Oct 27; anything newer is nightly / `:latest-dev`.

| Repo | Latest stable | Latest pre-release |
| --- | --- | --- |
| agentgateway | [v1.7.0](https://github.com/agentgateway/agentgateway/releases/tag/v1.7.0) (10-27) | [v1.7.0-rc.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.7.0-rc.1) (10-26) |
| website | [Docs for v1.7.0](https://github.com/agentgateway/website/releases/tag/v1.7.0) (10-27) | – |

No `v1.8.0-alpha.1` yet. Rolling release-note PR [website#1586](https://github.com/agentgateway/website/pull/1586) grew (11-29T11:01Z, 148 additions) and went `behind` → **`dirty`**: it conflicts with `main`'s release-notes pages, so it can't merge without an Update-branch plus a re-check of each note's heading. Its `Added 2026-11-29` block is the best view of a future 1.8 — three **breaking** entries (Bedrock native endpoints, JWT-email user identity, strict `backendAuth`) — and 11 reference URLs never seen in the docs.

## Highlights

- **Backlog documented in one batch**: 19 `github-actions[bot]` draft-docs PRs at 11-29T10:22Z. **Not new code** — every code PR they describe merged on or before 11-24, so the behaviour is already in the nightly; today it is documented. **All 19 sit `action_required` — CI has never run**, so "no failures" means untested.
- **Breaking pair.** Default `agentgateway.user` becomes `jwt.email` → `jwt.sub` → API-key owner, **no longer `apiKey.name`** (a label, not a person) — request logs, analytics and UI virtual-key ownership key off it ([#4430](https://github.com/agentgateway/agentgateway/pull/4430) → [#1644](https://github.com/agentgateway/website/pull/1644)). And short-form `backendAuth.key: main-key` now keeps sibling `credentials` (previously dropped) and unknown fields now fail validation ([#4514](https://github.com/agentgateway/agentgateway/pull/4514) → [#1643](https://github.com/agentgateway/website/pull/1643)).
- **Security pair.** Cross-namespace backend refs from backend-owned policies (`spec.policies.tunnel.backendRef`) need a ReferenceGrant, else `reason: PartiallyValid` and the target is silently unattached ([#4536](https://github.com/agentgateway/agentgateway/pull/4536) → [#1633](https://github.com/agentgateway/website/pull/1633)). CONNECT to a Dynamic Forward Proxy gets the loopback check (`503 backend not allowed`) unless `allowDynamicLoopback: true` ([#4528](https://github.com/agentgateway/agentgateway/pull/4528) → [#1630](https://github.com/agentgateway/website/pull/1630)).
- **Claude Code via Bedrock stopped 400-ing on beta headers** ([#4420](https://github.com/agentgateway/agentgateway/pull/4420) → [#1626](https://github.com/agentgateway/website/pull/1626)): maps `advanced-tool-use-2025-11-20` to the Bedrock tool-search/tool-examples betas, deduped, with a refreshed allowlist and an env override for native Messages.
- **Streaming guardrails got a real SSE parser** ([#4502](https://github.com/agentgateway/agentgateway/pull/4502) → [#1632](https://github.com/agentgateway/website/pull/1632)): `tokio_sse_codec` (unreleased since Aug 2023) replaced in-tree — it merged events on a split CRLF, rejected bare CR and **dropped everything after an oversized event**; LF/CR/CRLF now parse and later events are screened.
- **MCP behaviour shifts in the same run**: endpoint-scoped `mcp.endpoints` (IDs like `/sales/mcp:crm`) ([#4473](https://github.com/agentgateway/agentgateway/pull/4473)); sessions rebuild targets/policies per request ([#4532](https://github.com/agentgateway/agentgateway/pull/4532)); OpenAPI parsed at config load, so bad schemas fail config ([#4551](https://github.com/agentgateway/agentgateway/pull/4551)); request-phase guards extended to `tasks/*` ([#4493](https://github.com/agentgateway/agentgateway/pull/4493)).
- **New code queue, all open**: webhook mask replies hit the 2 MiB response limit, so long chats failed every mask — fail-closed rejected, **fail-open forwarded unmasked** ([#4593](https://github.com/agentgateway/agentgateway/pull/4593)); an unresolvable JWKS host now names host and cause ([#4591](https://github.com/agentgateway/agentgateway/pull/4591), split from #4394). Also new: response-webhook `llm.requestModel` ([#4594](https://github.com/agentgateway/agentgateway/pull/4594)) and `build_profile` detection ([#4595](https://github.com/agentgateway/agentgateway/pull/4595)).
- **No new CVEs or advisories.** Carried forward, still open: [#4589](https://github.com/agentgateway/agentgateway/pull/4589) Realtime/GPT-Live usage, [#4590](https://github.com/agentgateway/agentgateway/pull/4590) LiteLLM Vertex credential import, [#4586](https://github.com/agentgateway/agentgateway/pull/4586) model tokenizers.

## Merged PRs by repo

**None in window** — nothing merged in `agentgateway`, `website`, `community` or `benchmarks`. Newly **opened** instead:

| Repo | PR | Title | Author | Opened |
| --- | --- | --- | --- | --- |
| agentgateway | [#4593](https://github.com/agentgateway/agentgateway/pull/4593) | webhook guardrail replies use the LLM buffer limit | erentorlak | 11-29T12:55Z |
| agentgateway | [#4594](https://github.com/agentgateway/agentgateway/pull/4594) | expose `llm.requestModel` to response webhook headers | erentorlak | 11-29T12:59Z |
| agentgateway | [#4595](https://github.com/agentgateway/agentgateway/pull/4595) | detect build profile under newer cargo build-dir | erentorlak | 11-29T12:59Z |
| agentgateway | [#4591](https://github.com/agentgateway/agentgateway/pull/4591) | report hostname + cause for DNS failures | shubhamojha1 | 11-28T16:02Z |
| website | [#1644](https://github.com/agentgateway/website/pull/1644) | (breaking) prefer JWT email for the default user | github-actions[bot] | 11-29T10:22Z |
| website | [#1643](https://github.com/agentgateway/website/pull/1643) | backendAuth keeps sibling credentials | github-actions[bot] | 11-29T10:22Z |
| website | [#1639](https://github.com/agentgateway/website/pull/1639) | controller `azureContentSafety` guards (**CRD**) | github-actions[bot] | 11-29T10:22Z |
| website | [#1636](https://github.com/agentgateway/website/pull/1636) | mcp: rebuild session upstreams per request | github-actions[bot] | 11-29T10:22Z |
| website | [#1633](https://github.com/agentgateway/website/pull/1633) | expand route-and-policy ReferenceGrant checks | github-actions[bot] | 11-29T10:22Z |

+10 more in that batch ([#1632](https://github.com/agentgateway/website/pull/1632) SSE decoder, 1627, 1628, 1629, 1630, 1631, 1634, 1635, 1638, 1640, 1642) plus [website#1625](https://github.com/agentgateway/website/pull/1625) docs fixes — [all new PRs](https://github.com/search?q=org%3Aagentgateway+is%3Apr+created%3A%3E%3D2026-11-28&type=pullrequests).

## Watch list

| Item | Why |
| --- | --- |
| [#4593](https://github.com/agentgateway/agentgateway/pull/4593) | 2 MiB limit broke webhook masks; **failOpen forwarded unmasked** — re-test with a >2 MiB mask reply. |
| [#4591](https://github.com/agentgateway/agentgateway/pull/4591) | With parked [#4545](https://github.com/agentgateway/agentgateway/pull/4545)/[#4394](https://github.com/agentgateway/agentgateway/pull/4394), JWT demo changes on IdP outage. |
| [#4205](https://github.com/agentgateway/agentgateway/pull/4205) | **CRD change** `azureContentSafety` on Policy/Backend/Model — regenerate CRDs on omni-viper; `detectJailbreak` request-only, threshold 0–6. |
| [#4473](https://github.com/agentgateway/agentgateway/pull/4473) | New `mcp.endpoints`/`mcp.gateways` + endpoint-scoped IDs — config-schema change for the standalone lab. |
| [#4532](https://github.com/agentgateway/agentgateway/pull/4532) | A session reused across routes takes the *current* route's policy (`500` in tests) — regression-test stateful MCP. |
| [#4502](https://github.com/agentgateway/agentgateway/pull/4502) | Re-run the streamed-blocking demo with split CRLF, bare CR, oversized events. |
| [#4589](https://github.com/agentgateway/agentgateway/pull/4589) | Voice/Realtime cost attribution, with [#4590](https://github.com/agentgateway/agentgateway/pull/4590) Vertex credentials and [#4586](https://github.com/agentgateway/agentgateway/pull/4586) tokenizers. |

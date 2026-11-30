# agentgateway-updates - 2026-11-30

**The docs freeze broke: four `website` PRs merged at 11-30T12:07–12:12Z — the long-pending 1.8 drafts for Gateway API v1.7, for guardrails, and for a generated data-plane-metrics reference, plus a reference-docs refresh. The data plane is still frozen: `agentgateway` HEAD is `134cbf02` (#4556, 11-24T23:22Z) with 0 commits and 0 merges — the demo build stays the 11-24 nightly, the cut is still [v1.7.0](https://github.com/agentgateway/agentgateway/releases/tag/v1.7.0) (Oct 27). Three code PRs opened today, two of them CRD changes.**

_Window since the 2026-11-29 digest: `merged:>=2026-11-29` → 4 merged, all in `website` ([search](https://github.com/search?q=org%3Aagentgateway+is%3Apr+is%3Amerged+merged%3A%3E%3D2026-11-29&type=pullrequests)); `list_commits since=2026-11-29` empty on agentgateway._

## Releases

**None published in window** — cut still Oct 27; anything newer is nightly / `:latest-dev`.

| Repo | Latest stable | Latest pre-release |
| --- | --- | --- |
| agentgateway | [v1.7.0](https://github.com/agentgateway/agentgateway/releases/tag/v1.7.0) (10-27) | [v1.7.0-rc.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.7.0-rc.1) (10-26) |
| website | [Docs for v1.7.0](https://github.com/agentgateway/website/releases/tag/v1.7.0) (10-27) | – |

No `v1.8.0-alpha.1` yet. Rolling release-note PR [website#1586](https://github.com/agentgateway/website/pull/1586) grew again (11-30T10:33Z, +150 lines over both release-notes pages) and is still **`dirty`** — it conflicts with `main`'s release-notes headings, so it needs an Update-branch and a re-check of each note's placement before a 1.8 docs cut.

## Highlights

- **Gateway API v1.7.0 is the documented 1.8 target** ([website#1577](https://github.com/agentgateway/website/pull/1577), 12:12Z): `k8s-gw-version` pinned to 1.7.0 for `main` only (**`latest` stays 1.6.3**); support table adds GEP-5093 routability (Cluster only), GEP-5224 pre-routing filters (ExternalAuth only), TelemetryPolicy unsupported; **HTTPRoute retries are Standard in 1.7** (no experimental-CRD install, `attempts` defaults to 1); the stale "passes all v1.3 conformance" claim is gone. Verified on kind, controller `888badbb`, 1.6.3→1.7.0 in-place CRD upgrade at traffic 200.
- **Guardrail field renames** ([website#1576](https://github.com/agentgateway/website/pull/1576), 12:07Z): the K8s MCP guardrail field is now `backend.mcp.guardrails` — it was **`mcpGuardrails`** in both modes, so lab manifests and slides need updating. Every K8s prompt-guard example moved to the guard-entry `policies` field (agentgateway#4387); per-guard `openAIModeration`/`bedrockGuardrails`/`googleModelArmor` `.policies` is **deprecated**.
- **Denied MCP `tools/call` returns HTTP 200 with `isError: true`**, not a JSON-RPC `-32001` error (live-tested on standalone, [#1576](https://github.com/agentgateway/website/pull/1576)) — check what the guardrail demo asserts.
- **Docs are generated from code**: data-plane metrics tables copied from upstream `schema/metrics.md` ([website#1579](https://github.com/agentgateway/website/pull/1579), 12:09Z); reference refresh of API types, kubespec widgets, the three Helm charts, control-plane metrics, `agctl` CLI ([website#1621](https://github.com/agentgateway/website/pull/1621), 12:10Z).
- **Helm/upgrade mechanics changed** (in [#1577](https://github.com/agentgateway/website/pull/1577)): `helm template` of the CRD chart writes one compact-JSON `templates/crds.yaml` (agentgateway#4319) — use `helm pull --untar`/`files/crds`; a cross-namespace listener-mTLS CA ConfigMap needs a Gateway→ConfigMap ReferenceGrant (agentgateway#4315).
- **CRD change** [agentgateway#4600](https://github.com/agentgateway/agentgateway/pull/4600) — `analyzeText.categoryThresholds` (`hate`, `selfHarm`, `sexual`, `violence`) for Azure AI Content Safety. One global `severityThreshold` meant tightening SelfHarm also flagged Violence; unlisted categories never block (Azure's "Off"), mutually exclusive with `severityThreshold` (default 2), new xDS field `category_thresholds = 5`. Fixes #3626.
- **CRD change** [agentgateway#4597](https://github.com/agentgateway/agentgateway/pull/4597) — opt-in `notifyOnMcpAuthorizationChange`: editing a route's `policies.mcpAuthorization` broadcasts `notifications/tools/list_changed` to eligible `subscriptions/listen` clients (MCP `2026-07-28` only; legacy GET-SSE deferred). Fixes #4569, stale cached tool lists.
- [agentgateway#4601](https://github.com/agentgateway/agentgateway/pull/4601) fixes a **silent wrong answer**: a Responses request with `previous_response_id` translated to a Chat Completions backend returned **200 with only the current input**; now 400 (fixes #4599) — relevant to conversation-continuity demos.
- **No new CVEs or advisories.** Still open: [#4593](https://github.com/agentgateway/agentgateway/pull/4593) (webhook guardrail replies hit the 2 MiB buffer limit; fail-open forwarded unmasked content), [#4594](https://github.com/agentgateway/agentgateway/pull/4594), [#4595](https://github.com/agentgateway/agentgateway/pull/4595).

## Merged PRs by repo

| Repo | PR | Title | Author | Merged |
| --- | --- | --- | --- | --- |
| website | [#1577](https://github.com/agentgateway/website/pull/1577) | [docs] 1.8 draft for Gateway API v1.7 move | artberger | 11-30 12:12Z |
| website | [#1621](https://github.com/agentgateway/website/pull/1621) | [Automated] Update reference docs (main) | github-actions[bot] | 11-30 12:10Z |
| website | [#1579](https://github.com/agentgateway/website/pull/1579) | [docs] 1.8 draft for data-plane metrics generator | artberger | 11-30 12:09Z |
| website | [#1576](https://github.com/agentgateway/website/pull/1576) | [docs] 1.8 draft for guardrails | artberger | 11-30 12:07Z |

`agentgateway`, `community`, `benchmarks`: **none in window** (no commits since 11-29). Newly **opened**:

| Repo | PR | Title | Author | Opened |
| --- | --- | --- | --- | --- |
| agentgateway | [#4601](https://github.com/agentgateway/agentgateway/pull/4601) | reject response continuation when translating to Chat Completions | xixi-box | 11-30 12:27Z |
| agentgateway | [#4600](https://github.com/agentgateway/agentgateway/pull/4600) | per-category severity thresholds for Azure Content Safety | dongjiang1989 | 11-30 08:24Z |
| agentgateway | [#4597](https://github.com/agentgateway/agentgateway/pull/4597) | notify MCP tool-list subscribers on authz change | AlaricZz | 11-30 04:21Z |

The 11-29 batch of 19 draft-docs PRs is still open ([#1626](https://github.com/agentgateway/website/pull/1626) … [#1644](https://github.com/agentgateway/website/pull/1644), all re-touched by the 11-30T10:24Z triage run); [#1644](https://github.com/agentgateway/website/pull/1644) is now `behind`, not `dirty`.

## Watch list

| Item | Why |
| --- | --- |
| [#4600](https://github.com/agentgateway/agentgateway/pull/4600) | **CRD** `analyzeText.categoryThresholds` — regenerate CRDs + config schema on omni-viper; demo per-category not global thresholds. |
| [#4597](https://github.com/agentgateway/agentgateway/pull/4597) | **CRD** `notifyOnMcpAuthorizationChange`; route-wide broadcast, legacy SSE deferred — test on an MCP 2026-07-28 client. |
| [#4601](https://github.com/agentgateway/agentgateway/pull/4601) | Silent 200 → 400 on `previous_response_id`; breaks clients relying on the old behaviour. |
| [#1586](https://github.com/agentgateway/website/pull/1586) | `dirty` notes gate the 1.8 docs cut; previews 1.8's three breaking entries — Bedrock native endpoints (#4300), JWT-email user identity (#4430), strict `backendAuth` (#4514). |
| [#1577](https://github.com/agentgateway/website/pull/1577) | Move 1.8 demos on omni-viper to Gateway API 1.7.0 CRDs; retries Standard; CRD-chart output now `templates/crds.yaml`. |
| [#1576](https://github.com/agentgateway/website/pull/1576) | Rename `mcpGuardrails` → `backend.mcp.guardrails` in lab manifests; per-guard `.policies` deprecated. |
| [#4593](https://github.com/agentgateway/agentgateway/pull/4593) | >2 MiB webhook mask reply → **failOpen forwarded unmasked**; re-test a long chat. |
| [#4205](https://github.com/agentgateway/agentgateway/pull/4205) | `azureContentSafety` on Policy/Backend/Model (**CRD**) — pairs with #4600. |
| [#4532](https://github.com/agentgateway/agentgateway/pull/4532) · [#4502](https://github.com/agentgateway/agentgateway/pull/4502) | Per-request session rebuild, in-tree SSE decoder — regression-test stateful-MCP and streamed-guardrail labs. |

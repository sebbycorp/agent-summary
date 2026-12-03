# agentgateway-updates - 2026-12-03

**No new release since v1.8.1** — today is a hardening day on `main`: the two security-adjacent items from yesterday's watch list merged (**MCP path strictness** [#4611](https://github.com/agentgateway/agentgateway/pull/4611), **access-log injection quoting** [#4614](https://github.com/agentgateway/agentgateway/pull/4614)), plus **post-quantum TLS to backends by default** ([#4670](https://github.com/agentgateway/agentgateway/pull/4670)) and **ext_authz body reads without buffering the primary body** ([#4646](https://github.com/agentgateway/agentgateway/pull/4646)). Docs side: the 403-vs-503 loopback question from yesterday is settled (403 in 1.8) and a new Azure AI Foundry + Entra ID token-exchange guide is live. ~26 PRs merged.

_Window since the [2026-12-02 digest](https://github.com/search?q=org%3Aagentgateway+is%3Apr+is%3Amerged+merged%3A%3E%3D2026-12-02T11%3A00%3A00Z&type=pullrequests): 26 merged (~15 `agentgateway`, ~11 `website`); `community`/`benchmarks` quiet since Nov 27._

## Releases

| Repo | Tag | Date | Highlights |
| --- | --- | --- | --- |
| [agentgateway v1.8.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.8.1) | **latest stable** | 12-01 16:30Z | Flux CRD-chart fix + 3 post-1.8.0 patches (unchanged since 12-01) |
| [agentgateway v1.8.0](https://github.com/agentgateway/agentgateway/releases/tag/v1.8.0) | previous | 12-01 00:01Z | Bedrock native endpoints, MCP Skills, 5 advisories |
| [website v1.7.0](https://github.com/agentgateway/website/releases/tag/v1.7.0) | latest docs tag | 10-27 | still **no 1.8.x docs release tag** |

No prereleases either: latest RC on record is [v1.7.0-rc.1](https://github.com/agentgateway/agentgateway/releases/tag/v1.7.0-rc.1) (10-26) — nothing has been cut in the 1.9 window yet, so everything below is `main`-only.

## Highlights

- **Take these three from `main`, not from v1.8.1, when the demo is about security.** All merged in this window and therefore **not** in any published tag: [#4611](https://github.com/agentgateway/agentgateway/pull/4611) stops "well-known looking" paths from being served as MCP and tightens the client-registration path; [#4614](https://github.com/agentgateway/agentgateway/pull/4614) quotes/escapes client-controlled values (LLM `model`, headers, token claims, upstream bodies) in the **text** access log, closing newline/`key=value` log forgery — JSON, OTel and the log DB still store raw values; [#4646](https://github.com/agentgateway/agentgateway/pull/4646) lets ext_authz read its own body without buffering the primary request body (fixes [#4627](https://github.com/agentgateway/agentgateway/issues/4627)).
- **Post-quantum is now the default agentgateway → backend.** [#4670](https://github.com/agentgateway/agentgateway/pull/4670) puts `X25519MLKEM768` first in the default key-exchange groups (aws-lc and FIPS builds), matching Go 1.24+/OpenSSL 3.5+/rustls. Inbound was already PQ (the server picks the group); this changes only outbound. ClientHello grows ~1.2 KB; in FIPS builds a non-PQ backend now costs one HelloRetryRequest. Both directions are overridable per route via `policies.backendTLS.keyExchangeGroups` — good compliance talking point, and safe to demo.
- **`cel` can now see SNI on HTTPS traffic** ([#4660](https://github.com/agentgateway/agentgateway/pull/4660)) — enables per-hostname policy expressions on TLS-passthrough/shared-port listeners, a frequent omni-viper ask.
- **Bedrock/SSE conversion sweep:** buffered Bedrock request translations are now test-covered ([#4648](https://github.com/agentgateway/agentgateway/pull/4648)), the in-tree SSE decoder got a split-cap test ([#4644](https://github.com/agentgateway/agentgateway/pull/4644)), empty `tools` in Responses→Completions is handled ([#4655](https://github.com/agentgateway/agentgateway/pull/4655)), and multipart bodies with more than one model are now rejected ([#4663](https://github.com/agentgateway/agentgateway/pull/4663)) — expect a clean 400 rather than silent weirdness in audio/image demos.
- **Substrate stays on the unmerged contract** ([#4669](https://github.com/agentgateway/agentgateway/pull/4669)): assumptions about unmerged Substrate APIs were removed, so keep agentgateway and Substrate versions in lockstep on demo clusters.
- **UI truthfulness:** the home page now shows the **real** LLM and MCP ports instead of assumed ones ([#4668](https://github.com/agentgateway/agentgateway/pull/4668)) and long model option names wrap with unified copy buttons ([#4657](https://github.com/agentgateway/agentgateway/pull/4657)) — small, but these were the "why does the curl on the slide not work" complaints.
- **Docs that change what you say on stage:** refused loopback egress requests return **403 in 1.8**, not 503 ([website#1675](https://github.com/agentgateway/website/pull/1675)) — closes yesterday's open question; MCP `server-everything` 2.4.0 on Kubernetes needs `HOST` set or the pods are unreachable ([website#1676](https://github.com/agentgateway/website/pull/1676)); new **Azure AI Foundry + Entra ID token-exchange** guide ([website#1679](https://github.com/agentgateway/website/pull/1679)).

## Merged PRs by repo

| Repo | PR | Title | Author | Merged |
| --- | --- | --- | --- | --- |
| agentgateway | [#4670](https://github.com/agentgateway/agentgateway/pull/4670) | tls: prefer X25519MLKEM768 key exchange by default | howardjohn | 12-02 23:50Z |
| agentgateway | [#4611](https://github.com/agentgateway/agentgateway/pull/4611) | mcp: stricter path handling | howardjohn | 12-02 23:49Z |
| agentgateway | [#4614](https://github.com/agentgateway/agentgateway/pull/4614) | telemetry: quote untrusted values in the text access log | howardjohn | 12-02 23:49Z |
| agentgateway | [#4646](https://github.com/agentgateway/agentgateway/pull/4646) | ext authz: read extauthz body without buffering primary body | howardjohn | 12-02 23:44Z |
| agentgateway | [#4660](https://github.com/agentgateway/agentgateway/pull/4660) | cel: expose SNI for HTTPS traffic | howardjohn | 12-02 20:32Z |
| agentgateway | [#4669](https://github.com/agentgateway/agentgateway/pull/4669) | substrate: remove unmerged contract assumptions | keithmattix | 12-02 23:23Z |
| agentgateway | [#4648](https://github.com/agentgateway/agentgateway/pull/4648) | llm: cover buffered Bedrock request translations | markuskobler | 12-02 20:33Z |
| agentgateway | [#4655](https://github.com/agentgateway/agentgateway/pull/4655) | support empty tools in responses→completions | howardjohn | 12-02 23:55Z |
| agentgateway | [#4663](https://github.com/agentgateway/agentgateway/pull/4663) | llm: require multipart to have only one model | howardjohn | 12-02 20:30Z |
| agentgateway | [#4644](https://github.com/agentgateway/agentgateway/pull/4644) | llm: cap two-read splits in the SSE decoder test | howardjohn | 12-02 20:32Z |
| agentgateway | [#4668](https://github.com/agentgateway/agentgateway/pull/4668) | ui: show the real LLM and MCP port on the home page | stevenctl | 12-03 05:07Z |
| agentgateway | [#4657](https://github.com/agentgateway/agentgateway/pull/4657) | ui: wrap long model options, unify clipboard actions | howardjohn | 12-02 20:32Z |
| agentgateway | [#4662](https://github.com/agentgateway/agentgateway/pull/4662) | docs: clarify when backend auth runs | howardjohn | 12-03 00:02Z |
| website | [#1675](https://github.com/agentgateway/website/pull/1675) | egress proxy: refused loopback requests return 403 in 1.8 | kristin-kronstain-brown | 12-02 18:57Z |
| website | [#1679](https://github.com/agentgateway/website/pull/1679) | Azure AI Foundry with Entra ID token exchange guide | kristin-kronstain-brown | 12-02 13:51Z |
| website | [#1676](https://github.com/agentgateway/website/pull/1676) | MCP guides: set HOST for server-everything 2.4.0 on K8s | kristin-kronstain-brown | 12-02 18:55Z |
| website | [#1686](https://github.com/agentgateway/website/pull/1686) | homepage polish: ticker logos, spend chart, install cmd | sebbycorp | 12-03 00:12Z |
| website | [#1684](https://github.com/agentgateway/website/pull/1684) | reference docs (latest) regenerated from v1.8.1 | github-actions[bot] | 12-02 18:57Z |
| website | [#1680](https://github.com/agentgateway/website/pull/1680) | fix Cloudflare deploys: write schema widget subtree once | kristin-kronstain-brown | 12-02 14:36Z |
| website | [#1679](https://github.com/agentgateway/website/pull/1679) · [#1678](https://github.com/agentgateway/website/pull/1678) · [#1665](https://github.com/agentgateway/website/pull/1665) · [#1674](https://github.com/agentgateway/website/pull/1674) · [#1687](https://github.com/agentgateway/website/pull/1687) | Gemini `alt=sse` snippet, version-bump fixes, third-party pins, docs (main) | various | 12-02 → 12-03 |

`+6 more`: [agentgateway merged](https://github.com/agentgateway/agentgateway/pulls?q=is%3Apr+is%3Amerged+merged%3A%3E%3D2026-12-02T11%3A00%3A00Z) (incl. the 12-02 model catalog) · [website merged](https://github.com/agentgateway/website/pulls?q=is%3Apr+is%3Amerged+merged%3A%3E%3D2026-12-02T11%3A00%3A00Z) (homepage icons [#1682](https://github.com/agentgateway/website/pull/1682), [#1683](https://github.com/agentgateway/website/pull/1683)). `community`, `benchmarks`: **none in window**.

## Watch list

| Item | Why |
| --- | --- |
| [#4600](https://github.com/agentgateway/agentgateway/pull/4600) · [#4618](https://github.com/agentgateway/agentgateway/pull/4618) | **CRD/API changes still open:** Azure Content Safety `analyzeText.categoryThresholds` per-category severity, and shortening repeated/long schema descriptions (follow-on to the 1 MiB Flux Secret limit). Merge = regenerate CRDs + reference docs. |
| [#4612](https://github.com/agentgateway/agentgateway/pull/4612) | Vertex moves tool parameters to JSON schema — test tool-heavy Gemini demos on omni-viper before it lands. |
| [#4603](https://github.com/agentgateway/agentgateway/pull/4603) · [#4642](https://github.com/agentgateway/agentgateway/pull/4642) · [#4622](https://github.com/agentgateway/agentgateway/pull/4622) | The LLM conversion roadmap: Completions→Responses, Messages↔Completions via the typed IR, and `web_search_options`/URL-citation annotations. Together they change conversion fidelity claims in the LLM-fallback pitch. |
| [#4666](https://github.com/agentgateway/agentgateway/pull/4666) | Bedrock native Messages: filter `anthropic-beta` by allowlist — pairs with the 1.8 native-endpoint breaking change; watch for dropped betas in Claude Code demos. |
| [#4659](https://github.com/agentgateway/agentgateway/pull/4659) · [#4664](https://github.com/agentgateway/agentgateway/pull/4664) | Pin virtual model targets to the referenced model route; `If-Match` config-store writes. Both touch model routing + UI concurrency — good regression candidates. |
| [#4673](https://github.com/agentgateway/agentgateway/pull/4673) · [#4667](https://github.com/agentgateway/agentgateway/pull/4667) | xDS sends time out against stalled clients; proxy lingers on close with an unread HTTP/1 body — connection-lifecycle fixes worth a soak test. |
| [#4558](https://github.com/agentgateway/agentgateway/pull/4558) · [#4656](https://github.com/agentgateway/agentgateway/pull/4656) · [#4454](https://github.com/agentgateway/agentgateway/pull/4454) | Server-side API-key generation in the API; ClusterTrustBundle CA refs resolved during JWKS fetch; per-target MCP `instructions://` resources. |
| [website releases](https://github.com/agentgateway/website/releases) | `latest` docs content tracks v1.8.1, but the newest **docs release tag** is still v1.7.0 (10-27) — cite `latest` URLs, never version-tagged ones, in customer decks. |

# kagent-updates - 2026-12-23

**No new kagent release shipped today, but 22 upstream PRs merged across kagent, substrate, and website; the biggest omni-viper impacts for kagent Enterprise alpha12 / Agent Substrate 0.6 are new token-exchange and TLS-passthrough egress APIs, configurable UI header buffers for large OIDC cookies, and ongoing divergence in modern Substrate charts and catalogs.**

## Releases

- **None in window**

Current latest tags to track:
- **kagent stable:** [v1.1.0](https://github.com/kagent-dev/kagent/releases/tag/v1.1.0)
- **kagent prerelease:** [v1.1.0-rc1](https://github.com/kagent-dev/kagent/releases/tag/v1.1.0-rc1)
- **substrate stable:** [v1.1.0](https://github.com/kagent-dev/substrate/releases/tag/v1.1.0)
- **substrate prerelease:** [v1.1.0-rc.6](https://github.com/kagent-dev/substrate/releases/tag/v1.1.0-rc.6)
- **website stable:** [v1.1.0](https://github.com/kagent-dev/website/releases/tag/v1.1.0)
- **website prerelease:** [v1.1.0-beta2](https://github.com/kagent-dev/website/releases/tag/v1.1.0-beta2)

## Highlights

- **Egress gained RFC 8693 token exchange in [kagent PR #4065](https://github.com/kagent-dev/kagent/pull/4065):** `EgressPolicy`, `RemoteMCPServer`, and `ModelConfig` can now ask Substrate to exchange the Actor JWT for a destination token and inject it at the gateway. That is highly relevant for demos that need on-behalf-of access to enterprise APIs, but it is much newer than alpha12 / Substrate 0.6 and needs careful compatibility testing on omni-viper.
- **Egress also gained TLS passthrough in [kagent PR #4076](https://github.com/kagent-dev/kagent/pull/4076):** `EgressPolicy.spec.tlsPassthrough` can forward raw TLS without gateway decryption. This matters for destinations that require end-to-end TLS or break under MITM, but it is another post-0.6 API surface to validate before demo adoption.
- **Agent identity now exposes the session creator in [kagent PR #4058](https://github.com/kagent-dev/kagent/pull/4058):** services resolving agent identity can receive `session_creator` after Actor-to-Session binding checks. Useful for bridge and delegated-auth flows, but worth reviewing from an enterprise identity/privacy standpoint.
- **Large OIDC cookie/header handling improved in [kagent PR #4102](https://github.com/kagent-dev/kagent/pull/4102):** Helm now exposes `ui.nginx.largeClientHeaderBuffers`, with `"4 16k"` called out in the PR. If omni-viper demos hit 400s after login because of oversized cookie headers, this is the most practical new knob.
- **UI image CVE hygiene advanced in [kagent PR #4099](https://github.com/kagent-dev/kagent/pull/4099):** the UI nginx base digest was bumped to pick up glibc fixes. Good candidate for any downstream image refresh even if feature adoption is deferred.
- **Substrate is drifting structurally from the 0.6 era:** [substrate PR #252](https://github.com/kagent-dev/substrate/pull/252) moved fork-maintained Helm charts to `kagent-charts` to avoid collisions with upstream charts. Anything on omni-viper that assumes old chart paths or CI check names should be treated as potentially stale.
- **Substrate is experimenting with serving a model and MCP catalog directly from the egress gateway in [substrate PR #240](https://github.com/kagent-dev/substrate/pull/240).** That could become important for centralized enterprise demo topologies, but it is clearly ahead of the alpha12 / Substrate 0.6 baseline.
- **Docs caught up with cross-namespace WorkerPool guidance in [website PR #877](https://github.com/kagent-dev/website/pull/877),** reinforcing that cross-namespace pool placement, watched namespaces, and RBAC remain active integration sharp edges.

## Merged PRs by repo

| Repo | PR | Title | Author | Merged |
| --- | --- | --- | --- | --- |
| kagent | [#4065](https://github.com/kagent-dev/kagent/pull/4065) | feat(egress): exchange the Actor JWT for a token at an RFC 8693 endpoint | EItanya | 2026-12-22 |
| substrate | [#240](https://github.com/kagent-dev/substrate/pull/240) | poc: serve a model and MCP catalog from the egress gateway | EItanya | 2026-12-22 |
| kagent | [#4076](https://github.com/kagent-dev/kagent/pull/4076) | feat(api): let an EgressPolicy pass TLS through the egress gateway | rajatvig | 2026-12-22 |
| substrate | [#252](https://github.com/kagent-dev/substrate/pull/252) | Move the fork's Helm charts to kagent-charts | EItanya | 2026-12-22 |
| kagent | [#4102](https://github.com/kagent-dev/kagent/pull/4102) | feat(helm): make large client header buffers configurable for the UI | ebarault | 2026-12-22 |
| kagent | [#4058](https://github.com/kagent-dev/kagent/pull/4058) | feat(api): expose session creator in ResolveAgentIdentity | mjungsbluth | 2026-12-22 |
| website | [#877](https://github.com/kagent-dev/website/pull/877) | Clarify cross-namespace pools and UI settings | Rachael-Graham | 2026-12-22 |
| kagent | [#4099](https://github.com/kagent-dev/kagent/pull/4099) | fix(ui): bump Chainguard nginx digest for glibc CVEs | Charlesthebird | 2026-12-22 |
| kagent | [#4108](https://github.com/kagent-dev/kagent/pull/4108) | [backport] test(upgrade): run one upgrade and rollback scenario on the user path | iplay88keys | 2026-12-22 |
| kagent | [#3850](https://github.com/kagent-dev/kagent/pull/3850) | test(upgrade): run one upgrade and rollback scenario on the user path | iplay88keys | 2026-12-22 |
| substrate | [#248](https://github.com/kagent-dev/substrate/pull/248) | Check fork marker blocks across upstream syncs | jjamroga | 2026-12-22 |
| substrate | [#247](https://github.com/kagent-dev/substrate/pull/247) | Check fork markers continuously against the upstream base | jjamroga | 2026-12-22 |
| website | [#876](https://github.com/kagent-dev/website/pull/876) | [Automated] Refresh kagent UI screenshots (mock-backed) | github-actions[bot] | 2026-12-22 |
| website | [#868](https://github.com/kagent-dev/website/pull/868) | [Automated] Draft docs (kagent): fix(translator): omit public provider host when custom baseUrl is set | github-actions[bot] | 2026-12-22 |
| website | [#867](https://github.com/kagent-dev/website/pull/867) | [Automated] Draft docs (kagent): feat(api): set runtime CPU and memory limits per Harness (+2 related) | github-actions[bot] | 2026-12-22 |
| website | [#866](https://github.com/kagent-dev/website/pull/866) | [Automated] Draft docs (kagent): Use P384 JWT signing keys and certificate keys when possible. | github-actions[bot] | 2026-12-22 |
| website | [#865](https://github.com/kagent-dev/website/pull/865) | [Automated] Draft docs (kagent): fix(helm): disable UI service account token automounting | github-actions[bot] | 2026-12-22 |
| website | [#875](https://github.com/kagent-dev/website/pull/875) | chore(deps): bump wrangler from 4.173.1 to 4.176.0 | dependabot[bot] | 2026-12-22 |
| website | [#873](https://github.com/kagent-dev/website/pull/873) | chore(deps): bump @opennextjs/cloudflare from 1.21.0 to 1.21.2 | dependabot[bot] | 2026-12-22 |
| website | [#872](https://github.com/kagent-dev/website/pull/872) | chore(deps): bump the npm-minor-patch group with 8 updates | dependabot[bot] | 2026-12-22 |
| website | [#871](https://github.com/kagent-dev/website/pull/871) | chore(deps): bump peter-evans/create-pull-request from 8.1.3 to 8.1.4 in the actions group | dependabot[bot] | 2026-12-22 |
| website | [#870](https://github.com/kagent-dev/website/pull/870) | chore(deps): bump @playwright/test from 1.66.0 to 1.66.1 in /docs-site/playwright in the playwright-minor-patch group | dependabot[bot] | 2026-12-22 |

## Watch list

- **Alpha12 / Substrate 0.6 compatibility risk:** [kagent PR #4065](https://github.com/kagent-dev/kagent/pull/4065) and [#4076](https://github.com/kagent-dev/kagent/pull/4076) add newer egress APIs that likely depend on newer Substrate capabilities than the 0.6 line.
- **OIDC/login regressions:** if demos show oversized auth headers or cookie-related 400s, test `ui.nginx.largeClientHeaderBuffers` from [PR #4102](https://github.com/kagent-dev/kagent/pull/4102) on omni-viper.
- **Cross-namespace pools and RBAC:** keep validating the behavior documented in [website PR #877](https://github.com/kagent-dev/website/pull/877) against the earlier WorkerPool cross-namespace changes already on the watch list.
- **Substrate chart/layout drift:** [substrate PR #252](https://github.com/kagent-dev/substrate/pull/252) changes chart locations and related workflow names; automation or docs that still assume legacy `charts/` paths should be checked.
- **Catalog-on-egress future path:** [substrate PR #240](https://github.com/kagent-dev/substrate/pull/240) is worth tracking for centralized enterprise demos, but should be treated as exploratory until downstream version alignment is clear.

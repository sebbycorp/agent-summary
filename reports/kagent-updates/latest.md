# kagent-updates - 2026-12-24

**kagent v1.1.1 shipped; 11 upstream PRs merged across kagent, substrate, website, and doc2vec. Biggest omni-viper impacts for kagent Enterprise alpha12 / Agent Substrate 0.6 are a new patch release carrying RFC 8693 token exchange, embedded-controller auth hooks, workspace git-history depth, and docs/tutorial momentum around BYO harnesses.**

## Releases

- **kagent** — [v1.1.1](https://github.com/kagent-dev/kagent/releases/tag/v1.1.1) — 2026-12-23 — Patch release with backports for malformed tool-call rejection, upgrade/rollback testing, and RFC 8693 actor-token exchange. ([release notes](https://github.com/kagent-dev/kagent/releases/tag/v1.1.1))

Current latest tags to track:
- **kagent stable:** [v1.1.1](https://github.com/kagent-dev/kagent/releases/tag/v1.1.1)
- **kagent prerelease:** [v1.1.0-rc1](https://github.com/kagent-dev/kagent/releases/tag/v1.1.0-rc1)
- **substrate stable:** [v1.1.0](https://github.com/kagent-dev/substrate/releases/tag/v1.1.0)
- **substrate prerelease:** [v1.1.0-rc.6](https://github.com/kagent-dev/substrate/releases/tag/v1.1.0-rc.6)
- **website stable:** [v1.1.0](https://github.com/kagent-dev/website/releases/tag/v1.1.0)
- **website prerelease:** [v1.1.0-beta2](https://github.com/kagent-dev/website/releases/tag/v1.1.0-beta2)

## Highlights

- **kagent v1.1.1 is out in [v1.1.1](https://github.com/kagent-dev/kagent/releases/tag/v1.1.1):** it packages the recent RFC 8693 actor-token exchange work plus backports around malformed tool calls and upgrade rollback coverage; useful signal that the newer egress/auth path is being stabilized upstream.
- **Embedded-controller auth got a cleaner public integration surface in [kagent PR #4103](https://github.com/kagent-dev/kagent/pull/4103):** built-in trusted-proxy and insecure authenticators are now exposed for embedders. This matters if enterprise control-plane integrations on omni-viper need custom authorization without reimplementing auth behavior.
- **Session sharing can now fork into a reader-owned conversation in [kagent PR #4025](https://github.com/kagent-dev/kagent/pull/4025):** upstream now snapshots shared conversations instead of following the live thread. Strong demo feature, but far newer than alpha12 and called out with migration/runtime caveats in the PR.
- **Git workspaces can fetch bounded history in [kagent PR #4021](https://github.com/kagent-dev/kagent/pull/4021):** `depth` now allows review/diff workflows such as `git diff HEAD~1 HEAD` inside prepared workspaces. Helpful for release-note, regression, and code-review agent demos if downstream CRDs/runtimes support it.
- **Substrate install and release-branch hygiene kept moving in [substrate PR #261](https://github.com/kagent-dev/substrate/pull/261), [#256](https://github.com/kagent-dev/substrate/pull/256), [#254](https://github.com/kagent-dev/substrate/pull/254), and [#250](https://github.com/kagent-dev/substrate/pull/250):** mostly maintenance, but it reinforces that the current forked 1.1 line is diverging operationally from the older 0.6 baseline used on omni-viper.
- **Docs added a full bring-your-own Java agent tutorial in [website PR #880](https://github.com/kagent-dev/website/pull/880):** it walks Quarkus/LangChain4j to kagent BYO Harness on Agent Substrate. That is directly useful for field demos showing non-Python, non-Go agent onboarding.
- **Troubleshooting guidance was refreshed in [website PR #878](https://github.com/kagent-dev/website/pull/878):** docs now clarify that DELETING-state actors cannot resume until deletion finishes, which is relevant when demo environments appear stuck during cleanup/retry loops.
- **doc2vec chunk metadata became much richer in [doc2vec PR #165](https://github.com/kagent-dev/doc2vec/pull/165):** stored chunks now carry document title, kind, state, and source dates. That improves filtering and timeline-aware retrieval for any future docs/search demo workflows that consume doc2vec output.

## Merged PRs by repo

| Repo | PR | Title | Author | Merged |
| --- | --- | --- | --- | --- |
| kagent | [#4103](https://github.com/kagent-dev/kagent/pull/4103) | feat(controller): expose built-in authenticators for embedded controllers | ebarault | 2026-12-23 |
| kagent | [#4025](https://github.com/kagent-dev/kagent/pull/4025) | session: allow forking from a share link | shashankram | 2026-12-23 |
| kagent | [#4021](https://github.com/kagent-dev/kagent/pull/4021) | feat(workspace): let a workspace repository fetch more than one commit | paurosello | 2026-12-23 |
| doc2vec | [#165](https://github.com/kagent-dev/doc2vec/pull/165) | feat(sync): store document title, kind, state and dates with every chunk | rinormaloku | 2026-12-24 |
| website | [#880](https://github.com/kagent-dev/website/pull/880) | docs(blog): add bring-your-own Java agent tutorial for kagent | hguerrero | 2026-12-23 |
| substrate | [#256](https://github.com/kagent-dev/substrate/pull/256) | Wait for chart Jobs to finish during kubectl ate install | jjamroga | 2026-12-23 |
| website | [#878](https://github.com/kagent-dev/website/pull/878) | Update substrate troubleshooting guidance | Rachael-Graham | 2026-12-23 |
| kagent | [#4109](https://github.com/kagent-dev/kagent/pull/4109) | [backport] feat(egress): exchange the Actor JWT for a token at an RFC 8693 endpoint | EItanya | 2026-12-23 |
| substrate | [#261](https://github.com/kagent-dev/substrate/pull/261) | [release-1.1] Backport fork markers and their checks (#246, #254) | jjamroga | 2026-12-23 |
| substrate | [#254](https://github.com/kagent-dev/substrate/pull/254) | Check fork markers continuously and across upstream syncs | jjamroga | 2026-12-23 |
| substrate | [#250](https://github.com/kagent-dev/substrate/pull/250) | Add kagente2e regression tests for Kagent marker blocks | jjamroga | 2026-12-23 |

## Watch list

- **Alpha12 / Substrate 0.6 drift remains real:** [kagent PR #4109](https://github.com/kagent-dev/kagent/pull/4109) and [release v1.1.1](https://github.com/kagent-dev/kagent/releases/tag/v1.1.1) reinforce that token-exchange egress is now mainstream upstream, but it is still newer than the omni-viper baseline.
- **Potential rollout/migration mismatch on session sharing:** [kagent PR #4025](https://github.com/kagent-dev/kagent/pull/4025) explicitly calls out share-link migration behavior, controller rollback limits, and runtime-image requirements before enabling forking.
- **CRD/runtime skew risk for workspace depth:** [kagent PR #4021](https://github.com/kagent-dev/kagent/pull/4021) says older runtimes ignore `depth`; avoid demoing multi-commit workspaces on alpha12 unless CRDs and images are confirmed aligned.
- **Embedded-controller integrations:** [kagent PR #4103](https://github.com/kagent-dev/kagent/pull/4103) is worth testing if enterprise wrappers around kagent need trusted-proxy auth without forking upstream auth code.
- **Substrate troubleshooting/docs:** keep the updated DELETING-state guidance from [website PR #878](https://github.com/kagent-dev/website/pull/878) in mind when demo clusters look hung during actor cleanup.

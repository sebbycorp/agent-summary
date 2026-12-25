# kagent-updates - 2026-12-25

**Quiet upstream day: doc2vec shipped [v2.23.0](https://github.com/kagent-dev/doc2vec/releases/tag/v2.23.0) and added rich per-chunk document metadata in [PR #165](https://github.com/kagent-dev/doc2vec/pull/165); website only merged a glossary fix, and there were no new kagent or substrate PRs/releases in-window. Biggest omni-viper relevance for kagent Enterprise alpha12 / Agent Substrate 0.6 is improved retrieval/filtering potential upstream, while the main watch items remain recent 1.1-era auth, session, and workspace changes from the prior report.**

## Releases

- **doc2vec** — [v2.23.0](https://github.com/kagent-dev/doc2vec/releases/tag/v2.23.0) — 2026-12-24 — Current latest stable tag; released immediately after the chunk-metadata feature merge. ([release](https://github.com/kagent-dev/doc2vec/releases/tag/v2.23.0))

Current latest tags to track:
- **kagent stable:** [v1.1.1](https://github.com/kagent-dev/kagent/releases/tag/v1.1.1)
- **kagent prerelease:** [v1.1.0-rc1](https://github.com/kagent-dev/kagent/releases/tag/v1.1.0-rc1)
- **substrate stable:** [v1.1.0](https://github.com/kagent-dev/substrate/releases/tag/v1.1.0)
- **substrate prerelease:** [v1.1.0-rc.6](https://github.com/kagent-dev/substrate/releases/tag/v1.1.0-rc.6)
- **website stable:** [v1.1.0](https://github.com/kagent-dev/website/releases/tag/v1.1.0)
- **website prerelease:** [v1.1.0-beta2](https://github.com/kagent-dev/website/releases/tag/v1.1.0-beta2)
- **doc2vec stable:** [v2.23.0](https://github.com/kagent-dev/doc2vec/releases/tag/v2.23.0)

## Highlights

- **doc2vec landed richer source metadata in [PR #165](https://github.com/kagent-dev/doc2vec/pull/165):** chunks now carry document title, kind, state, and source dates, plus `content_updated_at` for when the newest text in the chunk changed. This is the only notable upstream feature merged in-window.
- **Why it matters for demos:** the PR explicitly enables filtering for things like closed issues, last activity, and time-bounded content in downstream vector stores, which makes future retrieval demos more believable than raw embed-only search. ([PR #165](https://github.com/kagent-dev/doc2vec/pull/165))
- **Backfill behavior is operationally friendly:** [PR #165](https://github.com/kagent-dev/doc2vec/pull/165) says existing data gains the new fields on next sync without changing text, hashes, point IDs, or requiring re-embedding, so it looks low-risk for upgrade-style evaluations.
- **SQLite and UI surfaces were updated upstream too:** [PR #165](https://github.com/kagent-dev/doc2vec/pull/165) notes the fields are exposed through the MCP server and controller UI, though MCP-side filtering is not yet included.
- **Website activity was only a terminology correction in [PR #881](https://github.com/kagent-dev/website/pull/881):** useful for consistency, but no material product or demo impact.
- **No new kagent/substrate merges today:** the main omni-viper watch items are still the recently shipped [kagent v1.1.1](https://github.com/kagent-dev/kagent/releases/tag/v1.1.1), [kagent PR #4103](https://github.com/kagent-dev/kagent/pull/4103), [#4025](https://github.com/kagent-dev/kagent/pull/4025), and [#4021](https://github.com/kagent-dev/kagent/pull/4021) from the prior window, because those remain newer than alpha12 / Substrate 0.6.

## Merged PRs by repo

| Repo | PR | Title | Author | Merged |
| --- | --- | --- | --- | --- |
| doc2vec | [#165](https://github.com/kagent-dev/doc2vec/pull/165) | feat(sync): store document title, kind, state and dates with every chunk | rinormaloku | 2026-12-24 |
| website | [#881](https://github.com/kagent-dev/website/pull/881) | docs: Fix Worker glossary entry, a Worker hosts many Actors | bibryam | 2026-12-24 |

## Watch list

- **Still test 1.1-era auth/egress drift before demoing on omni-viper:** [kagent v1.1.1](https://github.com/kagent-dev/kagent/releases/tag/v1.1.1) and [kagent PR #4109](https://github.com/kagent-dev/kagent/pull/4109) keep reinforcing newer RFC 8693 token-exchange behavior than the alpha12/Substrate 0.6 baseline.
- **Still validate CRD/runtime skew for newer session and workspace behavior:** [kagent PR #4025](https://github.com/kagent-dev/kagent/pull/4025) and [#4021](https://github.com/kagent-dev/kagent/pull/4021) remain worth explicit testing before enabling forked shares or multi-commit workspace history in demos.
- **doc2vec metadata enrichment is promising but not yet an omni-viper dependency:** [doc2vec PR #165](https://github.com/kagent-dev/doc2vec/pull/165) is worth tracking for future retrieval/search demos, especially if Enterprise workflows start leaning on time/state-aware document filtering.

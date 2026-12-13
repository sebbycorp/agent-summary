# kagent-updates - 2026-12-13

**No new upstream changes landed after yesterday’s burst: no kagent-dev releases or merged PRs since 2026-12-12, so the demo baseline is still kagent `v1.1.0-beta1` / `v1.0.2`, with substrate still waiting on a post-`v1.1.0-rc.1` cut.**

Window: since 2026-12-12 (prev `latest.md`). Today 2026-12-13 (Toronto).

## Releases

None in window.

Current latest tags to track:
- **kagent stable:** [v1.0.2](https://github.com/kagent-dev/kagent/releases/tag/v1.0.2) — published 2026-12-11; includes the Python header/session-state fix and nginx HTTP/2 CVE bump.
- **kagent prerelease:** [v1.1.0-beta1](https://github.com/kagent-dev/kagent/releases/tag/v1.1.0-beta1) — published 2026-12-11; current prerelease demo baseline.
- **substrate stable:** [v1.0.1](https://github.com/kagent-dev/substrate/releases/tag/v1.0.1).
- **substrate prerelease:** [v1.1.0-rc.1](https://github.com/kagent-dev/substrate/releases/tag/v1.1.0-rc.1).
- **tools stable:** [v0.3.2](https://github.com/kagent-dev/tools/releases/tag/v0.3.2).
- **website stable:** [v0.10.7](https://github.com/kagent-dev/website/releases/tag/v0.10.7); current 1.x docs tag is [v1.0.1](https://github.com/kagent-dev/website/releases/tag/v1.0.1).

## Highlights

- **Quiet day upstream:** GitHub search found **0 merged PRs** in `kagent-dev` with `merged:>=2026-12-12` ([search](https://github.com/search?q=org%3Akagent-dev+is%3Apr+is%3Amerged+merged%3E%3D2026-12-12&type=pullrequests)).
- **No new releases** were published in-window across the main demo repos checked: [kagent releases](https://github.com/kagent-dev/kagent/releases), [substrate releases](https://github.com/kagent-dev/substrate/releases), [tools releases](https://github.com/kagent-dev/tools/releases), and [website releases](https://github.com/kagent-dev/website/releases).
- **kagent Enterprise alpha12 / omni-viper implication:** keep testing against **kagent [v1.1.0-beta1](https://github.com/kagent-dev/kagent/releases/tag/v1.1.0-beta1)** for forward demos and **[v1.0.2](https://github.com/kagent-dev/kagent/releases/tag/v1.0.2)** for the current stable line, since nothing newer displaced them today.
- **Substrate 0.6 compatibility watch remains unchanged:** the newest substrate prerelease is still [v1.1.0-rc.1](https://github.com/kagent-dev/substrate/releases/tag/v1.1.0-rc.1), so yesterday’s unreleased post-rc.1 fixes are still the ones to watch before refreshing omni-viper.
- **Docs/tools cadence is also unchanged:** latest checked tags remain [website v1.0.1](https://github.com/kagent-dev/website/releases/tag/v1.0.1), [website v0.10.7](https://github.com/kagent-dev/website/releases/tag/v0.10.7), and [tools v0.3.2](https://github.com/kagent-dev/tools/releases/tag/v0.3.2).

## Merged PRs by repo

None in window.

## Watch list

- **Still validate kagent `v1.0.2` first** on any Python-agent demos because it is still the newest stable release with the header/session-state fix: [v1.0.2](https://github.com/kagent-dev/kagent/releases/tag/v1.0.2).
- **Keep `v1.1.0-beta1` as the forward demo build** until a newer prerelease lands: [v1.1.0-beta1](https://github.com/kagent-dev/kagent/releases/tag/v1.1.0-beta1).
- **Wait for the next substrate cut** beyond [v1.1.0-rc.1](https://github.com/kagent-dev/substrate/releases/tag/v1.1.0-rc.1) before assuming the latest release carries the post-rc.1 fixes called out in the prior digest.

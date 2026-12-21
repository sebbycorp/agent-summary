# kagent-updates - 2026-12-21

**No new upstream changes landed in kagent-dev since the 2026-12-20 report; field focus stays on kagent 1.1.0 / Substrate 1.1.0 validation for controller TLS, cross-namespace WorkerPools, and private token-exchange trust on omni-viper.**

## Releases

None in window.

Current latest tags to track:
- **kagent stable:** [v1.1.0](https://github.com/kagent-dev/kagent/releases/tag/v1.1.0); **prerelease:** [v1.1.0-rc1](https://github.com/kagent-dev/kagent/releases/tag/v1.1.0-rc1)

## Highlights

- No active `kagent-dev` repos besides [kagent](https://github.com/kagent-dev/kagent) showed pushes in the report window from the previous `latest.md` date, and no merged PRs were returned for `merged:>=2026-12-20`. [repo search](https://github.com/search?q=org%3Akagent-dev+pushed%3A%3E%3D2026-12-20+archived%3Afalse&type=repositories) [PR search](https://github.com/search?q=org%3Akagent-dev+is%3Apr+is%3Amerged+merged%3A%3E%3D2026-12-20&type=pullrequests)
- [kagent v1.1.0](https://github.com/kagent-dev/kagent/releases/tag/v1.1.0) remains the current stable release to demo; no newer stable or prerelease tag was published in-window.
- For **kagent Enterprise alpha12 / Agent Substrate 0.6 on omni-viper**, the main upstream changes still worth regression-testing are the TLS runtime listener from [PR #4036](https://github.com/kagent-dev/kagent/pull/4036), cross-namespace WorkerPools from [PR #3631](https://github.com/kagent-dev/kagent/pull/3631), and the watch-scope follow-up in [PR #4056](https://github.com/kagent-dev/kagent/pull/4056); all are called out in the current [v1.1.0 release notes](https://github.com/kagent-dev/kagent/releases/tag/v1.1.0).
- The same release notes also show the Substrate bump via [PR #4071](https://github.com/kagent-dev/kagent/pull/4071), so the kagent 1.1.0 line is still the reference point for current controller/Substrate behavior.

## Merged PRs by repo

None in window.

## Watch list

- Re-test controller runtime TLS behavior from [PR #4036](https://github.com/kagent-dev/kagent/pull/4036): port `8444`, service DNS naming, trust roots, and upgrade behavior are the most likely omni-viper sharp edges.
- Re-test shared WorkerPools with [PR #3631](https://github.com/kagent-dev/kagent/pull/3631) plus [PR #4056](https://github.com/kagent-dev/kagent/pull/4056): namespaced installs must include the WorkerPool namespace in normal watch scope/RBAC.
- Keep tracking the current stable release, [kagent v1.1.0](https://github.com/kagent-dev/kagent/releases/tag/v1.1.0), until a newer kagent-dev release or merged PR materially changes the demo story.

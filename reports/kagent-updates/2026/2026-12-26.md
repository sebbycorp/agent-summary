# kagent-updates - 2026-12-26

**No in-window upstream changes landed after the last report: kagent had no merged PRs, no commits, and no new releases since 2026-12-25; for omni-viper, the practical watch items remain the already-shipped 1.1.x auth/egress and session/workspace changes that are newer than kagent Enterprise alpha12 / Agent Substrate 0.6.**

## Releases

None in window.

Current latest tags to track:
- **kagent stable:** [v1.1.1](https://github.com/kagent-dev/kagent/releases/tag/v1.1.1)
- **kagent prerelease:** [v1.1.0-rc1](https://github.com/kagent-dev/kagent/releases/tag/v1.1.0-rc1)

## Highlights

- **No new merged PRs or commits were found in-window for [kagent](https://github.com/kagent-dev/kagent)** from the repo search plus merged-PR and commit queries run for changes since the prior report date.
- **No new releases were published in-window:** current latest stable remains [kagent v1.1.1](https://github.com/kagent-dev/kagent/releases/tag/v1.1.1), published 2026-12-23. Its release notes call out backports for malformed tool-call rejection, upgrade/rollback coverage, and RFC 8693 Actor JWT token exchange. ([release](https://github.com/kagent-dev/kagent/releases/tag/v1.1.1))
- **Current prerelease to keep testing against is still [v1.1.0-rc1](https://github.com/kagent-dev/kagent/releases/tag/v1.1.0-rc1):** it bundles notable newer platform work including [PR #4036](https://github.com/kagent-dev/kagent/pull/4036) for a TLS listener on runtime traffic and [PR #4041](https://github.com/kagent-dev/kagent/pull/4041) for model-endpoint telemetry.
- **For kagent Enterprise alpha12 / Agent Substrate 0.6 on omni-viper, the main gap is still 1.1-era auth and egress behavior:** [kagent v1.1.1](https://github.com/kagent-dev/kagent/releases/tag/v1.1.1) specifically includes backported RFC 8693 token-exchange work via [PR #4109](https://github.com/kagent-dev/kagent/pull/4109), which is newer than the stated baseline.
- **Session and workspace behavior remains worth explicit regression testing before demos:** prior-window changes like [PR #4025](https://github.com/kagent-dev/kagent/pull/4025) and [PR #4021](https://github.com/kagent-dev/kagent/pull/4021) are still the most relevant recent examples of upstream drift versus alpha12/Substrate 0.6.

## Merged PRs by repo

None in window.

## Watch list

- **Keep testing RFC 8693 / Actor JWT egress paths on omni-viper:** [kagent v1.1.1](https://github.com/kagent-dev/kagent/releases/tag/v1.1.1) includes the backport of [PR #4109](https://github.com/kagent-dev/kagent/pull/4109), so auth flows may differ from Enterprise alpha12 / Substrate 0.6.
- **Keep an eye on newer runtime-plane security and observability behavior:** [PR #4036](https://github.com/kagent-dev/kagent/pull/4036) added a TLS listener for runtime traffic, and [PR #4041](https://github.com/kagent-dev/kagent/pull/4041) records model endpoints on GenAI spans/metrics.
- **Continue validating session/workspace compatibility before customer demos:** [PR #4025](https://github.com/kagent-dev/kagent/pull/4025) and [PR #4021](https://github.com/kagent-dev/kagent/pull/4021) remain recent upstream changes likely to matter on older omni-viper baselines.

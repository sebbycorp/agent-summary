# agentdesktop-updates - 2026-12-18

agentdesktop landed device labels plus Cursor enterprise hooks for managed policy enforcement; no new releases shipped, and these changes are especially relevant for agentgateway-backed tool governance demos.

## Releases

- None in window.
- Latest stable for `agentdesktop` remains [v0.8.1](https://github.com/agentdesktop-dev/agentdesktop/releases/tag/v0.8.1), published 2026-12-09, including Cursor policy/telemetry management and earlier gateway OIDC sign-in fixes: [release](https://github.com/agentdesktop-dev/agentdesktop/releases/tag/v0.8.1).
- `agentdesktop` has no visible prerelease in the release feed: [releases](https://github.com/agentdesktop-dev/agentdesktop/releases).
- `website` has no releases: [repo](https://github.com/agentdesktop-dev/website).

## Highlights

- Only `agentdesktop` changed in the window; `website` still shows no activity since October: [repo](https://github.com/agentdesktop-dev/agentdesktop), [repo](https://github.com/agentdesktop-dev/website).
- Merged [PR #344](https://github.com/agentdesktop-dev/agentdesktop/pull/344) adds `programs.cursor.hooks`, letting agentdesktop write managed Cursor enterprise `hooks.json` entries on every platform.
- That means demos can now show centrally managed Cursor hook enforcement such as `beforeMCPExecution` policy checks, directly relevant to agentgateway-mediated tool use and MCP/package blocking flows: [PR #344](https://github.com/agentdesktop-dev/agentdesktop/pull/344).
- Cursor hook entries are written ahead of telemetry hooks and are not filtered by event or entry fields, so advanced hook settings like `failClosed`, `timeout`, `matcher`, and `loop_limit` are now available through policy: [commit](https://github.com/agentdesktop-dev/agentdesktop/commit/a708c9fe1be03d617daa43ccd2c1c34e859c4e47).
- Merged [PR #343](https://github.com/agentdesktop-dev/agentdesktop/pull/343) adds `controller.labels` to local config, sends them in the daemon `Hello`, validates them server-side, stores them on devices, and shows them in controller device views.
- Those device labels are not used for assignment yet, but the PR explicitly says assignments are next, so fleet targeting and demo segmentation look imminent: [PR #343](https://github.com/agentdesktop-dev/agentdesktop/pull/343).
- For agentgateway demos spanning Copilot CLI, Claude Code, Pi, and OpenCode, the biggest practical change is better policy surface area in Cursor rather than a release cut; no new binary/package release currently carries these merges: [releases](https://github.com/agentdesktop-dev/agentdesktop/releases).
- The rest of the merged work in-window was build/dependency maintenance plus a release-build tweak in [PR #340](https://github.com/agentdesktop-dev/agentdesktop/pull/340), with no visible breaking API or CRD changes.

## Merged PRs by repo

| Repo | PR | Title | Author | Merged |
| --- | --- | --- | --- | --- |
| `agentdesktop` | [#344](https://github.com/agentdesktop-dev/agentdesktop/pull/344) | feat(cursor): write configured hooks to Cursor's enterprise hooks.json | ibalat | 2026-12-17 |
| `agentdesktop` | [#343](https://github.com/agentdesktop-dev/agentdesktop/pull/343) | feat(controller): device labels from the local configuration | ibalat | 2026-12-17 |
| `agentdesktop` | [#340](https://github.com/agentdesktop-dev/agentdesktop/pull/340) | build(controller): only require a built UI for release builds | yuval-k | 2026-12-17 |
| `agentdesktop` | [#349](https://github.com/agentdesktop-dev/agentdesktop/pull/349) | build(deps): bump chainguard/glibc-dynamic from `4f076ea` to `a6de530` | dependabot[bot] | 2026-12-17 |
| `agentdesktop` | [#352](https://github.com/agentdesktop-dev/agentdesktop/pull/352) | build(deps): bump library/node from 26.14.0-bookworm to 26.15.0-bookworm in /examples/enrollment | dependabot[bot] | 2026-12-17 |
| `agentdesktop` | [#346](https://github.com/agentdesktop-dev/agentdesktop/pull/346) | build(deps): bump softprops/action-gh-release from 3.0.5 to 3.0.6 | dependabot[bot] | 2026-12-17 |
| `agentdesktop` | [#351](https://github.com/agentdesktop-dev/agentdesktop/pull/351) | build(deps): bump library/rust from 1.100.0-trixie to 1.100.1-trixie in /examples/enrollment | dependabot[bot] | 2026-12-17 |
| `agentdesktop` | [#350](https://github.com/agentdesktop-dev/agentdesktop/pull/350) | build(deps): bump library/node from 26.14.0-bookworm to 26.15.0-bookworm | dependabot[bot] | 2026-12-17 |
| `agentdesktop` | [#348](https://github.com/agentdesktop-dev/agentdesktop/pull/348) | build(deps): bump library/rust from 1.100.0-trixie to 1.100.1-trixie | dependabot[bot] | 2026-12-17 |
| `agentdesktop` | [#347](https://github.com/agentdesktop-dev/agentdesktop/pull/347) | build(deps): bump taiki-e/install-action from 2.90.16 to 2.91.1 | dependabot[bot] | 2026-12-17 |
| `agentdesktop` | [#345](https://github.com/agentdesktop-dev/agentdesktop/pull/345) | build(deps): bump dtolnay/rust-toolchain from 683b588c487a69d01f6c6ddf40f036ff682cc2c8 to d915a31d3cb64096b97269d1c7dd6373c82e7d31 | dependabot[bot] | 2026-12-17 |

## Watch list

- No open RC or prerelease is visible for `agentdesktop`, so these new features are merged but not yet packaged into a newer release than [v0.8.1](https://github.com/agentdesktop-dev/agentdesktop/releases/tag/v0.8.1): [releases](https://github.com/agentdesktop-dev/agentdesktop/releases).
- Retest managed Cursor behavior with agentgateway-backed setups, especially enterprise hook ordering and fail-closed enforcement around MCP execution: [PR #344](https://github.com/agentdesktop-dev/agentdesktop/pull/344).
- Watch the follow-on work after [PR #343](https://github.com/agentdesktop-dev/agentdesktop/pull/343): the PR notes assignments will consume device labels next, which could materially change demo stories for per-fleet or per-segment policy rollout.
- No merged PRs in the window indicate breaking CRD/API changes, but device `Hello` now includes labels and controller device detail/list responses now surface them, so controller integrations should be smoke-tested after the next release: [PR #343](https://github.com/agentdesktop-dev/agentdesktop/pull/343).

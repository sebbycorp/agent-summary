# agentdesktop-updates - 2026-12-17

agentdesktop merged an OIDC recovery fix that directly improves agentgateway sign-in stability; no new releases shipped and `website` stayed idle.

## Releases

- None in window.
- Latest stable for `agentdesktop` remains [v0.8.1](https://github.com/agentdesktop-dev/agentdesktop/releases/tag/v0.8.1), published 2026-12-09, including Cursor policy/telemetry management and an earlier gateway OIDC sign-in tab fix: [release](https://github.com/agentdesktop-dev/agentdesktop/releases/tag/v0.8.1).
- `agentdesktop` has no current prerelease in the release feed: [releases](https://github.com/agentdesktop-dev/agentdesktop/releases).
- `website` has no releases: [repo](https://github.com/agentdesktop-dev/website).

## Highlights

- Only `agentdesktop` was pushed in the window; no `website` activity was found: [repo search](https://github.com/search?q=org%3Aagentdesktop-dev+pushed%3A%3E%3D2026-12-16&type=repositories).
- Merged [PR #342](https://github.com/agentdesktop-dev/agentdesktop/pull/342) fixes a forced OIDC refresh loop after the controller stream opens, directly affecting agentgateway-backed sign-in resilience.
- The fix now resets token recovery only after the stream proves stable for a period or ends cleanly, instead of immediately on stream open: [PR #342](https://github.com/agentdesktop-dev/agentdesktop/pull/342).
- If a refreshed token is rejected right after stream open with `Unauthenticated`, the agent now moves toward re-enrollment instead of silently refresh-looping; that is the main behavior to retest for Copilot CLI, Claude Code, Pi, and OpenCode through agentgateway: [PR #342](https://github.com/agentdesktop-dev/agentdesktop/pull/342).
- The merged commit also added targeted auth recovery regression coverage, including a case where every stream is rejected after open and a case where a stable stream allows the next silent refresh: [commit](https://github.com/agentdesktop-dev/agentdesktop/commit/c5adb7c9c27ed3189cd314cdd0c239b395ca3622).
- No release in the current window packages this fix yet, so environments pinned to [v0.8.1](https://github.com/agentdesktop-dev/agentdesktop/releases/tag/v0.8.1) will not have it until the next cut.

## Merged PRs by repo

| Repo | PR | Title | Author | Merged |
| --- | --- | --- | --- | --- |
| `agentdesktop` | [#342](https://github.com/agentdesktop-dev/agentdesktop/pull/342) | fix(agent): stop the forced OIDC refresh loop after the stream opens | jagansanikommu | 2026-12-16 |

## Watch list

- No open RC or prerelease is visible for `agentdesktop`: [releases](https://github.com/agentdesktop-dev/agentdesktop/releases).
- Watch for the next `agentdesktop` release to confirm it includes [PR #342](https://github.com/agentdesktop-dev/agentdesktop/pull/342) before relying on the OIDC recovery fix in demos.
- For omni-viper and agentgateway validation, retest controller rejection flows after sign-in for Copilot CLI, Claude Code, Pi, and OpenCode, especially the case where a stream opens and is then rejected with `Unauthenticated`: [PR #342](https://github.com/agentdesktop-dev/agentdesktop/pull/342).

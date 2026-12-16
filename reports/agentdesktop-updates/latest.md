# agentdesktop-updates - 2026-12-16

agentdesktop merged a targeted OIDC recovery fix with direct impact on agentgateway sign-in stability; no new releases shipped, and `website` stayed idle.

## Releases

- None in window. Latest stable for `agentdesktop` remains [v0.8.1](https://github.com/agentdesktop-dev/agentdesktop/releases/tag/v0.8.1), published 2026-12-09, with Cursor policy/telemetry management and a gateway OIDC sign-in tab fix in the release notes: [release](https://github.com/agentdesktop-dev/agentdesktop/releases/tag/v0.8.1).
- `agentdesktop` has no current prerelease in the release feed: [releases](https://github.com/agentdesktop-dev/agentdesktop/releases).
- `website` has no releases: [repo](https://github.com/agentdesktop-dev/website).

## Highlights

- `agentdesktop` was the only repo pushed in the window; `website` had no observed activity: [repo search](https://github.com/search?q=org%3Aagentdesktop-dev+pushed%3A%3E%3D2026-12-15&type=repositories).
- Merged [PR #342](https://github.com/agentdesktop-dev/agentdesktop/pull/342) fixes an agent-side OIDC refresh loop that could repeatedly force token refresh after the controller stream opened, then got rejected with `Unauthenticated`; that matters directly for agentgateway sign-in resilience across managed tools.
- The fix changes recovery semantics so refresh state resets only after the stream stays up for a stable period or ends cleanly, reducing retry storms and making re-enrollment happen sooner when a refreshed token is still rejected: [PR #342](https://github.com/agentdesktop-dev/agentdesktop/pull/342).
- For demos of Copilot CLI, Claude Code, Pi, and OpenCode through agentgateway, this is the main upstream change to retest: auth recovery after controller-side rejection should now avoid repeated silent refresh loops while preserving reconnect behavior: [PR #342](https://github.com/agentdesktop-dev/agentdesktop/pull/342).
- No new release has packaged the fix yet, so demo environments pinned to [v0.8.1](https://github.com/agentdesktop-dev/agentdesktop/releases/tag/v0.8.1) will not include it unless you build from `main` or a post-v0.8.1 artifact once published.
- Latest shipped baseline is still [v0.8.1](https://github.com/agentdesktop-dev/agentdesktop/releases/tag/v0.8.1), whose release notes already include Cursor policy/telemetry management and an earlier gateway OIDC sign-in tab fix: [release](https://github.com/agentdesktop-dev/agentdesktop/releases/tag/v0.8.1).

## Merged PRs by repo

| Repo | PR | Title | Author | Merged |
| --- | --- | --- | --- | --- |
| `agentdesktop` | [#342](https://github.com/agentdesktop-dev/agentdesktop/pull/342) | fix(agent): stop the forced OIDC refresh loop after the stream opens | jagansanikommu | 2026-12-16 |

## Watch list

- No new RCs or prereleases are published for `agentdesktop`: [releases](https://github.com/agentdesktop-dev/agentdesktop/releases).
- Watch for the next `agentdesktop` release to confirm [PR #342](https://github.com/agentdesktop-dev/agentdesktop/pull/342) is included before relying on the OIDC recovery fix in customer demos.
- For omni-viper/agentgateway validation, retest controller rejection flows for Copilot CLI, Claude Code, Pi, and OpenCode after sign-in, especially the case where a stream opens and is then rejected with `Unauthenticated`: [PR #342](https://github.com/agentdesktop-dev/agentdesktop/pull/342).

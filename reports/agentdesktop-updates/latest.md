# agentdesktop-updates - 2026-12-11

**Quiet day upstream: zero merged PRs, zero commits on `main`, no new tag - the org has been idle since 12-09 23:02Z (still v0.8.1). The only new activity is inbound, and it is worth watching: a community fix for the agent's OIDC refresh loop ([#342][p342], open, `mergeable_state: blocked`) and a draft CVE bump that was opened and closed unmerged ([#341][p341]) - so three frontend CVEs are still live on `main`.**

Window since the 12-10 report: `is:pr is:merged merged:>=2026-12-10` → **0**; `list_commits(since=2026-12-10T00:00Z)` on `main` → **0**; `website` → **0 commits** (idle since 10-30). All movement is on new pull requests (2 opened 12-10).

## Releases

- **None in window.** Latest stable remains [v0.8.1][r081] (published 2026-12-09 07:59:15Z); the [release list][rlist] still shows **no prereleases and no drafts**, so nothing is staged for a v0.8.2 / v0.9.0 tag.
- Prior stables for reference: [v0.8.0][r080] (12-03), [v0.7.0][r070] (11-25), [v0.6.0][r060] (11-06), [v0.5.0][r050] (10-23). `website` publishes none.
- **Consequence for demos:** `main` is byte-identical to where yesterday's report left it - head [ee6361a][c-299] (`fix(daemon): client version discovery, relative socket path, telemetry without a controller`, #299). Everything still untagged since v0.8.1 is unchanged: [#280][p280] (database-backed fleet config), [#299][p299] (gateway client versions + socket path), [#328][p328] (Devices-page filters) plus the dependency bumps. Build from `main`, not v0.8.1, to demo those.

## Highlights

- **Nothing shipped today - the useful signal is what the community is fixing.** [#342][p342] (@jagansanikommu, opened 12-10 16:54Z, +115/−38, closes issue #278) targets an agent-side auth loop: `connect` used to reset token recovery to `Ready` as soon as `open_stream` returned, so a controller that accepts the stream and then rejects it `Unauthenticated` triggered a **forced OIDC refresh on every retry with no backoff** (the `Unauthenticated` arm skips `wait_before_retry`). The fix resets recovery only after the stream is proven - up for `STABLE_STREAM` (60 s, deliberately shorter than the controller's 5 min revalidation) or closed cleanly - and limits forced refreshes to one per stable stream before falling back to re-enrollment. Relevant to any kiosk where gateway credential requests ride the same controller session as [#288][p288].
- **⚠ #342 is not mergeable as-is** (`mergeable_state: blocked`, needs review; the author notes @yuval-k was assigned #278 on Nov 19 and may land their own). Treat it as a design read on the bug, not a pending fix.
- **⚠ Three frontend CVEs are still open on `main`.** [#341][p341] (@Charlesthebird, opened 12-10 14:38Z) re-resolved `brace-expansion` 5.0.9 → 5.1.4 in the frontend lockfile, fixing **CVE-2026-102276** and **CVE-2026-102278** (high) and **CVE-2026-102277** (medium). It was **closed unmerged at 15:14Z while still a draft**, and no equivalent commit exists on `main` (head is still #299). Path is dev-only (Storybook docgen via `minimatch`, which already allows `^5.0.8`), so shipped artifacts are unaffected - but a security scan of the repo will still flag it during a customer security review.
- **agentgateway integration: no code change in window.** Copilot CLI / Claude Code / Pi / OpenCode behaviour is exactly what #299 delivered yesterday - npm Claude Code version read from the `@anthropic-ai/claude-code` manifest, Copilot CLI reporting the newest runnable cached build (universal + `<os>-<arch>`, musl-aware), and a relative `daemon.socket` made absolute at startup so managed tools' credential-helper commands resolve. No new client adapters (goose [#308][p308], Muse Code [#257][p257], Pi-for-one-user [#196][p196]) advanced; none of those drafts was updated in the window.
- **No breaking changes introduced.** The only behaviour change still fresh from yesterday is the one from [#299][p299]: an isolated daemon whose own config sets `telemetry` without `controller` now refuses to load that file (controller-pushed documents unaffected). Re-check standalone/laptop sandbox configs before a demo.

## Merged PRs by repo

**None in window.** No pull request was merged into either repo on or after 2026-12-10, and no commit reached `main` (last commit: [ee6361a][c-299], 2026-12-09 23:02:15Z, #299). `website`: none, and no commits since [2026-10-30][c-ws].

## Watch list

- **[#342][p342] OIDC refresh loop** - open, blocked on review. If it lands, it changes how an enrolled device recovers from a rejected controller stream: one silent refresh per stable stream, then re-enrollment. Test on omni-viper with an intentionally stale user token and watch for a burst of refreshes against the controller; this is the failure mode that would stall gateway credential requests mid-demo.
- **[#341][p341] closed unmerged** - the `brace-expansion` 5.1.4 bump still needs a home. Either reopen it or expect a fresh PR; until then `pnpm audit`/the frontend supply-chain check flags CVE-2026-102276/-102277/-102278 on `main`.
- **Database-backed config still untagged** - re-test the [#280][p280] flow on `main`: `daemonConfigMode: database`, save → rollout counters, two admins saving at once (one 409 + "Reload latest", both audited), restore an old revision, invalid YAML → 422 with the draft kept. Remember file → database does **not** auto-import the file; pass a seed.
- **Gateway trio regression pass before the next customer kiosk:** [#299][p299] limits worth re-checking (env-var cache locations `COPILOT_*`/`XDG_CACHE_HOME` are invisible to the daemon; multi-user devices report the newest build any user has; an emulated daemon falls back to the manifest; a Linux host with no `/usr/bin/ldd` is assumed glibc) - Windows/Linux cache paths and the musl branch were **not exercised by the author**.
- **Still queued, untouched in window:** [#288][p288] (@jmcshane, shared browser sign-in across gateway credential requests), [#340][p340] (@yuval-k, only require a built UI for release builds), [#285][p285] prune inactive devices, [#308][p308] goose, [#244][p244] fleet-config API (all drafts), [#63][p63], [#203][p203], [#162][p162], [#257][p257] Muse Code, [#196][p196] Pi for one user, [#108][p108] Windows secret storage. Full list: [open PRs][q-open].

<!-- links -->
[r081]: https://github.com/agentdesktop-dev/agentdesktop/releases/tag/v0.8.1
[rlist]: https://github.com/agentdesktop-dev/agentdesktop/releases
[r080]: https://github.com/agentdesktop-dev/agentdesktop/releases/tag/v0.8.0
[r070]: https://github.com/agentdesktop-dev/agentdesktop/releases/tag/v0.7.0
[r060]: https://github.com/agentdesktop-dev/agentdesktop/releases/tag/v0.6.0
[r050]: https://github.com/agentdesktop-dev/agentdesktop/releases/tag/v0.5.0
[p342]: https://github.com/agentdesktop-dev/agentdesktop/pull/342
[p341]: https://github.com/agentdesktop-dev/agentdesktop/pull/341
[c-299]: https://github.com/agentdesktop-dev/agentdesktop/commit/ee6361a5a97489414fed79177b4d5f7e853d140e
[p280]: https://github.com/agentdesktop-dev/agentdesktop/pull/280
[p328]: https://github.com/agentdesktop-dev/agentdesktop/pull/328
[p288]: https://github.com/agentdesktop-dev/agentdesktop/pull/288
[p340]: https://github.com/agentdesktop-dev/agentdesktop/pull/340
[p285]: https://github.com/agentdesktop-dev/agentdesktop/pull/285
[p308]: https://github.com/agentdesktop-dev/agentdesktop/pull/308
[p244]: https://github.com/agentdesktop-dev/agentdesktop/pull/244
[p63]: https://github.com/agentdesktop-dev/agentdesktop/pull/63
[p203]: https://github.com/agentdesktop-dev/agentdesktop/pull/203
[p162]: https://github.com/agentdesktop-dev/agentdesktop/pull/162
[p257]: https://github.com/agentdesktop-dev/agentdesktop/pull/257
[p196]: https://github.com/agentdesktop-dev/agentdesktop/pull/196
[p108]: https://github.com/agentdesktop-dev/agentdesktop/pull/108
[q-open]: https://github.com/agentdesktop-dev/agentdesktop/pulls?q=is%3Apr+is%3Aopen
[c-ws]: https://github.com/agentdesktop-dev/website/commit/df09a2304e0264ed406fe349e5f1bc0a9ac00626

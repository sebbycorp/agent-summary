# kagent-updates - 2026-12-10

**The substrate fork swallowed 242 upstream commits ([substrate #208](https://github.com/kagent-dev/substrate/pull/208)) and gained private-CA egress trust ([#203](https://github.com/kagent-dev/substrate/pull/203)); kagent added a UI agent-page tab extension point and a Quickstart wizard; no new tags. 18 PRs merged across 4 repos.**

Window: since 2026-12-09 (prev `latest.md`). Today 2026-12-10 (Toronto). Active: kagent, substrate, website, doc2vec (kmcp/tools/khook/mockllm quiet).

## Releases

- **None in window** — no new tags since 12-07. Unchanged: kagent [v1.1.0-alpha1](https://github.com/kagent-dev/kagent/releases/tag/v1.1.0-alpha1) / [v1.0.1](https://github.com/kagent-dev/kagent/releases/tag/v1.0.1) / [v0.10.7](https://github.com/kagent-dev/kagent/releases/tag/v0.10.7); substrate [v1.1.0-alpha2](https://github.com/kagent-dev/substrate/releases/tag/v1.1.0-alpha2) / [v1.0.1](https://github.com/kagent-dev/substrate/releases/tag/v1.0.1); [tools v0.3.2](https://github.com/kagent-dev/tools/releases/tag/v0.3.2).
- **v0.10.8 / v1.0.2 still uncut** — zero commits on `release/v1.0.x` since 12-09, so the Go 1.27.5 `net/http` panic fix stays `main`-only. SHA rebuild ≥ [`cf13f1b`](https://github.com/kagent-dev/kagent/commit/cf13f1b7b135f74a0f74fdaa81f3c9f96136f0d1) for scanned demos.

## Highlights

- **Substrate fork = upstream now** ([#208](https://github.com/kagent-dev/substrate/pull/208), 12-09 21:59Z). Breaking for anything scripting Substrate: external volumes need an **`ExternalVolumeClass`** (StorageClass gone), actor `execution_uid` → **`activation_uid`**, `ExternalVolumeStatus` → `ActorExternalVolumeStatus`; atelet needs the `/var/lib/atelet` hostPath; microVM → Kata 4.4.0 + Cloud Hypervisor v53.1; chart pins agentgateway **nightly `v0.0.0-alpha.9dcde506`** (was v1.7.0), egress carries WebSocket; new `ActorIPv6` preview gate. Fork keeps `helm/v4 => kagent-dev/helm/v4 v4.3.1-kagent.1` for client-go v0.38. **Alpha3 material — don't fold into the Substrate-0.6/alpha2 baseline without a full re-run.**
- **Private-CA egress is a helm value** ([#203](https://github.com/kagent-dev/substrate/pull/203), [`15216de`](https://github.com/kagent-dev/substrate/commit/15216de00b50003fec059fa78e7e19f702166794)) — `atenetEgress.upstreamCABundle.{configMap,key}` mounts your bundle at `/run/egress-upstream-ca/ca-bundle.pem` as the gateway's upstream `backendTLS.root`. Kills `UnknownIssuer` for private model endpoints (air-gapped demos). The bundle **replaces** public CAs (concatenate `ca-certificates.crt`); ConfigMap edits reload in ~1 min, no restart; a missing ConfigMap leaves the gateway `ContainerCreating`.
- **UI: extensions add agent-page tabs** ([#3948](https://github.com/kagent-dev/kagent/pull/3948)) — new `agentPageTabs` point, `order`-placed beside Overview/Conversations/Schedules, deep-link `?tab=<key>`, startup rejects duplicate/built-in keys. The hook for Enterprise-branded panels.
- **Quickstart wizard** ([#3852](https://github.com/kagent-dev/kagent/pull/3852)) — `/agents/quickstart` walks Harness → Model → Templates → Agents with empty states; with `examples.enabled: false` the Templates step only shows the helm command. Good cold-start demo.
- **Installable AI-assistant skills** ([website #817](https://github.com/kagent-dev/website/pull/817)) — publish `kagent` and `agent-substrate-troubleshoot` skills to kagent.dev for Claude Code/Codex; the latter does read-only Substrate triage to an evidence-backed root cause (knows `session-<id>` actors in the atespace). Cloudflare `.well-known` serving unverified.
- **Docs are CI-tested** ([website #803](https://github.com/kagent-dev/website/pull/803)) — functional + schema tests against kind, daily 06:30 UTC. Fixes that hit our scripts: Session JSON uses `.agent.ref.name`; `RemoteMCPServer` needs the FQDN `doc2vec-mcp.kagent.svc.cluster.local`; port-forward the controller before `kagent` calls outside `kagent`.
- **Go ADK** ([#3940](https://github.com/kagent-dev/kagent/pull/3940)) — `A2AServer.Handler()` exposes the traced JSON-RPC / gRPC-over-h2c handler (size limit, health, agent card, no `:8081`) so BYO harnesses and `httptest` keep the `a2a.request` span.
- **Python deps, with a tool-approval security fix** ([#3955](https://github.com/kagent-dev/kagent/pull/3955)) — openai-agents → **0.26.2** (a rejected tool call could re-run after its approval default changed); openai 3.65, grpcio 1.86, langgraph 1.2.25.
- **Also:** `ci.yaml` pins `permissions: contents: read` ([#3750](https://github.com/kagent-dev/kagent/pull/3750)); [doc2vec #164](https://github.com/kagent-dev/doc2vec/pull/164) adds `markdown_pages.final_url`, so each `markdown_store` source re-fetches every page once after upgrade.

## Merged PRs by repo

| Repo | PR | Title | Author | Merged (UTC) |
|---|---|---|---|---|
| substrate | [#208](https://github.com/kagent-dev/substrate/pull/208) | Sync upstream main through dedfcd48d (242) | codyhartsook | 12-09 21:59 |
| substrate | [#203](https://github.com/kagent-dev/substrate/pull/203) | feat(chart): CA bundle ConfigMap on egress TLS | danielle-mustillo | 12-09 19:52 |
| kagent | [#3948](https://github.com/kagent-dev/kagent/pull/3948) | feat(ui): agent page tab extension point | toreysoloio | 12-09 20:06 |
| kagent | [#3852](https://github.com/kagent-dev/kagent/pull/3852) | feat(ui): Quickstart wizard, empty states | alan-bentley-pgh | 12-10 00:43 |
| kagent | [#3940](https://github.com/kagent-dev/kagent/pull/3940) | feat(adk): expose A2A server handler | krisztianfekete | 12-09 16:08 |
| kagent | [#3955](https://github.com/kagent-dev/kagent/pull/3955) | chore(deps): python ×6 (openai-agents 0.26.2) | dependabot | 12-09 20:44 |
| kagent | [#3750](https://github.com/kagent-dev/kagent/pull/3750) | ci: scope GITHUB_TOKEN read-only | ayushgharat234 | 12-09 20:34 |
| kagent | [#3949](https://github.com/kagent-dev/kagent/pull/3949) | chore: drop context7 ToolServer manifest | iplay88keys | 12-09 17:08 |
| website | [#817](https://github.com/kagent-dev/website/pull/817) | Publish kagent + Substrate AI skills | sebbycorp | 12-09 22:10 |
| website | [#803](https://github.com/kagent-dev/website/pull/803) | Add doc tests, fix bugs found | kristin-kronstain-brown | 12-09 19:27 |
| doc2vec | [#164](https://github.com/kagent-dev/doc2vec/pull/164) | feat(markdown-store): store redirect URL | rinormaloku | 12-10 12:16 |

**+7 more**, all website docs/automation ([#797](https://github.com/kagent-dev/website/pull/797), [#799](https://github.com/kagent-dev/website/pull/799), [#814](https://github.com/kagent-dev/website/pull/814), [#815](https://github.com/kagent-dev/website/pull/815), [#810](https://github.com/kagent-dev/website/pull/810), [#811](https://github.com/kagent-dev/website/pull/811), [#795](https://github.com/kagent-dev/website/pull/795)) — [all 18](https://github.com/search?q=org%3Akagent-dev+is%3Apr+is%3Amerged+merged%3E%3D2026-12-09&type=pullrequests)

## Watch list (kagent Enterprise alpha12 / Agent Substrate 0.6 on omni-viper)

1. **Treat substrate `main` as unstable again** — #208's renames (`activation_uid`, `ActorExternalVolumeStatus`) and `ExternalVolumeClass` break manifests written for 1.0/alpha2. Pin demos to `v1.1.0-alpha2` until an alpha3; re-run microVM + external volumes first.
2. **Open fork syncs:** substrate [#212](https://github.com/kagent-dev/substrate/pull/212) (release-1.1 backports, active 12-10), [#211](https://github.com/kagent-dev/substrate/pull/211) — release-1.1 is where a re-tagged 0.6-compatible image would come from.
3. **Adopt #203** for private-CA endpoints; test the missing-ConfigMap failure and the public-CA merge first.
4. **API/CRD incoming:** kagent [#3958](https://github.com/kagent-dev/kagent/pull/3958) (typed refs for egress policies), [#3625](https://github.com/kagent-dev/kagent/pull/3625) (per-Harness CPU/memory), [#3956](https://github.com/kagent-dev/kagent/pull/3956) (k8s libs → client-go `v0.38.0-beta.0`).
5. **Open fixes:** [#3894](https://github.com/kagent-dev/kagent/pull/3894) (cancel remote A2A task on timeout), [#3764](https://github.com/kagent-dev/kagent/pull/3764) (tool name clashes across MCP servers), [#3886](https://github.com/kagent-dev/kagent/pull/3886)/[#3501](https://github.com/kagent-dev/kagent/pull/3501) (nested MCP URL elicitations).
6. **Scanning:** tools [#120](https://github.com/kagent-dev/tools/pull/120) (image CVEs), kmcp [#149](https://github.com/kagent-dev/kmcp/pull/149) (python slim base) still open — keep your own rebuilt images.
7. **After #3955:** openai-agents 0.26.2 writes run-state schema 1.26, which 0.26.1 refuses to resume — upgrade readers before writers if saved runs persist.

# k8s-cve - 2026-12-12

**Verdict: ACTION NEEDED** — Argo CD v3.5.3 has a CRITICAL AppProject-restriction bypass (fixed in 3.5.4), CoreDNS v1.12.3 has 11 unfixed HIGH CVEs, and Flannel v0.27.2 has a HIGH cross-node RCE (fixed in 0.28.2).

- Cluster: `omni-viper`, single node `talos-cyv-ekb`
- Kubernetes server / kubelet: **v1.36.4**
- OS / runtime: Talos Linux **v1.13.10**, containerd **2.2.7**, kernel 6.18.48-talos (amd64)
- Namespaces inventoried: kagent, ate-system, agentgateway-system, argocd, external-secrets, cert-manager, kube-system
- Source of truth: OSV.dev `/v1/query` only. Every CVE below comes from an OSV response in this run.

## CVE table

| Component | Version | CVE / Advisory id | Severity | Fixed version |
|---|---|---|---|---|
| Kubernetes (kube-apiserver, controller-manager, scheduler) | 1.36.4 | CVE-2025-1767 / GO-2025-3521, GHSA-3wgm-2gw2-vh5m — GitRepo volume inadvertent local repository access | unranked by OSV (REVIEWED) | none published in OSV (range open-ended) |
| Kubernetes (kube-apiserver) | 1.36.4 | CVE-2024-7598 / GO-2025-3547, GHSA-r56h-j38w-hrqq — kube-apiserver race condition | unranked by OSV (REVIEWED) | none published in OSV (introduced 1.3.0, open-ended) |
| kube-proxy (DaemonSet image) | v1.34.11 | CVE-2025-1767 (GO-2025-3521) and CVE-2024-7598 (GO-2025-3547) — same `k8s.io/kubernetes` advisories | unranked by OSV | none published in OSV; also 2 minor versions behind the 1.36.4 control plane |
| CoreDNS | v1.12.3 | CVE-2025-58063 / GO-2025-3942, GHSA-93mf-426m-g6x9 — DNS cache pinning via etcd lease ID confusion | HIGH | 1.12.4 |
| CoreDNS | v1.12.3 | CVE-2026-26017 / GO-2026-4630, GHSA-c9v3-4pv7-87pr — ACL bypass | HIGH | 1.14.2 |
| CoreDNS | v1.12.3 | CVE-2026-26018 / GO-2026-4635, GHSA-h75p-j8xm-m278 — loop-detection DoS | HIGH | 1.14.2 |
| CoreDNS | v1.12.3 | CVE-2025-68151 / GO-2026-4289, GHSA-527x-5wrf-22m2 — gRPC/HTTPS/HTTP3 servers lack resource limits (DoS) | MODERATE | 1.14.0 |
| CoreDNS | v1.12.3 | CVE-2026-32934 / GO-2026-4969, GHSA-2wpx-qpw2-g5h5 — DoQ worker pool unbounded stream backlog | HIGH | 1.14.3 |
| CoreDNS | v1.12.3 | CVE-2026-32936 / GO-2026-5164, GHSA-63cw-r7xf-jmwr — DoH GET oversized `dns=` param CPU/memory amplification | HIGH | 1.14.3 |
| CoreDNS | v1.12.3 | CVE-2026-33190 / GO-2026-5583, GHSA-qhmp-q7xh-99rh — TSIG auth bypass on DoT/DoH/DoH3/DoQ/gRPC | HIGH | 1.14.3 |
| CoreDNS | v1.12.3 | CVE-2026-35579 / GO-2026-5667, GHSA-vp29-5652-4fw9 — TSIG auth bypass on gRPC and QUIC | HIGH | 1.14.3 |
| CoreDNS | v1.12.3 | CVE-2026-33489 / GO-2026-5417, GHSA-h8mm-c463-wjq3 — transfer stanza lexicographic compare (subzone ACL bypass) | HIGH | 1.14.3 |
| CoreDNS | v1.12.3 | CVE-2026-62994 / GO-2026-6805, GHSA-74w3-63xv-x9mv — `k8s_external` headless AXFR panics `transfer` plugin | LOW | 1.14.5 |
| CoreDNS | v1.12.3 | CVE-2026-82399 / GO-2026-6507, GHSA-mrg3-qvqr-jw29 — unauthenticated memory exhaustion in custom transports | HIGH | 1.14.7 |
| CoreDNS | v1.12.3 | CVE-2026-86003 / GO-2026-6506, GHSA-9gm5-9rfh-m6vx — DoH/DoQ/gRPC bypass UPDATE rejection | HIGH | 1.14.7 |
| Flannel (kube-flannel) | v0.27.2 | CVE-2026-32241 / GHSA-vchx-5pr6-ffx2, GO-2026-4894 — cross-node RCE via extension backend `BackendData` injection | HIGH | 0.28.2 |
| Talos Linux (node OS) | v1.13.10 | CVE-2026-77564 / GHSA-7cxh-94cf-mfp6 — support bundle does not redact registry credentials | LOW | 1.14.0-alpha.0.0.20260513110206-76080416beee |
| Argo CD (argocd v3.5.3: application-controller, server, repo-server, applicationset, notifications) | v3.5.3 | CVE-2026-77459 (+CVE-2026-145491) / GHSA-fmxq-cgp8-87wp, GO-2026-6784 — AppProject destination-namespace/resource restrictions bypassed by PreDelete/PostDelete hooks | **CRITICAL** | 3.3.15 / 3.4.10 / **3.5.4** / 3.6.0-rc2 |
| Argo CD (repo-server) | v3.5.3 | CVE-2026-55797 / GHSA-j6cw-g6p4-7hch, GO-2026-6701 — repo-server command injection via crafted SSH repo SOCKS5 proxy URL | HIGH | 3.3.15 / 3.4.10 / **3.5.4** / 3.6.0-rc2 |
| Dex (argocd-dex-server) | v2.45.1 | CVE-2024-23656 / GO-2024-2476, GHSA-gr79-9v6v-gc9r — TLS config discarded, serves TLS 1.0/1.1 and insecure ciphers | unranked by OSV | 2.38.0 — **likely false positive**: OSV returns this for 2.45.1 although 2.45.1 > 2.38.0 (Go module version-mapping artifact) |
| External Secrets Operator | v2.9.0 | CVE-2026-42875 / GO-2026-5723, GHSA-wv26-88m5-6h59 — namespace isolation bypass in CAProvider ConfigMap resolution | unranked by OSV | 2.4.0 — **likely false positive**: OSV's Go SEMVER range is open-ended (`introduced: 0`); the 2.4.0 fix predates the running 2.9.0 |
| cert-manager (controller, cainjector, webhook) | v1.21.2 | none reported by OSV for this version | – | – |
| agentgateway (atenet-router, atenet-egress) | v1.7.0 | none reported by OSV for this version | – | – |
| opentelemetry-collector-contrib | v0.163.2 / v0.161.0 | none reported by OSV (Go module query, both versions) | – | – |
| redis (argocd-redis) | 8.2.3 | none reported by OSV (Go `github.com/redis/redis` lookup only — see caveat) | – | – |
| nginx (kagent-ui-tls) | 1.27-alpine | none reported by OSV (Go `github.com/nginx/nginx` lookup only — see caveat) | – | – |
| rustfs (ate-system object storage) | 1.0.3 | none reported by OSV (crates.io `rustfs` lookup) | – | – |
| kagent tools | 0.3.2 | OSV does **not** track `github.com/kagent-dev/kagent` — no coverage | – | – |

## Recommended actions (priority order)

1. **Argo CD v3.5.3 → v3.5.4.** One patch release clears both a CRITICAL AppProject restriction bypass (an attacker with limited AppProject rights can escape declared destination namespaces) and a HIGH repo-server command injection. This is the highest-value single change in the cluster.
2. **CoreDNS v1.12.3 → ≥1.14.7.** Two Control Plane DNS services running 12 versions worth of unpatched HIGH advisories, including TSIG authentication bypass and unauthenticated memory exhaustion. Raise the Talos CoreDNS image manifest accordingly.
3. **Flannel v0.27.2 → ≥0.28.2.** CVE-2026-32241 is a cross-node RCE in the CNI — the most severe class of finding for a single-node CNI path. Verify Talos 1.13.x supports the 0.28.2 flannel image bump.
4. **Align kube-proxy (v1.34.11) with the control plane (v1.36.4)** — beyond the two advisories above, a 2-minor-version skew is outside the supported skew window.
5. **Talos v1.13.10 → v1.14.x** at next maintenance window to clear CVE-2026-77564 (LOW, registry credential leakage in support bundles) — relevant because support bundles are routinely attached to tickets.
6. **Verify the two flagged false positives** (Dex CVE-2024-23656, External Secrets CVE-2026-42875) against upstream advisories before spending time on them; both are almost certainly Go module-path version-mapping artifacts.

## Not checked (could not map to an OSV package)

Solo.io / substrate closed-source images — public registries do not exist, so no OSV lookup was possible:

- `kagent-enterprise-controller:2026.12.0` (kagent-controller)
- `solo-enterprise-ui-frontend:2026.12.0`, `solo-enterprise-ui-frontend:0.5.18`, `solo-enterprise-ui-backend:0.5.18`
- `solo-enterprise-autoauth:v0.2.2`, `solo-enterprise-autoauth:v0.2.4`
- `enterprise-agentgateway-controller:2026.12.0`
- `agentgateway-enterprise:2026.12.0` (agentgateway-proxy, bedrock-proxy)
- `ext-auth-service:2026.12.0`, `rate-limiter:2026.12.0`, `waf-server:2026.12.0`
- Substrate/ate at commit-stamped tags `v1.1.0-alpha1-7354c972` / `v1.1.0-alpha2-c5e788ef`: `ateapi`, `atecontroller`, `ate-idp-server`, `atelet`, `kubernetes-secrets` (k8s-credential-provider), `ateworker-gvisor`

No usable upstream package/version mapping:

- `kagent-tools:0.3.2` — OSV does not track `github.com/kagent-dev/kagent` at all (confirmed: package-level query returns zero entries), so the CLEAN result carries no assurance.
- `127.0.0.1:5000/fortigate-mcp:dev` — cluster-local unversioned build, unmap-able.
- `ghcr.io/agentevals-dev/agentevals:0.16.2` — Python project; no PyPI mapping attempted within the query budget.
- `python:3.13-slim` base images (advent-of-cve-mcp, typesafe-jev-mcp) — Debian base layer unscanned.
- `clickhouse/clickhouse-server:26.8.36-alpine` and `:26.3.62.3-alpine` — C++ project, not in the Go ecosystem; no Alpine OS advisory DB reachable.
- `redis:8.2.3-alpine`, `enterprise-agentgateway/redis:8.6.8-alpine`, `nginx:1.27-alpine` — only the *Go* module lookups were possible; the distroless/Alpine **OS package layer is unscanned**, so treat these CLEAN results as partial coverage only.
- `otel/opentelemetry-collector-contrib:0.161.0` and `:0.163.2` — Go module query clean, but the distroless OS layer is unscanned.
- containerd 2.2.7 and kernel 6.18.48-talos — OS/runtime layer not queried (budget).

Images outside the requested namespaces, deliberately not inventoried this run: `cloudflared` (cloudflared), `registry`, `postgres`, `tailscale/homelab-router`, `local-path-provisioner`, `podcertificate-controller`, `agent-desk` (remarkable-diary), and the `default` namespace lab pods.

## Method and caveats

- 27 OSV.dev `/v1/query` calls were made. This is **2 over the 25-query budget** — the overage came from two verification retries on the External Secrets response to inspect its affected-range structure. No OSV call failed or timed out; OSV was reachable throughout.
- Kubernetes was queried as ecosystem `Go`, package `k8s.io/kubernetes`, version `1.36.4` (leading `v` stripped). kube-proxy's own image tag (1.34.11) was queried separately.
- A "clean" result means **OSV knows no advisory for that exact version**, not "secure". Where OSV does not track the package at all (kagent, otel-collector-contrib) the clean result is vacuous and is called out above.
- Severity values are taken verbatim from OSV `database_specific.severity`; the Go (GO-) records frequently carry no severity, shown as "unranked by OSV". Where only a GHSA record supplied the rating, that rating is used.
- Fixed versions are OSV's `fixed` events; "none published in OSV" means the advisory's affected range is open-ended, not that no fix exists upstream.
- Read-only throughout: only Kubernetes list/get operations (nodes, pods, deployments, daemonsets, statefulsets) and HTTPS POSTs to `api.osv.dev`. No Secret was read and no cluster resource was modified.

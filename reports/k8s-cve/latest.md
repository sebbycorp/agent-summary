# k8s-cve - 2026-12-10

**Verdict: ACTION NEEDED** — 1 CRITICAL (Argo CD v3.5.3, fixed in v3.5.4) plus HIGH-severity findings in CoreDNS v1.12.3, Flannel v0.27.2 and kube-proxy skew.

- Cluster: `omni-viper` — single node `talos-cyv-ekb`, Kubernetes **v1.36.4**, Talos **v1.13.10**, containerd **2.2.7**, kernel 6.18.48-talos, amd64.
- All findings below come from live OSV.dev (`/v1/query`) responses in this session. Nothing is inferred from memory.
- Query budget honoured: ~22 of 25 OSV calls used; every row has an OSV backing.

## CVE table

| Component | Version | CVE / Advisory | Severity | Fixed version |
|---|---|---|---|---|
| Kubernetes (apiserver, controller-manager, scheduler) | v1.36.4 | CVE-2025-1767 / GO-2025-3521 / GHSA-3wgm-2gw2-vh5m — GitRepo volume inadvertent local repository access | not rated by OSV | not given in OSV |
| Kubernetes (kube-apiserver) | v1.36.4 | CVE-2024-7598 / GO-2025-3547 / GHSA-r56h-j38w-hrqq — race condition | not rated by OSV | not given in OSV |
| kube-proxy (skew vs control plane) | v1.34.11 | CVE-2025-1767 / GO-2025-3521; CVE-2024-7598 / GO-2025-3547 | not rated by OSV | not given in OSV |
| Argo CD (quay.io/argoproj/argocd) | v3.5.3 | **CVE-2026-77459** / GHSA-fmxq-cgp8-87wp / GO-2026-6784 — AppProject destination-namespace & resource restrictions bypassed by PreDelete hooks | **CRITICAL** | 3.5.4 (also 3.6.0-rc2 / 3.4.10 / 3.3.15) |
| Argo CD (repo-server) | v3.5.3 | CVE-2026-55797 / GHSA-j6cw-g6p4-7hch / GO-2026-6701 — command injection via crafted SSH repo SOCKS5 proxy URL | HIGH | 3.5.4 |
| CoreDNS (registry.k8s.io/coredns/coredns) | v1.12.3 | CVE-2025-58063 / GHSA-93mf-426m-g6x9 — DNS cache pinning via etcd lease ID confusion | HIGH | 1.12.4 |
| CoreDNS | v1.12.3 | CVE-2026-26017 / GHSA-c9v3-4pv7-87pr — ACL bypass | HIGH | 1.14.2 |
| CoreDNS | v1.12.3 | CVE-2026-26018 / GHSA-h75p-j8xm-m278 — loop-detection DoS | HIGH | 1.14.2 |
| CoreDNS | v1.12.3 | CVE-2026-32934 / GHSA-2wpx-qpw2-g5h5 — DoQ worker pool unbounded stream backlog | HIGH | 1.14.3 |
| CoreDNS | v1.12.3 | CVE-2026-32936 / GHSA-63cw-r7xf-jmwr — DoH GET oversized `dns=` amplification | HIGH | 1.14.3 |
| CoreDNS | v1.12.3 | CVE-2026-33190 / GHSA-qhmp-q7xh-99rh — TSIG auth bypass (DoT/DoH/DoH3/DoQ/gRPC) | HIGH | 1.14.3 |
| CoreDNS | v1.12.3 | CVE-2026-33489 / GHSA-h8mm-c463-wjq3 — transfer-stanza lexicographic compare (subzone ACL bypass) | HIGH | 1.14.3 |
| CoreDNS | v1.12.3 | CVE-2026-35579 / GHSA-vp29-5652-4fw9 — TSIG auth bypass (gRPC/QUIC) | HIGH | 1.14.3 |
| CoreDNS | v1.12.3 | CVE-2026-82399 / GHSA-mrg3-qvqr-jw29 — unauthenticated memory exhaustion in custom transports | HIGH | 1.14.7 |
| CoreDNS | v1.12.3 | CVE-2026-86003 / GHSA-9gm5-9rfh-m6vx — DoH/DoQ/gRPC bypass UPDATE rejection | HIGH | 1.14.7 |
| CoreDNS | v1.12.3 | CVE-2025-68151 / GHSA-527x-5wrf-22m2 — gRPC/HTTPS/HTTP3 servers lack resource limits | MODERATE | 1.14.0 |
| CoreDNS | v1.12.3 | CVE-2026-62994 / GHSA-74w3-63xv-x9mv — `k8s_external` headless AXFR panic | LOW | 1.14.5 |
| Flannel (ghcr.io/siderolabs/flannel) | v0.27.2 | **CVE-2026-32241** / GHSA-vchx-5pr6-ffx2 / GO-2026-4894 — cross-node RCE via extension-backend BackendData injection | HIGH | 0.28.2 |
| Talos Linux (node OS) | v1.13.10 | CVE-2026-77564 / GHSA-7cxh-94cf-mfp6 — support bundle does not redact registry credentials | LOW | 1.14.0-alpha.0.0.20260513110206-76080416beee |
| agentgateway OSS (cr.agentgateway.dev/agentgateway) | v1.7.0 | none reported — `github.com/agentgateway/agentgateway` returns no data for v1.7.0 (not indexed in OSV Go) | n/a | n/a |
| cert-manager (controller / cainjector / webhook) | v1.21.2 | none reported — `github.com/cert-manager/cert-manager` returns no data for v1.21.2 (control probe at v1.12.0 does return CVE-2024-12401, so the module is indexed) | n/a | n/a |

### Likely false positives (OSV Go module-version mapping artefacts — do NOT patch on these)

| Component | Version | Advisory flagged by OSV | Why it is suspect |
|---|---|---|---|
| External Secrets Operator | v2.9.0 | CVE-2026-42875 / GO-2026-5723 (GHSA-wv26-88m5-6h59), range `introduced 0`, `fixed 2.4.0` | Running v2.9.0 > the 2.4.0 fix, so it cannot be affected; the `/v2` module path is not mapped in OSV Go. |
| Dex (argocd dex-server) | v2.45.1 | CVE-2024-23656 / GO-2024-2476 (GHSA-gr79-9v6v-gc9r) | The advisory itself states the real range is "from v2.37.0 before v2.38.0" (v2.45.1 is outside it); the Go entry is an unmapped-version artefact (`introduced 0`). |
| agentgateway OSS | v1.7.0 | (probe only) GHSA-v2x6-wwfw-r2rq / CVE-2026-29791, fixed 0.12.0 | Only returned when probing an artificially low version (v0.5.0); the real product version v1.7.0 is far past the 0.12.0 fix. Not a finding. |

## Prioritised follow-ups

1. **Argo CD v3.5.3 → v3.5.4**: one patch release clears both the CRITICAL AppProject restriction bypass (CVE-2026-77459) and the repo-server command injection (CVE-2026-55797). Highest priority — it is an authorisation bypass in the GitOps tool that owns cluster write access.
2. **Flannel v0.27.2 → ≥0.28.2** (via Talos component bump): cross-node RCE primitive on the only node.
3. **CoreDNS v1.12.3 → ≥1.14.7** (Talos component bump): 12 unpatched advisories, 10 of them HIGH. Cluster-internal only, but it is the default DNS path for every workload.
4. **kube-proxy image v1.34.11** is two minor versions behind the v1.36.4 control plane — realign via Talos.
5. **Talos v1.13.10 → 1.14.x** picks up CVE-2026-77564 (LOW) plus the CoreDNS/Flannel bumps.

## Not checked (unmappable to an OSV package within budget)

Solo/private builds — no public Go module path, and no registry access for OS/base-layer scanning:

- `us-docker.pkg.dev/solo-public/substrate-enterprise/ate{worker-gvisor,api,controller,let,idp-server}` and `kubernetes-secrets` @ `v1.1.0-alpha1-7354c972` (substrate/ate)
- `us-docker.pkg.dev/solo-public/kagent-enterprise/kagent-enterprise-controller:2026.11.2` (upstream `github.com/kagent-dev/kagent` returned no OSV data at 0.3.1 or 0.1.0)
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-ui-frontend:2026.11.2` / `:0.5.18`, `solo-enterprise-ui-backend:0.5.18`, `solo-enterprise-autoauth:v0.2.2` / `v0.2.4`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/{enterprise-agentgateway-controller,agentgateway-enterprise,ext-auth-service,rate-limiter,waf-server}` @ `2026.12.0`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/...` kagent worker pools (ateworker-gvisor) share the same unscannable base

Other images skipped to stay inside the query budget (would need Alpine/Debian OS-ecosystem queries):

- `nginx:1.27-alpine` (kagent-ui-tls), `python:3.13-slim` (advent-of-cve-mcp, typesafe-jev-mcp)
- `redis:8.2.3-alpine` (argocd-redis), `redis:8.6.8-alpine` (enterprise ext-cache)
- `clickhouse/clickhouse-server:26.8.36-alpine`, `rustfs/rustfs:1.0.3`
- `otel/opentelemetry-collector-contrib:0.163.2` and `:0.161.0` (telemetry collectors)
- `ghcr.io/agentevals-dev/agentevals:0.15.1`
- `127.0.0.1:5000/fortigate-mcp:dev` (private registry, unpinned mutable tag — not scannable)

---
Generated read-only by `k8s_cve_checker` on 2026-12-10 (America/Toronto). Source: `https://api.osv.dev/v1/query`. No cluster resources were modified; no Secret data was read or printed.

# k8s-cve - 2026-12-02

**Verdict: ACTION NEEDED** — 1 CRITICAL (Argo CD 3.5.3), multiple HIGH (kube-flannel 0.27.2 cross-node RCE, 10× HIGH in CoreDNS 1.12.3), plus unpatched-in-OSV Kubernetes advisories on v1.36.4.

- Cluster: **omni-viper** — single node `talos-cyv-ekb`
- Kubernetes: **v1.36.4** (kubelet/containerd `containerd://2.2.7`)
- OS: **Talos (v1.13.10)**, kernel `6.18.48-talos` (amd64)
- Scan mode: read-only inventory + OSV.dev `v1/query` (api.osv.dev) — 23 queries
- Note: kube-system `kube-proxy` image is **v1.34.11** while the control plane is v1.36.4 (skew observation, not an OSV finding)

## Findings

| Component | Version | CVE / Advisory | Severity | Fixed version |
|---|---|---|---|---|
| Kubernetes (kube-apiserver et al.) `k8s.io/kubernetes` | v1.36.4 | CVE-2025-1767 · GO-2025-3521 · GHSA-3wgm-2gw2-vh5m — GitRepo volume inadvertent local repository access | not stated in OSV | none listed (open-ended `introduced:0`) |
| Kubernetes (kube-apiserver) `k8s.io/kubernetes` | v1.36.4 | CVE-2024-7598 · GO-2025-3547 · GHSA-r56h-j38w-hrqq — kube-apiserver race condition | not stated in OSV | none listed (`introduced:1.3.0`, no fixed) |
| CoreDNS `github.com/coredns/coredns` | v1.12.3 | CVE-2026-26017 · GHSA-c9v3-4pv7-87pr · GO-2026-4630 — ACL bypass | HIGH | 1.14.2 |
| CoreDNS | v1.12.3 | CVE-2026-26018 · GHSA-h75p-j8xm-m278 · GO-2026-4635 — loop-detection DoS | HIGH | 1.14.2 |
| CoreDNS | v1.12.3 | CVE-2025-58063 · GHSA-93mf-426m-g6x9 · GO-2025-3942 — DNS cache pinning via etcd lease ID confusion | HIGH | 1.12.4 |
| CoreDNS | v1.12.3 | CVE-2026-32934 · GHSA-2wpx-qpw2-g5h5 · GO-2026-4969 — DoQ worker pool unbounded stream backlog | HIGH | 1.14.3 |
| CoreDNS | v1.12.3 | CVE-2026-32936 · GHSA-63cw-r7xf-jmwr · GO-2026-5164 — DoH GET oversized `dns=` CPU/memory amplification | HIGH | 1.14.3 |
| CoreDNS | v1.12.3 | CVE-2026-33190 · GHSA-qhmp-q7xh-99rh · GO-2026-5583 — TSIG auth bypass (DoT/DoH/DoH3/DoQ/gRPC) | HIGH | 1.14.3 |
| CoreDNS | v1.12.3 | CVE-2026-35579 · GHSA-vp29-5652-4fw9 · GO-2026-5667 — TSIG auth bypass (gRPC + QUIC) | HIGH | 1.14.3 |
| CoreDNS | v1.12.3 | CVE-2026-33489 · GHSA-h8mm-c463-wjq3 · GO-2026-5417 — transfer stanza lexicographic compare (subzone ACL bypass) | HIGH | 1.14.3 |
| CoreDNS | v1.12.3 | CVE-2026-82399 · GHSA-mrg3-qvqr-jw29 · GO-2026-6507 — unauthenticated memory exhaustion in custom transports | HIGH | 1.14.7 |
| CoreDNS | v1.12.3 | CVE-2026-86003 · GHSA-9gm5-9rfh-m6vx · GO-2026-6506 — DoH/DoQ/gRPC bypass UPDATE rejection | HIGH | 1.14.7 |
| CoreDNS | v1.12.3 | CVE-2025-68151 · GHSA-527x-5wrf-22m2 · GO-2026-4289 — gRPC/HTTPS/HTTP3 servers lack resource limits (DoS) | MODERATE | 1.14.0 |
| CoreDNS | v1.12.3 | CVE-2026-62994 · GHSA-74w3-63xv-x9mv · GO-2026-6805 — `k8s_external` headless AXFR empty batch panics `transfer` | LOW | 1.14.5 |
| kube-flannel `github.com/flannel-io/flannel` | v0.27.2 (`ghcr.io/siderolabs/flannel`) | CVE-2026-32241 · GHSA-vchx-5pr6-ffx2 · GO-2026-4894 — cross-node RCE via extension-backend `BackendData` injection | HIGH | 0.28.2 |
| Argo CD `github.com/argoproj/argo-cd/v3` | v3.5.3 (controller, repo-server, server, applicationset, notifications) | CVE-2026-77459 · GHSA-fmxq-cgp8-87wp · GO-2026-6784 — AppProject destination-namespace/resource restrictions bypassed by PreDelete/PostDelete hooks | **CRITICAL** | 3.5.4 (3.4.10 / 3.3.15 / 3.6.0-rc2) |
| Argo CD | v3.5.3 | CVE-2026-55797 · GHSA-j6cw-g6p4-7hch · GO-2026-6701 — repo-server command injection via crafted SSH repo SOCKS5 proxy URL | HIGH | 3.5.4 (3.4.10 / 3.3.15 / 3.6.0-rc2) |
| Dex (argocd-dex-server) `github.com/dexidp/dex` | v2.45.1 | CVE-2024-23656 · GO-2024-2476 · GHSA-gr79-9v6v-gc9r — TLSConfig discarded, serves TLS 1.0/1.1 + weak ciphers | not stated in OSV | none in SEMVER range (Go custom range lists 2.38.0 — verify upstream) |
| Talos Linux `github.com/siderolabs/talos` | v1.13.10 | CVE-2026-77564 · GHSA-7cxh-94cf-mfp6 — support bundle does not redact registry credentials | LOW | 1.14.0-alpha.0.0.20260513110206-76080416beee |
| External Secrets Operator `github.com/external-secrets/external-secrets` | v2.9.0 | CVE-2026-42875 · GO-2026-5723 · GHSA-wv26-88m5-6h59 — namespace isolation bypass in CAProvider ConfigMap resolution for SecretStore | not stated in OSV | none in SEMVER range (Go custom range lists 2.4.0 — **likely false positive**, confirm upstream) |
| Talos system containerd | 2.2.7 | OSV: no known vulns | – | – |
| cert-manager controller / cainjector / webhook `github.com/cert-manager/cert-manager` | v1.21.2 | OSV: no known vulns | – | – |
| OpenTelemetry Collector contrib (kagent + agentgateway-system) `go.opentelemetry.io/collector` | 0.161.0 / 0.163.2 | OSV: no known vulns | – | – |
| kagent tools `github.com/kagent-dev/kagent` | 0.3.1 | OSV: no known vulns | – | – |
| agentgateway (atenet-egress / atenet-router) `agentgateway` (crates.io) | v1.7.0 | OSV: no known vulns (crates.io + Go module both queried) | – | – |

## Prioritised actions

1. **Argo CD v3.5.3 → v3.5.4** — CRITICAL AppProject restriction bypass (CVE-2026-77459) + HIGH repo-server command injection (CVE-2026-55797); both fixed in 3.5.4. Repo-server is exposed to repo credentials, so treat as the top item.
2. **kube-flannel v0.27.2 → ≥ v0.28.2** — HIGH cross-node RCE (CVE-2026-32241). Confirm whether the extension backend is used in the CNI manifest before/at patching via a Talos release that ships the newer flannel.
3. **CoreDNS v1.12.3 → ≥ 1.14.7** — clears 12 advisories at once (10 HIGH); single-node cluster with cluster-wide DNS blast radius.
4. **Dex v2.45.1** and **External Secrets v2.9.0** entries returned by OSV have no fixed version in their SEMVER range (Dex: unpatched per OSV; ESO: custom range says fixed in 2.4.0, i.e. below the running version — probable stale/false positive). Verify against upstream advisories before acting.
5. **Talos v1.13.10 → 1.14.x** when convenient — LOW, support-bundle credential redaction; also note the kube-proxy v1.34.11 vs control-plane v1.36.4 skew.
6. **Kubernetes v1.36.4** — OSV lists CVE-2025-1767 and CVE-2024-7598 with open-ended ranges and no fixed version; confirm with the upstream Kubernetes security-announce entries referenced in OSV rather than assuming a patch release exists. Mitigation for CVE-2025-1767: restrict/disallow `gitRepo` volumes.

## Not checked (could not map to an OSV package)

Proprietary / registry-internal images with no public module mapping:

- `us-docker.pkg.dev/solo-public/substrate-enterprise/*` (substrate/ate): `ateapi`, `atecontroller`, `ate-idp-server`, `kubernetes-secrets`, `ateworker-gvisor` — all `v1.1.0-alpha1-7354c972`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/*`: `agentgateway-enterprise`, `enterprise-agentgateway-controller`, `ext-auth-service`, `rate-limiter`, `waf-server`, `redis:8.6.8-alpine` — all `2026.11.1-patch.0`
- `us-docker.pkg.dev/solo-public/solo-enterprise/*`: `solo-enterprise-ui-frontend` (`2026.11.2`, `0.5.18`), `solo-enterprise-ui-backend:0.5.18`, `solo-enterprise-autoauth` (`v0.2.2`, `v0.2.4`)
- `us-docker.pkg.dev/solo-public/kagent-enterprise/kagent-enterprise-controller:2026.11.2`
- gVisor runtime inside `ateworker-gvisor` — no version available to query (a `github.com/google/gvisor` probe returned nothing)

Non-priority / non-Go or distro-base images (Go-ecosystem probes are not authoritative for C/C++/Java/interpreted projects):

- `rustfs/rustfs:1.0.3` (ate-system)
- `clickhouse/clickhouse-server:26.8.36-alpine` (kagent, agentgateway-system)
- `us-docker.pkg.dev/.../redis:8.6.8-alpine`, `public.ecr.aws/docker/library/redis:8.2.3-alpine` (argocd-redis)
- `nginx:1.27-alpine` (kagent-ui-tls)
- `python:3.13-slim` (advent-of-cve-mcp, typesafe-jev-mcp), `ghcr.io/agentevals-dev/agentevals:0.15.1`
- `127.0.0.1:5000/fortigate-mcp:dev` (untagged/dev build), `ghcr.io/kagent-dev/kagent/tools:0.3.1` (Go module checked; image base OS not checked)
- Outside the requested namespaces: `cloudflared`, `tailscale-operator` / `homelab-router`, `local-path-provisioner`, `postgres`, `registry`, `agent-desk`, `lab-jump`, the apiserver/controller-manager/scheduler static pods (covered by the `k8s.io/kubernetes` query)

## Method & caveats

- Inventory read via Kubernetes API only (nodes, pods, deployments, statefulsets, daemonsets) — no writes to the cluster.
- Every CVE/ID/severity/fixed-version above is taken verbatim from an OSV.dev `v1/query` response obtained in this session; OSV entries whose `severity` field was absent are marked "not stated in OSV" rather than assigned a rating.
- Duplicate GHSA/GO/BIT ids for the same advisory were collapsed to one row per CVE.
- OSV image findings reflect the Go/crates module version inferred from the image tag; distro/base-layer CVEs are not covered and images above are listed as not checked.

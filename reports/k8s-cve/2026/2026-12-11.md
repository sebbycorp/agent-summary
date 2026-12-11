# k8s-cve - 2026-12-11

**Verdict: ACTION NEEDED** — Argo CD v3.5.3 has an unpatched **CRITICAL** advisory (CVE-2026-77459, CVSS:3.1 with scope change, AppProject restriction bypass), CoreDNS v1.12.3 carries 12 open advisories, flannel has a HIGH cross-node RCE (CVE-2026-32241), and the `kagent-ui-tls` nginx image carries 35 open Alpine CVEs.

- Cluster: **omni-viper** — Kubernetes **v1.36.4**, single control-plane node `talos-cyv-ekb`, **Talos v1.13.10**, containerd 2.2.7, kernel 6.18.48-talos (amd64)
- Data source: **OSV.dev** (`https://api.osv.dev/v1/query`), 24 queries this session — reachable and healthy
- Every row below is traceable to an OSV response captured in this run. No CVE was inferred or carried over from a previous report.
- Namespaces inventoried: `kagent`, `ate-system`, `agentgateway-system`, `argocd`, `external-secrets`, `cert-manager`, `kube-system`

---

## Action needed (patch)

| Component | Version | CVE / Advisory | Severity | Fixed version |
|---|---|---|---|---|
| Argo CD (`argocd-applicationset-controller`, `-server`, `-repo-server`, `-notifications-controller`) | quay.io/argoproj/argocd:v3.5.3 | CVE-2026-77459 / CVE-2026-145491 (GHSA-fmxq-cgp8-87wp, GO-2026-6784) — AppProject destination-namespace & resource restrictions bypassed via PreDelete/PostDelete hooks | **CRITICAL** (CVSS:3.1 AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H) | **3.5.4** (also 3.4.10 / 3.3.15 / 3.6.0-rc2) |
| Argo CD (`argocd-repo-server`) | v3.5.3 | CVE-2026-55797 (GHSA-j6cw-g6p4-7hch, GO-2026-6701) — repo-server command injection via crafted SSH repo SOCKS5 proxy URL | **HIGH** (CVSS:3.1 AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H) | **3.5.4** |
| CoreDNS (`kube-system/coredns`) | registry.k8s.io/coredns/coredns:v1.12.3 | CVE-2026-86003 + CVE-2026-82399 (DoH/DoQ/gRPC UPDATE-rejection bypass; unauth memory exhaustion) | **HIGH** | **1.14.7** |
| CoreDNS | v1.12.3 | CVE-2026-33190 + CVE-2026-35579 (TSIG auth bypass on DoT/DoH/DoH3/DoQ/gRPC/QUIC) | **HIGH** | 1.14.3 |
| CoreDNS | v1.12.3 | CVE-2026-26017 (ACL bypass) + CVE-2026-26018 (loop-detection DoS) | **HIGH** | 1.14.2 |
| CoreDNS | v1.12.3 | CVE-2026-32934, CVE-2026-32936, CVE-2026-33489 (DoQ backlog, DoH amplification, subzone ACL bypass) | **HIGH** | 1.14.3 |
| CoreDNS | v1.12.3 | CVE-2025-58063 — DNS cache pinning via etcd lease ID confusion | **HIGH** | 1.12.4 |
| CoreDNS | v1.12.3 | CVE-2026-62994 — `k8s_external` headless AXFR panics `transfer` plugin | LOW | 1.14.5 |
| CoreDNS | v1.12.3 | CVE-2025-68151 — gRPC/HTTPS/HTTP3 servers lack resource limits (DoS) | MODERATE (CVSS 4.0) | 1.14.0 |
| Flannel CNI (`kube-system/kube-flannel`) | ghcr.io/siderolabs/flannel:v0.27.2 | CVE-2026-32241 (GHSA-vchx-5pr6-ffx2, GO-2026-4894) — cross-node RCE via extension-backend BackendData injection | **HIGH** (CVSS:3.1 AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H) | **0.28.2** |
| nginx TLS front (`kagent/kagent-ui-tls`) | nginx:1.27-alpine | 35 open Alpine advisories (ALPINE-CVE-2026-113425, -121810, -123007, -123633, -132779, -49975 …); 18 of them network-exploitable / low-complexity | HIGH / MODERATE (CVSS 4.0 vector only; Alpine gives no letter grade) | 1.30.8-r0 line (>= 1.30.7-r0 covers most); oldest listed fix 1.28.2-r0 |

## Review / monitor

| Component | Version | CVE / Advisory | Severity | Fixed version |
|---|---|---|---|---|
| Kubernetes control plane (all components) | **v1.36.4** | CVE-2025-1767 (GO-2025-3521, GHSA-3wgm-2gw2-vh5m) — GitRepo volume inadvertent local repository access | not given by OSV | not given by OSV (open-ended `introduced:0` range) |
| Kubernetes control plane | v1.36.4 | CVE-2024-7598 (GO-2025-3547, GHSA-r56h-j38w-hrqq) — kube-apiserver race condition | not given by OSV | not given by OSV (`introduced:1.3.0`) |
| kube-proxy | **registry.k8s.io/kube-proxy:v1.34.11** | Same two advisories as above (CVE-2025-1767, CVE-2024-7598) | not given by OSV | not given by OSV |
| Talos Linux (node OS) | Talos v1.13.10 | CVE-2026-77564 (GHSA-7cxh-94cf-mfp6) — support bundle does not redact registry credentials | LOW (CVSS:3.1 AV:L/AC:L/C:L) | 1.14 line (`1.14.0-alpha.0.0.20260513110206-76080416beee`) |

> Note on kube-proxy: the `kube-proxy` DaemonSet is pinned to **v1.34.11** while the control plane is **v1.36.4** — a 2-minor version skew. Worth confirming that is intentional rather than a stale manifest left from an earlier upgrade.

## Checked — clean (no OSV hits at installed version)

| Component | Version | Result |
|---|---|---|
| cert-manager (controller, cainjector, webhook) | v1.21.2 | Clean — OSV returned no advisories for `github.com/cert-manager/cert-manager@1.21.2` |
| External Secrets Operator (operator, cert-controller, webhook) | v2.9.0 | Clean — OSV's only advisory (CVE-2026-42875, namespace-isolation bypass in CAProvider ConfigMap resolution) has an ecosystem fix range of `introduced 0 → fixed 2.4.0`; **2.9.0 is above the fixed version, so not affected** |
| dex (`argocd-dex-server`) | ghcr.io/dexidp/dex:v2.45.1 | Clean — the only hit (CVE-2024-23656, GO-2024-2476, deprecated TLS 1.0/1.1) is scoped `introduced 2.37.0 → fixed 2.38.0`; **2.45.1 is above the fixed version, so not affected** |
| agentgateway (atenet-egress, atenet-router) | cr.agentgateway.dev/agentgateway:v1.7.0 | No OSV advisories returned (queried `github.com/agentgateway/agentgateway` in Go and `agentgateway` in crates.io) — see caveats |
| opentelemetry-collector-contrib (telemetry + k8sobjects collectors) | 0.163.2 and 0.161.0 | No OSV advisories returned for either version |
| kagent tools server (`kagent-tools`) | ghcr.io/kagent-dev/kagent/tools:0.3.2 | No OSV advisories for `github.com/kagent-dev/kagent@0.3.2` (module/controller version assumed to match the image tag — see caveats) |

## Not checked (could not map to an OSV package)

| Image / component | Namespace | Why not checked |
|---|---|---|
| `substrate-enterprise/ateapi:v1.1.0-alpha2-c5e788ef` | ate-system | Proprietary Solo.io Substrate image; no public OSV module |
| `substrate-enterprise/atecontroller:v1.1.0-alpha2-c5e788ef` | ate-system | Proprietary; no public OSV module |
| `substrate-enterprise/ate-idp-server:v1.1.0-alpha2-c5e788ef` | ate-system | Proprietary; no public OSV module |
| `substrate-enterprise/atelet:v1.1.0-alpha2-c5e788ef` | ate-system | Proprietary; no public OSV module |
| `substrate-enterprise/kubernetes-secrets:v1.1.0-alpha2-c5e788ef` | ate-system | Proprietary; no public OSV module |
| `substrate-enterprise/ateworker-gvisor:v1.1.0-alpha1-7354c972` and `-alpha2-c5e788ef` | kagent (worker pools: coding/default/high/medium) | Proprietary gVisor worker images; no public OSV module (also carries an unvetted gVisor sandbox) |
| `enterprise-agentgateway/agentgateway-enterprise:2026.12.0` (agentgateway-proxy, bedrock-proxy) | agentgateway-system | Proprietary enterprise build; date-based tag not resolvable to an upstream release |
| `enterprise-agentgateway/enterprise-agentgateway-controller:2026.12.0` | agentgateway-system | Proprietary; no public OSV module |
| `enterprise-agentgateway/ext-auth-service:2026.12.0`, `rate-limiter:2026.12.0`, `waf-server:2026.12.0` | agentgateway-system | Proprietary; no public OSV module |
| `enterprise-agentgateway/redis:8.6.8-alpine` | agentgateway-system | Solo-mirrored Redis with a non-upstream version scheme |
| `solo-enterprise/solo-enterprise-ui-frontend:2026.12.0` / `:0.5.18`, `solo-enterprise-ui-backend:0.5.18`, `solo-enterprise-autoauth:v0.2.4` | agentgateway-system | Proprietary; no public OSV module |
| `solo-enterprise/solo-enterprise-ui-frontend:2026.12.0`, `solo-enterprise-autoauth:v0.2.2` | kagent | Proprietary; no public OSV module |
| `kagent-enterprise/kagent-enterprise-controller:2026.12.0` | kagent | Proprietary; no public OSV module |
| `rustfs/rustfs:1.0.3` | ate-system, kagent | Rust binary; `rustfs` not present in the OSV crates.io index |
| `clickhouse/clickhouse-server:26.8.36-alpine` | kagent | OSV Git query needs a commit SHA (rejected); `clickhouse-server` absent from the Alpine index |
| `redis 8.2.3-alpine` (`argocd-redis`) | argocd | Alpine lookup needs the binary package release suffix (e.g. `8.2.3-r0`); plain-version Go/Alpine queries returned no data — needs an image scanner, not OSV |
| `agentevals-dev/agentevals:0.16.2` | kagent | Could not map the image to a Go module or PyPI package name |
| `python:3.13-slim` (advent-of-cve-mcp, typesafe-jev-mcp) | kagent | OS-level base image (Debian) — needs an image scanner, not the OSV package APIs used here |
| `127.0.0.1:5000/fortigate-mcp:dev` | kagent | Private, untagged-by-version dev build (`:dev`) — version not determinable |

## Caveats & recommended next step

- OSV's Go/Alpine APIs check **one package at a version**. They cannot see the OS packages, interpreted runtimes, or vendored dependencies inside a container image. The Solo enterprise, gVisor-worker, rustfs, clickhouse and redis images above need a real image scanner (e.g. Trivy/Grype); vendor CVE feeds for the Solo enterprise suite should also be checked directly with Solo.
- `agentgateway` and `kagent tools` returned zero hits, but this is **absence of evidence rather than proof of clean**: the upstream agentgateway binary is Rust (poorly covered by the Go index), and the kagent query used a module path/tag inferred from the image tag rather than verified build provenance.
- Highest-value actions, in order: (1) bump Argo CD to **v3.5.4** (CRITICAL, scope-changing advisory affecting the repo-server and the application controller), (2) bump CoreDNS to **>= 1.14.7**, (3) bump flannel to **>= 0.28.2**, (4) replace `nginx:1.27-alpine` with a supported tag (>= 1.30.8).

---

*Generated read-only by the k8s_cve_checker agent for cluster omni-viper on 2026-12-11 (America/Toronto). No cluster resources were modified.*

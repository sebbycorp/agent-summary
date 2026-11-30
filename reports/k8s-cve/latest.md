# k8s-cve - 2026-11-30

**Verdict: ACTION NEEDED** — HIGH cross-node RCE in the CNI (flannel 0.27.2, fix 0.28.2), a CRITICAL + a HIGH in Argo CD 3.5.3 (fix 3.5.4), 12 advisories in CoreDNS 1.12.3 (10 HIGH; fix 1.14.7), 4 in containerd 2.2.7 (fix 2.2.10), 5 HIGH RCEs in argocd-redis 8.2.3 (fix 8.2.6), and 8 Critical + 9 High nginx advisories on the kagent-ui-tls sidecar. The whole substrate/ate + enterprise-agentgateway + kagent-enterprise image set is un-scannable (no public package mapping).

- Cluster: `omni-viper` — single node `talos-cyv-ekb`, Kubernetes **v1.36.4**, Talos **v1.13.10**, containerd **2.2.7**, kernel 6.18.48-talos
- Namespaces inventoried: kagent, ate-system, agentgateway-system, argocd, external-secrets, cert-manager, kube-system
- Source of truth: **OSV.dev** `/v1/query` (24 queries this session). Every row below is from an OSV response in this session. OSV did not respond with any CVEs that I have not listed.
- Image tag resolution: `k8s_get_resources` on deployments/statefulsets/daemonsets (CONTAINERS/IMAGES columns), not pod listings.

## Findings

### Action needed

| Component | Running version | Advisory / CVE | Severity | Fixed in |
|---|---|---|---|---|
| flannel (CNI) — `ghcr.io/siderolabs/flannel` | v0.27.2 | GO-2026-4894 · GHSA-vchx-5pr6-ffx2 · **CVE-2026-32241** — cross-node RCE via extension backend `BackendData` injection | HIGH | **0.28.2** |
| Argo CD — `quay.io/argoproj/argocd` (server, repo-server, applicationset, notifications) | v3.5.3 | GO-2026-6784 · GHSA-fmxq-cgp8-87wp · **CVE-2026-77459** — AppProject destination-namespace/resource restrictions bypassed by PreDelete/PostDelete hooks | **CRITICAL** | **3.5.4** (also 3.3.15 / 3.4.10) |
| Argo CD — repo-server | v3.5.3 | GO-2026-6701 · GHSA-j6cw-g6p4-7hch · **CVE-2026-55797** — repo-server command injection via crafted SSH repository SOCKS5 proxy URL | HIGH (CVSS 3.1 AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H) | **3.5.4** (also 3.3.15 / 3.4.10) |
| CoreDNS — `registry.k8s.io/coredns/coredns` | v1.12.3 | 12 unique CVEs (GHSA+GO records deduplicated) — see CoreDNS detail table below | HIGH ×10, MODERATE ×1, LOW ×1 | **1.14.7** (covers all) |
| containerd (node runtime, Talos) | 2.2.7 | GO-2026-7007 · GHSA-vwhp-8p66-mq4f · **CVE-2026-95839** — image-triggered daemon crash via malformed digest in subject-annotated descriptor | HIGH | **2.2.10** |
| containerd (node runtime, Talos) | 2.2.7 | GO-2026-6444 · GHSA-7jxh-36q5-gcqv · **CVE-2026-53495** — CRI ExecSync goroutine leak → node-level DoS | MODERATE | 2.2.8 |
| containerd (node runtime, Talos) | 2.2.7 | GO-2026-6597 · GHSA-pg57-6jwg-q645 · **CVE-2026-53493** — image-pull DoS via crafted OCI index graph amplification | MODERATE | 2.2.9 |
| containerd (node runtime, Talos) | 2.2.7 | GO-2026-6796 · GHSA-rp3h-jf77-q9p4 · **CVE-2026-95838** — unpack DoS via repeated opaque whiteouts | MODERATE | 2.2.8 |
| argocd-redis — `public.ecr.aws/docker/library/redis` | 8.2.3-alpine | BIT-redis-2026-23479 · GHSA-93m2-935m-8rj3 · **CVE-2026-23479** — use-after-free in unblock-client flow, may allow RCE | HIGH | **8.2.6** |
| argocd-redis | 8.2.3-alpine | BIT-redis-2026-23631 · GHSA-8ghh-qpmp-7826 · **CVE-2026-23631** — Lua use-after-free, may allow RCE | HIGH | **8.2.6** |
| argocd-redis | 8.2.3-alpine | BIT-redis-2026-25243 · GHSA-c8h9-259x-jff4 · **CVE-2026-25243** — `RESTORE` invalid memory access, may allow RCE | HIGH | **8.2.6** |
| argocd-redis | 8.2.3-alpine | BIT-redis-2026-25588 · GHSA-7jwr-g5qv-w3gw · **CVE-2026-25588** — RedisTimeSeries `RESTORE` invalid memory access (module; likely not loaded in this image) | HIGH | **8.2.6** |
| argocd-redis | 8.2.3-alpine | BIT-redis-2026-25589 · GHSA-7862-34pw-44wv · **CVE-2026-25589** — RedisBloom `RESTORE` invalid memory access (module; likely not loaded in this image) | HIGH | **8.2.6** |
| kagent-ui-tls — `nginx:1.27-alpine` | 1.27 (queried as 1.27.0) | **8 Critical**: CVE-2026-113425 (`ngx_mail_proxy`), CVE-2026-121810 (`ngx_http_v3`), CVE-2026-123007 (`ngx_http_v2`), CVE-2026-123633 (`ngx_http_v2`), CVE-2026-123634 (resolver), CVE-2026-15176 (`ngx_http_core`), CVE-2026-42533 (map/regex), CVE-2026-42945 (`ngx_http_rewrite`) | **CRITICAL** | 1.30.7 / 1.31.9 (also 1.30.6/1.31.7, 1.30.4/1.31.3, 1.30.1 per advisory) |
| kagent-ui-tls — `nginx:1.27-alpine` | 1.27 (queried as 1.27.0) | **9 High**: CVE-2026-1642, CVE-2026-27651, CVE-2026-27654, CVE-2026-27784, CVE-2026-32647, CVE-2026-42946, CVE-2026-56434, CVE-2026-60005, CVE-2026-97629 | HIGH | 1.28.4 / 1.29.5 → 1.30.7 / 1.31.9 (per advisory) |
| kagent-ui-tls — `nginx:1.27-alpine` | 1.27 (queried as 1.27.0) | 10 Medium (incl. CVE-2024-7347, CVE-2025-23419, CVE-2025-53859, CVE-2026-120967, CVE-2026-28753, CVE-2026-40460, CVE-2026-40701, CVE-2026-42934, CVE-2026-48142, CVE-2026-95101) | MEDIUM | 1.28.3/1.29.7 → 1.30.7 / 1.31.9 (per advisory) |

Note on nginx: the reverse-proxy sidecar is an official `nginx:1.27-alpine`; OSV hits came from the **Bitnami** nginx dataset at version 1.27.0, so treated as an approximation of the bundled nginx source version.

### CoreDNS v1.12.3 detail (deduplicated — GHSA and GO records for the same CVE merged)

| Advisory set | CVE | Severity | Fixed in | Summary |
|---|---|---|---|---|
| GHSA-93mf-426m-g6x9 / GO-2025-3942 | CVE-2025-58063 | HIGH | 1.12.4 | DNS cache pinning via etcd lease ID confusion |
| GHSA-c9v3-4pv7-87pr / GO-2026-4630 | CVE-2026-26017 | HIGH | 1.14.2 | ACL bypass |
| GHSA-h75p-j8xm-m278 / GO-2026-4635 | CVE-2026-26018 | HIGH | 1.14.2 | Loop-detection denial of service |
| GHSA-2wpx-qpw2-g5h5 / GO-2026-4969 | CVE-2026-32934 | HIGH | 1.14.3 | DoQ worker pool does not bound stream backlog |
| GHSA-63cw-r7xf-jmwr / GO-2026-5164 | CVE-2026-32936 | HIGH | 1.14.3 | DoH GET oversized `dns=` param CPU/memory amplification |
| GHSA-h8mm-c463-wjq3 / GO-2026-5417 | CVE-2026-33489 | HIGH | 1.14.3 | `transfer` stanza selection lexicographic compare (subzone ACL bypass) |
| GHSA-qhmp-q7xh-99rh / GO-2026-5583 | CVE-2026-33190 | HIGH | 1.14.3 | TSIG authentication bypass (DoT/DoH/DoH3/DoQ/gRPC) |
| GHSA-vp29-5652-4fw9 / GO-2026-5667 | CVE-2026-35579 | HIGH | 1.14.3 | TSIG authentication bypass (gRPC + QUIC transports) |
| GHSA-74w3-63xv-x9mv / GO-2026-6805 | CVE-2026-62994 | LOW | 1.14.5 | `k8s_external` headless AXFR empty batch panics `transfer` |
| GHSA-9gm5-9rfh-m6vx / GO-2026-6506 | CVE-2026-86003 | HIGH | **1.14.7** | DoH/DoQ/gRPC bypass UPDATE rejection enforced on UDP/TCP |
| GHSA-mrg3-qvqr-jw29 / GO-2026-6507 | CVE-2026-82399 | HIGH | **1.14.7** | Unauthenticated memory exhaustion in custom transports |
| GHSA-527x-5wrf-22m2 / GO-2026-4289 | CVE-2025-68151 | MODERATE | 1.14.0 | gRPC/HTTPS/HTTP3 servers lack resource limits → DoS |

### Review (control-plane / low urgency)

| Component | Running version | Advisory / CVE | Severity | Fixed in |
|---|---|---|---|---|
| Kubernetes control plane (apiserver, controller-manager, scheduler) | v1.36.4 (`k8s.io/kubernetes` Go @1.36.4) | GO-2025-3521 · GHSA-3wgm-2gw2-vh5m · **CVE-2025-1767** — GitRepo volume inadvertent local repository access | not given by OSV | no fixed version in OSV record (range `introduced: 0`, unbounded) |
| Kubernetes control plane | v1.36.4 | GO-2025-3547 · GHSA-r56h-j38w-hrqq · **CVE-2024-7598** — kube-apiserver race condition | not given by OSV | no fixed version in OSV record (range `introduced: 1.3.0`, unbounded) |
| kube-proxy — `registry.k8s.io/kube-proxy` | **v1.34.11** | same two as above (queried as `k8s.io/kubernetes` Go @1.34.11) | not given by OSV | no fixed version in OSV record |
| Talos Linux (node OS) | v1.13.10 | GHSA-7cxh-94cf-mfp6 · **CVE-2026-77564** — support bundle does not redact registry credentials | LOW | 1.14.0 (OSV lists a pre-release commit tag) |

Note: the two Kubernetes advisories are OSV records whose Go ranges are open-ended (no `fixed` event returned), so OSV matches any version including v1.36.4; there is no published fixed release in the response. kube-proxy at v1.34.11 is also **3 minor versions behind** the v1.36.4 control plane — worth rebalancing regardless of CVEs.

### Clean — OSV returned no advisories for the running version

| Component | Version checked | Result |
|---|---|---|
| cert-manager controller / cainjector / webhook (`quay.io/jetstack/*`) | v1.21.2 (Go and Bitnami ecosystems) | **0 hits**. Sanity control: querying cert-manager Go @1.14.5 correctly returned CVE-2024-12401 / GHSA-r4pg-vg54-wxx4 (fixed 1.16.2), so the empty result for 1.21.2 is genuine. |
| External Secrets Operator (`ghcr.io/external-secrets/external-secrets`) | v2.9.0 | **0 in-range hits.** OSV returned GO-2026-5723 / CVE-2026-42875 (CAProvider ConfigMap namespace-isolation bypass, fixed 2.4.0) but its ecosystem range is `introduced 0 → fixed 2.4.0`, so **v2.9.0 is above the fixed version → false positive** from the unbounded Go-module range. |
| ext-cache redis (`…/enterprise-agentgateway/redis`) | 8.6.8-alpine (Bitnami @8.6.8) | **0 hits** — the redis 8.2.6 fixes above are already included. |

### Likely false positive (informational)

| Component | Version | Advisory | Note |
|---|---|---|---|
| argocd-dex-server — `ghcr.io/dexidp/dex` | v2.45.1 | GO-2024-2476 · GHSA-gr79-9v6v-gc9r · CVE-2024-23656 (deprecated TLS 1.0/1.1) | OSV returned it via an unbounded `introduced: 0` Go range; the advisory's ECOSYSTEM custom range is **v2.37.0 before v2.38.0**, so v2.45.1 is outside it. No action. |

## Not checked (could not map image → OSV package)

All of the following are running and were **not** covered by any OSV query — no public Go-module/crate/package name could be resolved:

- `us-docker.pkg.dev/solo-public/substrate-enterprise/*` (substrate / ate) @ `v1.1.0-alpha1-7354c972`: `ateapi`, `atecontroller`, `ate-idp-server`, `atelet`, `ateworker-gvisor`, `kubernetes-secrets` (k8s-credential-provider) — private builds, commit-tagged, not a public Go module
- `cr.agentgateway.dev/agentgateway` @ `v1.7.0` (atenet-router, atenet-egress) and `…/enterprise-agentgateway/agentgateway-enterprise` @ `2026.11.1-patch.0` (agentgateway-proxy, bedrock-proxy) — Rust crates.io lookup at 1.7.0 returned empty; enterprise build is a private fork
- `…/enterprise-agentgateway/*` @ `2026.11.1-patch.0`: `enterprise-agentgateway-controller`, `ext-auth-service`, `rate-limiter`, `waf-server` — private images
- `…/kagent-enterprise/kagent-enterprise-controller:2026.11.2`, `…/solo-enterprise/solo-enterprise-ui-frontend:2026.11.2` / `:0.5.18`, `solo-enterprise-ui-backend:0.5.18`, `…/solo-enterprise/solo-enterprise-autoauth:v0.2.2` / `v0.2.4` — private Solo.io images
- `ghcr.io/kagent-dev/kagent/tools:0.3.1` (kagent-tools) — Go query for `github.com/kagent-dev/kagent` @0.3.1 returned empty; module path/tag not confirmable
- `ghcr.io/agentevals-dev/agentevals:0.15.1` — not resolvable to a package
- `docker.io/otel/opentelemetry-collector-contrib` @ **0.163.2** (agentgateway-system ×2) and **0.161.0** (kagent statefulset) — Go ecosystem query returned empty for both, and a control query at 0.98.0 was also empty, so this module is simply not indexed in OSV's Go DB. **Absence of hits here is not evidence of "clean."**
- `clickhouse/clickhouse-server:26.8.36-alpine` (kagent-clickhouse) and `:26.3.62.3-alpine` (management-clickhouse)
- `rustfs/rustfs:1.0.3` — crates.io query for `rustfs` @1.0.3 returned empty
- `127.0.0.1:5000/fortigate-mcp:dev` (unreachable registry mirror + mutable `dev` tag — not even version-pinnable)
- `python:3.13-slim` (`typesafe-jev-mcp`) and other workloads outside the scoped namespaces (default, local-path-storage, podcertificate-controller-system, postgres, registry, remarkable-diary, tailscale)

## Suggested remediation order

1. **flannel → v0.28.2+** (CVE-2026-32241, HIGH cross-node RCE on the CNI — the most exposed component).
2. **Argo CD → v3.5.4+** (CVE-2026-77459 CRITICAL multi-tenant restriction bypass + CVE-2026-55797 repo-server command injection; Argo CD has repo-write access, so this is a cluster-widening path).
3. **CoreDNS → 1.14.7+** (TSIG-auth bypass and unauthenticated memory-exhaustion on the cluster DNS resolver).
4. **containerd → 2.2.10+** via a Talos patch bump (also picks up the CVE-2026-77564 LOW fix).
5. **argocd-redis → 8.2.6+** and **nginx sidecar → 1.30.7 / 1.31.9+**.
6. Rebalance **kube-proxy v1.34.11 → v1.36.4** to match the control plane.
7. Ask upstream vendors for SBOMs / CVE feeds for the private `solo-public` enterprise images listed under "not checked" — this scan cannot cover them.

---
Generated read-only by `k8s_cve_checker` against cluster `omni-viper`. Queries executed: 24/25 budget. All OSV responses were reachable and non-erroring; empty responses are marked as such above.

# k8s-cve - 2026-12-03

**VERDICT: ACTION NEEDED** — 1 CRITICAL + several HIGH findings, all with patch/upgrade paths (Argo CD 3.5.3 → 3.5.4, Flannel 0.27.2 → 0.28.2, containerd 2.2.7 → 2.2.10, CoreDNS 1.12.3 → 1.14.7).

- Cluster: `omni-viper` (read-only inventory), single node `talos-cyv-ekb` (control-plane, Ready)
- Kubernetes server / kubelet: **v1.36.4**; node OS **Talos v1.13.10**; runtime **containerd 2.2.7**; kernel `6.18.48-talos` (amd64)
- Check date: 2026-12-03 (America/Toronto). Data source: OSV.dev `/v1/query` — every CVE row below is taken verbatim from an OSV response in this session; nothing is inferred.

## Findings

| Component | Version | CVE / advisory | Severity | Fixed version |
|---|---|---|---|---|
| Argo CD (argocd-server, repo-server, application-controller, applicationset, notifications) `quay.io/argoproj/argocd` | v3.5.3 | **CVE-2026-77459** — GHSA-fmxq-cgp8-87wp / GO-2026-6784: AppProject destination-namespace & resource restrictions bypassed by PreDelete/PostDelete resource hooks | **CRITICAL** | **3.5.4** |
| Argo CD (same images) | v3.5.3 | **CVE-2026-55797** — GHSA-j6cw-g6p4-7hch / GO-2026-6701: repo-server command injection via crafted SSH repository SOCKS5 proxy URL | **HIGH** | **3.5.4** |
| Flannel CNI `ghcr.io/siderolabs/flannel` (hostNetwork, NET_ADMIN/NET_RAW) | v0.27.2 | **CVE-2026-32241** — GHSA-vchx-5pr6-ffx2 / GO-2026-4894: cross-node RCE via extension backend BackendData injection | **HIGH** | **0.28.2** |
| containerd (node runtime, shipped by Talos) | 2.2.7 | **CVE-2026-95839** — GHSA-vwhp-8p66-mq4f / GO-2026-7007: image-triggered daemon crash via malformed digest in subject-annotated descriptor | **HIGH** | **2.2.10** |
| containerd | 2.2.7 | CVE-2026-53495 — GHSA-7jxh-36q5-gcqv / GO-2026-6444: CRI ExecSync goroutine leak → node-level DoS | MODERATE | 2.2.8 |
| containerd | 2.2.7 | CVE-2026-95838 — GHSA-rp3h-jf77-q9p4 / GO-2026-6796: unpack DoS via repeated opaque whiteouts | MODERATE | 2.2.8 |
| containerd | 2.2.7 | CVE-2026-53493 — GHSA-pg57-6jwg-q645 / GO-2026-6597: image-pull DoS via crafted OCI index graph amplification | MODERATE | 2.2.9 |
| CoreDNS `registry.k8s.io/coredns/coredns` (kube-dns) | v1.12.3 | CVE-2026-86003 — GHSA-9gm5-9rfh-m6vx / GO-2026-6506: DoH/DoQ/gRPC bypass UPDATE rejection enforced on UDP/TCP | HIGH | 1.14.7 |
| CoreDNS | v1.12.3 | CVE-2026-82399 — GHSA-mrg3-qvqr-jw29 / GO-2026-6507: unauthenticated memory exhaustion in custom transports | HIGH | 1.14.7 |
| CoreDNS | v1.12.3 | CVE-2026-33190 — GHSA-qhmp-q7xh-99rh / GO-2026-5583: TSIG authentication bypass on DoT/DoH/DoH3/DoQ/gRPC | HIGH | 1.14.3 |
| CoreDNS | v1.12.3 | CVE-2026-35579 — GHSA-vp29-5652-4fw9 / GO-2026-5667: TSIG authentication bypass on gRPC and QUIC | HIGH | 1.14.3 |
| CoreDNS | v1.12.3 | CVE-2026-26017 — GHSA-c9v3-4pv7-87pr / GO-2026-4630: ACL bypass | HIGH | 1.14.2 |
| CoreDNS | v1.12.3 | CVE-2026-26018 — GHSA-h75p-j8xm-m278 / GO-2026-4635: loop-detection denial of service | HIGH | 1.14.2 |
| CoreDNS | v1.12.3 | CVE-2026-32934 — GHSA-2wpx-qpw2-g5h5 / GO-2026-4969: DoQ worker pool does not bound stream backlog | HIGH | 1.14.3 |
| CoreDNS | v1.12.3 | CVE-2026-32936 — GHSA-63cw-r7xf-jmwr / GO-2026-5164: DoH GET oversized `dns=` query parameter amplification | HIGH | 1.14.3 |
| CoreDNS | v1.12.3 | CVE-2026-33489 — GHSA-h8mm-c463-wjq3 / GO-2026-5417: transfer stanza lexicographic compare (subzone ACL bypass) | HIGH | 1.14.3 |
| CoreDNS | v1.12.3 | CVE-2025-58063 — GHSA-93mf-426m-g6x9 / GO-2025-3942: DNS cache pinning via etcd lease ID confusion | HIGH | 1.12.4 |
| CoreDNS | v1.12.3 | CVE-2025-68151 — GHSA-527x-5wrf-22m2 / GO-2026-4289: gRPC/HTTPS/HTTP3 servers lack resource limits (DoS) | MODERATE | 1.14.0 |
| CoreDNS | v1.12.3 | CVE-2026-62994 — GHSA-74w3-63xv-x9mv / GO-2026-6805: `k8s_external` headless AXFR can panic the `transfer` plugin | LOW | 1.14.5 |
| Kubernetes (kube-apiserver, controller-manager, scheduler, kubelet) | v1.36.4 | CVE-2025-1767 — GO-2025-3521 / GHSA-3wgm-2gw2-vh5m: GitRepo volume inadvertent local repository access | not given by OSV | not given (range `introduced:0`, no `fixed` event) |
| Kubernetes | v1.36.4 | CVE-2024-7598 — GO-2025-3547 / GHSA-r56h-j38w-hrqq: kube-apiserver race condition | not given by OSV | not given (range `introduced:1.3.0`, no `fixed` event) |
| kube-proxy image `registry.k8s.io/kube-proxy` | v1.34.11 | OSV returned the same two records for 1.34.11 (CVE-2025-1767, CVE-2024-7598) | not given by OSV | not given |
| Talos Linux (node OS) | v1.13.10 | CVE-2026-77564 — GHSA-7cxh-94cf-mfp6: support bundle does not redact registry credentials | LOW | 1.14.0-alpha.0.0.20260513110206-76080416beee |

## Checked, no actionable findings

| Component | Version | OSV result |
|---|---|---|
| cert-manager controller / cainjector / webhook `quay.io/jetstack/*` | v1.21.2 | `github.com/cert-manager/cert-manager` @ 1.21.2 → no vulns (control query @1.10.0 does return data, so the lookup is valid) |
| external-secrets, cert-controller, webhook | v2.9.0 | OSV returned CVE-2026-42875 / GO-2026-5723 / GHSA-wv26-88m5-6h59, but the advisory's own range is **"before v2.4.0"** → v2.9.0 **not affected** (scanner false-positive) |
| argocd-dex-server `ghcr.io/dexidp/dex` | v2.45.1 | OSV returned CVE-2024-23656 / GO-2024-2476, range **from 2.37.0 before 2.38.0** → v2.45.1 **not affected** (false-positive) |
| opentelemetry-collector-contrib `docker.io/otel/opentelemetry-collector-contrib` (agentgateway-system) | 0.163.2 | no OSV entries for the Go module at that version |
| opentelemetry-collector-contrib (kagent telemetry-collector) | 0.161.0 | no OSV entries for the Go module at that version |
| agentgateway `cr.agentgateway.dev/agentgateway` (atenet-egress, atenet-router) | v1.7.0 (digest 60216aa) | crates.io `agentgateway` @ 1.7.0 → no entries (Rust binary image; low-confidence mapping) |
| kagent-tools `ghcr.io/kagent-dev/kagent/tools` | 0.3.1 | `github.com/kagent-dev/kagent` @ 0.3.1 → `{}` — module not indexed by OSV, so this is **no coverage, not a clean pass** |
| argocd-redis `public.ecr.aws/docker/library/redis` | 8.2.3-alpine | no Go-module mapping → not checked (OS/base-image advisories only) |

## Not checked (image cannot be mapped to an OSV package)

- `us-docker.pkg.dev/solo-public/substrate-enterprise/ateworker-gvisor:v1.1.0-alpha1-7354c972` (kagent worker pools default / coding / high / medium)
- `us-docker.pkg.dev/solo-public/substrate-enterprise/ateapi`, `atecontroller`, `ate-idp-server`, `kubernetes-secrets` (all v1.1.0-alpha1-7354c972)
- `us-docker.pkg.dev/solo-public/kagent-enterprise/kagent-enterprise-controller:2026.11.2`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-ui-frontend:2026.11.2` and `:0.5.18`, `solo-enterprise-ui-backend:0.5.18`, `solo-enterprise-autoauth:v0.2.2` / `v0.2.4`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/agentgateway-enterprise:2026.11.1-patch.0`, `enterprise-agentgateway-controller:2026.11.1-patch.0`, `ext-auth-service`, `rate-limiter`, `waf-server` (all 2026.11.1-patch.0)
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/redis:8.6.8-alpine`
- `rustfs/rustfs:1.0.3`, `clickhouse/clickhouse-server:26.8.36-alpine`, `nginx:1.27-alpine`, `python:3.13-slim` (advent-of-cve-mcp, typesafe-jev-mcp), `127.0.0.1:5000/fortigate-mcp:dev` (private, mutable tag), `ghcr.io/agentevals-dev/agentevals:0.15.1`
- gVisor `runsc` (host-level, owned by the substrate/Talos stack — not visible in pod specs)

Reason: private registry with no public source, date-based tags with no corresponding Go module version, or distro/base-image packages outside the queried ecosystems. OSV queries were capped at 25 for this run and all 25 went to the Kubernetes version and the platform control-plane components.

## Notes / recommended actions

1. **Patch Argo CD to ≥ v3.5.4** — CRITICAL AppProject restriction bypass plus HIGH repo-server command injection; repo-server holds repo credentials and is the highest-value target.
2. **Bump Flannel to ≥ 0.28.2** (via the Talos patch channel) — HIGH cross-node RCE in a hostNetwork CNI carrying NET_ADMIN/NET_RAW.
3. **Move Talos to a build shipping containerd ≥ 2.2.10** — clears the HIGH crash bug plus three MODERATE DoS issues.
4. **Bump CoreDNS to ≥ 1.14.7** (Talos/kubeadm image tag) to clear all 12 advisories in one step.
5. Kubernetes 1.36.4: the two Go-database records for `k8s.io/kubernetes` carry **no severity and no fixed version** in OSV (CVE-2025-1767 references upstream PR kubernetes/kubernetes#130786); treat as informational unless your triage policy counts unbounded Go ranges as affected.
6. Version skew (inventory observation, not a CVE): the `kube-proxy` image is **v1.34.11** while the control plane is **v1.36.4** (~2 minor versions behind); align via the Talos cluster config.

*Generated read-only by the k8s_cve_checker agent. No cluster changes were made; the only writes are this report at `reports/k8s-cve/latest.md` and `reports/k8s-cve/2026/2026-12-03.md`.*

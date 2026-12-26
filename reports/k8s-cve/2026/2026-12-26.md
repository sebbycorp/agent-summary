# k8s-cve - 2026-12-26
Action needed: Argo CD 3.5.3 and CoreDNS 1.12.3 have OSV-listed vulnerabilities; Kubernetes 1.36.4 and several other checked components also have advisories.

## Inventory summary
- Kubernetes server/node version: `v1.36.4`
- Prioritized namespaces inventoried: `kagent`, `ate-system`, `agentgateway-system`, `argocd`, `external-secrets`, `cert-manager`, `kube-system`
- OSV queries used: 8 / 25

## CVE / advisory findings

| Component | Version | CVE / advisory id | Severity | Fixed version |
|---|---|---|---|---|
| Kubernetes | 1.36.4 | GO-2025-3521 (CVE-2025-1767) | n/a | not given |
| Kubernetes | 1.36.4 | GO-2025-3547 (CVE-2024-7598) | n/a | not given |
| Argo CD | 3.5.3 | GHSA-fmxq-cgp8-87wp (CVE-2026-77459, CVE-2026-145491) | CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H | 3.5.4 |
| Argo CD | 3.5.3 | GHSA-j6cw-g6p4-7hch (CVE-2026-55797) | CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H | 3.5.4 |
| External Secrets | 2.9.0 | GO-2026-5723 (CVE-2026-42875) | n/a | 2.4.0 |
| Dex | 2.45.1 | GO-2024-2476 (CVE-2024-23656) | n/a | 2.38.0 |
| CoreDNS | 1.12.3 | GHSA-2wpx-qpw2-g5h5 (CVE-2026-32934) | CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H | 1.14.3 |
| CoreDNS | 1.12.3 | GHSA-527x-5wrf-22m2 (CVE-2025-68151) | CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:N/VI:N/VA:H/SC:N/SI:N/SA:N/E:U | 1.14.0 |
| CoreDNS | 1.12.3 | GHSA-63cw-r7xf-jmwr (CVE-2026-32936) | CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H | 1.14.3 |
| CoreDNS | 1.12.3 | GHSA-74w3-63xv-x9mv (CVE-2026-62994) | CVSS:3.1/AV:N/AC:H/PR:N/UI:N/S:U/C:N/I:N/A:L | 1.14.5 |
| CoreDNS | 1.12.3 | GHSA-93mf-426m-g6x9 (CVE-2025-58063) | CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:L/A:H | 1.12.4 |
| kube-proxy | 1.34.11 | GO-2025-3521 (CVE-2025-1767) | n/a | not given |
| kube-proxy | 1.34.11 | GO-2025-3547 (CVE-2024-7598) | n/a | not given |
| flannel | 0.27.2 | GHSA-vchx-5pr6-ffx2 (CVE-2026-32241) | CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H | 0.28.2 |

## Checked components and image mapping
- Kubernetes server/node: `v1.36.4` → `k8s.io/kubernetes`
- Argo CD image `quay.io/argoproj/argocd:v3.5.3` → `github.com/argoproj/argo-cd/v3`
- External Secrets image `ghcr.io/external-secrets/external-secrets:v2.9.0` → `github.com/external-secrets/external-secrets`
- cert-manager images `quay.io/jetstack/cert-manager-{controller,cainjector,webhook}:v1.21.2` → `github.com/cert-manager/cert-manager` (no OSV vulns returned)
- Dex image `ghcr.io/dexidp/dex:v2.45.1` → `github.com/dexidp/dex`
- CoreDNS image `registry.k8s.io/coredns/coredns:v1.12.3` → `github.com/coredns/coredns`
- kube-proxy image `registry.k8s.io/kube-proxy:v1.34.11` → `k8s.io/kubernetes`
- flannel image `ghcr.io/siderolabs/flannel:v0.27.2` → `github.com/flannel-io/flannel`

## Not checked
Not checked due to query budget and/or no confident Go module mapping from the image name/tag:
- `us-docker.pkg.dev/solo-public/kagent-enterprise/kagent-enterprise-controller:2026.12.0`
- `ghcr.io/kagent-dev/kagent/tools:0.3.2`
- `ghcr.io/agentevals-dev/agentevals:0.16.2`
- `cr.agentgateway.dev/agentgateway:v1.7.0`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/agentgateway-enterprise:2026.12.0`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/enterprise-agentgateway-controller:2026.12.0`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/ext-auth-service:2026.12.0`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/rate-limiter:2026.12.0`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/ateapi:v1.1.0-alpha2-c5e788ef`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/atecontroller:v1.1.0-alpha2-c5e788ef`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/ate-idp-server:v1.1.0-alpha2-c5e788ef`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/atelet:v1.1.0-alpha2-c5e788ef`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/ateworker-gvisor:v1.1.0-alpha1-7354c972`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/ateworker-gvisor:v1.1.0-alpha2-c5e788ef`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/kubernetes-secrets:v1.1.0-alpha2-c5e788ef`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-ui-frontend:2026.12.0`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-ui-frontend:0.5.18`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-ui-backend:0.5.18`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-autoauth:v0.2.2`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-autoauth:v0.2.4`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/waf-server:2026.12.0`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/redis:8.6.8-alpine`
- `public.ecr.aws/docker/library/redis:8.2.3-alpine`
- `docker.io/otel/opentelemetry-collector-contrib:0.163.2`
- `docker.io/otel/opentelemetry-collector-contrib:0.161.0`
- `clickhouse/clickhouse-server:26.8.36-alpine`
- `clickhouse/clickhouse-server:26.3.62.3-alpine`
- `rustfs/rustfs:1.0.3`
- `python:3.13-slim`
- `nginx:1.27-alpine`
- `127.0.0.1:5000/fortigate-mcp:dev`

## Notes
- Inventory was read-only and limited to workload image specs in the requested namespaces.
- Findings only include advisories returned by OSV in this session.
- For OSV entries without an explicit severity array, severity is shown as `n/a`.
- Some OSV records report fixed versions as module ranges; the table lists the fixed version surfaced by the returned advisory when available.
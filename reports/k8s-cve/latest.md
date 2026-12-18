# k8s-cve - 2026-12-18
Action needed — Kubernetes v1.36.4 and some prioritized platform components have published advisories in OSV; several other images were inventoried but not checked within the 25-query budget.

## Scope
- Cluster: omni-viper
- Kubernetes server/node version: v1.36.4
- Namespaces inventoried: `kagent`, `ate-system`, `agentgateway-system`, `argocd`, `external-secrets`, `cert-manager`, `kube-system`
- OSV queries used: 11 / 25

## Prioritized checked components

| Component | Version | CVE / advisory id | Severity | Fixed version |
|---|---:|---|---|---|
| Kubernetes | 1.36.4 | GO-2025-3521 (CVE-2025-1767) | n/a | n/a |
| Kubernetes | 1.36.4 | GO-2025-3547 (CVE-2024-7598) | n/a | n/a |
| Argo CD | 3.5.3 | GHSA-fmxq-cgp8-87wp (CVE-2026-77459) | CRITICAL | 3.5.4 |
| Argo CD | 3.5.3 | GHSA-j6cw-g6p4-7hch (CVE-2026-55797) | HIGH | 3.5.4 |
| Dex | 2.45.1 | GO-2024-2476 (CVE-2024-23656) | n/a | 2.38.0 |
| Flannel | 0.27.2 | GHSA-vchx-5pr6-ffx2 (CVE-2026-32241) | HIGH | 0.28.2 |
| CoreDNS | 1.12.3 | GHSA-2wpx-qpw2-g5h5 (CVE-2026-32934) | HIGH | 1.14.3 |
| CoreDNS | 1.12.3 | GHSA-527x-5wrf-22m2 (CVE-2025-68151) | MODERATE | 1.14.0 |
| CoreDNS | 1.12.3 | GHSA-63cw-r7xf-jmwr (CVE-2026-32936) | HIGH | 1.14.3 |
| CoreDNS | 1.12.3 | GHSA-74w3-63xv-x9mv (CVE-2026-62994) | LOW | 1.14.5 |
| CoreDNS | 1.12.3 | GHSA-93mf-426m-g6x9 (CVE-2025-58063) | HIGH | 1.12.4 |

## Checked with no OSV matches returned
- External Secrets `v2.9.0` (queried as Go module)
- cert-manager `v1.21.2` (queried as Go module)
- agentgateway `v1.7.0` (queried as Go module)
- kagent tools/controller `0.3.2` (queried as Go module)
- OpenTelemetry Collector Contrib `0.163.2` (queried as Go module)

## Inventory of deduplicated images in scope
- `127.0.0.1:5000/fortigate-mcp:dev`
- `clickhouse/clickhouse-server:26.3.62.3-alpine`
- `clickhouse/clickhouse-server:26.8.36-alpine`
- `cr.agentgateway.dev/agentgateway:v1.7.0@sha256:60216aafb03d37f94e952ff3d51d2f630a65b10ecaebdc0a864882f92610c45b`
- `docker.io/otel/opentelemetry-collector-contrib:0.161.0`
- `docker.io/otel/opentelemetry-collector-contrib:0.163.2`
- `ghcr.io/agentevals-dev/agentevals:0.16.2`
- `ghcr.io/dexidp/dex:v2.45.1`
- `ghcr.io/external-secrets/external-secrets:v2.9.0`
- `ghcr.io/kagent-dev/kagent/tools:0.3.2`
- `ghcr.io/siderolabs/flannel:v0.27.2`
- `nginx:1.27-alpine`
- `public.ecr.aws/docker/library/redis:8.2.3-alpine`
- `python:3.13-slim`
- `quay.io/argoproj/argocd:v3.5.3`
- `quay.io/jetstack/cert-manager-cainjector:v1.21.2`
- `quay.io/jetstack/cert-manager-controller:v1.21.2`
- `quay.io/jetstack/cert-manager-webhook:v1.21.2`
- `registry.k8s.io/coredns/coredns:v1.12.3`
- `registry.k8s.io/kube-proxy:v1.34.11`
- `rustfs/rustfs:1.0.3@sha256:9ca9559533b537d10482fe923288b676ad08f92a7069d9a17327fbae3cab688b`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/agentgateway-enterprise:2026.12.0`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/enterprise-agentgateway-controller:2026.12.0`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/ext-auth-service:2026.12.0`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/rate-limiter:2026.12.0`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/redis:8.6.8-alpine`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/waf-server:2026.12.0`
- `us-docker.pkg.dev/solo-public/kagent-enterprise/kagent-enterprise-controller:2026.12.0`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-autoauth:v0.2.2`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-autoauth:v0.2.4`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-ui-backend:0.5.18`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-ui-frontend:0.5.18`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-ui-frontend:2026.12.0`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/ate-idp-server:v1.1.0-alpha2-c5e788ef`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/ateapi:v1.1.0-alpha2-c5e788ef`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/atecontroller:v1.1.0-alpha2-c5e788ef`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/atelet:v1.1.0-alpha2-c5e788ef`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/ateworker-gvisor:v1.1.0-alpha1-7354c972`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/ateworker-gvisor:v1.1.0-alpha2-c5e788ef`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/kubernetes-secrets:v1.1.0-alpha2-c5e788ef`

## Not checked
Skipped because they could not be confidently mapped to a public OSV package within the time/query budget, or were lower priority than the platform components above:
- `127.0.0.1:5000/fortigate-mcp:dev`
- `clickhouse/clickhouse-server:26.3.62.3-alpine`
- `clickhouse/clickhouse-server:26.8.36-alpine`
- `docker.io/otel/opentelemetry-collector-contrib:0.161.0`
- `ghcr.io/agentevals-dev/agentevals:0.16.2`
- `nginx:1.27-alpine`
- `public.ecr.aws/docker/library/redis:8.2.3-alpine`
- `python:3.13-slim`
- `rustfs/rustfs:1.0.3@sha256:9ca9559533b537d10482fe923288b676ad08f92a7069d9a17327fbae3cab688b`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/agentgateway-enterprise:2026.12.0`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/enterprise-agentgateway-controller:2026.12.0`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/ext-auth-service:2026.12.0`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/rate-limiter:2026.12.0`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/redis:8.6.8-alpine`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/waf-server:2026.12.0`
- `us-docker.pkg.dev/solo-public/kagent-enterprise/kagent-enterprise-controller:2026.12.0`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-autoauth:v0.2.2`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-autoauth:v0.2.4`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-ui-backend:0.5.18`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-ui-frontend:0.5.18`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-ui-frontend:2026.12.0`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/ate-idp-server:v1.1.0-alpha2-c5e788ef`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/ateapi:v1.1.0-alpha2-c5e788ef`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/atecontroller:v1.1.0-alpha2-c5e788ef`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/atelet:v1.1.0-alpha2-c5e788ef`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/ateworker-gvisor:v1.1.0-alpha1-7354c972`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/ateworker-gvisor:v1.1.0-alpha2-c5e788ef`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/kubernetes-secrets:v1.1.0-alpha2-c5e788ef`

## Notes
- Kubernetes version was taken from node inventory: `v1.36.4`.
- OSV does not always provide a severity or fixed version in a normalized way for every record; `n/a` reflects that the queried OSV response did not provide a simple field suitable for this summary.
- For Argo CD and CoreDNS, only unique advisories are listed once even though the same image is used by multiple workloads.

# k8s-cve - 2026-12-13

**Verdict:** review — Kubernetes v1.36.4 and Argo CD v3.5.3 have OSV-listed advisories; other prioritized checked components had no OSV matches in this session.

## Cluster inventory

- Kubernetes server/node version: `v1.36.4`
- Prioritized namespaces inventoried: `kagent`, `ate-system`, `agentgateway-system`, `argocd`, `external-secrets`, `cert-manager`, `kube-system`
- OSV query budget used: 5 / 25

## CVE / advisory findings

| Component | Version | CVE / advisory id | Severity | Fixed version |
|---|---|---|---|---|
| Kubernetes | 1.36.4 | GO-2025-3521 (aliases: CVE-2025-1767, GHSA-3wgm-2gw2-vh5m) | not provided | not provided |
| Kubernetes | 1.36.4 | GO-2025-3547 (aliases: CVE-2024-7598, GHSA-r56h-j38w-hrqq) | not provided | not provided |
| Argo CD | 3.5.3 | GHSA-fmxq-cgp8-87wp (aliases: BIT-argo-cd-2026-77459, CVE-2026-145491, CVE-2026-77459, GO-2026-6784) | CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H | 3.5.4 |
| Argo CD | 3.5.3 | GHSA-j6cw-g6p4-7hch (aliases: BIT-argo-cd-2026-55797, CVE-2026-55797, GO-2026-6701) | CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H | 3.5.4 |
| Dex | 2.45.1 | GO-2024-2476 (aliases: CVE-2024-23656, GHSA-gr79-9v6v-gc9r) | not provided | not provided |

## Checked with no OSV matches in this session

- External Secrets `v2.9.0` → Go module `github.com/external-secrets/external-secrets/v2`
- cert-manager `v1.21.2` → Go module `github.com/cert-manager/cert-manager`

## Prioritized images inventoried

### kagent
- `python:3.13-slim`
- `127.0.0.1:5000/fortigate-mcp:dev`
- `ghcr.io/agentevals-dev/agentevals:0.16.2`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/ateworker-gvisor:v1.1.0-alpha1-7354c972`
- `us-docker.pkg.dev/solo-public/kagent-enterprise/kagent-enterprise-controller:2026.12.0`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-autoauth:v0.2.2`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/ateworker-gvisor:v1.1.0-alpha2-c5e788ef`
- `ghcr.io/kagent-dev/kagent/tools:0.3.2`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-ui-frontend:2026.12.0`
- `nginx:1.27-alpine`
- `clickhouse/clickhouse-server:26.8.36-alpine`
- `docker.io/otel/opentelemetry-collector-contrib:0.161.0`

### ate-system
- `us-docker.pkg.dev/solo-public/substrate-enterprise/ateapi:v1.1.0-alpha2-c5e788ef`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/atecontroller:v1.1.0-alpha2-c5e788ef`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/ate-idp-server:v1.1.0-alpha2-c5e788ef`
- `cr.agentgateway.dev/agentgateway:v1.7.0@sha256:60216aafb03d37f94e952ff3d51d2f630a65b10ecaebdc0a864882f92610c45b`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/kubernetes-secrets:v1.1.0-alpha2-c5e788ef`
- `rustfs/rustfs:1.0.3@sha256:9ca9559533b537d10482fe923288b676ad08f92a7069d9a17327fbae3cab688b`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/atelet:v1.1.0-alpha2-c5e788ef`

### agentgateway-system
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/agentgateway-enterprise:2026.12.0`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/enterprise-agentgateway-controller:2026.12.0`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/ext-auth-service:2026.12.0`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/redis:8.6.8-alpine`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/rate-limiter:2026.12.0`
- `docker.io/otel/opentelemetry-collector-contrib:0.163.2`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-ui-frontend:0.5.18`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-ui-backend:0.5.18`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-autoauth:v0.2.4`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/waf-server:2026.12.0`
- `clickhouse/clickhouse-server:26.3.62.3-alpine`

### argocd
- `quay.io/argoproj/argocd:v3.5.3`
- `ghcr.io/dexidp/dex:v2.45.1`
- `public.ecr.aws/docker/library/redis:8.2.3-alpine`

### external-secrets
- `ghcr.io/external-secrets/external-secrets:v2.9.0`

### cert-manager
- `quay.io/jetstack/cert-manager-controller:v1.21.2`
- `quay.io/jetstack/cert-manager-cainjector:v1.21.2`
- `quay.io/jetstack/cert-manager-webhook:v1.21.2`

### kube-system
- `registry.k8s.io/coredns/coredns:v1.12.3`
- `ghcr.io/siderolabs/flannel:v0.27.2`
- `registry.k8s.io/kube-proxy:v1.34.11`

## Not checked

Skipped to stay within the 25-query budget, or could not confidently map image → public Go module/version from the image tag alone:

- `us-docker.pkg.dev/solo-public/kagent-enterprise/kagent-enterprise-controller:2026.12.0`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/agentgateway-enterprise:2026.12.0`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/enterprise-agentgateway-controller:2026.12.0`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/ext-auth-service:2026.12.0`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/rate-limiter:2026.12.0`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/waf-server:2026.12.0`
- `cr.agentgateway.dev/agentgateway:v1.7.0@sha256:60216aafb03d37f94e952ff3d51d2f630a65b10ecaebdc0a864882f92610c45b`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/ateapi:v1.1.0-alpha2-c5e788ef`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/atecontroller:v1.1.0-alpha2-c5e788ef`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/ate-idp-server:v1.1.0-alpha2-c5e788ef`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/atelet:v1.1.0-alpha2-c5e788ef`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/ateworker-gvisor:v1.1.0-alpha1-7354c972`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/ateworker-gvisor:v1.1.0-alpha2-c5e788ef`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/kubernetes-secrets:v1.1.0-alpha2-c5e788ef`
- `ghcr.io/kagent-dev/kagent/tools:0.3.2`
- `ghcr.io/agentevals-dev/agentevals:0.16.2`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-ui-frontend:2026.12.0`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-ui-frontend:0.5.18`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-ui-backend:0.5.18`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-autoauth:v0.2.2`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-autoauth:v0.2.4`
- `registry.k8s.io/coredns/coredns:v1.12.3`
- `ghcr.io/siderolabs/flannel:v0.27.2`
- `registry.k8s.io/kube-proxy:v1.34.11`
- `docker.io/otel/opentelemetry-collector-contrib:0.161.0`
- `docker.io/otel/opentelemetry-collector-contrib:0.163.2`
- `clickhouse/clickhouse-server:26.8.36-alpine`
- `clickhouse/clickhouse-server:26.3.62.3-alpine`
- `public.ecr.aws/docker/library/redis:8.2.3-alpine`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/redis:8.6.8-alpine`
- `nginx:1.27-alpine`
- `python:3.13-slim`
- `rustfs/rustfs:1.0.3@sha256:9ca9559533b537d10482fe923288b676ad08f92a7069d9a17327fbae3cab688b`
- `127.0.0.1:5000/fortigate-mcp:dev`

## Notes

- OSV was reachable during this run.
- Only OSV responses gathered in this session are reported in the findings table.
- Some OSV records did not include an explicit severity or fixed version for the queried version/package combination.
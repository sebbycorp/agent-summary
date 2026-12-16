# k8s-cve - 2026-12-16

**Verdict:** action needed

## Scope
- Cluster: omni-viper
- Kubernetes server/node version observed: `v1.36.4`
- Namespaces inventoried: `kagent`, `ate-system`, `agentgateway-system`, `argocd`, `external-secrets`, `cert-manager`, `kube-system`
- OSV queries used: 7 / 25

## CVE / advisory findings

| Component | Version | CVE / advisory id | Severity | Fixed version |
|---|---|---|---|---|
| Kubernetes | 1.36.4 | GO-2025-3521 (aliases: CVE-2025-1767, GHSA-3wgm-2gw2-vh5m) | not provided | not provided |
| Kubernetes | 1.36.4 | GO-2025-3547 (aliases: CVE-2024-7598, GHSA-r56h-j38w-hrqq) | not provided | not provided |
| Argo CD | 3.5.3 | GHSA-fmxq-cgp8-87wp (aliases: BIT-argo-cd-2026-77459, CVE-2026-145491, CVE-2026-77459, GO-2026-6784) | CRITICAL | 3.5.4 |
| Argo CD | 3.5.3 | GHSA-j6cw-g6p4-7hch (aliases: BIT-argo-cd-2026-55797, CVE-2026-55797, GO-2026-6701) | HIGH | 3.5.4 |
| External Secrets Operator | 2.9.0 | GO-2026-5723 (aliases: CVE-2026-42875, GHSA-wv26-88m5-6h59) | not provided | 2.4.0 |
| CoreDNS | 1.12.3 | GHSA-93mf-426m-g6x9 (aliases: CVE-2025-58063, GO-2025-3942) | HIGH | 1.12.4 |

## Checked components with no OSV findings returned
- cert-manager `1.21.2` via Go module `github.com/cert-manager/cert-manager`
- Dex `2.45.1` via Go module `github.com/dexidp/dex`
- OpenTelemetry Collector `0.163.2` via Go module `go.opentelemetry.io/collector`

## Not checked
Prioritized OSV budget was spent on Kubernetes and platform images. These images were inventoried but not checked in OSV, or could not be confidently mapped to a Go package from the image name/tag alone:

- `us-docker.pkg.dev/solo-public/kagent-enterprise/kagent-enterprise-controller:2026.12.0`
- `ghcr.io/kagent-dev/kagent/tools:0.3.2`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/ateapi:v1.1.0-alpha2-c5e788ef`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/atecontroller:v1.1.0-alpha2-c5e788ef`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/ate-idp-server:v1.1.0-alpha2-c5e788ef`
- `cr.agentgateway.dev/agentgateway:v1.7.0@sha256:60216aafb03d37f94e952ff3d51d2f630a65b10ecaebdc0a864882f92610c45b`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/agentgateway-enterprise:2026.12.0`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/enterprise-agentgateway-controller:2026.12.0`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/ext-auth-service:2026.12.0`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/rate-limiter:2026.12.0`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/waf-server:2026.12.0`
- `ghcr.io/agentevals-dev/agentevals:0.16.2`
- `ghcr.io/jetstack/cert-manager-controller:v1.21.2`
- `quay.io/jetstack/cert-manager-cainjector:v1.21.2`
- `quay.io/jetstack/cert-manager-webhook:v1.21.2`
- `public.ecr.aws/docker/library/redis:8.2.3-alpine`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/redis:8.6.8-alpine`
- `docker.io/otel/opentelemetry-collector-contrib:0.163.2`
- `rustfs/rustfs:1.0.3@sha256:9ca9559533b537d10482fe923288b676ad08f92a7069d9a17327fbae3cab688b`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-ui-frontend:0.5.18`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-ui-backend:0.5.18`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-autoauth:v0.2.4`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-ui-frontend:2026.12.0`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-autoauth:v0.2.2`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/ateworker-gvisor:v1.1.0-alpha1-7354c972`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/ateworker-gvisor:v1.1.0-alpha2-c5e788ef`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/kubernetes-secrets:v1.1.0-alpha2-c5e788ef`
- `python:3.13-slim`
- `nginx:1.27-alpine`
- `127.0.0.1:5000/fortigate-mcp:dev`

## Image inventory snapshot
Deduplicated images observed across the target namespaces:
- `127.0.0.1:5000/fortigate-mcp:dev`
- `cr.agentgateway.dev/agentgateway:v1.7.0@sha256:60216aafb03d37f94e952ff3d51d2f630a65b10ecaebdc0a864882f92610c45b`
- `docker.io/otel/opentelemetry-collector-contrib:0.163.2`
- `ghcr.io/agentevals-dev/agentevals:0.16.2`
- `ghcr.io/dexidp/dex:v2.45.1`
- `ghcr.io/external-secrets/external-secrets:v2.9.0`
- `ghcr.io/kagent-dev/kagent/tools:0.3.2`
- `nginx:1.27-alpine`
- `public.ecr.aws/docker/library/redis:8.2.3-alpine`
- `python:3.13-slim`
- `quay.io/argoproj/argocd:v3.5.3`
- `quay.io/jetstack/cert-manager-cainjector:v1.21.2`
- `quay.io/jetstack/cert-manager-controller:v1.21.2`
- `quay.io/jetstack/cert-manager-webhook:v1.21.2`
- `registry.k8s.io/coredns/coredns:v1.12.3`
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
- `us-docker.pkg.dev/solo-public/substrate-enterprise/ateworker-gvisor:v1.1.0-alpha1-7354c972`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/ateworker-gvisor:v1.1.0-alpha2-c5e788ef`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/kubernetes-secrets:v1.1.0-alpha2-c5e788ef`

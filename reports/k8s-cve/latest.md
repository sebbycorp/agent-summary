# k8s-cve - 2026-12-19

Verdict: action needed — Argo CD 3.5.3 is affected by OSV-listed advisories; Kubernetes 1.36.4 and the other checked Go components had no OSV hits in this session.

## Inventory summary
- Cluster: omni-viper
- Kubernetes server/node version: `v1.36.4`
- Namespaces inventoried: `kagent`, `ate-system`, `agentgateway-system`, `argocd`, `external-secrets`, `cert-manager`, `kube-system`
- OSV queries used: 5 / 25

## CVE / advisory results

| Component | Version | CVE / advisory id | Severity | Fixed version |
|---|---:|---|---|---|
| Argo CD (`quay.io/argoproj/argocd`) | 3.5.3 | GHSA-fmxq-cgp8-87wp (aliases: CVE-2026-145491, CVE-2026-77459, GO-2026-6784) | CRITICAL | 3.5.4 |
| Argo CD (`quay.io/argoproj/argocd`) | 3.5.3 | GHSA-j6cw-g6p4-7hch (aliases: CVE-2026-55797, GO-2026-6701) | HIGH | 3.5.4 |
| Dex (`ghcr.io/dexidp/dex`) | 2.45.1 | GO-2024-2476 (aliases: CVE-2024-23656, GHSA-gr79-9v6v-gc9r) | n/a | not given in OSV query response |

## Checked with no OSV findings in this session
- Kubernetes `k8s.io/kubernetes` `1.36.4`
- External Secrets `github.com/external-secrets/external-secrets/apis` `2.9.0`
- cert-manager `github.com/cert-manager/cert-manager` `1.21.2`

## Prioritized inventory of running images

### Mapped and checked
- `quay.io/argoproj/argocd:v3.5.3`
- `ghcr.io/dexidp/dex:v2.45.1`
- `ghcr.io/external-secrets/external-secrets:v2.9.0`
- `quay.io/jetstack/cert-manager-controller:v1.21.2`
- `quay.io/jetstack/cert-manager-cainjector:v1.21.2`
- `quay.io/jetstack/cert-manager-webhook:v1.21.2`

### Not checked
Could not map confidently to a Go module from the image tag alone, or deprioritized to stay within the 25-query budget:
- `us-docker.pkg.dev/solo-public/kagent-enterprise/kagent-enterprise-controller:2026.12.0`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-autoauth:v0.2.2`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/ateworker-gvisor:v1.1.0-alpha1-7354c972`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/ateworker-gvisor:v1.1.0-alpha2-c5e788ef`
- `ghcr.io/kagent-dev/kagent/tools:0.3.2`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-ui-frontend:2026.12.0`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/ateapi:v1.1.0-alpha2-c5e788ef`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/atecontroller:v1.1.0-alpha2-c5e788ef`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/ate-idp-server:v1.1.0-alpha2-c5e788ef`
- `cr.agentgateway.dev/agentgateway:v1.7.0@sha256:60216aafb03d37f94e952ff3d51d2f630a65b10ecaebdc0a864882f92610c45b`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/kubernetes-secrets:v1.1.0-alpha2-c5e788ef`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/agentgateway-enterprise:2026.12.0`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/enterprise-agentgateway-controller:2026.12.0`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/ext-auth-service:2026.12.0`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/rate-limiter:2026.12.0`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/waf-server:2026.12.0`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-ui-frontend:0.5.18`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-ui-backend:0.5.18`
- `us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-autoauth:v0.2.4`
- `us-docker.pkg.dev/solo-public/substrate-enterprise/atelet:v1.1.0-alpha2-c5e788ef`
- `registry.k8s.io/coredns/coredns:v1.12.3`
- `registry.k8s.io/kube-proxy:v1.34.11`
- `ghcr.io/siderolabs/flannel:v0.27.2`
- `docker.io/otel/opentelemetry-collector-contrib:0.163.2`
- `docker.io/otel/opentelemetry-collector-contrib:0.161.0`
- `public.ecr.aws/docker/library/redis:8.2.3-alpine`
- `us-docker.pkg.dev/solo-public/enterprise-agentgateway/redis:8.6.8-alpine`
- `clickhouse/clickhouse-server:26.8.36-alpine`
- `clickhouse/clickhouse-server:26.3.62.3-alpine`
- `rustfs/rustfs:1.0.3@sha256:9ca9559533b537d10482fe923288b676ad08f92a7069d9a17327fbae3cab688b`
- `python:3.13-slim`
- `127.0.0.1:5000/fortigate-mcp:dev`
- `ghcr.io/agentevals-dev/agentevals:0.16.2`
- `nginx:1.27-alpine`

## Notes
- OSV was reachable and queried directly from this session.
- Results above include only advisories returned by OSV in this session.
- Some OSV entries do not include an explicit severity or fixed version for the exact queried module/version; those cells are marked accordingly.

# k8s-cve - 2026-12-20

**Verdict:** action needed

Cluster: **omni-viper**  
Kubernetes server/node version observed: **v1.36.4**

## Checked components

| component | version | CVE / advisory id | severity | fixed version |
|---|---|---|---|---|
| Kubernetes | 1.36.4 | GO-2025-3521 (CVE-2025-1767) | not provided | not provided |
| Kubernetes | 1.36.4 | GO-2025-3547 (CVE-2024-7598) | not provided | not provided |
| Argo CD | 3.5.3 | GHSA-fmxq-cgp8-87wp (CVE-2026-77459, CVE-2026-145491) | CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:H | 3.5.4 |
| Argo CD | 3.5.3 | GHSA-j6cw-g6p4-7hch (CVE-2026-55797) | CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H | 3.5.4 |
| Dex | 2.45.1 | GO-2024-2476 (CVE-2024-23656) | not provided | not provided in matched OSV result |
| flannel | 0.27.2 | GHSA-vchx-5pr6-ffx2 (CVE-2026-32241) | CVSS:3.1/AV:N/AC:H/PR:L/UI:N/S:U/C:H/I:H/A:H | 0.28.2 |
| External Secrets | 2.9.0 | none found in OSV query | — | — |
| cert-manager | 1.21.2 | none found in OSV query | — | — |
| agentgateway | 1.7.0 | none found in OSV query | — | — |
| OpenTelemetry Collector Contrib | 0.163.2 | none found in OSV query | — | — |

## Prioritised image inventory observed

- kagent:
  - us-docker.pkg.dev/solo-public/kagent-enterprise/kagent-enterprise-controller:2026.12.0
  - us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-autoauth:v0.2.2
  - ghcr.io/kagent-dev/kagent/tools:0.3.2
  - us-docker.pkg.dev/solo-public/substrate-enterprise/ateworker-gvisor:v1.1.0-alpha1-7354c972
  - us-docker.pkg.dev/solo-public/substrate-enterprise/ateworker-gvisor:v1.1.0-alpha2-c5e788ef
- ate-system:
  - us-docker.pkg.dev/solo-public/substrate-enterprise/ateapi:v1.1.0-alpha2-c5e788ef
  - us-docker.pkg.dev/solo-public/substrate-enterprise/atecontroller:v1.1.0-alpha2-c5e788ef
  - us-docker.pkg.dev/solo-public/substrate-enterprise/ate-idp-server:v1.1.0-alpha2-c5e788ef
  - cr.agentgateway.dev/agentgateway:v1.7.0@sha256:60216aafb03d37f94e952ff3d51d2f630a65b10ecaebdc0a864882f92610c45b
  - us-docker.pkg.dev/solo-public/substrate-enterprise/kubernetes-secrets:v1.1.0-alpha2-c5e788ef
- agentgateway-system:
  - us-docker.pkg.dev/solo-public/enterprise-agentgateway/agentgateway-enterprise:2026.12.0
  - us-docker.pkg.dev/solo-public/enterprise-agentgateway/enterprise-agentgateway-controller:2026.12.0
  - us-docker.pkg.dev/solo-public/enterprise-agentgateway/ext-auth-service:2026.12.0
  - us-docker.pkg.dev/solo-public/enterprise-agentgateway/rate-limiter:2026.12.0
- argocd:
  - quay.io/argoproj/argocd:v3.5.3
  - ghcr.io/dexidp/dex:v2.45.1
- external-secrets:
  - ghcr.io/external-secrets/external-secrets:v2.9.0
- cert-manager:
  - quay.io/jetstack/cert-manager-controller:v1.21.2
  - quay.io/jetstack/cert-manager-cainjector:v1.21.2
  - quay.io/jetstack/cert-manager-webhook:v1.21.2
- kube-system:
  - ghcr.io/siderolabs/flannel:v0.27.2
  - registry.k8s.io/kube-proxy:v1.34.11
  - registry.k8s.io/coredns/coredns:v1.12.3

## Not checked / could not map within query budget

Skipped to stay within the 25-query budget, or could not confidently map image -> Go package from in-cluster data alone:

- us-docker.pkg.dev/solo-public/kagent-enterprise/kagent-enterprise-controller:2026.12.0
- us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-autoauth:v0.2.2
- ghcr.io/kagent-dev/kagent/tools:0.3.2
- us-docker.pkg.dev/solo-public/substrate-enterprise/ateworker-gvisor:v1.1.0-alpha1-7354c972
- us-docker.pkg.dev/solo-public/substrate-enterprise/ateworker-gvisor:v1.1.0-alpha2-c5e788ef
- us-docker.pkg.dev/solo-public/substrate-enterprise/ateapi:v1.1.0-alpha2-c5e788ef
- us-docker.pkg.dev/solo-public/substrate-enterprise/atecontroller:v1.1.0-alpha2-c5e788ef
- us-docker.pkg.dev/solo-public/substrate-enterprise/ate-idp-server:v1.1.0-alpha2-c5e788ef
- us-docker.pkg.dev/solo-public/substrate-enterprise/kubernetes-secrets:v1.1.0-alpha2-c5e788ef
- us-docker.pkg.dev/solo-public/enterprise-agentgateway/agentgateway-enterprise:2026.12.0
- us-docker.pkg.dev/solo-public/enterprise-agentgateway/enterprise-agentgateway-controller:2026.12.0
- us-docker.pkg.dev/solo-public/enterprise-agentgateway/ext-auth-service:2026.12.0
- us-docker.pkg.dev/solo-public/enterprise-agentgateway/rate-limiter:2026.12.0
- registry.k8s.io/kube-proxy:v1.34.11
- registry.k8s.io/coredns/coredns:v1.12.3
- us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-ui-frontend:2026.12.0
- us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-ui-frontend:0.5.18
- us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-ui-backend:0.5.18
- us-docker.pkg.dev/solo-public/solo-enterprise/solo-enterprise-autoauth:v0.2.4
- us-docker.pkg.dev/solo-public/enterprise-agentgateway/waf-server:2026.12.0
- us-docker.pkg.dev/solo-public/enterprise-agentgateway/redis:8.6.8-alpine
- public.ecr.aws/docker/library/redis:8.2.3-alpine
- rustfs/rustfs:1.0.3@sha256:9ca9559533b537d10482fe923288b676ad08f92a7069d9a17327fbae3cab688b
- python:3.13-slim
- nginx:1.27-alpine

## Notes

- OSV queries performed: 8 total.
- Results are limited to what OSV.dev returned during this session.
- Kubernetes version was taken from node inventory because cluster configuration did not expose a populated server version field.

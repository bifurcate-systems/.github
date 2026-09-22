# Bifurcate Systems

Bifurcate is an open-source, tenant-aware task orchestration service. This
organization owns its product source, CLI, release artifacts, and Helm chart.

The Kubernetes desired state for RE8CH deployments remains in
[`re8ch/service-backend`](https://github.com/re8ch/service-backend). GitHub is
the collaboration and release authority; Kubernetes is the runtime authority.

The initial source import is experimental and is not yet safe for multi-tenant
production use. Follow the production-readiness checklist in the
[`bifurcate`](https://github.com/bifurcate-systems/bifurcate) repository before
deploying it as a shared service.

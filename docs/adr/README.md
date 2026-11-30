# Architecture Decision Records

This directory records the decisions behind the lab's delivery and observability setup. The records cover why build and deployment are split between Jenkins and ArgoCD, why the application uses a flat Kustomization rather than a Helm chart, how the app is instrumented for Prometheus, how the local Minikube environment is built, and why images carry build-number tags that are committed back to git.

Each record states the context as the repository actually is, including the parts that are still manual or inconsistent. Statuses are as of 2026-11-28. Superseding a decision means adding a new record rather than rewriting an accepted one.

| Number | Title | Status |
|---|---|---|
| 0001 | Jenkins for CI, ArgoCD for CD | Accepted |
| 0002 | Kustomize instead of Helm for one environment | Accepted |
| 0003 | Instrument the app and scrape with a ServiceMonitor | Accepted |
| 0004 | A local Minikube lab with a bootstrap script | Accepted |
| 0005 | Monotonic build-number image tags with a GitOps bump | Accepted |

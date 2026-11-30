# 0002. Kustomize instead of Helm for one environment

- Status: Accepted
- Date: 2026-11-28
- Deciders: Andreia Valente

## Context

The application has three manifests under `infra/k8s`: a Deployment, a Service, and a ServiceMonitor. `kustomization.yaml` lists those three resources and applies a single `images` entry that rewrites `app` to `quitanias/app-devops-monitoring-stack` with a numeric `newTag`.

This is a single flat Kustomization. There is no `base/` plus `overlays/` split, no patch, no generator, and one target: the `default` namespace of the local Minikube cluster. Helm is present in the lab anyway, but only because `bootstrap.sh` uses it to install `kube-prometheus-stack`; it is not used for the application.

## Decision

Describe the application with plain Kubernetes YAML assembled by Kustomize, using the `images` transformer as the only per-build customization.

## Consequences

### Positive

- `kubectl apply -k infra/k8s/` works with the kubectl binary, so deploying needs no extra plugin.
- The manifests stay readable as ordinary Kubernetes objects; there are no templates or values indirection.
- The image bump is a single deterministic line, which Jenkins applies with `kustomize edit set image`.
- The rendered output is trivially inspectable with `kubectl kustomize infra/k8s/`.

### Negative

- No packaged reuse: the manifests cannot be consumed as a versioned chart by another repository.
- No chart versioning, app version metadata, or values schema; there is no equivalent of `helm test` or `helm lint`.
- Kustomize cannot template arbitrary fields, so environment-specific values would need patches or replacements.
- A second environment would force a base/overlay refactor that has not been done.
- The `kustomize` binary must exist on the Jenkins agent; `bootstrap.sh` installs it on the host only, not in the Jenkins container.

### Neutral

- Helm remains in the repository for the third-party monitoring stack, so both tools coexist for different jobs.

## Alternatives considered

- **Raw manifests plus `sed` or `kubectl set image`.** Avoids the extra tool, but makes the desired image less explicit and harder to review.
- **A Helm chart for the application.** Provides reusable packaging and versioning, at the cost of templates and values the project does not need for one environment.
- **Helm plus a Kustomize post-renderer.** Useful when a chart must be patched, but adds a second layer without a chart to justify it.

## References

- `infra/k8s/kustomization.yaml`
- `infra/k8s/deployment.yaml`
- `infra/k8s/service.yaml`
- `infra/k8s/servicemonitor.yaml`
- `bootstrap.sh`

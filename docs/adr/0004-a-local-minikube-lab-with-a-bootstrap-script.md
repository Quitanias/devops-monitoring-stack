# 0004. A local Minikube lab with a bootstrap script

- Status: Accepted
- Date: 2026-11-28
- Deciders: Andreia Valente

## Context

`bootstrap.sh` builds the whole environment on one workstation. With `set -e` in effect it verifies Docker, starts Minikube with the `docker` driver, creates the `argocd` namespace and applies the upstream ArgoCD install manifest, applies `infra/argocd/argocd-app.yaml`, installs Helm if missing, adds the `prometheus-community` repository, and installs `kube-prometheus-stack` as release `monitoring` in namespace `monitoring`. It then starts Jenkins as a Docker container on ports 8080 and 50000 with a `jenkins_home` volume and the host Docker socket, waits for the ArgoCD and monitoring pods, prints the Grafana and ArgoCD admin passwords, builds the application image inside Minikube's Docker daemon, applies `infra/k8s`, and installs the `kustomize` binary.

`Makefile` provides the access path: port-forwards for the application, ArgoCD, Grafana, and Prometheus, plus a Jenkins target.

## Decision

Use a single-node Minikube cluster created and populated by `bootstrap.sh`, with port-forwards from the Makefile as the only way to reach the services. Do not depend on a cloud account for this project.

## Consequences

### Positive

- The lab is reconstructible from the repository with one script; no cloud spend and no external cluster.
- Third-party components are installed from their upstream manifests and Helm charts, so the versions track upstream rather than a local fork.
- Access details and generated passwords are printed at the end of the run instead of being documented from memory.
- Port-forwards keep every service bound to localhost, which suits a workstation.

### Negative

- Not production parity: one node, no ingress controller, no TLS on the application, no resource requests or limits, and no PodDisruptionBudget.
- No real load is generated, so the latency histogram and autoscaling behaviour are exercised only by manual requests.
- The image referenced by the committed Kustomization must exist in the cluster. `bootstrap.sh` builds `app:latest` inside Minikube's daemon, but `kustomization.yaml` overrides the image to `quitanias/app-devops-monitoring-stack:18`, so `kubectl apply -k` resolves to a Docker Hub pull and the local build is unused unless the tag is aligned first.
- `argocd-app.yaml` is applied before `kube-prometheus-stack` is installed, so the first sync can fail while the ServiceMonitor CRD is still missing; ArgoCD retries, but the ordering is fragile.
- Jenkins runs as a container rather than a Kubernetes workload, so `make forward-jenkins`, which targets `svc/jenkins` in namespace `jenkins`, does not match the environment the script creates.
- Mounting the Docker socket gives the Jenkins container effective root on the host.

### Neutral

- The script is idempotent by convention rather than by design: it relies on `|| true`, `helm upgrade --install`, and container replacement.

## Alternatives considered

- **kind or k3d.** Lighter clusters, but Minikube is the documented target and its `docker-env` is what the local image build relies on.
- **Docker Compose for the whole stack.** Simpler, but drops the Kubernetes objects, ArgoCD, and the ServiceMonitor that the project exists to demonstrate.
- **A managed cloud cluster.** Closer to production, but introduces cost and credentials for a lab whose point is local reproducibility.

## References

- `bootstrap.sh`
- `Makefile`
- `infra/argocd/argocd-app.yaml`
- `infra/k8s/kustomization.yaml`
- `README.md`

# 0001. Jenkins for CI, ArgoCD for CD

- Status: Accepted
- Date: 2026-11-28
- Deciders: Andreia Valente

## Context

The repository holds a FastAPI service, its Kubernetes manifests, and the automation around both. `app/Jenkinsfile` owns the build path: it creates a virtualenv, installs dependencies and runs `pytest` in `app/` (the stage was a no-op until this change; the `Checkout` stage stays commented out because Jenkins checks the repository out through its SCM configuration), builds a Docker image tagged with `BUILD_NUMBER`, logs in to Docker Hub with `dockerhub-creds`, pushes the image, rewrites the image reference in `infra/k8s/kustomization.yaml`, and commits that file back to `main` using `github-creds`. No stage of the pipeline talks to the cluster.

Cluster state is owned by ArgoCD. `infra/argocd/argocd-app.yaml` declares an Application named `python-api-gitops` whose source is this repository at `infra/k8s`, `targetRevision: HEAD`, with automated sync, `prune: true`, and `selfHeal: true`.

## Decision

Keep the split: Jenkins performs everything that produces an artifact (build, push, manifest bump); ArgoCD performs everything that changes the cluster, by reconciling `infra/k8s` from git.

Jenkins holds no kubeconfig and runs no `kubectl apply`. The only hand-off between the two systems is the commit that changes `newTag` in the Kustomization.

## Consequences

### Positive

- Desired state lives in git; the running cluster can be diffed against a commit.
- Rollback is a revert of one manifest commit, not a rebuild.
- `selfHeal` corrects manual `kubectl edit` drift and `prune` removes resources deleted from git.
- Access is separated: Jenkins holds registry and git write credentials, ArgoCD holds cluster credentials.

### Negative

- Two systems to install, upgrade, and debug; a failed deployment can sit in either half.
- Jenkins needs write access to `main` and a Docker Hub credential, making CI a high-value target.
- The suite Jenkins runs is the app's pytest file only; the manifests, the Jenkinsfile itself and the Dockerfile are unchecked by that pipeline (GitHub Actions covers the first two).
- The pipeline's push can race with a human push to `main`; `[ci skip]` is a convention, not a guarantee.
- The delay between the push and the rollout is ArgoCD's polling interval, not the pipeline's runtime.

### Neutral

- The repository is the contract between the tools; neither invokes the other directly.

## Alternatives considered

- **One tool, Jenkins for CI and CD.** Fewer moving parts, but the pipeline would need cluster credentials and apply manifests directly, hiding desired state and defeating drift detection.
- **ArgoCD alone.** ArgoCD does not build or push images, so a build system is still required.
- **ArgoCD Image Updater or registry polling.** Removes the manifest commit, but the deployed tag becomes less explicit in git history.

## References

- `app/Jenkinsfile`
- `infra/argocd/argocd-app.yaml`
- `infra/k8s/kustomization.yaml`
- `README.md`

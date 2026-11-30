# 0005. Monotonic build-number image tags with a GitOps bump

- Status: Accepted
- Date: 2026-11-28
- Deciders: Andreia Valente

## Context

`app/Jenkinsfile` sets `IMAGE_TAG = "${env.BUILD_NUMBER}"`, builds and pushes `$IMAGE_NAME:$IMAGE_TAG`, then runs `kustomize edit set image app=$IMAGE_NAME:$IMAGE_TAG` in `infra/k8s`. The resulting change to `kustomization.yaml` is committed as `chore: update image to ${IMAGE_TAG} [ci skip]` and pushed to `main` over HTTPS with `github-creds`. The committed `newTag` is `"18"`, an earlier build number.

Because ArgoCD tracks `infra/k8s` at `HEAD`, the commit is the deployment trigger. The tag is the only link between a Jenkins build and the image the cluster runs.

## Decision

Tag every image with the Jenkins `BUILD_NUMBER` and commit the new tag to the Kustomize file in the same pipeline run. Never deploy a mutable tag such as `latest` from the pipeline.

## Consequences

### Positive

- Every deployment maps to a unique image and to the build that produced it.
- Rollback is `git revert` of one manifest commit, after which ArgoCD reconciles back to the previous tag.
- The git history is an audit trail of what was deployed and when.
- Tags sort monotonically within one Jenkins job, which makes "newer" unambiguous for a single pipeline.

### Negative

- One commit per build, so `main` accumulates CI noise and the log becomes harder to read.
- Jenkins needs write access to `main`; a leaked `github-creds` allows arbitrary commits to the deployment path.
- A push that loses a race with a human commit fails after the image has already been pushed, leaving the registry ahead of git.
- Build numbers are only monotonic per job; recreating the job or changing its configuration can reuse numbers and overwrite an existing tag.
- The image must still exist in the registry for a rollback to work, so registry retention interacts with rollback depth.

### Neutral

- The tag is a build number, not a semantic version; it carries ordering but no compatibility meaning.

## Alternatives considered

- **Deploy `latest`.** Simplest tag to produce, but there is no immutable artifact to roll back to, no audit trail, and a reused tag interacts badly with image pull policy.
- **Tag with the git commit SHA.** Immutable and traceable to source, but requires the pipeline to read the revision and does not convey build ordering.
- **Pin by digest.** Strongest immutability, but the manifest becomes unreadable and every bump needs a registry lookup.

## References

- `app/Jenkinsfile`
- `infra/k8s/kustomization.yaml`
- `infra/argocd/argocd-app.yaml`
- `README.md`

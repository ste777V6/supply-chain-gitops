# supply-chain-gitops

Configuration repository for the [supply-chain](https://github.com/ste777V6/supply-chain) project.
Argo CD deploys **only** from this repository. Application source code lives in the source repository.

| Path | Content | Applied by |
|---|---|---|
| `apps/sc-app/` | Kustomize app: namespace, Deployment, Service. The image digest is set in `kustomization.yaml` | Argo CD (Application `sc-app`) |
| `argocd/` | Argo CD `Application` objects | `kubectl apply` (bootstrap, once) |
| `platform/kyverno/` | Kyverno `ImageValidatingPolicy` that verifies signature, SLSA provenance and SBOM | `kubectl apply` (for now) |
| `.github/workflows/validate.yml` | Renders every app with Kustomize, check with Kubeconfig and rejects images unless pinned by digest | GitHub Actions on every PR |

## How a release reaches the cluster

1. A merge to `main` in the source repo runs **L3-supply-chain**: build, scan, sign, attest, verify.
2. Its **promote** job runs `kustomize edit set image ghcr.io/ste777v6/supply-chain@<digest>` in this repo
   and opens a pull request, using a GitHub App token so that this repo's checks run on it.
3. `validate` passes, auto-merge merges the PR.
4. Argo CD (automated sync) applies the change; Kyverno verifies the image at admission.

Nobody edits the digest by hand. The bootstrap digest in `apps/sc-app/kustomization.yaml`
(`sha256:a5e264…`, L3 run #3) is replaced by the first promote PR.

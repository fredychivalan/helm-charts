# Changelog

All notable changes to the **argocd-gitops-platform** Helm chart are documented in this file.

## [2.1.0]

### Added
- Support for `git.directories` discovery alongside `git.files` under `appsetsHelm` (`anyOf`).
- Explicit Helm source controls (`helm.releaseName`, `helm.skipCrds`, and `helm.ignoreMissingValueFiles`) in `appsetsHelm.*.targetSourceOverride`.
- Opt-in `applicationSetSyncPolicy` (`preserveResourcesOnDeletion`, `applicationsSync`) and per-ApplicationSet `finalizers` overrides while preserving clean GitOps cascade deletion by default.

### Changed
- Sample `AppProject` and `ApplicationSet` entries in `values.yaml` now default to `enabled: false` for collision-free multi-release deployments.
- `kubeVersion` constraint switched to an open-ended compatibility floor (`>=1.35.0-0`).

### Compatibility
- **Kubernetes (`kubeVersion`):** `>=1.35.0-0` (validated against `1.35.11`, `1.36.7`, `1.37.3`)
- **Argo CD CRDs:** `v3.6.3` (`argoproj.io/v1alpha1`)

## [2.0.0]

### Added
- Declarative Argo CD GitOps platform orchestration (`AppProject` and `ApplicationSet` Matrix Generators: `clusters` × `git`).
- Support for multi-source Helm workloads (`appsetsHelm` with `$values` reference) and Kustomize overlays, components, and patches (`appsetsKustomize`).
- Strict closed-world Draft-07 `values.schema.json` validation rejecting empty cluster selectors, ambiguous destinations, and unknown keys.
- Explicit governance policy (`global.allowDefaultProject`, defaulting to `false`) and deduplicated `syncOptions` merging.

### Compatibility
- **Kubernetes (`kubeVersion`):** `>=1.35.0-0 <1.38.0-0` (validated against `1.35.11`, `1.36.7`, `1.37.3`)
- **Argo CD CRDs:** `v3.6.3` (`argoproj.io/v1alpha1`)

# Recipe — Promote a release to the next Environment

`ComponentRelease` is immutable. Promotion = creating a new `ReleaseBinding` for the next Environment, referencing the same `ComponentRelease`. `occ releasebinding generate` handles it.

For promoting multiple components at once (project-wide or namespace-wide), see [`bulk-promote.md`](./bulk-promote.md).

This recipe acts on a component's **main line**. To promote or roll back a release line (v1.4+), add `--release-line <line>` to the same commands. See [`release-lines.md`](./release-lines.md).

> **Promoting the project cell** follows the same immutable-release model but on the `ProjectReleaseBinding` instead of a component binding: **bump `spec.projectRelease`** on `namespaces/<ns>/projects/<project>/release-bindings/<project>-<env>.yaml` to the release the source environment runs, commit, PR (rollback = point at an older `ProjectRelease`). There's no generator — edit the field in Git. Read the source pin with `occ projectreleasebinding get <project>-<source-env> -n <ns>`; list releases with `occ projectrelease list -n <ns>`. Full flow in [`deploy-project.md`](./deploy-project.md) *Promote / roll back the cell*. The cell for the target environment must be promoted before (or with) the components you promote into it.

## Preconditions

- The component has at least one ComponentRelease in the repo, and a ReleaseBinding in the source environment (typically `development`) that's `Ready=True`.
- The target environment exists in the namespace's DeploymentPipeline. Confirm:
  ```bash
  occ deploymentpipeline get <pipeline> -n <ns>
  # spec.promotionPaths[] lists the env ordering
  ```

## Steps

### 1. Identify the chain

```bash
occ deploymentpipeline get standard -n default
```

Look at `spec.promotionPaths[]`. Typical:

```yaml
promotionPaths:
  - sourceEnvironmentRef: { name: development }
    targetEnvironmentRefs: [{ name: staging }]
  - sourceEnvironmentRef: { name: staging }
    targetEnvironmentRefs: [{ name: production }]
```

To promote dev → staging, the next target is `staging`. To promote staging → production, target is `production`.

### 2. Generate the ReleaseBinding for the next env

```bash
occ releasebinding generate \
  --mode file-system --root-dir <repo> \
  --project <project> --component <component> \
  --target-env staging --use-pipeline standard \
  --component-release <release-name>             # optional; defaults to latest
```

`--component-release` is the safer choice in GitOps — explicitly pin the release name so the promotion is deterministic and reproducible. Without it, the latest release in the repo is used (which can change if a new build lands between commands).

Writes `release-bindings/<component>-staging.yaml`.

### 3. Commit, PR, wait

Branch `release/<component>-promote-<env>-<ts>`, paths `namespaces/<ns>/projects/<project>/components/<component>/release-bindings/`, message `"Promote <component> to <env> (release <release-name>)"`. Canonical flow in [`../authoring.md`](../authoring.md) *Git workflow*.

### 4. Verify

```bash
flux get kustomizations -A
occ releasebinding get <component>-staging -n <ns>
# Watch: ReleaseSynced → ResourcesReady → Ready

# Cross-check: same releaseName as the dev binding?
occ releasebinding get <component>-development -n <ns> | grep releaseName
occ releasebinding get <component>-staging -n <ns> | grep releaseName
```

For public-facing services, curl `status.endpoints[]` to confirm.

## Rollback

Bind the previous ComponentRelease to the same Environment:

```bash
occ releasebinding generate \
  --mode file-system --root-dir <repo> \
  --project <project> --component <component> \
  --target-env staging --use-pipeline standard \
  --component-release <previous-release-name>
```

This overwrites `release-bindings/<component>-staging.yaml` to point at the older release. Commit + PR + reconcile. OpenChoreo redeploys the previous release.

Alternatively, edit the file directly:

```yaml
# release-bindings/<component>-staging.yaml
spec:
  releaseName: <previous-release-name>            # change this
```

Both produce the same result. The `occ` path is safer (matches generator semantics; less typo surface).

### Restore a whole earlier spec from revision history

OpenChoreo records every spec a binding has had as a numbered revision (`<binding>-r<N>`), with the release, the per-environment overrides, the cause, and how healthy it was. Use it to find what to put back in Git, especially when a rollback must restore overrides as well as the release:

```bash
occ component revisions <component>-staging -n <ns>                # history: cause, release, health, active, known-good
occ component revision get <component>-staging <N> -n <ns> -o yaml # spec.bindingSpec = the full spec revision N recorded
```

Pick the newest known-good revision that isn't active. Copy its `spec.bindingSpec` (the release, every per-environment override and `state`) into the `spec` of `release-bindings/<component>-staging.yaml`, then commit + PR + reconcile. Keep the file's own `spec.revisionHistoryLimit`: revisions don't record it. When the applied spec matches revision N, the controller makes N active again instead of recording a new revision (a `RevisionReactivated` event on the binding). For a Resource binding: `occ resource revisions` / `occ resource revision get`.

> **Don't use `occ component rollback` / `occ releasebinding rollback` here.** They write the binding directly, so they refuse bindings that Flux (or Argo CD) applies, dry runs included: the next sync would restore the spec in Git. The history commands above are read-only and work on any binding. If `occ component revisions` doesn't exist, the CLI or server predates revision history.

## Soft-undeploy

To remove a component from an environment without deleting the binding (so the release name is preserved for fast re-deploy):

Edit the ReleaseBinding's `spec.state` to `Undeploy`:

```yaml
spec:
  environment: staging
  state: Undeploy                                  # was Active (default)
  owner:
    componentName: <component>
    projectName: <project>
  releaseName: <release-name>
```

Commit + PR + reconcile. The platform tears down the rendered K8s resources on the DataPlane but keeps the binding record. To re-deploy, flip back to `Active`.

For hard delete (remove the binding entirely), delete the file in Git and let Flux prune.

## Variants

### Promote to multiple targets from one source

If the pipeline forks (e.g. `staging → [production-us, production-eu]`), `occ releasebinding generate` produces one binding per call. Loop:

```bash
for ENV in production-us production-eu; do
  occ releasebinding generate \
    --mode file-system --root-dir <repo> \
    --project <project> --component <component> \
    --target-env $ENV --use-pipeline standard \
    --component-release <release-name>
done
```

Commit all in one PR (one branch, one `gh pr create`).

### Override during promotion

A ReleaseBinding for staging may need different replicas / resources / env vars than dev. Add overrides under `componentTypeEnvironmentConfigs`, `traitEnvironmentConfigs`, or `workloadOverrides`. See [`override-per-environment.md`](./override-per-environment.md).

`occ releasebinding generate` writes a base binding without overrides. Edit the file post-generation to add them.

### One PR per env (safer)

For shared / production repos, one PR per environment is the safer default — reviewer attention per env, clean rollback, smaller blast radius. The recipe above produces one PR per call.

For sandboxes / dev work, bundling many promotions in one PR is fine — pick per the repo profile.

## Gotchas

- **Pin `--component-release` for deterministic promotions.** Without it, `releasebinding generate` picks the latest `ComponentRelease` at run time — fine for dev, risky for staging / production where you want to bind a specific known-good build.
- **`--target-env` must match an Environment that exists.** If the namespace doesn't have a `staging` env, the binding sits at `Ready=False`.
- **`--use-pipeline` is required with `--all` or when the Project's pipeline ref is ambiguous.** Always set explicitly.
- **ReleaseBindings are env-specific.** One per env per component. The file name convention is `<component>-<env>.yaml`; overwriting an existing one (e.g. rollback) is normal and intended.
- **Rollback history is limited.** By default each binding keeps its 10 newest old revisions. Set `spec.revisionHistoryLimit` on a binding file to keep more or fewer (0 keeps none); changing it records no revision. The Environment's `spec.componentRevisionHistoryLimit` (PE-owned) sets the default for its bindings.
- **Cross-env config drift.** Two different `componentTypeEnvironmentConfigs` per env is by design. If both envs should look the same except for env-specific endpoints, share the configs via the ComponentType defaults rather than duplicating in every binding.

## Related

- [`bulk-promote.md`](./bulk-promote.md) — promote many components at once
- [`release-lines.md`](./release-lines.md) — promote one release line of a component
- [`override-per-environment.md`](./override-per-environment.md) — per-env replicas, resources, env vars
- [`onboard-component-byo.md`](./onboard-component-byo.md), [`onboard-component-source-build.md`](./onboard-component-source-build.md)
- [`../concepts.md`](../concepts.md) *ReleaseBinding*, *ComponentRelease*

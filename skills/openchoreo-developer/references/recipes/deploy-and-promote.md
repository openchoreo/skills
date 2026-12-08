# Deploy and promote

Deploy a Component release to its first environment and promote it through the pipeline (e.g. `development → staging → production`). Also: rollback to an earlier revision or an older release, undeploy, and redeploy an undeployed binding.

Everything here acts on the Component's **main line**. For a release line (v1.4+), the same calls take `release_line` and bind that line's releases. See [`release-lines.md`](release-lines.md).

## How releases and bindings relate

```text
Component + Workload
        ↓
ComponentRelease (immutable snapshot, named like {component}-<hash>)
        ↓
ReleaseBinding (one per environment — what's actually deployed there)
        ↓
Deployment + Service + HTTPRoute (in the data plane)
```

`auto_deploy: true` on the Component creates the **first environment's** ReleaseBinding automatically when a new ComponentRelease appears. Subsequent environments are manual.

To list releases for a component:

```yaml
list_component_releases
  namespace_name: default
  component_name: my-service
```

To list current bindings:

```yaml
list_release_bindings
  namespace_name: default
  component_name: my-service
```

## Deploy the project cell (do this first)

A Component only deploys into an environment once its **project's cell** exists there. The cell namespace for each environment is owned by a `ProjectReleaseBinding` — create one per environment, with the release pin left empty. Each stays pending and the controller seeds the pin with the project's latest `ProjectRelease` once it's cut, so a not-yet-existing release isn't a blocker:

```yaml
create_project_release_binding
  namespace_name: default
  name: my-app-development                 # convention: {project}-{environment}
  project_name: my-app
  environment: development
  # project_release omitted → controller seeds it with the project's latest release
```

Verify the cell is up before deploying components into it:

```yaml
get_project_release_binding
  namespace_name: default
  name: my-app-development
```

`status.conditions[]` should reach `Ready=True` (`Synced`, `NamespaceReady`, `ResourcesReady` all `True`); the cell namespace shows on `status.namespace`. (Projects created through Backstage or `occ project scaffold` get one binding per pipeline environment automatically; when you `create_project` via MCP you create them yourself.)

### Promote the project cell

Same shape as component promotion — advance the **target** environment's binding to the release the source environment runs. Read the source pin, set it on the target:

```yaml
get_project_release_binding namespace_name: default name: my-app-development   # read spec.projectRelease
create_project_release_binding                                                # or update_ if it exists
  namespace_name: default
  name: my-app-staging
  project_name: my-app
  environment: staging
  project_release: my-app-a1b2c3d4          # the release running in development
```

Advance an existing binding with `update_project_release_binding` (partial — pass `project_release` and/or `environment_configs`). Rollback is the same operation pointing at an older `ProjectRelease`. Per-env project values go in `environment_configs` (validated against the ProjectType's `environmentConfigs` schema).

## Recipe — first environment

If `auto_deploy: true` was set on `create_component`, the first environment's ReleaseBinding is created automatically when the ComponentRelease lands. Skip ahead to verification.

If `auto_deploy: false` (or you want explicit control), create the binding manually:

```yaml
create_release_binding
  namespace_name: default
  project_name: default
  component_name: my-service
  environment: development
  release_name: my-service-5d7f658d9c
```

### Verify

```yaml
get_release_binding
  namespace_name: default
  binding_name: my-service-development
```

`status.conditions[]` should show `Ready`, `ReleaseSynced`, `ResourcesReady` all `True`. Read the deployed URL from `status.endpoints[]`.

## Recipe — promote to next environment

Promotion is "create a new ReleaseBinding for the next environment, pointing at the same release." Pipelines define the allowed source → target paths; the platform validates against them.

```yaml
create_release_binding
  namespace_name: default
  project_name: default
  component_name: my-service
  environment: staging
  release_name: my-service-5d7f658d9c     # same release that's running in dev
```

For per-environment overrides at promotion time, see `recipes/override-per-environment.md` — pass `component_type_environment_configs`, `trait_environment_configs`, and `workload_overrides` on the same call.

### Verify

```yaml
list_release_bindings
  namespace_name: default
  component_name: my-service
```

Confirm a binding now exists for `staging` with the expected `release_name`. Then check status as above.

## Variant — roll back to an earlier revision

Every change to a binding's spec (deploy, promote, override change, undeploy, redeploy) is recorded as a numbered **revision**: a `ReleaseBindingRevision` named `{binding}-r{N}` and shown as `{component}-r{N}`. Each revision holds the whole binding spec: the release **and** the per-environment overrides. A rollback restores that whole spec, so the configuration comes back along with the release. If `list_release_binding_revisions` isn't in the tool list, the server predates revision history: use *Variant — bind an older release* below.

### 1. Pick the target from this binding's history

```yaml
list_release_binding_revisions
  namespace_name: default
  component_name: my-service
  binding_name: my-service-production       # this binding only
```

Always pass `binding_name`. Every binding numbers its revisions from r1: other environments, and other release lines in the same environment, have their own r1, r2, …. Each entry shows `revision`, `cause` (`Deploy` / `Promote` / `Override` / `Undeploy` / `Redeploy`), the release, `health` (`Progressing` / `Healthy` / `Degraded` / `Failed` / `Unknown`), `active`, and `knownGood` (it stayed Healthy for the known-good window, 60s by default). **Pick the newest `knownGood` revision that isn't `active`.** Pick one that isn't known-good only when the user names it.

`get_release_binding_revision name: <revision object name>` shows the full spec a revision recorded. Use the object name as the list returns it. Don't build it: long names are shortened and hashed.

### 2. Dry run, show it to the user, then apply

```yaml
rollback_release_binding
  namespace_name: default
  name: my-service-production
  revision: 3
  # dry_run defaults to true: nothing changes
```

Report the target revision, every field in `changes`, and every entry in `warnings` word for word, then ask the user to confirm. Only after they confirm, call again with the same `revision` and `dry_run: false`. Pass `message` only if the user gave a reason; it goes on the binding's `RevisionReactivated` event and the audit log.

No new revision is created. The target becomes active again under its own name and number, `status.currentRevision` on the binding names it, and its health restarts at `Progressing`.

### 3. Verify

`get_release_binding` and wait for `Ready`, then list the revisions again: the target should be `active` and back to `Healthy`. Use `get_resource_tree` / `get_resource_logs` to confirm the older code is running (see `recipes/inspect-and-debug.md`).

### When the rollback is refused

- **Auto-deploy is on and the binding is in the first environment.** Auto-deploy would bind the latest release again straight away. Turn it off first (`patch_component auto_deploy: false`, or `patch_release_line` for a line), roll back, and turn it back on once a fixed build exists.
- **The binding is applied from Git** (Flux or Argo CD). GitOps would restore the spec in Git on its next sync. Revert the binding's file in Git instead (the `openchoreo-developer-gitops` skill).
- **Conflict:** the release the revision binds was deleted, or the binding changed in the meantime. Re-run the dry run before retrying.

**Resources** have the same three tools: `list_resource_release_binding_revisions` (with `resource_name` + `binding_name`), `get_resource_release_binding_revision` and `rollback_resource_release_binding`, with the same procedure.

## Variant — bind an older release

To change only the release and keep the binding's current overrides, point the binding at an older ComponentRelease. The release stays in the registry forever (releases are immutable); only the binding's `release_name` changes. Like any spec change, this records a new revision (or reactivates an earlier one whose spec matches).

### Find the older release

```yaml
list_component_releases
  namespace_name: default
  component_name: my-service
```

The output lists all releases for the component. Pick the older release name to roll back to.

### Update the binding

```yaml
update_release_binding
  namespace_name: default
  binding_name: my-service-production
  release_name: my-service-a1b2c3d4e5     # the older release to roll back to
```

### Verify

`status.conditions[]` flips through `ReleaseSynced: False` while the new release rolls out, then back to `True`. Use `get_resource_tree` to find the new pod, then `get_resource_logs` to confirm the older code is running. See `recipes/inspect-and-debug.md`.

## Variant — undeploy

Take a binding offline without deleting it. Config (overrides, release pointer) stays intact for a future redeploy.

```yaml
update_release_binding
  namespace_name: default
  binding_name: my-service-staging
  release_state: Undeploy
```

Valid `release_state` values: `Active`, `Undeploy`. `update_release_binding` is a partial update — only the field(s) you pass change, so this leaves overrides and `release_name` untouched.

The Deployment, Service, and HTTPRoute in the data plane disappear; the ReleaseBinding resource itself stays. Re-activating restores them with the same config.

## Variant — redeploy an undeployed binding

```yaml
update_release_binding
  namespace_name: default
  binding_name: my-service-staging
  release_state: Active
```

The Deployment / Service / HTTPRoute come back with the binding's existing release and overrides. To redeploy with a *different* release at the same time, pass both fields in one call: `update_release_binding release_state: Active, release_name: <new>`.

## Variant — hard-delete a binding

When the binding is no longer needed (not just temporarily down), `delete_release_binding namespace_name: <ns>, binding_name: <name>` removes the ReleaseBinding resource itself. Config and overrides are gone — destructive, no automatic redeploy path. Confirm with the user before running. For reversible removal, prefer `release_state: Undeploy` above.

## Gotchas

- **`auto_deploy` only auto-creates the *first* environment's binding.** Promotion to staging/prod is always manual via `create_release_binding`.
- **Releases are immutable.** Once a ComponentRelease exists, its image and Workload spec are frozen. You cannot "edit" a release — make a new ComponentRelease (by updating the Workload) and point the binding at it.
- **`create_release_binding` fails if a binding already exists for that environment.** To change the release in an existing binding, use `update_release_binding release_name: <new>`. The MCP tool description says this explicitly.
- **Pipelines gate promotion paths.** If the pipeline only allows `dev → staging → prod`, you cannot skip from `dev → prod` directly. Override at the PE side or change the pipeline.
- **Promoted bindings start without overrides.** Each environment's ReleaseBinding is independent — promotion creates a fresh binding for the new env. Re-apply per-environment overrides explicitly. See `recipes/override-per-environment.md`.
- **`Undeploy` does not delete the binding.** It just removes the data-plane resources. The ReleaseBinding resource itself stays with all config intact, ready for a future redeploy.
- **Two kinds of rollback.** `rollback_release_binding` restores a revision's whole spec (release + overrides). `update_release_binding release_name: <older>` changes only the release, and the current overrides survive. If the older release expected different env vars, prefer the revision rollback, or also pass `workload_overrides` on the same call.
- **Rollback history is limited.** By default a binding keeps its 10 newest old revisions, oldest deleted first. The platform can change that per Environment (`spec.componentRevisionHistoryLimit`) or per binding (`spec.revisionHistoryLimit`); 0 keeps none, so there is nothing to roll back to. The active revision and the newest known-good one can't be deleted by hand.
- **`create_release_binding` requires all five of `namespace_name`, `project_name`, `component_name`, `environment`, `release_name`.** `release_name` is not optional. If `auto_deploy: true` and the Workload just changed, a fresh ComponentRelease is created automatically — find its name via `list_component_releases`.

## Related recipes

- [`release-lines.md`](release-lines.md) — deploy, promote and roll back a release line of the component
- [`override-per-environment.md`](override-per-environment.md) — overrides applied at promotion time
- [`inspect-and-debug.md`](inspect-and-debug.md) — verify the new release deployed cleanly
- [`configure-workload.md`](configure-workload.md) — changing the base Workload generates a new release
- [`deploy-prebuilt-image.md`](deploy-prebuilt-image.md) / [`build-from-source.md`](build-from-source.md) — produce the releases you'll promote

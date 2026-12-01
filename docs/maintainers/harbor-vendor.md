# Harbor maintenance

## Bundled runtime

PhysDesignBench uses a vendored Harbor runtime to support its task execution
contracts: separate final evaluation, trusted artifact collection, credential
isolation and reliable process cleanup. The local dependency is selected in
[`pyproject.toml`](../../pyproject.toml) and pinned by `uv.lock` and the repository
revision. The benchmark-clock helper is in
`runtime/compat/picagent/harbor/benchmark_status.py`.

The upstream base is Harbor `v0.24.0`, commit
`b53b8134e1241686dca7759af188f987ecc48e8b`. Fork and imported-source revisions are
recorded in [pilot-source.json](../../releases/0.1.0-pilot.1/pilot-source.json). Use the complete
tracked vendor tree when reproducing a release; the package version alone does
not identify its full contents. Harbor retains its [Apache 2.0 license](../../vendor/harbor/LICENSE).

## Compatibility changes

| Area | Required behavior | Source under `vendor/harbor/src/harbor/` |
|---|---|---|
| Final evaluation | Collect final source and sidecar diagnostics separately; publish verifier-owned artifacts. | `trial/trial.py`, `trial/artifact_handler.py` |
| Isolation and images | Preserve task resource/security settings, read-only mounts and digest-pinned image bindings. | `environments/docker/`, `environments/factory.py`, `models/task/config.py` |
| Cancellation | Stop and await host/container process trees; prevent late execs and stop learners before privileged mount changes. | `environments/docker/`, `trial/trial.py` |
| Credentials | Use name-only environment arguments; reject host startup overrides and protect agent auth files. | `environments/docker/docker.py`, `agents/installed/codex.py` |
| Verifier outputs | Capture stdout safely; lock outputs and read bounded reward files without following links. | `verifier/verifier.py`, `environments/docker/docker_unix.py` |
| Deadlines and errors | Initialize the benchmark clock and distinguish cleanup failures from evidence-integrity failures. | `trial/trial.py`, `trial/errors.py`, `trial/single_step.py`, `trial/multi_step.py` |
| Agent adapters | Preserve provider routing, native session evidence, usage accounting and existing timeout policies. | `agents/installed/` |
| Packaging | Exclude generated caches from task checksums and omit unused upstream workspace packages. | `models/task/task.py`, package metadata |

The pilot suite covers the migrated task and release tooling. Additional focused
regressions are needed when changing agent adapters, cleanup races or other
Harbor backends.

## Update procedure

1. Create an update branch and select an explicit upstream release and commit.
   Compare its source and package metadata with the current vendored tree.
2. Port the required compatibility behavior above. Remove a local change only
   after focused tests demonstrate equivalent upstream behavior. Update the
   benchmark-clock helper if upstream interfaces change.
3. Record the new upstream/source revisions, bump the local package revision and
   regenerate the lockfile with `uv lock`.
4. Run the repository checks:

   ```sh
   uv sync --locked --extra dev
   uv run python scripts/check_structure.py
   uv run pytest tests/release tests/tasks -q
   ```

   Also test affected cancellation, credential, reward-publication and agent
   behavior. The pilot suite alone does not cover every compatibility change.
5. Validate Harbor execution on a compatible Docker host and complete the
   [scientific checks](../../releases/0.1.0-pilot.1/README.md#validation).
   Review the update before changing the production dependency.

Preserve historical manifests and image digests. Publish a new image version if
image inputs change. Replace the vendored dependency with an upstream package
only when the required execution contracts pass without local changes.

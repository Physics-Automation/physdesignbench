# Maintaining the vendored Harbor runtime

## Why this dependency is vendored

PhysDesignBench preserves the runtime used by the existing implementation rather
than replacing its agent/evaluator architecture during distribution. The pilot
uses a learner container, a probe sidecar and an independent final-verifier
container. Reliable source collection, credential separation, cancellation and
trusted artifact publication are part of this execution contract.

The project selects `vendor/harbor` through `[tool.uv.sources]` in
[`pyproject.toml`](../pyproject.toml); `uv.lock` records this local dependency.
`uv sync --locked` therefore installs the tracked compatibility implementation,
not an independently changing PyPI wheel. The small benchmark-clock helper is
tracked separately under `runtime/compat/picagent/harbor/benchmark_status.py`.
No checkout of the original implementation repository is needed at runtime.
Harbor retains its [Apache 2.0 license](../vendor/harbor/LICENSE) and attribution.

## Provenance and the actual pin

- Upstream repository: <https://github.com/harbor-framework/harbor>.
- Upstream base: `v0.24.0`, commit
  `b53b8134e1241686dca7759af188f987ecc48e8b`.
- Historical compatibility fork commit:
  `3e6cf0b4ee76aa2574d81586e7a17220823b42bd`.
- Imported implementation snapshot:
  `cacc35d31725c713a2f3f5740395f348624640f2`, recorded in
  [pilot-source.json](releases/pilot-source.json).
- Preserved package version: `0.24.0+picbench.2`. Its suffix is an existing
  internal compatibility identifier, not a new public benchmark name.

The historical fork commit and version string alone do **not** identify all
vendored bytes. The imported snapshot includes later agent-adapter and trial
lifecycle changes. The PhysDesignBench Git revision, tracked `vendor/harbor/`
contents and lockfile are the authoritative pin. Do not reconstruct the current
runtime from the historical fork commit alone.

## Compatibility changes retained in this snapshot

These are execution and integration contracts, not changes to scientific
models, task validity rules, scoring or simulator settings. Some surrounding
features also exist upstream; the presence of an upstream feature name is not
proof that its behavior is equivalent to this snapshot.

| Area | Retained behavior | Main implementation paths under `vendor/harbor/src/harbor/` |
|---|---|---|
| Separate final grading | Required collection hooks export the final source; sidecar diagnostics can be collected without uploading them as authoritative final input; verifier-owned artifacts are published independently. | `trial/trial.py`, `trial/artifact_handler.py`, `environments/base.py`, `models/task/config.py` |
| Docker isolation and image bindings | Task security/resource fields and read-only mounts are preserved; image environment templates are resolved, with immutable-image enforcement for existing task namespaces. | `environments/docker/`, `environments/factory.py`, `models/task/config.py`, `models/trial/config.py` |
| Cancellation and cleanup | Compose clients and marked container process trees are terminated and awaited; cancellation tombstones prevent late accepted execs from launching after cancellation. Main-service shutdown precedes privileged mount ownership changes. | `environments/docker/docker.py`, `environments/docker/docker_unix.py`, `trial/trial.py` |
| Credential transport | Per-exec secrets travel through inherited process environment with name-only Compose arguments. Host Docker/Compose, loader and startup-hook variables are rejected at client boundaries. Agent auth/config files use restrictive ownership and permissions. | `environments/docker/docker.py`, `agents/installed/codex.py` |
| Trusted reward/output handling | Privileged verifier output is captured through `ExecResult`; mounted outputs are locked, reward reads are bounded and do not follow links, and canonical files are published safely. Read-only evaluator images can use their baked executable test launcher. | `verifier/verifier.py`, `environments/docker/docker_unix.py` |
| Deadlines and lifecycle evidence | The benchmark-clock helper initializes the agent deadline. Cleanup failures are distinguished from evidence-integrity failures; trusted final grading must not bypass integrity or isolation failures. | `trial/trial.py`, `trial/errors.py`, `trial/single_step.py`, `trial/multi_step.py` |
| Existing agent integrations | Codex, Claude Code, Gemini and mini-SWE integrations retain provider routing, native session/evidence handling and usage accounting. Existing transport and timeout policies are preserved; missing costs remain unknown. | `agents/installed/codex.py`, `claude_code.py`, `gemini_cli.py`, `gemini_openrouter.py`, `mini_swe_agent.py`, `mini_swe_openrouter_argon.py` |
| Packaging and task checksums | Generated tool/Python caches do not change task checksums. Optional upstream monorepo workspace/source tables are removed from the vendored package metadata because those packages are not shipped here. | `models/task/task.py`, `vendor/harbor/pyproject.toml` (repository-relative) |

The pilot tests exercise the migrated task and release tooling. They are **not**
a comprehensive regression suite for every retained adapter, cleanup race or
upstream Harbor backend. A green pilot run alone is insufficient evidence for
removing the compatibility implementation.

## Updating to a new upstream release

1. Work on a separate branch and keep the current runtime available for
   comparison. Select an explicit upstream tag and full commit, not `latest`.
2. Fetch upstream into an ignored comparison checkout. For example, from the
   repository root:

   ```sh
   mkdir -p .release
   git clone --filter=blob:none https://github.com/harbor-framework/harbor.git \
     .release/harbor-upstream
   git -C .release/harbor-upstream checkout --detach \
     b53b8134e1241686dca7759af188f987ecc48e8b
   git diff --no-index -- .release/harbor-upstream/src/harbor \
     vendor/harbor/src/harbor > .release/harbor-current-delta.patch
   ```

   A diff exit status of 1 means differences were found. This establishes the
   current delta against the recorded base; then inspect the selected new
   upstream release separately. Compare package metadata as well as source.
3. Review each compatibility area above against the new upstream behavior.
   Retain or port the required changes; remove a local change only when upstream
   equivalence is demonstrated by focused tests. Resolve API changes in the
   benchmark-clock helper too. Do not relax isolation or rewrite evaluators to
   make an upgrade pass.
4. Record the new upstream tag/commit, imported source revision, compatibility
   decisions and resulting PhysDesignBench commit. Bump the local package
   revision when its contents change. Update `pyproject.toml` if needed,
   regenerate `uv.lock` with `uv lock`, and verify `uv sync --locked --extra dev`.
5. Run the repository checks and targeted regressions for changed behavior:
   cancellation/late exec cleanup, secret-safe environment transport, protected
   reward handling, separate-verifier collection, deadline propagation and any
   affected agent adapters. Add or port those focused regressions if absent;
   the current pilot suite does not cover all of them.
6. On a compatible Docker host, validate the existing digest-pinned pilot with
   `--harbor`: startup, health checks, probe transport, final-source collection,
   independent grading and artifact authority. Review any execution differences.
   With runtime credentials, also complete the provider-connected reference
   evaluation and meaningful invalid-design rejection checks described in the
   [scientific certification checklist](releases/pilot-validation.md#scientific-certification--pending).
7. Submit the runtime update and validation evidence for review before changing
   the production dependency. Preserve old image digests and historical
   manifests. A host-only Harbor update does not itself require rebuilding task
   images; if image inputs change, publish a new explicit version.

Switch to an upstream package only after these execution contracts and tests
pass without the local changes. Do not delete the fork or its provenance merely
because a newer upstream version is available.

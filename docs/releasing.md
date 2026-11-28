# Releasing task images

The release tools build task images, publish versioned tags to Docker Hub, and
generate Harbor task packages pinned to immutable image digests.

## Requirements

Install Python 3.12+, uv, Git, and Docker with Buildx. The current task images
require Linux AMD64 and support for nested user namespaces.

```sh
uv sync --locked --extra dev
```

See [Harbor maintenance](harbor-vendor.md) for the bundled runtime and upgrade
instructions. Supply provider credentials at runtime, never during image builds.

## Build and check

Set the task ID and a new release version:

```sh
release_task=TASK_ID
release_version=0.1.0

uv run python -m scripts.release inventory \
  --task "$release_task" --version "$release_version" --manifest .release/plan.json
uv run python -m scripts.release build \
  --task "$release_task" --version "$release_version" --manifest .release/build.json
uv run python -m scripts.release check --manifest .release/build.json
```

Release builds require clean, committed source. Add `--dry-run` to `build` to
preview the configuration. `--allow-dirty` permits local development builds,
which cannot be published.

Checks inspect image layers, credential exposure, learner/evaluator separation,
platform and revision labels, and offline dependencies. Licensed simulator
operations require separate provider-connected validation.

## Publish

Run the manual **Task image release** GitHub Actions workflow with a task ID and
release version. Set `dry_run=true` to build and check, or `dry_run=false` to
publish using the `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN` repository secrets.
Pull-request checks do not publish.

To publish locally after `docker login`:

```sh
uv run python -m scripts.release publish --manifest .release/build.json \
  --execute --output .release/image-manifest.json
```

Images use `docker.io/physicsautomation/physdesignbench` with tags
`<task-id>-<image-role>-v<release-version>`. Existing version tags are not
overwritten. The manifest records image digests, source revisions and build inputs.
The workflow uploads the manifest and generated task package as artifacts.

## Generate a Harbor package

```sh
uv run python -m scripts.release pin --manifest .release/image-manifest.json \
  --destination ".release/package-$release_version"
uv run python -m scripts.release validate --manifest .release/image-manifest.json \
  --package ".release/package-$release_version" --output .release/validation.json
```

The generated copy pins learner, verifier and service images to registry digests.
Development task files are unchanged. Private credential files are rejected;
Git metadata and interpreter caches are excluded.

## Validate execution

Add `--harbor` to `validate` to check container startup, probes, submission
collection and independent final grading.

The current scientific validation helper supports the SWG task's reference source:

```sh
uv run --env-file /path/to/private.env python -m scripts.release validate \
  --manifest .release/image-manifest.json --package ".release/package-$release_version" \
  --scientific --reference /path/to/reference.py
```

This can incur simulation charges under the task's existing limits. Add
`--expected-j VALUE` to compare the objective with a verified current reference.
The helper's source-error test does not replace a meaningful invalid-design test.
Scientific certification requires both a successful provider-connected reference
final and rejection of a buildable design for an original validity requirement.
See the [release status](releases/pilot-validation.md#scientific-certification).

## Add a task

1. Add its Harbor task package and required shared dependencies.
2. Define each image in `release.toml`: build context, Dockerfile, Harbor
   `config_paths`, Compose `compose_services`, and any build arguments,
   smoke commands or forbidden image paths.
3. Declare image/digest variable bindings and review evaluator contents for
   public distribution. Set `release.public_evaluator_reviewed=true` for a
   reviewed separate evaluator.
4. Build, check, publish, pin and validate the task.

Single-image tasks use a learner role. Separate evaluators and other services
use additional roles. Repeat `--task` to select multiple tasks, or use `--task all`
for all configured tasks.

Use `PHYSDESIGNBENCH_` for new project environment variables and
`org.physdesignbench.` for new project labels. Preserve existing runtime aliases
only where imported tasks require them; follow the [task naming guide](task-format.md#naming-new-task-interfaces).

## Recover a published manifest

If images were published but their manifest is unavailable, use the original
clean build plan, pull the versioned images, then check and resolve them:

```sh
uv run python -m scripts.release check --manifest .release/build.json
uv run python -m scripts.release resolve --manifest .release/build.json \
  --output .release/image-manifest.json
```

Recovery verifies all image bindings and does not push or overwrite tags.

# Release status — 0.1.0-pilot.1

The SWG beamsplitter learner and evaluator images are published.
**Provider-connected scientific validation passed.**

## Validation

| Check | Status |
|---|---|
| Structural checks and dependency installation | Passed |
| Host tests | 51 passed, six skipped for unavailable optional dependencies |
| Linux AMD64 image builds and content checks | Passed |
| Registry pulls and digest-pinned task configuration | Passed |
| Harbor startup, probes, artifact collection and independent final provenance | Passed |
| Provider-connected reference evaluation | Passed; valid and score-eligible, J = 0.66618 |
| Meaningful invalid-design rejection | Passed; buildable design rejected for forbidden mask layer 99/0 |

The [release records](../../releases/0.1.0-pilot.1/) contain the image manifest,
validation results and retained lifecycle evidence.

## Scientific certification

The independently graded reference final passed the current validity requirements.
Its objective, J = 0.666180569542655, matched an independent calculation from the
retained simulation spectrum. A buildable invalid design was rejected for a
forbidden mask layer.

The [scientific validation summary](../../releases/0.1.0-pilot.1/scientific-validation.json)
records the source, image and physical-profile hashes for these checks.

## Published images

Repository: `docker.io/physicsautomation/physdesignbench`.

| Role | Version tag | Digest |
|---|---|---|
| Learner | `anisotropic-swg-beamsplitter-v0-learner-v0.1.0-pilot.1` | `sha256:5636798a97b08b335d3e606e3c5de051d71d7ab69ceafdfc79b9607771308264` |
| Evaluator | `anisotropic-swg-beamsplitter-v0-evaluator-v0.1.0-pilot.1` | `sha256:bf35b3e02b80b6f639a561865230baae369d005ebaa8866dec5b3b947dca8c66` |

Full image bindings and source revisions are in the
[manifest](../../releases/0.1.0-pilot.1/image-manifest.json).

## Use the released package

After installing the runtime:

```sh
uv run python -m scripts.release pin \
  --manifest releases/0.1.0-pilot.1/image-manifest.json \
  --destination .release/package-0.1.0-pilot.1
uv run python -m scripts.release validate \
  --manifest releases/0.1.0-pilot.1/image-manifest.json \
  --package .release/package-0.1.0-pilot.1 --harbor
```

See the [release guide](../releasing.md) for provider-connected validation.

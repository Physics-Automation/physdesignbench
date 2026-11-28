# Release status — 0.1.0-pilot.1

The SWG beamsplitter learner and evaluator images are published.
**Scientific certification is pending.**

## Validation

| Check | Status |
|---|---|
| Structural checks and dependency installation | Passed |
| Host tests | 51 passed, six skipped for unavailable optional dependencies |
| Linux AMD64 image builds and content checks | Passed |
| Registry pulls and digest-pinned task configuration | Passed |
| Harbor startup, probes, artifact collection and independent final provenance | Passed |
| Provider-connected reference evaluation | Pending |
| Meaningful invalid-design rejection | Pending |

The [release records](../../releases/0.1.0-pilot.1/) contain the image manifest,
validation results and retained lifecycle evidence.

## Scientific certification

Certification requires:

1. A provider-connected reference final using the current physical profile,
   confirming validity, score eligibility and objective calculation.
2. Rejection of a buildable design for a specific original geometry or physical
   validity requirement, with source, diagnostics and image/profile provenance.

Container startup, licence failures and deliberate Python exceptions do not
satisfy these requirements. The `--scientific` helper checks a reference final
and a source-error case; the invalid-design test is a separate requirement.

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

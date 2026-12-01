# PhysDesignBench 0.1.0-pilot.1

This pilot release contains **anisotropic-swg-beamsplitter-v0**, the paper's SWG beamsplitter Reimplementation example. It is a single-task release, not the complete 26-task benchmark.

Two Linux AMD64 images are published at `docker.io/physicsautomation/physdesignbench`: one learner image and one evaluator image. The evaluator image is used both for probes and for independent final grading. The learner does not receive the evaluator implementation or reference solution. Provider credentials are supplied only at runtime.

## Validation

The pilot's recorded checks passed:

| Check | Recorded result |
| --- | --- |
| Host tests | 51 passed, six skipped (unavailable optional dependencies) |
| Image build and content checks | Passed on Linux AMD64 |
| Registry pull and immutable digest pinning | Passed |
| Harbor startup, probes, collection, and independent final provenance | Passed |
| Provider-connected reference final | Valid and score-eligible, `J = 0.666180569542655` |
| Buildable invalid submission | Rejected for forbidden mask layer `99/0` |

The reference objective matched a separate calculation from the simulation spectrum. These results document validation of **this task and release**, not all PhysDesignBench tasks.

## Images and evidence

| Role | Published tag | SHA256 digest |
| --- | --- | --- |
| Learner | `anisotropic-swg-beamsplitter-v0-learner-v0.1.0-pilot.1` | `5636798a97b08b335d3e606e3c5de051d71d7ab69ceafdfc79b9607771308264` |
| Evaluator | `anisotropic-swg-beamsplitter-v0-evaluator-v0.1.0-pilot.1` | `bf35b3e02b80b6f639a561865230baae369d005ebaa8866dec5b3b947dca8c66` |

- [`image-manifest.json`](image-manifest.json): exact image references, build inputs, source revision, and digests
- [`harbor-validation.json`](harbor-validation.json): lifecycle and submission provenance
- [`scientific-validation.json`](scientific-validation.json): reference and invalid-design verification, with source and physical-profile hashes
- [`evidence/`](evidence/): recorded evaluation artifacts
- [`pilot-source.json`](pilot-source.json): provenance hashes for the migrated task source

The task targets 1250–1750 nm with a 10 nm wavelength grid, uses a 30-probe budget and a 120-minute agent budget, and evaluates excess loss, imbalance and quadrature phase error. Its learner and evaluator retain the task's existing resource limits and isolation controls. The bundled `solution/solve.sh` is guidance-only; validation uses an author fixture in a disposable task copy.

## Use this release

After installing the runtime with `uv sync --locked --extra dev`:

```sh
uv run python -m scripts.release pin \
  --manifest releases/0.1.0-pilot.1/image-manifest.json \
  --destination .release/package-0.1.0-pilot.1

uv run python -m scripts.release validate \
  --manifest releases/0.1.0-pilot.1/image-manifest.json \
  --package .release/package-0.1.0-pilot.1 --harbor
```

The generated task package pins images by digest. To publish another task or run provider-connected scientific validation, see the [maintainer release guide](../../docs/maintainers/releasing.md). Simulator access is described in [simulation setup](../../docs/simulation-setup.md).

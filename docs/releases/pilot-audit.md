# SWG beamsplitter task package

`tasks/anisotropic-swg-beamsplitter-v0/` is a Reimplementation task based on an
anisotropic sub-wavelength-grating 2 × 2 MMI beamsplitter. Its task mode is
`implementation_optimization`.

## Images and evaluation

| Image | Dockerfile | Build context | Use |
|---|---|---|---|
| Learner | `environment/Dockerfile` | `environment/` | Agent workspace |
| Evaluator | `evaluator/Dockerfile` | Task directory | Probe sidecar and independent final verifier |

Images target `linux/amd64`. PhotonForge constructs the layout; a restricted
builder exports GDS for trusted geometry checks and Tidy3D FDTD simulation.
The objective measures worst-band loss, imbalance and phase error across
1250–1750 nm, with strict y-mirror symmetry.

## Resources

| Setting | Limit |
|---|---|
| Agent time | 7,200 seconds |
| Final evaluation time | 1,800 seconds |
| Evaluator probes | 30 |
| CPU and memory per environment | 4 CPUs, 8,192 MiB |
| Simulation guard | 100 FlexCredits overall; 4 per evaluation, including a protected final reserve |

The task configuration defines the full resource and isolation settings.

## Credentials and isolation

Provider credentials are injected into trusted evaluator environments at runtime.
The learner uses a restricted layout-licence proxy and has no simulation key.
The learner image excludes evaluator code and reference solutions. The evaluator
image contains public evaluation code and the physical profile, but no credentials
or reference source. Final grading independently rebuilds the collected submission.

## Reference validation

The packaged `solution/solve.sh` supplies guidance rather than installing a
reference design. The validation helper installs the author reference in a
disposable task copy. Provider-connected reference and invalid-design verification
remain pending; see [release status](pilot-validation.md).

Task-source hashes are recorded in [pilot-source.json](pilot-source.json).
See [Harbor maintenance](../harbor-vendor.md) for runtime compatibility and
[releasing task images](../releasing.md) for publishing commands.

# Simulation setup

PhysDesignBench tasks use domain-specific simulation tools. Requirements depend
on the task: use its documented backend, pinned versions and runtime settings.
A task that uses a local solver need not require a cloud account. The SWG
beamsplitter pilot uses PhotonForge for layout construction and Tidy3D for cloud
FDTD simulation.

## Flexcompute account and access

Create or use your [Tidy3D account](https://tidy3d.simulation.cloud/) and obtain
an API key from the account's API-key settings. Confirm that the account has the
PhotonForge access required by the task and enough simulation credits. Cloud
simulation charges are separate from language-model inference charges; use the
task's existing cost and probe guards.

See the provider's [Tidy3D key-management instructions](https://docs.flexcompute.com/projects/tidy3d/en/v2.11.2/install.html#advanced-key-management)
and [PhotonForge getting-started guide](https://docs.flexcompute.com/photonforge/latest/getting_started/).
The published task images already contain their pinned Python packages. A local
SDK installation or cached host login is not automatically visible inside a
container.

## Set credentials at runtime

Keep the credential file outside the checkout. Create a private file:

```sh
mkdir -p "$HOME/.config/physdesignbench"
(umask 077; touch "$HOME/.config/physdesignbench/simulation.env")
chmod 600 "$HOME/.config/physdesignbench/simulation.env"
```

Edit that file locally and add your real API key in place of this placeholder:

```dotenv
TIDY3D_API_KEY=your_flexcompute_api_key
```

The SWG evaluator accepts `TIDY3D_API_KEY` or the provider's `SIMCLOUD_APIKEY`
alias, and synchronizes the missing alias in its trusted runtime. If both are
set, use the same key. Other task packages must document their supported variables.
Model-provider credentials are separate; add those required by the selected agent
to your private runtime configuration too.

After installing the benchmark runtime and selecting a digest-pinned released
task, pass the private file to your normal Harbor invocation. Replace the task
path, agent and model placeholders:

```sh
uv run --env-file "$HOME/.config/physdesignbench/simulation.env" harbor run \
  --path /path/to/released/task --agent <agent> --model <model>
```

For the single-task image pilot, follow the [release guide](releasing.md) to
assemble the digest-pinned task package before running it. Do not pass credentials
as image build arguments or add them to Dockerfiles, task source, source archives,
commits, issue reports or logs. The task configuration injects simulation
credentials into the trusted evaluator; do not expose them in the learner
container or work around the task's proxy and isolation settings.

## Check readiness

A healthy container or a rejected credential-free attempt does not establish that
simulation works. Licence/authentication errors require valid runtime access;
insufficient-credit errors require provider credits. Scientific verification
requires a successful provider-connected reference evaluation and meaningful
invalid-design rejection, using the original evaluator and physical profile.

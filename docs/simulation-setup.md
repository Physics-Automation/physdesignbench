# Simulation setup

Check each task's documentation for its simulator, dependencies, CPU and memory
requirements. Use the provided task environment and specified software versions.

## Cloud services

Tasks that use cloud simulation require a provider account with the necessary
access and simulation credits. Simulation charges are separate from model
inference costs.

For Tidy3D and PhotonForge, use a Flexcompute account and obtain an API key from
its account settings. See the [provider setup instructions](https://docs.flexcompute.com/projects/tidy3d/en/v2.11.2/install.html#advanced-key-management).

## Environment variables

Create a private environment file outside the repository, such as
`~/.config/physdesignbench/simulation.env`. Add the variables required by the
selected task. For Flexcompute services:

```dotenv
TIDY3D_API_KEY=your_api_key
```

`SIMCLOUD_APIKEY` is also supported. If both variables are set, use the same key.
Include the model-provider credentials required by your selected agent.
Keep the file private and do not commit credentials or include them in images.

## Run a task

After installing the benchmark runtime, pass the private environment file to
Harbor. Replace the task path, agent and model with your chosen configuration:

```sh
uv run --env-file "$HOME/.config/physdesignbench/simulation.env" harbor run \
  --path /path/to/task --agent AGENT --model MODEL
```

Simulation credentials are supplied through the task's evaluator configuration.

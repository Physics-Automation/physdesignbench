# Task format

PhysDesignBench tasks use a Harbor-compatible layout. Exact internal evaluator packaging can differ between task families; follow an agreed proposal and a reference implementation.

```text
tasks/<task-id>/
├── instruction.md
├── task.toml
├── environment/
├── solution/
└── tests/
```

| Path | Purpose |
| --- | --- |
| `instruction.md` | Agent-facing engineering problem, constraints, and submission format |
| `task.toml` | Harbor configuration and execution settings |
| `environment/` | Initial design, simulator configuration, and agent runtime |
| `solution/` | Reference design and any scripts needed to reproduce it |
| `tests/` | Evaluation entry points, validity and objective checks, and tests |

Some existing tasks separate evaluator implementation into further directories. **Do not expose hidden evaluator logic or reference answers inside the agent workspace.** The isolation boundary matters more than the presence of a particular folder name.

## Naming new task interfaces

Use PhysDesignBench names for new public interfaces: environment variables should
use the `PHYSDESIGNBENCH_` prefix, and project-specific build labels should use
`org.physdesignbench.`. Keep simulator vendors' documented credential names.

Imported tasks may retain legacy runtime aliases for compatibility. Those aliases
are not a template for new contributions. Do not copy the pilot's internal
namespace into new task packages, and do not rename its working runtime
identifiers as part of an unrelated task contribution.

## Before opening a PR

1. Confirm the instructions identify the final submission artifact unambiguously.
2. Rebuild and evaluate the reference using the same evaluator pathway intended for submitted artifacts.
3. Check representative invalid submissions and document what the evaluator returns.
4. Record the simulator, runtime, version, resource limits, and evaluation commands.
5. Document performance targets, objective direction, and reference values.

This repository's structural CI is intentionally lightweight and is **not** a substitute for running Harbor or validating the physics.

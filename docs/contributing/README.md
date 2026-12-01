# Contributing to PhysDesignBench

We welcome physics-based engineering tasks from researchers and engineers across computational physics. The benchmark is not limited to its current domains. The main way to contribute is to propose a task that an agent can attempt and an independent evaluator can check.

**[Propose a task](https://github.com/Physics-Automation/physdesignbench/issues/new?template=task-proposal.yml)** before investing in a full implementation. You can describe an incomplete evaluation plan; maintainers will discuss the scope with you.

## What makes a suitable task?

A task should come from a genuine research or engineering problem. A proposal should identify:

- **Physical system and objective:** design variables, operating conditions, units, and whether the numerical objective is minimized or maximized
- **Validity and engineering targets:** physical, fabrication, and numerical constraints, with performance targets kept distinct from validity checks
- **Independent evaluation:** a verifier that evaluates the submitted artifact, rather than accepting an agent-reported score; document solver tolerances and tests for invalid submissions
- **Reference:** a reproducible design that passes all validity checks, with its objective value and evaluation procedure
- **Runtime:** required simulator and version, hardware, licensing, expected run time, and proposed agent/probe budgets

The difficulty should come from the engineering problem, not deliberately obscure instructions or arbitrary restrictions. Tasks must be feasible to evaluate within their declared resources. Cloud simulation costs or access requirements should be stated up front.

## From proposal to pull request

1. **Propose.** Open an issue with the system, variables, objective, constraints, simulator, and reference design or plan for one. Maintainers check scope, feasibility, and overlap.
2. **Agree on the evaluation.** Settle validity checks, performance targets, budgets, and the evaluator boundary before building the task.
3. **Implement.** Follow the [task format](../task-format.md), including the agent workspace, evaluator, and reference solution.
4. **Test.** Run the reference and representative invalid designs through the evaluator. Record commands, versions, numerical results, and at least one end-to-end agent attempt.
5. **Submit.** Open a pull request with the task package and test evidence. Maintainers and relevant domain experts review it.

## What reviewers check

We review the physical assumptions, material parameters, boundary conditions, units, and numerical tolerances; whether validity checks reject malformed or physically invalid designs; whether the score measures the intended objective; and whether the reference result can be independently reproduced. We also check that agents cannot access privileged evaluation material, and that simulation dependencies and runtime requirements are documented.

Where possible, a domain expert other than the author reviews the scientific content. Maintainers may request changes to both the proposal and implementation.

**Merging a task does not automatically add it to an official benchmark release or leaderboard.** Release membership and changes to published evaluators or scoring are reviewed separately.

## Other ways to contribute

You can review existing tasks, [run additional agents](https://physdesignbench.com/run), or [report problems](https://github.com/Physics-Automation/physdesignbench/issues) with specifications, evaluators, or documentation.

Original contributions should be suitable for release under [Apache 2.0](../../LICENSE). Identify third-party code or materials and any licensing or redistribution restrictions.

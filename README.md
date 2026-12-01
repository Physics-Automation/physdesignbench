<h1 align="center"><img src="docs/assets/physdesignbench_logo.svg" alt="PhysDesignBench logo" height="110"><br/>PhysDesignBench</h1>

<p align="center"><em>Can AI agents turn engineering specifications into working physical designs?</em></p>

<p align="center">
PhysDesignBench evaluates AI agents on physics-based engineering design. Agents use simulation tools to design and optimize physical devices; their final submissions are independently rebuilt and checked against engineering constraints and performance objectives.
</p>

## Links

- [Paper](https://arxiv.org/abs/2611.40007)
- [Website](https://physdesignbench.com)
- [Leaderboard](https://physdesignbench.com/leaderboard)
- [Tasks](https://physdesignbench.com/tasks)
- [Explore results](https://physdesignbench.com/extended)
- [Run the benchmark](https://physdesignbench.com/run)

## Benchmark

The paper evaluates **26 tasks**: 16 Design tasks and 10 Reimplementation tasks.

Agents work with domain-specific simulators under fixed time and evaluation budgets. The benchmark reports the **mean normalized score (MNS)** of final submissions and **engineering pass rate (EPR)**, which measures how often final designs meet the selected performance targets.

For task specifications, design examples, and results, see the [website](https://physdesignbench.com).

## Running PhysDesignBench

See the [run guide](https://physdesignbench.com/run) for installation and execution. The [available task packages](tasks/) are being published incrementally; the first image release and its validation are documented in the [pilot release notes](releases/0.1.0-pilot.1/README.md).

Some tasks need specific simulation software or computational resources. See [simulation setup](docs/simulation-setup.md) for the relevant requirements.

## Contributing

We welcome new design problems, expert reviews, and evaluations of additional agents.

Read the [contribution guide](docs/contributing/README.md) for task requirements and the submission process, or [propose a task](https://github.com/Physics-Automation/physdesignbench/issues/new/choose).

## Contributors

We acknowledge the researchers who develop PhysDesignBench, contribute tasks, and review their scientific and engineering validity.

<table width="100%">
  <tr><th colspan="4" align="left"><img src="docs/assets/spacer.svg" width="900" height="0" alt="">Core Contributors</th></tr>
  <tr>
    <td width="25%"><a href="https://ch.linkedin.com/in/ali-momeni-3029b6a3">Ali Momeni</a></td>
    <td width="25%"><a href="https://babak70.github.io/">Babak Rahmani</a></td>
    <td width="25%"></td>
    <td width="25%"></td>
  </tr>
  <tr><th colspan="4" align="left"><img src="docs/assets/spacer.svg" width="900" height="0" alt="">Advisory</th></tr>
  <tr>
    <td width="25%"><a href="https://scholar.google.com/citations?user=SOi3kXgAAAAJ&hl=en">David Norris</a></td>
    <td width="25%"><a href="https://people.epfl.ch/romain.fleury?lang=en">Romain Fleury</a></td>
    <td width="25%"></td>
    <td width="25%"></td>
  </tr>
  <tr><th colspan="4" align="left"><img src="docs/assets/spacer.svg" width="900" height="0" alt="">Task Contributors</th></tr>
  <tr>
    <td width="25%"><a href="https://www.epfl.ch/labs/lwe/page-142114-en-html/">Jiahui Wang</a></td>
    <td width="25%"><a href="https://www.linkedin.com/in/farhadinia/">Mohammadreza Farhadinia</a></td>
    <td width="25%"></td>
    <td width="25%"></td>
  </tr>
  <tr><th colspan="4" align="left"><img src="docs/assets/spacer.svg" width="900" height="0" alt="">Scientific Reviewers</th></tr>
  <tr>
    <td width="25%"><a href="https://www.epfl.ch/labs/lwe/page-142114-en-html/">Jiahui Wang</a></td>
    <td width="25%"><a href="https://people.epfl.ch/amir.jafargholi?lang=en">Amir Jafargholi</a></td>
    <td width="25%"></td>
    <td width="25%"></td>
  </tr>
</table>

## Citation

If you use PhysDesignBench in your research, please cite:

```bibtex
@misc{momeni2026physdesignbench,
  title = {PhysDesignBench: Can AI Agents Perform Real-World Physics Engineering Design?},
  author = {Ali Momeni and Babak Rahmani and Jiahui Wang and Amir Jafargholi and David Norris and Matthias Bethge and Nader Engheta and Romain Fleury},
  year = {2026},
  eprint = {2611.40007},
  archivePrefix = {arXiv},
  primaryClass = {cs.LG},
  url = {https://arxiv.org/abs/2611.40007}
}
```

## License

Copyright 2026 PhysDesignBench contributors.

PhysDesignBench's original benchmark framework and task implementations are
licensed under the [Apache License 2.0](LICENSE). Third-party components retain
their existing licenses and notices, including [Harbor's license](vendor/harbor/LICENSE).

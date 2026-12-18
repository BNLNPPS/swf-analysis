# swf-analysis

Distributed user analysis and adaptive workflows in [epicprod](https://epic-devcloud.org/prod/analysis/),
part of the [ePIC workflow management system](https://epic-wfms-docs.readthedocs.io/en/latest/analysis/).

The first priority is to make it straightforward for a physicist to run a
PanDA task on ePIC data and use its results. A physicist can also organize
related work into a study, share it with colleagues and preserve it independently.

## [Adaptive workflows](docs/adaptive-workflows.md)

How should the results of a computation guide the choice of what to
compute next? The [scientific plan](docs/adaptive-workflows.md) uses
detector design to explore how a physicist and a frontier model could
direct a distributed investigation together.

- [Computing cost and statistical precision in a detector optimization](docs/adaptive-workflows.md#a-detector-study-of-computing-cost-and-statistical-precision)
- [A collaborative study of mirror misalignment](docs/adaptive-workflows.md#a-collaborative-drich-investigation)
- [Applications across PanDA](docs/adaptive-workflows.md#applications-across-panda)
- [Development and demonstration](docs/adaptive-workflows.md#development-and-demonstration)

## [Initial design](docs/design.md)

- [Conventional analysis and adaptive workflows with AID2E](docs/design.md#two-uses-of-the-same-computing-services)
- [Collaborating on a study and reusing its artifacts](docs/design.md#sharing-a-study)
- [Git preservation and optional synchronization to a user's GitHub repository](docs/design.md#git-preservation-under-the-users-control)
- [Development alongside production](docs/design.md#development-alongside-production)
- [Proposed implementation sequence](docs/design.md#proposed-implementation-sequence)

## Development

This repository is starting with the design. It follows the coordinated SWF
release branches (`infra/baseline-vNN`) alongside
[swf-testbed](https://github.com/BNLNPPS/swf-testbed),
[swf-monitor](https://github.com/BNLNPPS/swf-monitor) and
[swf-common-lib](https://github.com/BNLNPPS/swf-common-lib).

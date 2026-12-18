# swf-analysis

Distributed user analysis and adaptive workflows in [epicprod](https://epic-devcloud.org/prod/analysis/),
part of the [ePIC workflow management system](https://epic-wfms-docs.readthedocs.io/en/latest/analysis/).

The first priority is to make it straightforward for a physicist to run a
PanDA task on ePIC data and use its results. A physicist can also organize
related work into a study, share it with colleagues and preserve it independently.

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

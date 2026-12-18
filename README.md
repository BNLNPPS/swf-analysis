# swf-analysis

swf-analysis is the analysis component under development for
[epicprod](https://epic-devcloud.org/prod/analysis/), the production and
monitoring service of the [ePIC experiment](https://www.epic-eic.org/).
The immediate goal is to let a physicist select data, run an analysis on
PanDA and use the results. Existing analysis frameworks can use these
services while retaining their own software and organization. A physicist
can also collect related work in a study that colleagues can inspect,
extend and reproduce.

The planned [miniana sandbox](docs/analysis.md#miniana) will exercise
the services from a separate user repository, alongside independently
developed ePIC benchmarks. Both provide a way to test standard Snakemake
workflows with Dmitry Kalinkin's [PanDA executor](https://github.com/eic/snakemake-executor-plugin-panda).

In an adaptive workflow, the results determine what to compute next.
Detector design provides a concrete example. Given two designs with
comparable nominal performance, would the next simulation be better spent
testing another geometry or measuring how well each design tolerates
misalignment? A longer-term goal is to let a physicist and a frontier
model pursue such questions together.

## Documentation

| Question | Document |
| --- | --- |
| How would an analysis use the services? | [Using epicprod from an analysis](docs/analysis.md) covers data access, Snakemake, miniana and collaboration at the command line. |
| How does a study fit into epicprod? | [Analysis and study design](docs/design.md) describes service responsibilities and what makes scientific work transferable. |
| Can results be combined or compared? | [Measurements](docs/measurements.md) covers scientific definitions, aggregation, validation and histories across batch and streaming work. |
| How can results guide what to compute next? | [Adaptive workflows](docs/adaptive-workflows.md) illustrates this process through two detector studies and describes how to assess the model's contribution. |
| How can previous computations inform a new search? | [Warm starts and knowledge reuse](docs/warm-starts.md) examines AgenticWF and AID2E, including when earlier measurements can be used again. |
| How can a physicist retain an independent copy? | [Study preservation](docs/preservation.md) describes the proposed Git service, downloads and optional GitHub synchronization. |
| What is being built and how will it be demonstrated? | [Implementation plan](docs/implementation.md) tracks the work, dependencies and acceptance tests. |

## Foundations

The [AID2E collaboration](https://aid2e.github.io/aid2e/) has developed a
framework for distributed detector optimization. Two presentations at the
2026 Artificial Intelligence for the Electron-Ion Collider workshop
describe complementary parts of the work on which this proposal builds.

- Amit Bashyal, on behalf of the AID2E collaboration,
  [AI-assisted detector design and optimization for large-scale experiments](https://indico.bnl.gov/event/33532/contributions/133542/attachments/74789/127742/AI4EIC-2026-Duke-University-AID2E.pdf).
- Wen Guan, Amit Bashyal and Tadashi Maeno,
  [Scaling ML Workflows with PanDA and iDDS](https://indico.bnl.gov/event/33532/contributions/133385/attachments/74845/127823/ML_workflows_PanDA_iDDS.pptx.pdf),
  presented by Wen Guan.

The [ePIC workflow management documentation](https://epic-wfms-docs.readthedocs.io/en/latest/analysis/)
describes services available today. The documents here distinguish those
services and the collaborators' work from proposed swf-analysis capabilities.

## Development

swf-analysis follows the coordinated Streaming Workflow (SWF) release
branches (`infra/baseline-vNN`) alongside
[swf-testbed](https://github.com/BNLNPPS/swf-testbed),
[swf-monitor](https://github.com/BNLNPPS/swf-monitor) and
[swf-common-lib](https://github.com/BNLNPPS/swf-common-lib).

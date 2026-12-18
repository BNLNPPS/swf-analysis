# Warm starts and knowledge reuse

A detector study may spend most of its computing budget evaluating designs
that will never be built. Those evaluations can still guide a later
investigation. A revised engineering constraint may favor a previously
uncompetitive design. A different analysis of the same simulated events
may yield a new objective without repeating the simulation.

Wen Guan presented a way to make this reuse routine in
[Scaling ML Workflows with PanDA and iDDS, slides 12–14](https://indico.bnl.gov/event/33532/contributions/133385/attachments/74845/127823/ML_workflows_PanDA_iDDS.pptx.pdf#page=12),
with Amit Bashyal and Tadashi Maeno. The proposed swf-analysis integration
builds on Guan's work on AgenticWF and the AID2E collaboration's
optimization framework.

A [study](design.md#sharing-a-study) supplies the scientific context,
evidence and decisions behind a result. A **knowledge base** makes
relevant previous work discoverable and can use it to suggest computations.
One study can contribute many runs. A new search in that study or another
can draw on several sources, including work by other investigators.

## Which parts of an earlier calculation apply?

| Operation | What carries forward | What needs checking |
| --- | --- | --- |
| Resume an interrupted run | Checkpoint and outstanding work for that run | Which tasks have already completed or are still running? |
| Start a new search from suggested points | Candidate parameter values | Are the mapped values meaningful and feasible in the new problem? Evaluate them afresh. |
| Import earlier observations | Measurements that inform the optimizer directly | Are the evaluations scientifically comparable, and have any already been counted? |
| Reanalyze stored events | Simulation or reconstruction output | Does the change affect only downstream processing? |
| Reuse a scientific assessment | Evidence for a choice of method, rejected region or proposed check | Do the original assumptions and limitations still apply? |

For example, two studies may use the same parameter names and the same
pion–kaon separation objective. If the reconstruction or alignment
procedure changed, a promising geometry may be worth evaluating again.
Its previous separation measurement describes the old procedure. If the
simulated hits are still suitable, the new comparison could begin with
reconstruction.

## Existing capabilities and sources

### AID2E and Ax

AID2E already supports [initializing a new Ax experiment from a saved
snapshot](https://github.com/aid2e/AID2E-framework/blob/89abd0b224facd345d6acf58c088be45504ac056/src/aid2e/optimizers/ax/optimizer.py#L267-L346).
This is useful when the investigator has selected a compatible previous
experiment. AID2E checks the search space and objectives before copying
trials.

Guan's [AID2E pull request 79](https://github.com/aid2e/AID2E-framework/pull/79)
adds selection across runs using the AgenticWF knowledge base. The
integration described below refers to the proposed changes at
[`38da57e`](https://github.com/wguanicedew/AID2E-framework/tree/38da57eb77a655f2e25ccf729b2b9cd96e0f6b4d).
It was separate from the [AID2E main revision examined](https://github.com/aid2e/AID2E-framework/tree/89abd0b224facd345d6acf58c088be45504ac056).

### AgenticWF knowledge service

[AgenticWF-KB](https://github.com/wguanicedew/AgenticWF-KB/tree/673b6d46c15669c79277cc868d610ba064b82602)
supports documents, questions and answers, and structured records. It
combines text and vector search with operations specific to a record type.
The hyperparameter optimization (HPO) plugin is one application. A
[client for Optuna](https://github.com/wguanicedew/AgenticWF-KB/blob/673b6d46c15669c79277cc868d610ba064b82602/client/src/agenticwf/kb/client/hpo.py)
illustrates the use of the same service with another optimizer.

The [HPO plugin](https://github.com/wguanicedew/AgenticWF-KB/blob/673b6d46c15669c79277cc868d610ba064b82602/src/agenticwf/kb/runtime/records/plugins/hpo/__init__.py#L80-L229)
exposes the read-only operation `suggest_initial_points` to an agent.
It selects accessible records for the specified objective and direction
with completed trials and at least one shared parameter. A request can
choose knowledge bases and filter metadata. The service supports parameter
aliases and can use a language model to propose aliases for review.

The [point selection algorithm](https://github.com/wguanicedew/AgenticWF-KB/blob/673b6d46c15669c79277cc868d610ba064b82602/src/agenticwf/kb/runtime/records/plugins/hpo/algorithm.py#L255-L314)
can also be called directly. Its numerical selection is reproducible for
fixed inputs and seed.

1. Rank runs by parameter overlap, compatibility of ranges and choices,
   and similarity of descriptions when available. Reduce the weight of
   runs with few completed trials.
2. Take high-ranking trials by percentile within each source run. Map
   their parameters into the new space, recording values clipped to bounds
   or filled in for missing parameters.
3. Merge near-duplicates and choose a spread of promising candidates.
   The response identifies contributing runs and trials, with scores and
   a breakdown of the similarity calculation.

The service can fill unused places with a scrambled Halton sequence of
points spread across the search space. These points carry no prior
measurement. The AID2E integration uses its own initializer for this
purpose.

An investigator can inspect and constrain the source selection. For
example, an alignment study might restrict the search to a particular
detector component and simulation version. A descriptive match alone
does not establish that two parameters have the same units or meaning.

### From a suggestion to a new AID2E run

In Guan's [DTLZ2 example for PanDA](https://github.com/wguanicedew/AID2E-framework/blob/38da57eb77a655f2e25ccf729b2b9cd96e0f6b4d/examples/dtlz2/configurations/dtlz2_ax_panda_kb.yml),
up to four of twenty initial evaluations come from the knowledge base.
The optimizer fills the remaining places with Sobol points and continues
with Bayesian optimization. Local JobLib and distributed PanDA runs can
contribute to the same collection. Keeping part of the initial search
independent limits the risk of concentrating on a region favored by a
different problem. Guan suggests trying a warm fraction of 20–50%.

The [AID2E adapter](https://github.com/wguanicedew/AID2E-framework/blob/38da57eb77a655f2e25ccf729b2b9cd96e0f6b4d/src/aid2e/optimizers/kb_warm_start.py#L329-L417)
disables measurement import by default. This option supports a single
objective and requires a matching
search space, objective name and direction. An investigator still needs
to [establish scientific compatibility](measurements.md#establishing-comparability)
before importing a measured value.

**Example of a change in bounds.** In a small local exercise of the
selection algorithm, ten synthetic trials used integer-valued settings
0 through 9 of a continuous parameter with bounds 0 to 10. The two best
settings were 9 and 8. With history import requested, the original space
admitted ten observations. Lowering the upper bound to 7 mapped both
suggestions to 7. Deduplication left one candidate and the changed space
admitted no observations. The new point requires a measurement. This
exercise used the numerical routine alone, without a running service.

### What the ranking preserves

For multiple objectives, the proposed integration [uploads one record
per objective and an optional hypervolume record](https://github.com/wguanicedew/AID2E-framework/blob/38da57eb77a655f2e25ccf729b2b9cd96e0f6b4d/src/aid2e/optimizers/kb_warm_start.py#L487-L572).
It scores individual points relative to a reference derived from the
source run's observed worst values. The hypervolume of the full set of
trade-offs and its reference point are recorded separately.

The individual score favors designs that do well across objectives.
A later investigator may prize one extreme of the trade-off. Retaining
all objective values allows a different ranking. Comparisons between
searches require a [common independent evaluation](adaptive-workflows.md#a-detector-study-of-computing-cost-and-statistical-precision).

## The transfer record

The proposed epicprod integration would use AgenticWF for suggestions
and link each contribution back to its scientific record. The minimum
addition to a study is a record of **what came from where and how it was
used**. It can be stored alongside the run in the
[portable representation](design.md#minimum-portable-record).

Guan's [Ax integration](https://github.com/wguanicedew/AID2E-framework/blob/38da57eb77a655f2e25ccf729b2b9cd96e0f6b4d/src/aid2e/optimizers/ax/optimizer.py#L1039-L1057)
already attaches the source and score to a suggested point. The study
can use those references and retain the mapping details returned by the
knowledge service, including values filled in or clipped to new bounds.

| Record | Information needed later |
| --- | --- |
| Source | Study revision, run, trial and objective, plus the knowledge-base record and version or content digest |
| Selection | Requested sources and filters, ranking method, random seed, actual suggestions and reasons for accepting or setting aside relevant candidates |
| Mapping | Original and proposed values with units, aliases, changed bounds, missing parameters and any transformation |
| Use | New evaluation, reanalysis or imported observation, with the target run, evidence for compatibility and resulting measurement |
| Dependencies | Code and detector versions, calibration, event selection, objective definition, statistics, uncertainty and random streams |

The [records service](https://github.com/wguanicedew/AgenticWF-KB/blob/673b6d46c15669c79277cc868d610ba064b82602/src/agenticwf/kb/runtime/records/service.py#L482-L509)
can update an existing record as more batches finish. A record identifier
alone may therefore retrieve a different set of trials later. Preserve
the actual inputs to the decision. A suggested point's source index should
be resolved to a stable trial identity at selection time.

Imported measurements retain their original identities. Guan's adapter
already omits imported trials when contributing new results. Two studies
that inherit the same measurement supply one observation. A new simulation
at the same point with fresh, independent events supplies another.

The study also retains failed evaluations, selection effects, costs,
validated programs and reasons for rejecting designs. A numerical ranking
can identify a promising geometry. A linked assessment may explain why
its engineering tolerance was unacceptable. Both can inform a new search.

The [integration exercise](implementation.md#warm-starts-across-studies)
tests transfer between investigators, the effect on validated performance
and the recovery of this information independently of the service.

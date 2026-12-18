# Measurement definitions, aggregation and history

A physicist looking at a change in efficiency needs to know which events
entered the denominator, which passed the selection and how much of the
sample has been processed. Those questions arise with a two-file test,
a distributed analysis, an optimization trial and a control-room display.

This design describes the information that should travel with a measurement.
An existing analysis can supply it through its own output format. The
amount required depends on whether a result will be displayed, combined,
compared or used to make a decision.

## Scientific identity

A name helps an investigator find a quantity. A unique identifier
distinguishes the particular object. Determining whether two observations
can be combined requires a definition of what was measured.

| Object | Information to retain |
| --- | --- |
| Measurement definition | Persistent identifier and revision, scientific description, units, reference convention, population, selections, matching, binning, estimator and uncertainty treatment |
| Implementation | Source revision, executable or workflow target, dependencies, configuration and tests of the calculation |
| Evaluation | Unique identifier, definition revision, implementation, exact inputs and conditions, random streams where relevant, and links to tasks and attempts |
| Result | Evaluation identifier, contributing work, values and uncertainties, coverage, artifacts and revision |
| Comparison | The two result revisions, intended use, compatibility assessment, supporting evidence and any transformation applied |

Use existing persistent references wherever available. A production sample
retains its composed name and revision, and a dataset its Rucio identifier.
A file list or content digest fixes the input actually used. A change in a
selection or reference convention must be visible in the definition
history. A reader change can leave the scientific definition intact.

For example, an efficiency conditional on the reconstruction of two tracks
can increase while the fraction of generated decays found decreases.
Calling both quantities vertex efficiency hides the reason. The
denominator belongs in the definition and in the saved numerical evidence.

### Establishing comparability

A model can inspect two definitions, read the programs and configuration,
and propose a comparison. It can also construct examples on which two
apparently equivalent implementations would disagree. The investigator
should be able to inspect the relevant lines of code and the measured
outcome of the test.

Record whether the definitions are equivalent for the intended use,
equivalent under stated conditions, comparable after a specified
transformation, different, or unresolved. Preserve the evidence and any
limits on the conclusion. Equivalence on one population may fail on
another. A shared name, a similar description or a matching digest by
itself cannot establish scientific equivalence.

The distinction matters for [warm starts](warm-starts.md). Similarity may
justify evaluating a previous candidate. Importing its measured value
requires stronger evidence.

## Combining distributed results

Suppose one worker measures 90 successes in 100 trials and another 1 in
10. The combined efficiency for disjoint, equally weighted trials is
91/110, about 82.7%. Averaging the two reported efficiencies would give
50%. The difference cannot be recovered from two percentages alone.

Each analysis specifies what can be merged and how. Examples include
bin counts with fixed edges, weighted sums with the statistics needed
for their uncertainties, and likelihood contributions for a common fit.
Some quantities require a final calculation over the combined inputs.
A plot, a fitted width or a benchmark verdict can be useful evidence
even when it cannot serve as a partial result.

A practical first implementation needs only four pieces per contribution.

1. The definition revision and evaluation it belongs to.
2. The logical input partition and the attempt that produced the contribution.
3. The mergeable quantities, including counts of selected, excluded and
   unusable observations.
4. The input coverage and links to any diagnostic artifacts.

Identify partitions independently of job attempts. Accept one contribution
per partition for a given result revision. A replacement supersedes the
previous contribution. If partitions overlap, resolve the overlap or
report it before combining them. Two jobs can succeed on the same events.

An aggregate should identify the accepted contributions, the merge
procedure and what is still missing. A late result produces a new revision.
A reader must be able to recover the observation on which an earlier
decision was based. For an adaptive trial, the evaluator determines when
there is sufficient coverage and precision to return an objective.

## Batch and streaming use

The [fast processing workflow](https://epic-wfms-docs.readthedocs.io/en/latest/streaming/#fast-processing-pipeline)
aims to deliver initial results to the control room and AI consumers on
a timescale of ten seconds. A standing pool processes sampled time frame
(TF) slices as data arrive. The latency objective applies to a useful
measurement with known coverage, including aggregation and delivery.

| Batch processing | Fast processing |
| --- | --- |
| A file or event range contributes to a selected sample. | A TF slice contributes to a defined observation window. |
| A file manifest specifies the expected coverage. | Run, window, sampling policy and expected slices specify coverage. |
| A partial result can guide inspection before the task finishes. | An initial result can be displayed while late slices are outstanding. |
| A recovered partition revises the aggregate. | A late or retried slice revises the affected window. |

Reuse the scientific calculation where it applies to both inputs.
Snakemake can organize batch processing. Fast processing uses the
testbed's persistent workers and messaging. A useful common interface is
the contribution emitted by each worker and the procedure for combining it.

For streaming, distinguish the fraction intentionally sampled from the
fraction of that sample successfully processed. Display the observation
time, age of the latest contribution and missing coverage alongside the
value. A falling rate during a processing backlog and a falling detector
rate can otherwise produce similar displays.

## Validation and evolution

The [production validation interface](https://github.com/BNLNPPS/swf-epicprod/blob/main/docs/EPICPROD_VALIDATION.md)
provides catalog and completion information. An analysis can use these
read interfaces to select data, calculate observations and investigate
discrepancies. The ePIC validation process determines official criteria
and signoff. Exploratory findings stay associated with their evidence and
do not change the production validation state.

Selected measurements could contribute a point to a Snapper history for
each relevant task or time window. Each point should lead back to the
result revision, coverage and production conditions. Mark definition
changes and breaks in comparability explicitly. A trend across changing
sample populations can be misleading even when the calculation is
unchanged.

To investigate a discontinuity, hold the measurement and event selection
fixed and vary one processing condition where possible. Conversely, apply
two measurement revisions to the same input to isolate an analysis change.
The explanation, unresolved alternatives and any confirming calculation
belong with the history. A subsequent investigator should be able to
recover why a change was accepted or why further work was requested.

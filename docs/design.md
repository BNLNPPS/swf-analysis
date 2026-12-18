# Analysis and study design

**A study is a unit of transferable scientific work.** A colleague should
be able to follow how a result was obtained, reuse part of the analysis or
continue the investigation elsewhere. The physicist decides whether to
use a study and how to conduct the investigation.

The [ePIC analysis service](https://epic-wfms-docs.readthedocs.io/en/latest/analysis/)
already provides access to production data and monitoring of analysis tasks.
This document describes the proposed architecture for swf-analysis.
The [analysis interface](analysis.md) describes use from an existing
framework or a small external application. The [implementation plan](implementation.md)
covers delivery and verification.

## Two uses of the same computing services

A physicist selects a subset of a dataset, supplies analysis code and
parameters and runs a small test. After inspecting the output, the
physicist submits the full task, follows its jobs and arranges placement
of the results. Either run can be added to a study later. Neither requires
one at submission.

An [adaptive workflow](adaptive-workflows.md) makes repeated use of those
services as results arrive. One detector configuration may require many
simulation and reconstruction jobs. The resulting measurement can inform
the next design point, justify extending the sample at the same point or
motivate an investigation of a different uncertainty.

In both cases the description of the calculation is distinct from any one
execution. A physicist can change the inputs, rerun the same calculation
with fresh random seeds or recover a failed execution. Retaining that
distinction prevents a retry from being counted as independent evidence.

## Where the work runs

The [Streaming Workflow architecture](https://github.com/BNLNPPS/swf-epicprod/blob/main/docs/ARCHITECTURE_MAP.md)
provides a common platform for analysis and production. The proposed
division of work keeps scientific payloads on computing elements and
coordination on the service hosts.

| Component | Responsibility |
| --- | --- |
| User application | Scientific programs, measurement definitions and the choice of workflow tools |
| Snakemake with the PanDA executor | Dependencies among rules and submission of distributed work for Snakemake applications |
| swf-analysis | Processing descriptions, workflow integration, study representation and preservation tools |
| swf-monitor | Analysis pages, programmatic interfaces and persistent records in the existing Django application |
| Analysis operations agent (AOPS) | Assemble workflows, initiate authorized operations and follow their progress across interruptions |
| AID2E | Detector descriptions, evaluation workflows, numerical optimization and scheduler integration |
| Intelligent Data Delivery Service (iDDS) | Workflow execution and dependencies, including Python functions submitted as tasks |
| Production and Distributed Analysis system (PanDA) | Task and job management, resource selection, execution and retries |
| Rucio | Data identifiers, replicas and placement |
| epic-devcloud | User access and identity, collaborative artifacts and the proposed Git service |

AOPS is a separate, independently restartable service using the shared SWF
agent infrastructure. It reuses existing PanDA and Rucio interfaces. It
records the initiating identity, authorization and remote identifiers for
each operation. After an interruption it reconciles pending requests with
the remote service before attempting another submission.

Wen Guan, Amit Bashyal and Tadashi Maeno describe two routes to distributed
execution in [slides 6–10 of their PanDA and iDDS presentation](https://indico.bnl.gov/event/33532/contributions/133385/attachments/74845/127823/ML_workflows_PanDA_iDDS.pptx.pdf#page=6).

- For an analysis expressed as Python functions, iDDS can package the
  source and execute importable functions with `@work` and `@workflow`.
  An analysis developed in a notebook can move the tested calculation
  into a module and retain the notebook for inspection of results.
- For detector optimization the AID2E framework supplies the workflow.
  Its [trial interface](https://github.com/aid2e/AID2E-framework/blob/89abd0b224facd345d6acf58c088be45504ac056/docs/user-guide/notes/cli.md#L45-L47)
  supports evaluating one specified design through the same function
  used in a search. Where AID2E and iDDS already advance a trial, AOPS
  follows its identifiers. It can arrange further evaluations requested
  by the investigator.

### Collaboration and execution

The diagram shows the proposed interaction during a model-assisted study.
The physicist can use the analysis tools directly, work with a model in
[command-line dialogue](analysis.md#collaboration-at-the-command-line)
or delegate a calculation. The degree of delegation can change during a
study. Scientific programs perform the measurements in each case.

```mermaid
flowchart TB
    P[Physicist] <--> M[Frontier model]
    P <--> S[Study record and evidence]
    M <--> S
    P <--> T[Scientific and numerical tools]
    M <--> T
    T <--> E[epicprod and AOPS]
    S <--> E
    E <--> D[PanDA, iDDS and Rucio]
    D <--> C[Distributed computing and storage]
```

## Sharing a study

The initiator is the lead collaborator. The study resides in that
collaborator's repository. Studies are open for reading under the usual
epicprod access rules. Editing a study and authorizing computation are
separate actions. A collaborator can contribute to one study without
acquiring write access to other studies in the repository.

A study can draw on several campaigns and change its input selections over
time. Each run retains the actual inputs it used, including their production
configuration in the Physics Configuration System (PCS) where applicable.
A task, dataset or artifact may be relevant to several studies. There is
no parent campaign.

A stable study URL allows a colleague to join the work, download a specific
revision or start a separate study from it. A derived study records its
source and revision. A [warm start](warm-starts.md) can use selected
evaluations from several studies without copying the studies themselves.

### Continuing an investigation

A colleague or a new model session should be able to propose and perform
the next useful calculation. Record the scientific question, open
alternatives, available procedures and the conditions under which a result
would change the decision. For a discriminating test, save the expectation
before the calculation and link it to the subsequent measurement. Retain
negative results and the conditions under which they were obtained.

When work is delegated, make the allowed changes, protected inputs,
resource limits, stopping conditions and questions reserved to the
physicist explicit. The services can check permissions, account for
outstanding work and enforce configured limits. An unresolved scientific
choice may suspend one line of work while independent calculations proceed.
Copying a study transfers its scientific content. The recipient authorizes
new execution under their own identity.

### Following the evidence in both directions

Recording a planned computation before submission makes it possible to
answer which samples a comparison requires, which are available and which
are still missing. A requirement may be satisfied by discovering existing
data. It need never generate a task.

For example, an investigator may need an independent sample for each of
two mirror geometries. One sample exists, the second is being produced,
and neither has yet been used for the final comparison. A progress view
based only on submitted jobs cannot describe the state of that comparison.

| Starting point | Question the links should answer |
| --- | --- |
| Scientific question | Which measurements were proposed, obtained, set aside or still needed? |
| Result or plot | Which selection, program, input files and calibration produced it? |
| Dataset or trial | Why was it requested, which results used it and where was it reused? |
| Revised calibration | Which comparisons and subsequent decisions need review? |

Capture the relationships when the work takes place. Look up current job
status and replica locations through their services. Preserve the revisions
and evidence used for a decision even when the live records change.

### Continuity across investigators and model sessions

Extend the existing epicprod narratives and [corun-ai](https://github.com/BNLNPPS/corun-ai)
facilities. Physicists and models can both initiate and contribute to
versioned documents, assessments and discussions. Retain attribution and
links to the evidence. Study material can be omitted from unrelated
documentation listings without restricting access.

An investigator returning months later, possibly with a different model,
should be able to determine which conclusions are supported, which
hypotheses remain open, why alternatives were set aside, where statistics
are inadequate, what work and resources remain and which decisions require
scientific judgment. For the [mirror study](adaptive-workflows.md#a-collaborative-drich-investigation),
the reason for measuring efficiency separately matters as much as the
final plots.

Amit Bashyal describes context management with OpenViking in
[slide 22 of the AID2E presentation](https://indico.bnl.gov/event/33532/contributions/133542/attachments/74789/127742/AI4EIC-2026-Duke-University-AID2E.pdf#page=22).
Retrieval and summaries can help a model find the relevant material.
The scientific record must remain intelligible independently of the
model, retrieval service and optimizer.

### Minimum portable record

Use ordinary files with a small versioned manifest. A possible layout for
one study in the lead collaborator's repository is shown below.

```text
studies/drich-alignment/
  README.md
  study.yaml
  analysis/
  runs/
  results/
  notes/
```

- The README explains the question, how to exercise the analysis and what
  remains uncertain.
- The manifest gives the study a stable unique identifier and identifies
  its revision, contributors and sources.
  It locates the run records and artifacts by relative path and permits
  additional workflow-specific fields.
- Run records identify the code, configuration, software environment,
  parameters, seeds, actual input selection, tasks and outputs. An AID2E
  run relates each point to its evaluations, uncertainties and objectives.
  The [reuse record](warm-starts.md#the-transfer-record) describes any
  contribution from previous work.
- Include the executable entry point, a reference calculation, the
  [measurement definitions](measurements.md#scientific-identity) and the
  state needed to resume the investigation. Reference the same definitions
  from the results and comparisons that use them.
- Include small files, plots and the text of relevant versioned artifacts.
  For external data retain identifiers, file lists, checksums, retrieval
  instructions and known retention limits.

The [preservation design](preservation.md) covers independent copies of
this record and the checks on what can be recovered from them.

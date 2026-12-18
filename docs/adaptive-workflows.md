# Adaptive workflows in swf-analysis

Which detector design best meets the physics requirements within engineering
constraints and the available computing budget? A search over nominal
geometries may identify several promising designs. Choosing between them
may require finding out how much performance each detector can recover
through calibration with the data expected to be available.

In an **adaptive workflow**, results obtained as the investigation proceeds
guide the choice of what to compute next, how much computing to devote to it
and when to stop. In this example the next use of the available computing
might be to simulate calibration data for two designs already studied.

The aim of swf-analysis is to make such investigations practical at the scale
of distributed computing in the [ePIC experiment](https://www.epic-eic.org/).
The proposed extension to epicprod, the ePIC production and monitoring
service, would let a physicist specify a scientific problem and work with
a frontier large language model (LLM) to construct, execute and revise the
workflow as the evidence develops. The physicist directs the investigation.
Within that direction the model can devise and carry out tests that neither
the original workflow nor the initial request specified.

[AI-assisted Detector Design for the Electron-Ion Collider (AID2E)](https://aid2e.github.io/aid2e/)
is the proposed first application and a natural development partner.
The [analysis design](design.md) describes the computing services and how
to introduce them alongside production. This plan describes the scientific
questions those services should support and how to assess their usefulness.

- [The role of the model](#the-role-of-the-model-in-an-optimization)
- [Computing cost and statistical precision](#a-detector-study-of-computing-cost-and-statistical-precision)
- [Design-dependent systematic uncertainties](#design-dependent-systematic-uncertainties)
- [A collaborative dRICH investigation](#a-collaborative-drich-investigation)
- [Applications across PanDA](#applications-across-panda)
- [Scientific tools and continuity](#how-epicprod-would-support-an-investigation)
- [Development and demonstration](#development-and-demonstration)

## The role of the model in an optimization

The [AID2E presentation at AI4EIC 2026](https://indico.bnl.gov/event/33532/contributions/133542/attachments/74789/127742/AI4EIC-2026-Duke-University-AID2E.pdf)
illustrates two complementary capabilities. In the optimization loop on
slide 8, the configuration specifies the design parameters, constraints,
objectives, algorithm and trial budget. The optimizer proposes a design
point. A workflow evaluates it and returns the objectives that guide the
next proposal. The monitoring agent on slide 19 has tools to launch an
optimization, inspect its progress and interpret the results.

The further opportunity is to give the model responsibility for deciding
how to pursue the physics objective. A Bayesian optimizer can select the
next point in a specified parameter space. The model might use that
optimizer to identify promising regions, examine unexpected behavior in
one region, commission a study of a previously neglected uncertainty and
return to the optimizer with a revised problem agreed with the physicist.

Established numerical methods may be the most efficient way to explore a
well-defined, high-dimensional parameter space. The potential contribution
of the model lies in combining the numerical evidence with detector
knowledge, recognizing when the formulation is inadequate and devising a
way to test a different explanation.

Brunzema et al., [*Agentic Bayesian Optimization through Surrogate-Augmented
Autoresearch*](https://arxiv.org/abs/2608.00316), report competitive
performance with conventional Bayesian optimization on benchmarks and
improvements when the agent can use domain knowledge. The agent can change
the search strategy during an investigation. The proposed detector studies
would test the value of this division of work for ePIC.

## A detector study of computing cost and statistical precision

[Slide 14 of the AID2E presentation](https://indico.bnl.gov/event/33532/contributions/133542/attachments/74789/127742/AI4EIC-2026-Duke-University-AID2E.pdf#page=14)
shows a search over designs for the dual-radiator ring-imaging Cherenkov
detector (dRICH). The figure compares several choices of the number of
simulated events per design point. The measure of progress is observed
hypervolume, the volume of objective space dominated by the designs found
so far relative to a reference point. Larger values indicate a better set
of measured trade-offs for the same objectives and reference point.

Approximate values read from the plot illustrate the difficulty of
interpreting the progress of the search.

| Events per trial | Observed hypervolume at 40 completed trials | Subsequent progress in the figure |
| ---: | ---: | --- |
| 100 | 0.71 | Little change through trial 50 |
| 500 | 0.59 | About 0.60 at the end of the curve |
| 1,000 | 0.59 | About 0.80 at trial 50 |
| 5,000 | 0.65 | The curve ends at trial 40 |

The trial count measures neither computing cost nor the precision of the
objective estimates. At 40 trials the 100-event and 5,000-event searches
have requested 4,000 and 200,000 events respectively. The apparent advantage
of a search with small samples could reflect chance variation in the search,
fluctuations in individual evaluations or preferential selection of designs
whose performance fluctuated upward.

**At a fixed computing budget, which search finds the best designs under
independent evaluation?** Conversely, how much computing does each search
require to reach the same validated performance?

A proposed comparison would proceed as follows.

1. Repeat the fixed-sample searches with different optimizer seeds and
   independent simulation streams. Record actual core-hours and elapsed
   time, including failed work. Retain candidate sets at comparable costs.
2. Compare these searches with a strategy that starts with small samples
   and adds statistics where the uncertainties could change which designs
   are preferred. Record why each sample was extended.
3. Freeze the candidate sets before validation. Evaluate them with a common
   high-statistics protocol on fresh events independent of the searches.
   Use the same objective definitions, normalization and reference point.
4. Compare validated hypervolume and its uncertainty at equal cost, and
   cost to reach a specified validated performance. Report the cost of
   independent validation separately and include it in the total.

If the comparison leads to a revised search, reserve fresh events for its
final validation.

To test the model's scientific initiative, give it the original search
results, the design requirements and a computing budget. Ask which designs
merit further work. Leave the choice of checks open. The physicist can then
assess whether the model recognized the ambiguity in the plot, proposed a
test capable of resolving it and used the outcome in its recommendation.

## Design-dependent systematic uncertainties

Let `f(x, θ)` describe performance for a design `x` and uncertain physical,
engineering or modeling parameters `θ`. The preferred design depends on
which property matters for the physics measurement.

| Scientific question | Quantity to evaluate |
| --- | --- |
| How well does the design perform as specified? | Performance at nominal conditions |
| What performance is expected in operation? | Mean over a justified joint distribution of conditions |
| Which uncertainties matter for this design? | Sensitivities to individual variations and their interactions |
| How often would a requirement be missed? | Probability of falling below the required performance |
| What degradation could occur under credible conditions? | Worst performance within an agreed range of conditions |
| How does the design affect a physics result? | Contribution to the uncertainty of the reconstructed physics observable |

A design with slightly poorer nominal performance may satisfy a requirement
more reliably. Different designs may also be limited by different sources
of systematic uncertainty. Discovering such a difference can change which
variations deserve further simulation.

For construction tolerances or mirror misalignment, the relevant comparison
may be the **residual effect after calibration and alignment**. Simulate
the imperfections, derive corrections with the amount and type of calibration
data expected in operation, and measure the residual effects on independent
events. The ranking can change if one design is easier to calibrate.
The uncertainty assumptions, correlations and calibration procedure must
accompany the result so that another investigator can assess the comparison.

## A collaborative dRICH investigation

Consider a hypothetical comparison of two designs with similar nominal
particle identification performance. The physicist adds a notebook plot of
pion–kaon separation versus momentum to the study. Under a simulated mirror
displacement one design loses more separation than expected over a narrow
momentum interval. The physicist asks the model how to distinguish a change
in acceptance from a loss of resolution.

The model compares the accepted tracks and proposes repeating the analysis
on tracks accepted by both designs. The physicist points out that requiring
acceptance by both could conceal the loss of tracks in one design. They
agree to measure efficiency relative to the same generated particles in a
fixed fiducial region and examine resolution separately for matched tracks.

Within an agreed computing budget, the model reuses existing samples,
identifies momentum bins where statistics limit the comparison and submits
additional simulations where needed. The physicist can inspect intermediate
results in the same notebook and redirect the work. If a difference remains,
the next test could apply realistic alignment corrections and repeat the
measurement with independent events generated using fresh random seeds.

The assessment belongs with the scientific result. Which suggestion
changed the analysis or the design decision? Which conclusions survived
independent checks? What did the physicist have to correct? Record the
physicist's time spent developing the analysis, checking results and
correcting mistakes alongside elapsed time and computing cost. This
provides a practical test of the value of the collaboration during ordinary
analysis work.

## Applications across PanDA

The Production and Distributed Analysis system (PanDA) and the Intelligent
Data Delivery Service (iDDS) already support distributed execution and
workflows in which later tasks depend on earlier results. The
[iDDS project description](https://iris-hep.org/projects/idds.html)
documents applications of the hyperparameter optimization infrastructure
to Monte Carlo confidence limits and of PanDA, iDDS and REANA to active
learning.

| Application | Decision informed by the results so far |
| --- | --- |
| Detector design | Which configurations to evaluate and where to investigate tolerances |
| Hyperparameter optimization | Which models to train further and which trials to end |
| Active learning | Which observations or simulations would be most informative |
| Systematic uncertainty estimation | Which variations, combinations and correlations merit evaluation |
| Confidence intervals and exclusions | Where additional pseudoexperiments would improve precision |
| Simulation validation | Which discrepancies to investigate and how to isolate their origins |
| Reconstruction development | Which algorithm or configuration changes warrant a larger comparison |

A fixed ensemble of variations is an ordinary batch workload. In an
adaptive exclusion study, an initial scan can indicate where the location
of the contour remains uncertain. Subsequent rounds can concentrate Monte
Carlo pseudoexperiments there. The statistical procedure must account for
the sampling and stopping rules. For a confidence interval with a stated
coverage probability, validation should test coverage of the full adaptive
procedure, including the decisions to collect more data or stop.

These applications share a need to distribute large ensembles, collect
results as they become available, track computing expenditure and initiate
further work. Each application supplies its own statistical methods and
criteria for judging the evidence.

## How epicprod would support an investigation

The [Streaming Workflow (SWF) architecture](https://github.com/BNLNPPS/swf-epicprod/blob/main/docs/ARCHITECTURE_MAP.md)
provides a common platform for production and analysis. Epicprod already
connects the Physics Configuration System (PCS), the task catalog, data
management, operations, monitoring and resource accounting. A study can
use the production configuration and provenance of an input dataset
without being tied to the campaign that produced it.

AID2E supplies detector descriptions, workflow construction, evaluators,
optimization packages and scheduler integration. Its
[trial execution interface](https://eic-code-browser.sdcc.bnl.gov/lxr/source/AID2E-framework/docs/user-guide/notes/cli.md#0045)
provides a useful point of integration. The same `run_trial_workflow`
function used in the optimization can evaluate a specified design point.
This makes it possible to request an independent check of one point or
extend a sample without repeating a complete search.

The proposed analysis operations agent (AOPS) would assemble the requested
workflows, submit authorized operations and follow them across restarts.
Where AID2E and iDDS already manage dependencies within a trial, AOPS can
track the trial through their identifiers. PanDA distributes the computing
to participating sites. Rucio manages the data. The physicist and model
can follow the same tasks and inspect the same results through epicprod.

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

### Scientific tools

The Model Context Protocol (MCP) provides a way to expose scientific
capabilities to a model working with a physicist in a command-line
environment such as Claude Code or Codex CLI.
An interface organized around the investigator's questions would allow
different combinations of tools as the investigation develops.

| Purpose | Proposed capabilities |
| --- | --- |
| Formulate the problem | Inspect detector geometry, discover configurable parameters and constraints, retrieve related studies |
| Conduct an experiment | Evaluate a design, launch an ensemble, extend a sample with independent events |
| Analyze results | Compare distributions, estimate uncertainties, examine correlations and residuals |
| Optimize | Fit a surrogate model, propose points, compare the trade-offs on a Pareto front |
| Investigate anomalies | Inspect individual events, check geometry, reproduce an unexpected result |
| Manage computing | Estimate cost, inspect the remaining budget, allocate resources, monitor, suspend or end work |
| Maintain continuity | Retrieve evidence, record hypotheses and decisions, recover outstanding work |

Some investigations will require analysis programs that do not yet exist.
The physicist and model should be able to develop a program in a familiar
working environment, check it on a small sample and compare its output
with a known result. A validated program can then be packaged with its
configuration and dependencies for distributed execution on computing
elements and reuse in another study. The same authorization and accounting
apply to work initiated through a notebook, the web interface or MCP.

### Continuity across investigators and model sessions

[A study is a unit of transferable scientific work.](design.md#sharing-a-study)
It may generate thousands of tasks over months, span many model sessions
and be revisited by another physicist using a different model. Both people
and models can initiate and contribute to study artifacts. The existing
[corun-ai](https://github.com/BNLNPPS/corun-ai) integration provides
versioned narratives, discussions, assessments and supporting evidence.

The record should enable a new participant to establish the following.

- Which conclusions are supported, and by which data, configurations and analyses?
- Which hypotheses remain open, and why were particular alternatives set aside?
- Which results are provisional or limited by the available statistics?
- Which computations are outstanding, what have they cost and what resources remain?
- Which decisions require the physicist's judgment?

For the mirror study, a plot of matched tracks alone would lose the reason
for the separate efficiency measurement. Preserving the proposed selection,
the physicist's objection and the revised comparison explains why both
plots are needed. Each plot should lead back to the code, event samples
and corrections used to produce it.

Context management tools such as OpenViking, discussed on slide 22 of the
AID2E presentation, can help a model locate relevant material. The underlying
record must remain usable independently of a particular retrieval system
or model. A colleague can continue a shared study, reuse selected artifacts
or derive a new study from a recorded revision. The
[Git preservation plan](design.md#git-preservation-under-the-users-control)
provides for download and an optional independent copy in a user-controlled
GitHub repository, including the material needed to interpret the results.

## Development and demonstration

The immediate ePIC requirement is convenient access to PanDA analysis
processing and data management. The [implementation plan](design.md#proposed-implementation-sequence)
makes that capability available independently of the adoption of studies.
It also provides the starting point for the adaptive workflow program.

**First phase — distributed analysis and AID2E.** Run a conventional user
analysis from dataset selection through output retrieval. In parallel with
the development of studies, assemble a small AID2E optimization using its
existing tools. Follow a point through simulation, reconstruction and
analysis, return the objectives to the optimizer and observe the next
proposal. Repeat a point with different seeds and distinguish an independent
evaluation from a retry. Use both applications to determine what the
portable study record must contain. Demonstrate that a colleague can
reproduce a result and reuse the workflow.

**Subsequent work — model-directed investigation.** Expose the scientific
operations through MCP and exercise the computing-cost comparison and
collaborative misalignment study. The first tests whether an adaptive
allocation improves independently validated performance at a given cost.
The second tests whether the physicist and model together identify and
resolve an ambiguity that matters to the detector decision.

For PanDA, the longer-term opportunity is to support an investigation
whose distributed workload emerges as the scientific problem is explored.
A physicist could specify the requirements, review the evidence as it
accumulates, redirect the computation and share a reproducible account of
how the final choice was made.

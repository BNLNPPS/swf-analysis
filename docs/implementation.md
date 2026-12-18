# Implementation plan for swf-analysis

This is a proposed work plan. The [design](design.md) defines the
responsibilities of the services. The [scientific case](adaptive-workflows.md)
sets out the questions to be tested. Completion of each part of the plan
requires a demonstration using the corresponding services.

The immediate priority is PanDA analysis for ePIC users. Development can
proceed on the submission interface while the development instance is
prepared. The AID2E exercise and the first study representation should
inform each other. Neither studies nor GitHub integration are prerequisites
for using the analysis service.

## Development alongside production

A separate monitor instance isolates frequent development restarts.
Make the development service clearly identifiable and
available to the same users as production. Physicists will do real work
there. Both instances use the same database, identities, task identifiers,
catalog and artifact records.

- Route `/dev/` through a separate swf-remote process group to a distinct
  monitor path on the existing HTTPS connection. Verify sign-in, callback
  routing, cookie scope and identity forwarding for both paths. A second
  mount alone does not provide single sign-on.
- Give development its own web and Model Context Protocol (MCP) processes, deployment directories,
  static assets, temporary files and restart targets. Isolate background
  consumers so that a second instance cannot process an operation twice.
- Build the development deployment from a recorded set of commits in
  separate worktrees. The deploy command should have only one possible
  target. Reject an unexpected checkout, branch, dependency path or service
  before making changes. Record and display the revisions actually running.
- Introduce compatible schema changes that the running production version
  can tolerate. Keep experimental changes out of production deployment
  sources until ready. Move stable capabilities into production individually.
  A task begun in development should be usable from production as soon as
  the corresponding capability arrives there, without copying any records.

Exercise the new deployment procedure in development before considering
changes to the production procedure. Keep swf-analysis in the coordinated
SWF release cycle. A development deployment and an SWF release are separate
events.

The repository follows the coordinated baseline branches. Add swf-analysis
to the [SWF release procedure](https://github.com/BNLNPPS/swf-testbed/blob/main/docs/releases.md)
and check that the release inventory includes it.

**Acceptance test.** Start a development deployment from an incorrect
worktree and verify rejection before any service changes. With the correct
revisions, restart and roll back development while production continues
serving requests. Check that an operation already in flight runs once.

## Conventional analysis

Provide the shortest path from a catalog selection to a usable result.
Reuse the existing analysis monitoring view, task and job records, data
access and placement services. Add a submission description, input
resolution, execution under the signed-in identity and a way to follow
outputs through registration and retrieval. Start the analysis operations
agent (AOPS) as a separately restartable service.

Exercise an ordinary batch payload first. Also evaluate the
[iDDS function interface](design.md#where-the-work-runs) with a small
analysis developed in a notebook. Establish how to package the importable
module and its dependencies, verify the distributed result against a small
reference calculation and recover failures without repeating successful
work.

**Acceptance test.** A physicist using development selects real data,
runs a short test and a larger task, inspects an output and requests its
placement. Restart AOPS during the exercise. Verify that the existing task
and data identifiers remain usable from production when the capability
moves there. No study is required.

## AID2E and the first studies

Use the AID2E collaboration's existing optimizer and PanDA/iDDS workflow.
Start with the synthetic DTLZ2 benchmark to exercise the integration at
low cost. Follow with a small detector evaluation so that the design
accounts for simulation and reconstruction, analysis of the combined
sample and propagation of uncertainties.

1. Evaluate one specified point. Trace the stages and task identifiers,
   including the combination of outputs from several jobs.
2. Follow the optimizer through a subsequent proposal based on returned
   objectives. Repeat a point with fresh random seeds. Exercise a failed
   job separately and verify that a retry adds no independent sample.
3. Use this run and the conventional analysis to test the
   [minimum portable record](design.md#minimum-portable-record). Record
   a required sample before submission and associate an existing result
   with a study after execution. Check navigation from the question to the
   result and back.
4. Have another investigator reuse a selected artifact and derive a new
   study. Retain the source revision while each study evolves independently.

Use these exercises to decide which additional relationships need database
queries and which can stay in the manifest. Start in the existing monitor
application with compatible schema additions. Revisit the application
boundary if the actual schema or operations justify it.

## Warm starts across studies

Include a small transfer exercise in the initial AID2E work. Use
[Wen Guan's DTLZ2 example](https://github.com/wguanicedew/AID2E-framework/blob/38da57eb77a655f2e25ccf729b2b9cd96e0f6b4d/examples/dtlz2/configurations/dtlz2_ax_panda_kb.yml)
with an explicitly identified framework revision and a test collection.
Verify the state of the [integration proposal](https://github.com/aid2e/AID2E-framework/pull/79)
before selecting that revision. Keep the analysis service usable while
the knowledge service is unavailable.

- Run a cold search against an empty collection. Confirm which records
  are contributed after each saved batch. Associate them with the study
  and source revision.
- Start a later run in the same study. Compare the actual fraction of
  transferred points with the requested fraction. Verify that their
  evaluations are fresh and that an interrupted or unavailable lookup
  is distinguishable from a successful lookup with no matches.
- Have a second investigator select accessible sources from another
  study. Change a constraint and check how each affected point was mapped.
  Trace a selected point back to its originating evaluation and forward
  to the new decision. Test a source the second investigator cannot read
  and verify that it contributes nothing.
- Check that a different calibration with unchanged parameter names can
  supply a suggestion without importing a measurement. Exercise optional
  history import separately on a compatible single-objective problem.
  Confirm that a shared observation cannot be counted twice.

**Assessment.** Compare cold and warm searches over multiple seeds at equal
new computing cost. Account separately for the original cost of building
the collection. Freeze the available source records for each comparison
so later repetitions cannot learn from earlier test runs. Validate the
shortlisted candidates independently and report both improvements and
cases where reuse hindered exploration. Use the
[detector comparison](adaptive-workflows.md#a-detector-study-of-computing-cost-and-statistical-precision)
to extend this test beyond the synthetic benchmark.

**Integration decisions.** Determine where the knowledge service will run,
how investigator identities and collection permissions will be mapped,
and which artifacts can be contributed. Establish how to identify the
exact source revision when a run is updated between suggestion and
retrieval. Keep the initial implementation to the existing record and
suggestion interfaces wherever possible.

## Independent preservation

Implement the [preservation design](preservation.md) using the same
portable record exercised above.

- A worker on epic-devcloud retrieves pending revisions over the existing
  connection to the monitor and commits them locally. This keeps write
  access to the bare repositories local to epic-devcloud.
- Keep repositories outside the web deployment tree. Existing backups
  do not cover this new state. Before relying on it, arrange a dedicated
  backup and verify restoration of the original commit history.
- Serve [Git over HTTPS](https://git-scm.com/docs/git-http-backend) through
  an authenticated, read-only endpoint. Keep long transfers out of the
  production web worker pool. Check authorization before serving any
  repository data, including references.

Exercise a study download before adding periodic GitHub synchronization.
Test notification with the optional GitHub App separately. Verify that
revoking the app leaves scheduled pulls working and that a divergent
destination branch is reported without overwriting it.

**Recovery test.** From a fresh clone of the preservation branch, have a
colleague reproduce a result on a small validation sample without access
to epicprod, corun-ai or the original knowledge base. Check what must be
retrieved for a full rerun. Reconstruct the study's contributed records in
an empty test collection and confirm that the source trials remain
identifiable.

## Subsequent work on model-directed investigation

The first phase uses the existing AID2E optimizer. Assess frontier-model
direction once investigators can inspect, reproduce and extend its runs.

Review the AID2E and PanDA MCP tools against the
[scientific capabilities](adaptive-workflows.md#scientific-tools) needed
for the two detector exercises. Reuse existing operations. Make the same
evidence available to the physicist through a notebook and to the model
through MCP. Keep the agreed resource budget and authorization in force
across sessions.

- For the [computing-cost comparison](adaptive-workflows.md#a-detector-study-of-computing-cost-and-statistical-precision),
  leave the choice of validation checks open. Assess whether the model
  recognizes the statistical ambiguity and tests it.
- For the [mirror study](adaptive-workflows.md#a-collaborative-drich-investigation),
  assess what changed in the physics conclusion, which contributions
  survived independent checks and the effort spent supervising the work.

Resume the investigation in a fresh model session. Check that the
investigator can recover both the scientific rationale and outstanding
computations from the study alone.

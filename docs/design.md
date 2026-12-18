# Analysis and adaptive workflows in epicprod

**A study is a unit of transferable scientific work.** A colleague should be
able to follow how a result was obtained, use part of the analysis in another
study, or take the study elsewhere and continue it.

This is the initial design. The [existing analysis service](https://epic-wfms-docs.readthedocs.io/en/latest/analysis/)
already provides access to production data and monitoring of PanDA analysis
tasks. The first development priority is to make it easy to submit and manage
a physicist's own processing and data through epicprod. A study is optional.
The physicist decides how to conduct the investigation.

The companion [adaptive workflows plan](adaptive-workflows.md) describes
the scientific motivation, detector studies and proposed collaboration
between a physicist and a frontier model.

## Two uses of the same computing services

**Conventional analysis.** A physicist finds a dataset from a simulation
campaign, selects a subset, supplies analysis code and parameters, and runs
a small test. After inspecting the output, they submit the full task, follow
its jobs, locate the resulting files and arrange their placement. They can
associate either run with a study at any time. An analysis that ends with
the retrieval of a histogram is a complete use of the service.

**Adaptive analysis.** Results of earlier computations determine what to
compute next. In an [AID2E detector design optimization](https://indico.bnl.gov/event/33532/contributions/133542/attachments/74789/127742/AI4EIC-2026-Duke-University-AID2E.pdf),
one design point can require many simulation and reconstruction jobs.
Analysis of the combined sample yields objectives and uncertainties that
inform the choice of subsequent points. An investigator may also request
more statistics at an existing point or introduce a design-dependent
systematic variation.

Start with AID2E's existing configuration, optimizer and PanDA/iDDS support.
For a small exercise, follow a proposed point through distributed evaluation,
return its measured objectives to the optimizer and observe the next choice.
Repeat a point with different random seeds. The record must distinguish an
independent statistical sample from a retry of a failed computation.

The same pattern can support hyperparameter optimization, active learning
and adaptive sampling for confidence limits. A fixed ensemble of systematic
variations or Monte Carlo toys can use ordinary batch processing. It becomes
adaptive when, for example, the observed uncertainty near an exclusion
contour determines where to generate more toys.

## Where the work runs

| Component | Responsibility |
| --- | --- |
| swf-analysis | Analysis-specific processing descriptions, workflow integration, study representation and preservation tools |
| swf-monitor | Analysis pages, REST and MCP interfaces, persistent records in the existing Django application |
| Analysis operations agent (AOPS) | Assemble workflows, initiate authorized operations, follow their progress and resume interrupted coordination |
| PanDA, iDDS and Rucio | Existing task execution, workflow services and data management |
| Computing elements (CEs) | Run the user's analysis, simulation, reconstruction and other scientific payloads |
| epic-devcloud | User access and identity, collaborative artifacts and the Git service described below |

AOPS runs independently of the production operations agent and the web
processes. It can restart without interrupting production operations.
Use the shared SWF agent infrastructure and the existing PanDA and Rucio
interfaces. Keep the initiating identity and authorization with each
operation. User payloads run on CE resources. The monitor host coordinates
the work.

AOPS can have a substantial role in assembling a complex workflow and
carrying it across interruptions. Establish the division of work with
AID2E in the first exercise. For example, if iDDS already advances a trial,
AOPS follows that trial by its existing identifier. Before retrying an
interrupted submission, reconcile it with the remote service so that a
lost response cannot result in a second submission.

## Sharing a study

The initiator is the lead collaborator. The study resides in that
collaborator's repository. Studies are open for reading under the usual
epicprod access rules. Editing a study and authorizing computation are
separate actions.
A collaborator can contribute to one study without acquiring write access
to the owner's other studies.

A study has no parent campaign. It can use data from several campaigns and
change those selections over time. The record for each run preserves the
actual inputs it used. A task, dataset or artifact may be relevant to
several studies.

A colleague can use a stable study URL to join the work, download a specific
revision, reuse a configuration or workflow, or start a new study in their
own repository. A derived study records its source study and revision.
Subsequent changes to either study leave the other's history intact.

Extend the existing epicprod narrative and corun-ai facilities. People and
AI assistants can both initiate and contribute to documents, annotations
and discussions. Preserve the contributions, their attribution and the
evidence behind important decisions. Keep study material out of unrelated
documentation listings. Visibility in a listing has no bearing on access.

### Minimum portable record

Begin with ordinary files and a small versioned manifest. The following
illustrates one possible layout, with two studies in one user's repository.

```text
studies/
  tracking-efficiency/
    README.md
    study.yaml
    analysis/
    runs/
    results/
    notes/
  drich-alignment/
    ...
```

- The README explains the question, how to run the analysis, the conclusions
  reached so far and what remains uncertain.
- The manifest identifies the study, contributors and any source revision,
  and locates the run records and artifacts. Use relative paths and allow
  additional fields for workflow-specific information.
- Each run records code and configuration revisions, software environment,
  parameters, seeds where applicable, input selection, task identifiers and
  outputs. AID2E trials add the relation between a point, its evaluations
  and the resulting objectives.
- Include small files, plots and the actual text of relevant versioned
  corun-ai artifacts. For external data record dataset identifiers, file
  lists, checksums, retrieval instructions and known retention limits.
  A dataset identifier alone cannot guarantee future availability.

Keep the first schema small. Start by identifying the records missing for
an analysis submission and its execution, a study and its associations.
Reuse existing tasks, catalog entries and versioned artifacts by reference.
The first conventional task and AID2E trial should determine which fields
need database queries and which belong in the manifest. No separate Django
application is planned.

## Git preservation under the user's control

Working from a laptop, a notebook or a remote login should give the same
view of the study. Epicprod maintains one ordinary Git repository per user
on epic-devcloud, created on first use. No workstation checkout or separate
Git hosting platform is required. The repository contains the studies that
user leads. The study URL and a single-study download are available
independently of GitHub.

The shared database and artifact services hold the working records. A
saved scientific revision generates a Git commit with the contributor and
source revisions recorded. Examples include a new analysis configuration,
a completed evaluation and a revised interpretation of the results.
Transient job status updates need no commits. Serialize updates per repository
and make an interrupted export safe to repeat. Display any revision still
awaiting export.

Construct the export from the portable record, excluding credentials,
service logs and unrelated material before the first commit. The proposed
implementation on epic-devcloud has three requirements.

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

### An independent copy on GitHub

The user can keep a copy that remains useful if epicprod becomes unavailable.
The proposed GitHub Actions workflow runs in a repository the user controls.
The user chooses the destination and its visibility. Make
clear at setup that a repository copy includes **all studies led by that
user and their exported history**. Use a study download for a single study.

| Mode | When GitHub fetches changes | Additional GitHub access granted to epicprod |
| --- | --- | --- |
| Periodic | On a schedule, initially hourly, or on demand with **Run workflow** | None |
| Immediate | After an export, with the schedule retained as a fallback | Optional GitHub App with Actions write permission on the selected repository |

Both modes run the same workflow in the user's GitHub repository. Keep the
workflow on its default branch. The workflow fetches the epic-devcloud Git
history and advances a dedicated preservation branch using GitHub's own
[repository-scoped token](https://docs.github.com/en/actions/concepts/security/github_token).
The token with Contents write permission stays on GitHub. For the fetch,
issue a revocable credential that can read only the owner's export. The
user stores it as a GitHub Actions secret. An ordinary epicprod API token
would grant much broader access. Send each credential only to its intended
host. Ordinary epicprod sign-in remains unchanged.

Use a fixed source and destination configured by the user. Treat fetched
files as data and never run study code during synchronization. Preserve
commit identities by fast-forwarding only. If the histories diverge, stop
and report the conflict. Changes in the GitHub copy do not flow back into
epicprod. A dedicated destination repository simplifies these guarantees.

**Immediate preservation is opt-in.** After a commit, epicprod requests a
[workflow run](https://docs.github.com/en/rest/actions/workflows#create-a-workflow-dispatch-event).
The owner can revoke the [GitHub App installation](https://docs.github.com/en/apps/using-github-apps/installing-a-github-app-from-a-third-party)
and retain periodic preservation. The app needs no Contents write permission.
Explain at setup that [Actions write](https://docs.github.com/en/rest/authentication/permissions-required-for-github-apps)
applies to workflows across that repository and permits other operations,
including disabling workflows. This is broader than sending a single notification.

GitHub can delay or skip [scheduled runs](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#schedule)
and disables schedules after 60 days of inactivity in public repositories.
A subsequent run catches up from the last copied commit. Distinguish the
latest source commit, a requested run and a verified copy. Show the last
confirmed destination commit and time where available. If epicprod cannot
verify a private destination, direct the owner to the workflow result on
GitHub and show the status as unverified.

**Recovery test.** From a fresh clone of the preservation branch, reproduce
a selected result with a small validation sample, without accessing epicprod
or corun-ai. Identify the external data and software needed for a full rerun.

## Development alongside production

The reason for a second monitor instance is the frequency of restarts
during development. Make the development service clearly identifiable and
available to the same users as production. Physicists will do real work
there. Both instances use the same database, identities, task identifiers,
catalog and artifact records.

- Route `/dev/` through a separate swf-remote process group to a distinct
  monitor path on the existing HTTPS connection. Verify sign-in, callback
  routing, cookie scope and identity forwarding for both paths. A second
  mount alone does not provide single sign-on.
- Give development its own web and MCP processes, deployment directories,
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

## Proposed implementation sequence

The repository and this design are steps 1 and 2. The following are proposed
next steps.

3. **Isolate development.** Add swf-analysis to the coordinated release
   procedure. Specify routing, worktrees, deployment checks and service
   ownership. Demonstrate a development restart and
   rollback while production continues serving requests. Verify that a
   mismatched checkout fails before any service is touched.
4. **Run a conventional user analysis.** Establish the smallest submission
   record and independently restartable AOPS service. Select data, submit
   under the user's identity, monitor the task and retrieve its output.
   Move each usable piece to production as soon as it is stable.
5. **Exercise AID2E and studies together.** Start with a small distributed
   AID2E evaluation. Use it and the conventional run to define the first
   manifest. Have a second physicist reuse an artifact and derive a study.
6. **Demonstrate independent preservation.** Implement the epic-devcloud
   Git export, URL and download, then the scheduled GitHub pull and recovery
   test. Add immediate notification with explicit consent and verify that
   revocation leaves scheduled pulls working.

Design the portable record and preservation boundary into steps 4 and 5.
The first analysis submission need not wait for GitHub integration.

## Beyond the first phase

Give a frontier model the tools to direct an adaptive computation under
the investigator's direction. Through MCP, the scientist and model can
inspect the same evidence, propose the next computation, run an authorized
step and record the reasoning behind a change of course. For example, the
model may identify sensitivity to misalignment, the physicist specify the
credible range, and the model arrange additional trials before revising the
comparison. The study should let either participant pick up the work where
the other left it.

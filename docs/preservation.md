# Preserving a study independently of epicprod

The [portable study record](design.md#minimum-portable-record) should
remain useful if the original services are unavailable. This design
describes the proposed storage and synchronization arrangements. The
[implementation plan](implementation.md#independent-preservation) covers
deployment and recovery tests.

## A repository on epic-devcloud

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

Include the [transfer record](warm-starts.md#the-transfer-record) for
each warm start. Retain the source revisions, selected trial data and
transformations needed to understand the decision. A future query of a
knowledge base may return different candidates. The preserved record
should also allow a user to reconstruct contributions from that study in
an empty knowledge base. Exclude credentials, service logs and unrelated
material before the first commit. For contributions from another
collection, check whether its contents can be redistributed to the
destination audience. Where only a reference can be shared, identify
the dependency and the resulting limit on independent reproduction.

## An independent copy on GitHub

The user can keep a copy that remains useful if epicprod becomes unavailable.
The proposed GitHub Actions workflow runs in a repository the user controls.
The user chooses the destination and its visibility. The setup page should
state that a repository copy includes **all studies led by that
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
host. Ordinary epicprod sign-in remains unchanged. Periodic preservation
requires no additional GitHub authorization for epicprod. Both modes
require the user to install the workflow and configure source access.

Use a fixed source and destination configured by the user. Treat fetched
files as data and never run study code during synchronization. Preserve
commit identities by fast-forwarding only. If the histories diverge, stop
and report the conflict. Changes in the GitHub copy do not flow back into
epicprod. A dedicated destination repository simplifies these guarantees.

## Optional notification

**Immediate preservation is opt-in.** After a commit, epicprod requests a
[workflow run](https://docs.github.com/en/rest/actions/workflows#create-a-workflow-dispatch-event).
The owner can revoke the [GitHub App installation](https://docs.github.com/en/apps/using-github-apps/installing-a-github-app-from-a-third-party)
and retain periodic preservation. The app needs no Contents write permission.
Explain at setup that [Actions write](https://docs.github.com/en/rest/authentication/permissions-required-for-github-apps)
applies to workflows across that repository and permits other operations,
including disabling workflows. This is broader than sending a single notification.

## Confirmation and recovery

GitHub can delay or skip [scheduled runs](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#schedule)
and disables schedules after 60 days of inactivity in public repositories.
A subsequent run catches up from the last copied commit. Distinguish the
latest source commit, a requested run and a verified copy. Show the last
confirmed destination commit and time where available. If epicprod cannot
verify a private destination, direct the owner to the workflow result on
GitHub and show the status as unverified.

Revoking notification access leaves the workflow and its schedule under
the user's control. Revoking access to the source stops further fetches.
The independent copy and its history remain available in either case.
Large external datasets and software still depend on their own retention
arrangements.

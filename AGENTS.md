# AGENTS.md

At the beginning of every new Codex session, follow the document-reading order
under "Before editing"; inspect the current Git status, submodule status, and
recent commits; and reconstruct the current project state from the repository.
Do not rely on memory from prior chat sessions.

## Repository shorthand

Within the current teaching workspace:

- `332` refers to the most recent MATH 332 course repository.
- `565` refers to the most recent MATH 565 course repository.

If older course repositories are also open in the workspace, refer to them
explicitly by year (e.g., `565-2025` or `MATH565Fall2025`) to avoid ambiguity.

## Repository purpose

This is the active, authoritative MATH 565 course repository. It contains the
Fall 2026 course website and course materials.

## Repository boundaries

- Write course-specific changes only in this authoritative repository.
- `classlib` may be edited only for genuinely reusable academic-library code
  and presentation infrastructure. Validate, commit, and push an intended
  change in `HickernellAcademicLib` first, then intentionally update the
  `classlib` pointer in this repository. Never advance the pointer merely
  because a newer `classlib` commit exists.
- `qmcpy` and `assets/tests/archive` (`HickernellTestArchive`) are
  read-only pinned dependencies unless the user explicitly authorizes a
  change.
- Routine builds and deployment must initialize the recorded submodule commits
  recursively and must not use `git submodule update --remote`.
- The most recent MATH 332 repository is a separate active course repository.
  Do not modify it during MATH 565 work unless the task explicitly includes
  MATH 332.
- `MATH565Fall2025` is a permanently read-only historical reference. Never
  perform any write operation there—including editing files, restoring files,
  committing, or pushing—and never include it in a checkpoint. If it is dirty,
  report the condition and stop rather than modifying it.
- The architecture and course-material reference repositories named in
  `PLAN.md` are read-only.
- Do not write to any other repository unless the user explicitly changes
  these instructions.

## Shared guidance

This repository uses `classlib` as a shared submodule. The authority chain is:

1. Global operational workflow in `SharedConfigs/codex/AGENTS.md`
2. Shared teaching, presentation, and infrastructure guidance in
   `classlib/AGENTS.md`
3. MATH 565 additions and exceptions in this repository

Before creating or substantially revising slides, webpages, reusable
components, shared styling, or notebook presentation, read
`classlib/AGENTS.md`. Local documentation should record only course-specific
policies, terminology, notation, navigation, validation requirements, and
intentional exceptions. Do not duplicate universal style guidance locally.

If local guidance conflicts with shared guidance, follow an explicitly
documented local exception and flag any apparent accidental inconsistency.

## Before editing

Before substantial work, read these documents when they exist, in this order:

1. `README.md`
2. `PLAN.md`
3. `STATUS.md`
4. `AUTHOR_WORKFLOW.md`
5. `AGENTS.md`

Before making substantial slide changes, read `classlib/AGENTS.md`,
`classlib/docs/slide-style.md`, and then `docs/slide-style.md`. Before making
substantial page changes, read `classlib/AGENTS.md`,
`classlib/docs/webpage-style.md`, and then `docs/pages-style.md`. The shared
guides are authoritative for universal conventions; the local guides contain
only MATH 565 additions and explicit exceptions.

Read `notes/NEXT.md` early in each work session. Treat it as the current
cross-session handoff, not as authorization to begin its task without the
user's request. Before a checkpoint, update it when the immediate next task
has changed; keep longer-term work in `notes/TODO-LATER.md`.

When a deck is finished in class, reconcile its hours and outline structure on the
welcome page using the [Course Outline workflow](AUTHOR_WORKFLOW.md#maintaining-the-course-outline).

### Next-task shorthand

Interpret `Next?` as a request to read and summarize `notes/NEXT.md` from both
active repositories, `MATH332Fall2026` and `MATH565Fall2026`. Interpret
`Next 332?` and `Next 565?` as requests for only the named course. Read the
files each time rather than relying on conversation memory. Reporting a next
task does not authorize beginning it.

### Lecture-update shorthand

Interpret the exact command `Lecture update` as authorization to perform the
complete post-lecture pacing reconciliation workflow in both active course
repositories, MATH332Fall2026 and MATH565Fall2026. Apply each course's
[`AUTHOR_WORKFLOW.md`](AUTHOR_WORKFLOW.md#post-lecture-pacing-reconciliation)
and reconcile the courses independently. `Lecture update 332` and
`Lecture update 565` select only the named active course from either
repository. The command authorizes the required read-only Illinois Tech email
check, Panopto inspection, schedule edit, and single-occurrence calendar-note
edit for each selected course without another confirmation. An already
reconciled course needs no duplicate update; a recording or access blocker
in one course does not prevent completing the other.

Reconcile the most recent completed instructional meeting that has not already
been reconciled. Never treat a quiz, test, examination, or other
assessment-only meeting as the source lecture or as the destination for a
continuation note. If an assessment intervenes, carry the continuation to the
next instructional meeting. If no recording is available or there is no
unreconciled instructional meeting, report that state without guessing or
changing the schedule or calendar.

At the beginning of every session in either active course repository, after
the standard startup document checks, read
`notes/LECTURE-UPDATES.md` and `pages/schedule.qmd`. Compare the current
America/Chicago date and time with the course meeting time recorded in the
ledger. If an instructional meeting has ended after the ledger's latest
reconciled meeting or accepted baseline, alert the instructor before ordinary
nonurgent work, identify the overdue lecture date, and suggest the exact
`Lecture update` command. Do not trigger on assessment-only meetings and do
not run the external workflow merely because it is overdue; the instructor's
command indicates that they are present.

Every successful lecture update must append or update the course ledger in the
same working tree, recording the reconciled lecture date, the Panopto
recording identifier or link, the next instructional event annotated, and the
check date. A missing recording does not count as reconciliation and must not
advance the ledger.

When the instructor requests all lectures through a date, use the retrospective
lecture-audit workflow in `AUTHOR_WORKFLOW.md`. Consult the existing ledger
first, audit the requested instructional range, and reconcile the 565 Dashboard
and handoff files with actual coverage and remaining actions. A recording-based
historical audit supersedes an accepted baseline; do not reopen audited meetings
solely because older notes describe that baseline.

### Project-topic update shorthand

Interpret `Update 565 project topics` as authorization to complete the
project-topic approvals and resubmissions workflow in `AUTHOR_WORKFLOW.md`:
read the instructor's saved decisions in the current private Forms response
workbook, mark every older response for a resubmitting student `SUPERSEDED`,
refresh the existing student-facing approval workbook, verify the saved
results and course-page link, and reconcile the matching Dashboard task and
iCloud Academic reminder. Preserve prior feedback and submission history;
never infer approval or put student data in Git. Discover the live workbooks
afresh and prefer the workbook linked from the course page over an older
similarly named local copy. Commit/push and new announcements still require
their existing authorizations.

### Assignment request shorthand

When the user asks to create, set up, or materially revise an assignment,
including a minimal “here is an assignment” request, treat it as authorization
to carry out the complete
[`AUTHOR_WORKFLOW.md`](AUTHOR_WORKFLOW.md#adding-or-updating-an-assignment)
assignment workflow unless the user explicitly limits its scope. Start with a
compact checklist that distinguishes supplied details, standing course
defaults, and genuinely unresolved decisions. Ask only one bundled question
when required information cannot be discovered or defaulted safely.

Complete all authorized local work, validation, duplicate checks, and draft
preparation before pausing. Remind the user when the exact `Checkpoint` command
is needed to deploy the website. After the public links are verified, summarize
the prepared Canvas group set, assignment, and announcement and request one
combined publication confirmation. Once confirmed, finish the Canvas sequence
without asking again unless Canvas reveals a material conflict. If interrupted,
resume from the latest verified repository and Canvas state and do not create
duplicates. After final Canvas verification and tracked handoff updates, request
one closeout `Checkpoint` when needed to preserve the completed state; do not
treat it as another Canvas confirmation.

### Grade upload and release

Follow the grade-upload workflow in `AUTHOR_WORKFLOW.md`. By default, load
grades for instructor review without publishing them. Before entering the first
score, verify that the assignment uses manual grade posting. Obtain explicit
instructor approval after the review before releasing grades or an announcement.
An ordinary request to upload grades does not authorize publication. When the
instructor approves posting grades from a grading workbook, release both the
scores and the saved individual feedback, and verify both in Canvas. After
loading, draft a grades-posted announcement using the workbook's general-comments
tab and publish it only after approval and verification of the grade and
feedback release.

### Assessment-release shorthand

Interpret `Assessment release COURSE ASSESSMENT` as authorization to perform
the complete post-grading workflow in
[`AUTHOR_WORKFLOW.md`](AUTHOR_WORKFLOW.md#releasing-a-graded-quiz-test-or-examination).
For example, `Assessment release 565 Test 2` or
`Assessment release 332 Quiz 1` identifies the active course and assessment
unambiguously. If the course number is omitted, use the current active course
repository only when the intended course is clear; otherwise ask for the
course number before making a consequential change.

The command confirms that grading is complete and authorizes posting the
reviewed assessment grades, publishing only the answer-version PDF with its
anonymous distribution, updating and pushing the canonical test archive and
affected course repository in the required order, verifying the live release,
maintaining any syllabus-defined synthetic grade item such as **Best Test**,
and preparing an all-sections Canvas announcement. Keep the announcement
unpublished for instructor review. `Publish the assessment announcement`
authorizes the final Canvas publication after the draft and live links have
been verified.

### Automatic announcement closeout

After publishing and verifying any course announcement, automatically reconcile
the course handoff files and the MATH 565 Dashboard entries before reporting
completion. Do not wait for a separate request or Checkpoint to make these
updates. Record the verified announcement link and audience, remove completed
actions under the Dashboard completion rules, and preserve remaining work.
For an unpublished draft or interrupted workflow, record that state explicitly
without marking publication complete. Follow the Dashboard's own rules and
keep private grading and assessment information out of public handoff files.
This authorizes documentation edits; committing and pushing still follow the
existing Checkpoint rules.

### Dashboard reconciliation at Checkpoint

As part of every Checkpoint, read `notes/NEXT.md` from both active teaching
repositories and minimally reconcile their entries in the authoritative
`GitTracked/Check-In-Dashboard.md`. Follow `GitTracked/AGENTS.md` and all
Dashboard editing, status, completion, synchronization, and timestamp rules.

- Ensure the current next task for MATH 332 and MATH 565 appears under the
  matching Teaching project and the dot status required by the Dashboard.
- Remove completed course-task bullets from those two Teaching projects when
  completion is established by the work being checkpointed.
- Preserve the `T2. MATH 332` and `T1. MATH 565` project headings and IDs.
- Do not change, move, reorder, rewrite, or remove any other Dashboard item.

Inspect the state of every repository relevant to the task. Never overwrite
or discard pre-existing user changes. Include them in an authorized Checkpoint
according to its preservation scope. Run the established
synchronization workflow only when required by the project's synchronization
rules or explicitly requested by the user. Keep reference repositories
read-only.

Report any divergence, dirty worktree, unavailable remote, or submodule
mismatch before proceeding when it could affect the requested work.

Follow the repository roles and target architecture defined in `PLAN.md`.
Keep course-specific work in the authoritative repository, move only genuinely
reusable infrastructure into `classlib`, and leave read-only dependencies and
references unchanged.

## Durable project memory

Git-tracked project documents—especially `README.md`, `PLAN.md`, `STATUS.md`,
and `AGENTS.md`—are durable project memory shared across machines and Codex
sessions. Update the appropriate document when work changes repository
purpose, strategy, construction state, workflow, or agent behavior.

`STATUS.md` is the durable construction checklist. Completed items remain
checked and visible; insert new tasks in the appropriate phase, and do not
remove completed work merely because it is finished.

## Institutional memory

The `notes/` directory is this repository's institutional memory. Agents
should consult its files when planning work, proposing changes, drafting or
revising course materials, or making architectural decisions.

These files document design intent, rationale, deferred ideas, and
implementation knowledge. Detailed institutional memory belongs there rather
than in this concise `AGENTS.md` file.

The files under `notes/` are not student-facing course content and must not be
treated as source material for lectures, slides, notebooks, assignments,
exams, or the course website.

Content from `notes/` should appear in student-facing materials only after it
has been intentionally incorporated into those materials or when the user
explicitly requests it.

## Git and checkpoints

### Shared teaching Checkpoint scope

`Checkpoint 332` and `Checkpoint 565` explicitly select only the named active
course and its changed writable submodules. The course number is a scope
selector, not a commit message. With no text after the selector, construct a
descriptive commit message. For `Checkpoint 332 <message>` or
`Checkpoint 565 <message>`, use the text after the scope selector as the exact
commit message. Dashboard reconciliation still applies without adding
infrastructure repositories to the commit/push scope.

When invoked from either active teaching project, `Checkpoint` applies to both
`MATH332Fall2026` and `MATH565Fall2026`, unless the user explicitly limits its
scope. This is an intentional local exception to the global default of
checkpointing only the current project's repositories: these two courses share
one teaching workspace and are preserved together.

- Review, validate, commit, and push all eligible pending changes in both course
  repositories, including user edits and changes from other completed tasks;
  do not restrict the snapshot to the current conversational task.
- Before staging, inspect the status of Codex tasks working in either course
  repository or its writable dependencies. Recheck before committing. If a
  task is still running or the working tree is still being modified, defer that
  repository and any dependent submodule publication; checkpoint the other
  idle repository normally. Do not interrupt another task, wait for it to finish,
  or commit an intermediate state solely to complete this Checkpoint.
- Report every deferred repository and the running task or concurrent changes
  that caused the deferral. Do not claim both courses are checkpointed when one
  was deferred; preserve its work for a later Checkpoint.
- Apply the full global and repository-specific workflow independently to each
  included repository: handoff review, confidentiality audit, previous CI check,
  appropriate validation, writable-submodule ordering, and final status report.
- Historical/reference repositories and pinned read-only dependencies remain
  excluded. This scope rule does not authorize routine synchronization or add
  SharedConfigs or GitTracked to the commit/push scope; the existing teaching
  Dashboard reconciliation remains applicable.
- The same repository scope and running-task exception apply to supported
  Checkpoint variants, including `Express Checkpoint`; their validation and
  commit-message rules remain as defined in the global guidance.

Do not commit or push during ordinary intermediate work unless the user asks.

The word **"Finished"** has no special meaning. Treat it as ordinary
conversation unless the user explicitly asks to commit or push.

The normal Checkpoint commands are:

- `Checkpoint`
- `Checkpoint <commit message>`

The global Express Checkpoint variants are also supported with their expedited
validation rules.

Either normal command is explicit authorization to validate, document durable
conventions when needed, stage every modified or untracked non-ignored file,
commit the complete repository state, and push the current branch. A
checkpoint is a preservation snapshot, not a task-scoped commit: do not omit a
change merely because it was created by the user, predates the current task,
or appears unrelated. Files properly ignored by Git remain excluded. For
`Checkpoint <commit message>`, use the text after `Checkpoint ` as the exact
commit message. For `Checkpoint`, construct a concise commit message that
accurately describes the complete set of changes.

1. Inspect the authoritative repository and every submodule recursively using
   status output that includes all untracked files.
2. Inventory every tracked modification and every untracked, non-ignored file
   in the authoritative repository and any writable repository in scope, such
   as `classlib`.
3. Run appropriate validation for the complete set of changes before
   committing.
4. Decide whether the work established a permanent convention or workflow
   that belongs in developer documentation such as `docs/slide-style.md`,
   `AUTHOR_WORKFLOW.md`, or another appropriate file. Document durable
   guidance when needed, but do not record transient debugging or failed
   attempts.
5. When `classlib` contains non-ignored changes, include all of them and
   publish `classlib` using the arrive/validation/depart sequence documented
   under "Propagating classlib changes" in `AUTHOR_WORKFLOW.md`.
6. Update the authoritative repository's `classlib` submodule pointer if
   needed.
7. Stage every modified and untracked non-ignored file in the authoritative
   repository and create the commit using the requested or constructed
   message.
8. Push the current branch.
9. Confirm that the authoritative course repository and every writable
   repository in scope are clean and synchronized with their upstream
   branches. Confirm that pinned read-only submodules remain unchanged.
10. Report the commit hash, confirmation that the push succeeded, whether
    documentation was updated and where, and any remaining follow-up items.

Never include changes from `qmcpy`, `assets/tests/archive`, or either
reference repository in this checkpoint workflow. If any protected read-only
repository is dirty, do not discard or silently omit its work and do not claim
the checkpoint is complete; report the blocker and obtain user direction.

<!-- classlib-consumer-contract:start -->
## Shared classlib guidance

This repository consumes `classlib` as a pinned submodule. Initialize the
recorded submodule commit before substantive work; do not replace it with a
moving branch tip during routine setup or validation.

Before substantive work involving shared teaching, presentation, webpage,
content, component, or infrastructure conventions, read
`classlib/AGENTS.md`. Guidance applies in this order:

1. applicable global instructions;
2. shared guidance in the pinned `classlib/AGENTS.md`;
3. explicit consumer-local instructions and exceptions.

Keep universal guidance in `classlib` rather than copying it locally. Record a
genuine local exception explicitly, including its scope and reason. Flag an
apparent accidental conflict for review instead of silently resolving it.
<!-- classlib-consumer-contract:end -->

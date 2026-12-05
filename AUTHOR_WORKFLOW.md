# MATH 565 Quarto Website — Author Workflow

The `main` branch contains source files only. Rendered output is published to
the root of the `gh-pages` branch by GitHub Actions.

## Repository structure

- `index.qmd` — landing page
- `pages/*.qmd` — course pages
- `slides/*.qmd` — RevealJS slide decks
- `assets/` — course assets
- `classlib/` — shared styling, metadata, snippets, and notebooks (submodule)
- `qmcpy/` — QMCPy source and course dependencies (submodule)

Make genuinely reusable shared-style or presentation-infrastructure changes in
the `classlib` submodule. Validate, commit, and push those changes to
HickernellAcademicLib first, then intentionally update the course repository's
`classlib` pointer. Keep course-specific content and styling in this
repository, and do not leave course-only modifications in `classlib`.

## Maintaining the Course Outline

After finishing a deck in class, update its entry in the welcome page's
Course Outline (`index.qmd`). Compare the deck with the course schedule and
lecture-update ledger, estimate the instructional time attributable to it,
and round to the nearest whole 50-minute classroom hour. A 75-minute MATH 565
meeting counts as 1.5 classroom hours; divide mixed-deck meetings according
to the material taught and exclude assessment-only time. Use the schedule to
estimate hours when exact transitions are unavailable, and revise the estimate
if later pacing changes it.

Account for project presentations separately as about one hour of student
class time per student: presenting once and observing two other presentations.
Do not count the full presentation-day schedule as each student's class time.
Keep the presentation and observation requirements on `pages/project.qmd`
authoritative for individual and team session lengths.

Reconcile the outline's headings, order, and topic bullets with the taught
decks. Split, combine, or rename outline entries when the actual deck sequence
requires it; do not preserve an outdated outline structure merely to retain
an earlier hour allocation. Render and inspect the welcome page after editing.

## Project topic approvals and resubmissions

Keep the Microsoft Forms response workbook private: it contains student
identities, contact details, proposal text, and article files. Review its
`Status` and `Comments` columns together. When the web grid is ambiguous,
export a CSV and check the actual cell values before reporting a missing
comment or approval. Students use the same Project Selection form for initial
and revised proposals; leave multiple responses enabled. A resubmission
creates another response row. Mark every older response `SUPERSEDED` in the
private workbook's approval/status column and evaluate the newest active
response for that A-number. In its comments, identify the replacement response
ID and submission date, retaining earlier instructor feedback. Preserve all
response rows and original submission fields. `SUPERSEDED` replaces the former
`OUTDATED` convention.

Maintain a separate student-facing approval workbook with only A-number,
current status, and instructor comment. Omit names, emails, proposal text,
and uploaded-file links. Copy the instructor's comment faithfully, especially
when a topic needs revision. This workbook is a manually maintained view:
after every review or resubmission, update the relevant row, remove or mark
superseded entries, and refresh its as-of date. A student whose A-number is
absent has no recorded current submission. Share the approval workbook as
`Can view` with the verified active course roster, and check the permission
list before linking it from Canvas or the course page. Do not create a broad
organization-wide editing link.

The command **`Update 565 project topics`** authorizes this complete maintenance
workflow after the instructor has reviewed submissions:

1. Discover the current Forms response workbook and the existing approval
   workbook linked from `pages/project.qmd`. Prefer the live saved workbook
   over similarly named historical exports; an open Excel workbook may be
   authoritative. Save pending edits before reading a file export. On M5 the
   live workbooks currently sync at the Illinois Tech OneDrive root as
   `MATH 565 Project Selection — Fall 2026.xlsx` and
   `MATH565 Project Topic Approval Fall 2026.xlsx`; the older approval export
   under the course's `Projects/` folder is not the live list. Rediscover these
   locations on other machines. Begin protected browser access at the Illinois
   Tech portal, as required by the global authentication workflow.
2. Normalize A-numbers for matching (trim whitespace, uppercase, add a missing
   `A` to an eight-digit number). Choose the latest response by completion
   timestamp and response ID. Do not match by name alone or infer a teammate's
   approval. Resolve ambiguous identity, timestamps, or decisions with the
   instructor before changing the affected entry.
3. Mark older responses `SUPERSEDED` as above. Copy only the newest response's
   instructor decision and comment into the student-facing list. Map `Yes` to
   `Approved`, `No` to `Not approved`, and `More info needed` to
   `More information needed`; retain a blank decision as pending review.
   Clear obsolete feedback when the current response has no comment. Keep
   the verified active roster, including `No submission` rows when already
   present, and exactly one current row per student.
4. Refresh the as-of date, save both workbooks through Excel/OneDrive, and
   verify the saved rows against the complete latest-response mapping. Check
   that no student name, email, proposal text, or file link was introduced
   into the approval list. Preserve existing sharing permissions and formatting.
   Verify that the live course page still points to the intended workbook;
   a stale local export is not evidence that the shared workbook is stale.
   Follow the approval link from the deployed course page and inspect the
   workbook's Manage Access list: each verified active student must have
   `Can view` access. A successful instructor open alone does not verify
   student access. Students must sign in with their shared Illinois Tech
   account; anonymous access is not required. Report permission evidence
   separately from an actual test under a student's account.
5. Reconcile `notes/NEXT.md`, the matching T1 Dashboard action, and its iCloud
   Academic reminder under their completion rules. Completing this maintenance
   pass does not mean that every student has submitted or that all topics are
   approved. Retain any genuinely unresolved publication/verification action.
   Record only nonsensitive operational status in Git. Do not create an
   announcement, commit, or push without the applicable authorization.

## Project presentation sign-up and audit

The Fall 2026 sign-up workbook lives in the private MATH 565 OneDrive course
folder under `Projects/`.
It has one row per 20-minute slot on November 23–24, 2026. The 9:00 AM–noon
morning and 2:20–5:00 PM afternoon sessions include a 10:20–10:40 AM and a
3:40–4:00 PM break each day, leaving 30 bookable slots. The workbook is the
authoritative live schedule. During student sign-up, share it as `Can edit`
with the verified active course roster, verify the resulting access list,
and link its direct URL from Canvas and the course page. Recheck access when
the roster changes. When Fred closes sign-up, change student permissions to
`Can view` and verify that no group or link still grants editing access.
For an instructor-review draft, preserve every existing signup, fill only
missing assignments in a private copy, and keep the live schedule unchanged
until the draft is approved. Compare the live values with the saved source
snapshot before applying approved additions.
Apply approved assignments as values in the existing live workbook, preserving
student access as `Can view` and all earlier signups. Keep assignment-origin
highlights and private review notes out of the student-facing schedule. Use a
uniform body font and size, fit row heights, and verify the saved workbook's
quotas and permissions after applying the additions. Update the Project and
Schedule pages to identify final assignments and route corrections to the
instructor; publication follows the normal Checkpoint workflow.

Students enter one name in `Presenter(s)` for each slot. An individual uses
one row and a concise `Project title`. A two-person team uses adjacent rows,
with one teammate's name in each and the same title on both. Titles should
distinguish different projects because the checker uses matching titles to
identify a team. Observer registration begins after presenter slots are set.
Each student observes two different
projects and never their own. A team project's observers use either of its
two rows, entering each observer once, and attend its entire 40 minutes; it
counts as one observed project. There are two observer columns on each row.

For a repeatable roster check:

1. Export the current sign-up sheet as CSV from Excel. Save the export and a
   private roster CSV outside the public course repository. The roster must
   have a `Name` column with every enrolled student's full name. Use the same
   spelling in the sheet; the checker ignores capitalization and extra spaces.
   The schedule shows 10:20–10:40 AM and 3:40–4:00 PM `BREAK` rows on each
   day; these are not bookable and do not count among the 30 presentation slots.
2. Run:

   ```bash
   python3 tools/check_project_bookings.py schedule.csv roster.csv --summary booking-summary.csv
   ```

3. Review every reported issue and the private summary. The checker flags
   missing or duplicate presentation/observation bookings, unknown names,
   missing titles, self-observation, nonadjacent or malformed team pairs,
   and observers entered on both team rows. Re-export and rerun after
   corrections. Do not place the roster, bookings export, or student summary
   in Git.

Use the same row layout and script in later terms after replacing the dates,
session windows, roster, and course-specific web instructions. Confirm that
roster names are unique before opening sign-ups; resolve any collision in a
private roster workflow rather than adding A-numbers to a student-visible
sheet.

## Adding or updating an assignment

### Fall 2026 Canvas grading policy

Each numbered homework assignment is worth 20 points. Canvas drops one
lowest homework score in the Assignments group; the 10-point Diagnostic
Survey retains its point value and is marked Never Drop.

When setting up a future assignment, reuse its existing unpublished Canvas
placeholder recorded in `notes/NEXT.md`, rather than creating a duplicate.
A placeholder reserves the grade item and schedule date; complete the normal
assignment workflow before publication.

### Dates before assignment details

When due dates are set before assignment content, add numbered, unlinked
`Details TBD` entries to the course Schedule. The schedule entry reserves the
date; it does not create or publish an assignment. Plan to publish the complete
course website and Canvas assignment one week before each due date, adapting
the dates each semester. Track that publication date on the Check-In Dashboard
under this course, and move its reminder to Urgent one calendar day before
publication while keeping the source task. Announce each assignment to all
sections when its details and live links are published. Do not post separate
announcements merely to announce tentative due dates. Replace each placeholder
with the assignment-detail link during the full workflow below.

Use this workflow whenever the instructor asks to create, set up, or materially
revise an assignment, including a minimal “here is an assignment” request. A
minimal request normally needs only the assignment number, assigned content,
and due date. Unless the instructor says otherwise, ordinary MATH 565
assignments use these standing defaults:

- `Assignment N` as the Canvas assignment title;
- 20 points, due at 11:59 PM America/Chicago on the stated date;
- individual work or one partner, using 20 assignment-specific self-sign-up
  groups limited to two students;
- one shared group grade from one group submission using Canvas's file-upload
  submission type, with unlimited attempts; and
- a Canvas description that links to the authoritative course-hosted assignment
  page and the course Assignments page, followed by an all-sections Canvas
  announcement after publication.

At intake, give the instructor one compact checklist covering the assignment
page, Assignments table, Schedule, deck reminder, rendering and deployment,
Canvas groups and assignment, announcement, and final verification. Identify
the details supplied by the instructor, the standing defaults being applied,
and only the unresolved decisions that would materially change the result. Do
not pause for a value covered by these defaults or one that can be established
from authoritative course sources. Never invent the assigned content or the due
date.

Complete every safe, reversible, and local step before asking for input. The
workflow has two publication gates:

1. After local validation, request the exact `Checkpoint` command if the
   instructor has not already issued it. The public website must be deployed
   and verified before Canvas publication.
2. After the public links are live and the Canvas changes are completely
   prepared, present one combined summary of the group set, assignment, and
   announcement and request one final Canvas publication confirmation. Once
   confirmed, finish those Canvas actions in order without another pause unless
   Canvas exposes a material conflict or unexpected setting.

After Canvas publication and verification, automatically reconcile the MATH 565
Dashboard entries and the tracked handoff and status files before reporting
completion. Do not wait for a separate request to make these documentation
updates. Request one closeout `Checkpoint` if those completion updates
are uncommitted. This preserves the finished external state and is not another
Canvas confirmation.

Then carry out the following steps:

1. Audit the repository and Canvas for an existing assignment page, assignment
   item, group set, or announcement. Resume and verify valid existing work
   rather than creating duplicates. Confirm any nonstandard content, coverage,
   date, points, submission requirements, or Canvas settings.
2. Create only an unpublished Canvas draft at this stage when one does not
   already exist, and record every Canvas assignment URL as
   `canvas.assignment_N` in `course-metadata.yml`. The saved URL supports site
   links, later verification, and duplicate prevention even when no current
   page consumes the metadata key. Do not publish the Canvas assignment or
   announce it while its course-website links are unavailable.
3. Create or update `assignments/assignment_N.qmd` when the assignment needs a
   course-hosted detail page. State the due date, assignment, and submission
   requirements, and link back to the ground rules in `pages/homework.qmd`.
4. Add or update the assignment in the table in `pages/homework.qmd`, with its
   descriptive title, coverage, and due date. Link to the course-hosted detail
   page when one exists; otherwise link directly to Canvas.
5. Add or update the due-date entry in `pages/schedule.qmd`, linking to the
   same authoritative assignment details.
6. Determine from the assignment coverage which RevealJS deck contains the
   relevant notes. Put the assignment name and due date on exactly one deck's
   title slide. If the appropriate deck is ambiguous, choose one suitable deck
   rather than duplicating the reminder. When useful, add a brief linked
   logistics slide describing the assignment and group-submission
   expectations. Because `slides/` is an independent Quarto project, link from
   a deck to a root-site assignment page using its published `.html` path
   rather than its `.qmd` source path. Retain past assignment reminders on their
   original decks as a chronological record; do not remove or replace them
   merely because their due dates have passed.
7. Render the root website and the independent slide project, assemble the
   complete site, and verify the assignment page, assignments table, schedule,
   Canvas links, deck notice, and internal links. Inspect the visible assignment
   page and affected deck at the standard RevealJS viewport. After the
   instructor issues the exact `Checkpoint` command, checkpoint and push the
   website changes, then verify that the public assignment and Assignments-page
   URLs are live. This publication check is a hard gate before publishing the
   Canvas assignment.
8. Finish the Canvas configuration only after the website is live. Unless the
   assignment explicitly requires individual work, first create or verify a
   separate self-sign-up group set named `Assignment N Groups` with 20 groups
   limited to two students, so students may choose a new partner each time.
   Configure the unpublished assignment against that group set so one
   submission and grade are shared by both group members. Keep the
   assignment-specific details authoritative on the course-hosted detail page;
   the Canvas description should link only to that page and to the course
   Assignments page rather than repeat instructions that could later diverge.
   Publish and verify the assignment, then post and verify an all-sections
   Canvas announcement linking to the live course pages and providing only the
   operational group and submission information students need. Do not repeat
   the assignment content or due date in the announcement.
9. Re-open the published Canvas assignment and announcement and verify their
   titles, points, due date and time, file-upload submission type, unlimited
   attempts, publication status, and all-sections audience. Verify that the
   assignment uses its 20-group self-sign-up set with a two-student limit and a
   shared group grade; that its description contains both intended course-page
   links and no duplicated assignment details; and that the announcement links
   to the live pages without repeating the assignment content or due date.
   Update the appropriate project handoff and status files so a later session
   does not repeat completed work. If the workflow is interrupted, preserve any
   draft, report the last verified step, and resume by auditing current
   repository and Canvas state rather than relying on conversational memory.
   Request the exact `Checkpoint` command to publish any post-Canvas completion
   updates still uncommitted in the repository.

## Preparing assignment grading materials

When asked to prepare an assignment for grading, inspect the previous
assignment's private OneDrive grading folder and use its workbook and folder
organization as the reference. Keep all submissions, student identities,
scores, and feedback outside the public course repository.

1. Verify the current assignment and its SpeedGrader roster. Reconcile groups
   afresh for each assignment; do not carry forward a previous assignment's
   partner mapping. Keep non-submission rows visible and exclude Test Student.
2. Use Canvas's normal **Download Submissions** action to obtain the bulk ZIP
   and save it in the private `Homework/Assignment N` folder. If automated
   downloading fails, distinguish that failure from a restriction on the
   instructor's access. An automated browser error, even one displaying an
   organization-policy message, does not establish that manual downloading
   will fail or that IT assistance is required. For Assignment 2, the normal
   manual Canvas download succeeded after automated attempts failed.
3. When a manual download is needed, clearly say that the instructor's action
   is required and give the steps immediately: open the assignment, left-click
   **Download Submissions**, wait for Canvas to prepare the ZIP, and save it
   in the private assignment folder or Downloads. Do not substitute **Save
   Link As** for the normal Canvas flow. Do not bypass security controls. If
   the manual flow also fails, report that specific result and seek an
   institution-approved resolution.
4. Once the ZIP is saved, resume autonomously: verify archive integrity,
   preserve the original, record its checksum, organize files by submitter,
   safely extract nested archives, and reconcile attachment IDs against
   Canvas. Do not execute uninspected student code.
5. Prepare or update the Excel tracker with local folder paths, separate
   exercise scores, totals that remain blank until all required scores are
   entered, feedback, and a separate general-comments tab. Include the top
   progress row defined in the
   [shared grading-tracker guidance](classlib/AGENTS.md#grading-tracker-progress).
   Preserve existing instructor edits. Flag apparent missing deliverables for
   review without assigning automatic deductions. Save a private grading guide and handoff
   describing the verified state and any remaining work.

## Loading grades, instructor review, and release

1. Use the instructor's saved `.xlsx` grading workbook when available, rather
   than an older CSV. Select the grading sheet by name, not the active tab.
   Match the total and feedback columns by their headers, confirm the points
   scale, and match each row to its Canvas student or group. Preserve the
   instructor's scores and feedback; leave blank feedback blank. Keep private
   grading files outside the public course repository.
2. **Before entering any score**, inspect the assignment's grade-posting policy
   and set it to manual posting if necessary. Verify the setting so the uploaded
   grades remain hidden for instructor review. Check feedback visibility too;
   if comments cannot remain hidden, retain them locally until release is
   approved. If Canvas cannot support a private upload, explain the limitation
   before entering data. Do not rely on hiding grades after automatic posting
   has already exposed them.
   Use the standard Gradebook or SpeedGrader for a private upload, not
   Individual View: [Canvas documents that Individual View does not support
   all Gradebook settings](https://community.instructure.com/en/kb/articles/660826-how-do-i-use-the-gradebook).
   A Manual label alone is insufficient after grades have previously been
   posted to Everyone. Verify the new score's actual unposted state before
   continuing; if that cannot be established, stop the upload and retain the
   remaining scores privately.
3. Load and verify all intended grades and eligible hidden feedback. Check group
   propagation and exclude Test Student. Verify saved comments in the Gradebook
   submission tray before retrying: for individuals on a group assignment,
   SpeedGrader and submission details may omit comments that were actually
   saved. Avoid duplicate comments.
4. Open the Grades page for the instructor to scan. After loading, draft an
   announcement stating that the grades are posted and incorporating the
   workbook's separate general-comments tab. Preserve its meaning, with light
   editing for clarity. Keep this draft local or otherwise unpublished; do not
   schedule an automatic release. Present the completed upload and announcement
   for review and wait for explicit publication approval.
5. Approval to post grades from the grading workbook covers both scores and
   every nonblank individual feedback entry. Post them as one release. Match
   each comment to its intended recipient and check the live recipient list
   before using a group assignment's comment controls. Verify the posted scores
   and confirm each saved comment appears in its recipient's Grades view before
   publishing an approved grades-posted announcement. Approval to draft an
   announcement is separate from approval to publish it. Record the verified
   outcome in the private grading handoff, where student records belong.

## Adding or updating a test or examination

Use the following workflow whenever a test or final-examination detail is
finalized or materially revised:

When dates are established before coverage or other details are final, first
follow the shared
[`Save-the-date announcements`](classlib/docs/assessment-save-the-date.md)
workflow. Then apply the MATH 565 rules below as the remaining details are
finalized.

For every quiz, test, and final examination, keep all assessment PDFs out of
the public course repository until the assessment has been administered and
grading is complete. Do not publish the student/no-answers copy. After grading,
publish only the answer-key PDF under `assets/tests/current/`, include an
anonymous score distribution with the released answers, and link that released
copy from the Tests page. Keep student names and the private LaTeX source out of
the public repository. Copy the same released PDF into the `565/` folder of the
canonical `HickernellTestArchive` checkout. Publish the archive change
separately, then intentionally advance this course's pinned archive to that
published commit; do not update another course's pin merely to add a MATH 565
file. The only exception is a take-home component of a final examination: its
student/no-answers copy may be published when the instructor intentionally
releases it to students, but its answers and score distribution remain private
until grading is complete.

1. Confirm the assessment name, date, duration, coverage, room, current PDF,
   and Canvas status. Leave unresolved details explicitly marked TBA.
2. Maintain `pages/tests.qmd` as the authoritative location for the assessment
   schedule, coverage, and course-wide testing rules.
3. Add the assessment to `pages/schedule.qmd`. Put only its name in the class
   event column. In the materials column, link to every covered deck by its
   full title, placing each link on its own line with `<br>`. The Tests page is
   available through the site navigation and should not be linked redundantly
   from an assessment's schedule row.
4. Add the assessment name and date to the title slide of the latest deck
   included in its coverage. Do not put the coverage or duration on the title
   slide, and remove or replace stale notices as the course advances.
5. Render the root website and independent slide project, assemble the complete
   site, and verify the Tests page, schedule links, assessment notice, internal
   navigation, and affected deck at the standard RevealJS viewport.

## Releasing a graded quiz, test, or examination

Use this workflow after grading is complete. The recommended trigger is
`Assessment release 565 Test 2`; substitute `332` and the exact assessment name
as needed. The command authorizes the grade release, answer-key publication,
required repository commits and pushes, live verification, and preparation of
an unpublished Canvas announcement. Publishing the announcement remains a
separate final action after the instructor reviews the draft.

1. Reconstruct the current state before changing anything. Inspect the private
   LaTeX source and trailing private notes, the grading workbook or other
   authoritative score record, the Canvas assignment and posting policy, the
   course Tests page, the current-assessment directory, the canonical test
   archive, repository status, submodule status, and relevant recent commits.
   Confirm that grading is complete and that the assessment name, point total,
   and Canvas column agree. Stop rather than guessing if scores or identities
   conflict.
2. Reconcile every correction between the authoritative score record and
   Canvas. Before entering scores that have not yet been reviewed, follow
   **Loading grades, instructor review, and release** above. Exclude Test
   Student. Treat a zero as a nonparticipant only when Canvas or the grading
   record establishes that the student did not take the assessment; otherwise
   retain it as an earned score.
3. Add an anonymous score distribution to the answer version. Include all and
   only participating students, omit names and identifiers, and use the
   course's established exam-style stem-and-leaf and summary statistics. Keep
   questions and worked solutions in the authoritative private LaTeX source
   using `Answer` environments. Build with `fh-exam-build.py`, which creates
   the explicit `_NO_Answers.pdf` and `_Answers.pdf` outputs, and visually
   inspect the complete answer PDF. Never publish the no-answers copy.
4. Verify manual posting in Canvas immediately before release. Post the
   assessment grades and any approved held feedback to the intended graded
   students, then verify the student-facing posting state. If the course uses
   a synthetic item such as **Best Test**, confirm its point value, assignment
   group, no-submission setting, and published state. Leave it ungraded until
   the underlying scores needed for its calculation exist; when they do,
   enter and verify the value defined by the syllabus policy.
5. Copy the verified `_Answers.pdf` into the matching course folder of the
   canonical `HickernellTestArchive`. Commit and push the archive first. Then
   copy that identical PDF into `assets/tests/current/`, update the course's
   pinned archive commit, and link the current copy from `pages/tests.qmd`.
   Do not advance another course's archive pin merely because the archive now
   contains this release.
6. Update the course handoff files and reconcile the authoritative
   `GitTracked/Check-In-Dashboard.md`. Remove every completed grading task for
   the released assessment under the Dashboard completion policy, preserve
   related work that remains incomplete, ensure the course's current next task
   is still represented, and update the Dashboard timestamp. Follow the
   Dashboard repository's own synchronization and commit-scope rules rather
   than silently bundling it into the course commit. Render the affected page
   and perform the public-repository confidentiality audit:
   the diff may contain only the released answer PDF, anonymous distribution,
   public links, and nonsensitive release status. It must not contain student
   data, the private source, grading files, the no-answers PDF, or unreleased
   assessment details.
7. Commit and push the affected course repository after the archive push.
   Push or verify every writable submodule involved in the release, while
   leaving read-only pinned dependencies unchanged. Do not update or push an
   unrelated course merely as part of a single-course release.
8. Wait for the course-site deployment because the next step depends on live
   links. Verify the deployment result, the Tests page, the current answer-PDF
   URL, and the archive URL. Confirm that both public PDFs return successfully
   and are byte-identical to the visually inspected release copy.
9. Draft a concise all-sections Canvas announcement stating that grades are
   posted and linking to the live Tests page. When applicable, explain how a
   **Best Test** item will implement the syllabus weighting without exposing
   any student's result. Keep the announcement unpublished for instructor
   review; Canvas may provide only a **Publish** button, in which case leave
   the completed editor open and report that the draft is not durably saved.
10. Report the Canvas posting result, live links, archive and course commit
    hashes, deployment result, validation performed, clean repository states,
    intentionally uncommitted work, and remaining actions. The usual remaining
    action is `Publish the assessment announcement` after reviewing the draft.

## Post-lecture pacing reconciliation

After an instructional meeting, reconcile the public schedule and the next
lecture plan against the Panopto recording. The exact command `Lecture update`
runs this workflow independently for both
active courses, MATH 332 and MATH 565, using each course's own repository and
workflow. `Lecture update 332` and `Lecture update 565` select only the named
active course from either course repository. The command itself authorizes
the email, Panopto, schedule, and single-occurrence calendar actions below for
each selected course. Skip duplicate work when a course is already reconciled;
complete the other course if one is blocked.

1. Check the Illinois Tech email account for the Panopto “Ready to view”
   notice. This standing workflow authorizes that read-only email check. If
   Panopto authentication is required, begin at `https://portal.iit.edu` and
   continue in the same browser session.
2. Reconcile the most recent completed instructional meeting that has not
   already been reconciled. Inspect the recording near the end of its
   substantive lecture portion, before any quiz, test, or administrative
   wrap-up. Use the captions and the visible slide, notebook, or board to
   identify the last topic actually completed and the first topic still
   needing attention; do not infer the stopping point from the planned
   schedule alone.
3. Update the completed meeting's row in `pages/schedule.qmd` to describe what
   was actually covered. Update the next instructional meeting's row with the
   continuation topic and its existing deck, notebook, or other material link.
   Keep assessment rows and coverage statements intact. Never use an
   assessment-only meeting as the continuation destination; when a quiz, test,
   or examination intervenes, carry the continuation to the next
   instructional meeting.
4. Add a concise continuation note to the next instructional MATH 565 event on
   the Illinois Tech `Calendar` calendar. Name the deck and first slide,
   section, or notebook point to resume, followed by a short record of what the
   preceding lecture completed. Edit only that occurrence of the recurring
   course event unless the instructor explicitly requests a series-wide
   change.
5. Verify the calendar account, occurrence date, event time, location, and
   saved note, then render or otherwise validate the changed schedule page.
6. Record the successful reconciliation in `notes/LECTURE-UPDATES.md`,
   including the lecture date, Panopto recording identifier or link, next
   instructional event annotated, and check date. Do not advance the ledger
   when the recording or stopping point could not be verified.
7. Leave repository changes uncommitted and unpublished until the instructor
   gives the exact `Checkpoint` command.

### Retrospective lecture audit

When the instructor requests an audit of all lectures through a stated date,
apply the same recording-evidence standard to every completed instructional
meeting in that range. Match recordings by their actual meeting dates; ignore
short duplicate or incomplete recordings when a complete recording is available.
Record missing evidence as unresolved rather than treating a planned topic or
an accepted baseline as verified coverage. Use captions to distinguish a slide
preview from substantive teaching, and link each completed row to its covered
decks. Preserve assessment-only meetings and deadline entries.

Record the historical audit in `notes/LECTURE-UPDATES.md`, explicitly
superseding an earlier accepted baseline when appropriate. Do not recreate
historical calendar notes; reconcile only the next instructional occurrence,
retaining an already verified continuation note when it is still accurate.
Update `notes/NEXT.md`, `STATUS.md`, and the MATH 565 Dashboard tasks to reflect
the verified stopping point and remaining publication work. Preserve pending
grading, Canvas publication, and instructor-review tasks until completed.

If the recording notice has not arrived, do not guess. Leave the schedule and
calendar unchanged and report that the lecture update is waiting for the
recording. If the latest course meeting was an assessment and all earlier
instructional meetings are already reconciled, report that no lecture update
is needed.

## Propagating classlib changes

Develop and review a reusable change in the course repository's `classlib`
working tree. Leave both the classlib change and the course submodule pointer
uncommitted until issuing `Checkpoint`.

During the checkpoint, use this sequence:

1. Review the validated consumer prototype, transfer it to the canonical
   HickernellAcademicLib checkout, and inspect that checkout's complete diff.
2. Validate, commit, and push the shared change from HickernellAcademicLib.
   Confirm the intended commit is available upstream before changing a
   consumer pointer.
3. Fetch and check out that exact published commit in the course's `classlib`
   submodule. Preserve unrelated local work and all other pinned dependencies;
   do not use a moving branch tip or `git submodule update --remote`.
4. Run the complete course validation, including the root website render,
   independent slide render, and assembled-site check. Review the pointer diff.
5. Commit the intended course changes and submodule pointer, then push the
   course repository through the normal Checkpoint workflow.
6. Confirm that HickernellAcademicLib and the course repository are clean and
   synchronized with their upstreams and that protected submodules remain clean.

Keep `arrive` and `depart` separate from Checkpoint. Do not run broad machine
synchronization to propagate one selected dependency. After successful
publication, remind Fred to run `depart` in Warp before leaving the machine,
as required by the global Checkpoint workflow.

## Prerequisites

Install:

- Git
- Quarto
- Conda for the standard `qmcpy` Python environment and Jupyter kernel
- R with `knitr`, `rmarkdown`, and `reticulate`

Install the required R packages when they are not already available:

```r
install.packages(c("knitr", "rmarkdown", "reticulate"))
```

## Fresh clone and Python environment

If the `qmcpy` environment does not already exist, create it once with Python
3.11 or later:

```bash
conda create --name qmcpy "python>=3.11"
```

Then install the course dependencies and register that environment as the
`qmcpy` kernel:

```bash
git clone --recurse-submodules https://github.com/fjhickernell/MATH565Fall2026.git
cd MATH565Fall2026
git submodule update --init --recursive
conda activate qmcpy
python -m pip install -e classlib
python -m pip install -e "qmcpy/.[class]"
python -m pip install -r requirements.txt
python -m ipykernel install --user --name qmcpy --display-name "qmcpy"
```

Copy `.Renviron.example` to `.Renviron` and adjust the Python path when the
local `qmcpy` environment is not in the default location.

## Course-wide simulation notation

Use the following default data flow in new or substantially revised course
notebooks, slides, and related explanations:

\[
\boldsymbol U \sim \operatorname{Unif}([0,1]^d), \qquad
\boldsymbol X = \boldsymbol T(\boldsymbol U), \qquad
Y = f(\boldsymbol X).
\]

- Write the uniform and normal distribution names as `\operatorname{Unif}`
  and `\operatorname{Norm}` in notebooks, matching the slides' `\Unif` and
  `\Norm` macros. Do not use calligraphic U or N for these distributions.
- Use \(n\) for sample size consistently in explanations, code, and plot
  labels. Give distribution parameters such as a binomial trial count
  distinct descriptive names when needed to avoid a collision.
- Use the vector `\vU` in course source for the underlying uniform random
  input, whether its points are IID or low discrepancy. In a one-dimensional
  example, a scalar \(U\) is acceptable when the dimension matters
  pedagogically.
- Use `\vX` for the target sample obtained after a quantile transformation, transport
  map, stochastic-process construction, or other transformation of the
  uniform input. State the transport \(\boldsymbol T\) when students first need it.
- Use \(Y=f(\boldsymbol X)\) for the output of an integrand, option payoff,
  simulator, or other potentially complicated black box. Use
  \(\boldsymbol Y=f(\boldsymbol X)\) only when the output is genuinely
  vector-valued.
- Use \(\boldsymbol Z\sim\varrho_{\mathrm{prop}}\) for a proposal or base/source
  draw and \(\boldsymbol X\sim\varrho_{\mathrm{tar}}\) for a target draw.
  A proposal may itself be uniform. Show
  \(\boldsymbol Z=\boldsymbol S(\boldsymbol U)\) only when the uniform-input
  construction matters; do not add it merely to complete a diagram.
- Vector-valued maps are bold (`\vS`, `\vT`, or `\vA`);
  scalar maps remain unbold. Use \(\boldsymbol T\) for a general change of
  variables with correction weight \(w_T\). Exact transport is the special
  case that sends the stated source distribution to the specified target,
  giving \(w_T=1\) on the proposal support. Use \(\boldsymbol A\) for an
  antithetic map.
- Keep the original output \(Y=f(\boldsymbol X)\) distinct from an alternative
  contribution \(\widetilde Y=g(\boldsymbol Z)\) with the same mean
  \(\mu=\mathbb E(Y)=\mathbb E(\widetilde Y)\). Controls naturally use
  \(g(\boldsymbol X)\); conditioning may use a subvector or an auxiliary
  variable. Equal means do not imply equal output distributions. Exact transport
  preserves the output distribution and IID variance; its choice can still
  affect the composed integrand and low discrepancy performance.
- Use \(h\) for a scalar integrand on the uniform-input cube, such as
  \(h_g=g\circ\boldsymbol S\). Variation and scrambling-smoothness statements
  concern that composed cube integrand. Deterministic nodes are
  \(\boldsymbol u_i\); random uniform-design points are \(\boldsymbol U_i\).
  Fixed-stratum points need not be individually uniform on the whole cube.
- Use \(V\) for a decision uniform or a locally defined conditioning variable,
  \(I\) for an acceptance indicator, \(w\) for a weight function, and
  \(W=w(\boldsymbol Z)\) for its random value. Keep these roles distinct.
- Use \(\varrho\) for probability masses and densities, whether normalized or
  unnormalized; reserve \(\rho\) for correlation. State normalization explicitly.
  When both forms appear together, distinguish them with a tilde, for example
  \(\varrho_{\mathrm{tar}}=\widetilde\varrho_{\mathrm{tar}}/C_{\mathrm{tar}}\),
  where \(C_{\mathrm{tar}}\) is the integral of the unnormalized form.
  Self-normalized IS is a ratio estimator, generally biased at finite sample
  size; keep it distinct from fixed equal-mean IID contribution averages.
  MCMC proposals have the conditional law
  \(\boldsymbol Z_i\mid\boldsymbol X_i\sim
  \varrho_{\mathrm{prop}}(\cdot\mid\boldsymbol X_i)\); target marginal laws
  hold at stationarity, not automatically from an arbitrary start.
- Use target-space nodes \(\boldsymbol x_i\) for discrepancy and quadrature,
  \(F_{\mathrm{tar}}\) for the target, and \(F,G\) for arbitrary distribution
  comparisons. Nodes need not already represent the target accurately.
- Distinguish application state from target sampling: queue event states are
  \(\boldsymbol Q_i\), full durations are \(D_k^{\mathrm{arr}}\) and
  \(D_j^{\mathrm{srv}}\), and customer time in the system is \(\tau_j\).
  Observed data are distinct from Monte Carlo outputs; posterior parameter
  draws are identified with target samples before defining output summaries.

Keep this notation consistent across the mathematical explanation, Python
variables, plots, captions, and links between decks and notebooks. Apply it
as materials are created or substantially revised. An instructor-authorized
notation review also applies these conventions to previously taught material.
Preserve numerical algorithms and align mathematical plot labels and saved figures.

## Variable accents in notebooks and slides

Use `\widehat{...}` for hats and `\overline{...}` for bars over variables,
rather than narrow `\hat` or `\bar` accents. The existing shared bar macros
already use `\overline`; retain them when their meaning matches. Keep sample
indices outside the accent unless the entire indexed expression is averaged.
Before editing a notebook, name it to the instructor so an open copy can be
reloaded afterward. Preserve existing edits and saved outputs when changing
only Markdown notation.

## Deck 03 notebook dependencies

`QueueSimulation.ipynb` uses SimPy >=4.1.2 in addition to the standard course
runtime. It is recorded in the course `requirements.txt`; install it with
`python -m pip install -r requirements.txt` in the `qmcpy` environment.
The notebook's Colab setup uses the same minimum version; 4.1.2 is the validated version.
Publish `notebooks/queue_examples.py` with the notebook. Validate its process
and accounting code with
`python -m unittest discover -s tests -p 'test_queue_examples.py'`.

`BayesianMCMC.ipynb` uses the course's transparent Metropolis and tempering
implementations with ArviZ diagnostics. The PyMC quickstart is an optional
external supplement, not a required package or unfinished prerequisite for
Deck 03. A course-owned PyMC/NUTS extension requires a distinct teaching purpose.

## Notebook sampling libraries

Use QMCPy for IID and low discrepancy sampling, probability-measure
transformations, Brownian paths, and supported integration and financial-option
examples in MATH 565 notebooks. Prefer `IIDStdUniform`, `DigitalNetB2`,
`Gaussian`, `BrownianMotion`, `CustomFun`, and `FinancialOption` as appropriate.
Use explicit model settings to preserve the intended payoff, monitoring dates,
and averaging convention when replacing an implementation.
SciPy remains appropriate for analytic densities and distribution functions,
quadrature reference values, optimization, and other supporting calculations
without a suitable QMCPy interface. A deliberate direct inverse-CDF example
may expose its formula for teaching; routine simulation should use QMCPy.

## Beam MLMC companion

`notebooks/performance/MultilevelBeam.ipynb` imports the course-owned
`notebooks/beam_mlmc.py` helper. Publish that helper with the notebook. Validate
the beam model and QMCPy adapter with the `qmcpy` environment using
`python -m unittest discover -s tests -p 'test_beam_mlmc.py'`, then execute the
complete notebook and inspect its figures. The classroom model needs no Docker
container, model server, or additional dependencies.
Keep the region count and material bounds consistent between the simulation,
QMCPy adapter, and analytic reference functions when changing the problem.

## CPU/GPU demonstration

`notebooks/performance/GPU_MonteCarlo_Demo.ipynb` is the Deck 05 hardware
comparison. Its optional PyTorch dependency is in `requirements-gpu.txt`;
install it into the course environment with
`python -m pip install -r requirements-gpu.txt`. Without PyTorch, the NumPy
comparisons still run. MPS or CUDA rows appear only when that GPU backend
is available; CPU execution must never be labeled as GPU execution.

For this hardware benchmark only, use native NumPy/PyTorch generators
rather than routing sampling through QMCPy. Generation, evaluation, and
reduction are included in the backend timing. Use bounded sample and center
batches, GPU synchronization, untimed warmup, explicit seeds, and a PyTorch
CPU float32 baseline. Timing and empirical-error results describe the machine
that ran the notebook; rerun on the presentation machine before class.

The extended classroom defaults take roughly one minute on Mini, with small cases for
overhead and larger cases for throughput. Read separate generation/evaluation
timings and the fixed-total batch-size sweep before attributing a performance
gap to hardware or a framework. Report speedup against explicit CPU64 and
CPU32 baselines for both sample count and number of expectations, label each
summary with the machine, processor, and reported GPU core count, and provide
declarative, run-specific interpretations rather than discussion questions.
Share inputs only for evaluation-only diagnostics;
complete-run and generation-only timings use native backend generators.
MPS is the Apple GPU backend; do not equate
CUDA unavailability with unavailable GPU execution. Reload an externally
revised notebook before Run All; after a kernel restart include its first
setup cell so imports and the runtime timer are initialized.

## Notebook execution timing

Every course notebook must set
`NOTEBOOK_START_TIME = time.perf_counter()` in its initial setup cell, before
Colab detection and setup, and keep a final code cell with the ID
`notebook-runtime` that reports `Total execution time for this notebook is …
min … sec.` The runtime cell must remain the notebook's last cell. Validate the
complete run and its timing output with the `qmcpy` kernel before publication;
separate clean-Colab execution is not a publication prerequisite. The instructor
accepts the established Colab setup based on successful use across many
notebooks; investigate and fix Colab problems when they arise. Keep local
execution validation and record instructor content review separately from
publication.

## Preview and render

Preview the website with:

```bash
quarto preview
```

Build the complete local output with:

```bash
quarto render
(cd slides && quarto render)
rm -rf _site/slides
mkdir -p _site/slides
rsync -a --delete slides/_site/ _site/slides/
```

The GitHub Actions workflow performs these steps and publishes the result on
every push to `main`. Do not commit `_site/` or other rendered output.

The workflow explicitly requests a GitHub Pages build after pushing the rendered
files to `gh-pages`: a push made with `GITHUB_TOKEN` does not trigger that build
automatically. Publishing to the branch and deploying the public website are
separate stages. When live verification is required, confirm that the latest
Pages build is successful at the current `gh-pages` commit and check the actual
public page; a green rendering/publishing run alone does not establish that the
website has updated.

For Schedule changes, follow the shared
[webpage style guide](classlib/docs/webpage-style.md)
guidance. Inspect every monthly table, including sparse future rows; check
column balance, wrapping, clipping, and assessment coverage formatting.

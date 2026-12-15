# Next task

## Immediate next work — final grading and project follow-up

The [Tests page](https://fjhickernell.github.io/MATH565Fall2026/pages/tests.html)
links to the in-class final solutions and anonymous score distribution. The
same answer PDF is in the canonical test archive.

Submit and verify final grades in Banner. The official deadline is Wednesday,
December 16 at noon CST.

Check for any outstanding follow-up from the
[November 23–24 presentations](https://iit.instructure.com/courses/25777/discussion_topics/110202).

## Project Presentation grades — posted December 7

Canvas confirmed all Project Presentation grades were posted. Fred's
[Project grades are posted announcement](https://iit.instructure.com/courses/25777/discussion_topics/111956)
was published to **All Sections** on **December 7, 2026, at 8:14 PM CST**.
The saved announcement text and audience were verified.

## Class schedule announcement — published November 17

Fred published [Upcoming Class Schedule](https://iit.instructure.com/courses/25777/discussion_topics/110652)
to **All Sections** on **November 17, 2026, 7:31 PM CST**. The saved body and
audience are verified: November 19 has no lecture, with classroom availability
for project/course questions; November 24 has no regular class meeting, with
project presentations scheduled for that week; December 1 and 3 are review.
The [HTML reference](drafts/2026-11-17-class-schedule-announcement.html)
preserves Fred's final text. Do not repost. The completed notification task
was removed from the Dashboard; Q&A preparation and grading remain open.
Matching Academic reminder state remains unverified under the retained access
restrictions; no reminder was changed.

## Selected Topics practice questions — released November 24

The [Tests page](https://fjhickernell.github.io/MATH565Fall2026/pages/tests.html)
links to the [practice handout](https://fjhickernell.github.io/MATH565Fall2026/assets/tests/practice/selected-topics-practice.pdf).
The live download matched the reviewed student copy. Canvas posted
[Selected Topics practice questions are available](https://iit.instructure.com/courses/25777/discussion_topics/111135)
to **All Sections** on **November 24 at 9:13 AM CST**, fulfilling the
[November 12 announcement](https://iit.instructure.com/courses/25777/discussion_topics/110260).
The [announcement reference](drafts/2026-11-24-selected-topics-practice-available.html)
preserves the posted text.

On **December 4**, the revised [Question 7](../assets/tests/practice/selected-topics-practice.pdf#page=3)
went live. The Asian call example shows how the fine and coarse Brownian steps
determine the stock prices and payoffs. The deployed PDF matched the reviewed
student copy. Canvas posted [Review Question 7 clarified](https://iit.instructure.com/courses/25777/discussion_topics/111765)
to **All Sections** at **9:56 AM CST**, with the handout link and the Brownian
bridge explanation promised in the [December 3 review](LECTURE-UPDATES.md).
The [December 1 audit](DECK-AUDIT.md#december-1-2026--all-five-fall-2026-decks)
records the corrected examples, notebook results and presentation checks.

## Syllabus revision — reviewer draft started November 17

Proposed title: **MATH 565: Monte Carlo Methods**. Art Owen is the primary
text; Glasserman is the reference. Reviewers are **Igor Cialenco, Yuhan Ding,
and Fred J. Hickernell**; review remains open.

The private Word draft is `MATH565-Syllabus-Revision-2026-11-17.docx`, beside
`Syllabus Math 565 rev 2016 Sep.doc` in OneDrive's
`Class Work/MATH 565 MC Methods Finance/MATH 565 Promotion` folder. It follows
the 2016 format, naming sampling and variance-reduction methods and listing
selected topics separately. Objective iv names modern software environments.
The proposed hours are 5/6/8/9/12 (40 total), and the primary text has a
clickable link to Art Owen's book. Brief review notes are in the separate
`MATH565-Syllabus-Revision-Handoff-2026-11-17.docx` in that folder.

Fred confirms sending **MATH 565 syllabus revision - comments welcome** to
Yuhan and Igor with the revised Word syllabus attached on **November 17**.
Await their comments; Fred will circle back at the end of the semester.

Next: incorporate reviewer feedback, review prerequisites and contact-hour
accounting, and refresh selected topics against the completed Fall 2026 lecture
record. Planned return to the revision is **December 15**, with completion due
**December 31, 2026**. The separate handoff records the provisional hours and
coverage. Syllabus approval remains open.

## November 16 seminar invitation — published November 14

The [Canvas announcement](https://iit.instructure.com/courses/25777/discussion_topics/110398)
is published to **All Sections**, November 14 at **2:08 PM CST**. It invites
students to Fred’s Applied Mathematics and Statistics Seminar, *Sampling More
Strategically But Just as Flexibly as IID*, November 16, **1:50–2:50 PM CST,
RE 104**, with a short research summary and the official full-abstract link.
The posted body, link and saved audience are verified; the
[HTML reference](drafts/2026-11-16-seminar-announcement.html) preserves the text.
Do not repost. No seminar-announcement task remained in the Dashboard;
lecture preparation, grading and talk preparation remain open.

## UM-Bridge workshop announcement — published

Canvas lists the [UM-Bridge workshop announcement](https://iit.instructure.com/courses/25777/discussion_topics/110259)
as posted to All Sections on November 12 at 7:47 AM CST. The
[local HTML reference](drafts/2026-12-07-um-bridge-workshop-announcement.html)
preserves the prepared text; do not repost.

## Ready for instructor walkthrough

The visible SGD continuation "When component gradients agree" now explains
exact agreement with GD and small sampling noise from similar gradients.
The following noise example distinguishes equal loss values from gradient
agreement; the fuller presenter notes remain available.

Each of Deck 05's four topic openers now states its main idea before the
outline: concurrent sample evaluation, cheap/coupled multilevel contributions,
sampled optimization updates, and simulation-guided tree search. The idea
paragraphs reserve the upper-right marker area; the SGD opener retains its
path picture without an extra top offset.
Keep these topic sentences unless bullets make a long explanation easier
to scan. The MLMC wording now places high dimensionality on the random
input, and coupling on the fine/coarse outputs within a correction. The
goal is small variance of their difference; the covariance identity and
correct-marginal requirement are in notes. Small output variance alone
does not establish QMC/RQMC efficiency.

The requested [GD and SGD compared](../slides/05-selected-topics.qmd#gd-and-sgd-compared)
summary is complete, after the fixed-dataset accuracy example and
before Beyond SGD. Its seven rows contrast direction, per-update and total
work at the same accuracy, persistent fixed-batch noise, learning rates and
monitoring. The learning-rate row describes expanding/backtracking with
full loss for GD, and short pilots followed by fixed/decaying schedules for
SGD; it replaces the fixed-learning-rate behavior row. The notes distinguish
this practical guidance from the notebook's curvature-based GD and declared
SGD rates. The feature column is 20%, leaving 40% for each method.
Separate update counts K_GD/K_SGD and additional work C_GD/C_SGD
keep the full comparison explicit. The toy's exact gradient MSE 10/b remains
in the notes, along with convergence and gradient-versus-update-noise details.
The slide and outline link pass 1600×1000 and 1280×800 review.
The opening optimization slide now distinguishes gradient direction,
curvature, conditioning and cost. Its sampling question concerns a cheaper
gradient estimate for the same objective; it does not imply that sampling
fixes conditioning. The revised opening renders and passes visible review.
Monitoring work now counts diagnostic checks on s observations separately
from full checks on N: O(m[Kb+J_s s+J_N N]), with their frequencies explained.
The implementation and local review for
[Issue #6](https://github.com/fjhickernell/MATH565Fall2026/issues/6) are complete;
this checkpoint includes its closeout. Remote deployment of the new refinements
remains to be verified after publication.

The restored banana geometry, b=10 toy pictures and MCTS companion are ready
for Fred's walkthrough. Independent final checks confirm matching SGD paths
and consistent MCTS selection/expansion/backup counts. These refinements
preserve notebook code and current outputs. The MCTS opener has an unlabeled search tree in
its right column, beside the section outline; the labeled route explanation
follows on the next slide. The prior checkpoint `c3feafc` publishing workflow
succeeded, and its MCTS slides and notebook listing are verified live.
The new use-cases slide follows the airport example: AlphaGo/AlphaZero,
UCT's sailing experiment and AlphaTensor, with primary references and a
brief distinction between learned policies, learned values and rollouts.
Two further slides now explain the synthetic travel-time inputs and
deterministic game search with an opponent's replies. North's first segment
is 10 minutes with probability .65 or 36 with probability .35; those are
declared teaching parameters, not measured traffic. The notebook prose
matches; its ten code cells and current outputs are preserved. Keep random
search choices distinct from random simulated traffic, and opponent choices
distinct from chance outcomes. The game fragment is a toy, not a chess position.
The iteration table occupies 78% of the content width, with 20% for step
names and 80% for concise descriptions. It explicitly runs all phases in
order per simulation, skipping expansion/completion for a complete plan
while still sampling traffic and backing up the return.
The UCT slide now defines s as the current partial plan and a as a next
road choice, and states the untried-choice/maximum-score rule explicitly.
Selection repeats at each child until expansion or a complete plan.
MCTS retains three primary headings (decision problem, one search iteration,
final recommendation); the worked-tree sequence adds continuation slides.
The opener lists only those three main headings. Returns and visit statistics
follow the traffic model before the game and application comparisons. All
prior slide anchors remain intact. The clarity audit adds visible definitions for D=80 minutes,
W/N and their choice-indexed versions, Qbar, s/a and c; the notebook also
defines H, j, a_j and the recommended itinerary before using them.
Regular SGD and MCTS slides and their openers have navigation markers;
SGD uses the existing Stochastic Optimization tree label. The large-data
example highlights both Stochastic Optimization and Estimation. Continuations
remain marker-free under the established course convention. Preview from
the assembled `_site/slides/` so shared artwork paths resolve.
The revised comparison, MCTS opener and use-cases slide pass 1600×1000
and 1280×800 visual review; internal links and local asset paths in the
rendered deck resolve. These additions are included in this checkpoint.
Reload an open SGD notebook from disk before running it; the MCTS companion
is `notebooks/applications/MonteCarloTreeSearch.ipynb`.

## November 17 lecture closeout and November 19 optional Q&A

Selected Topics concluded on November 17 with the travel-time MCTS walkthrough,
backup, and final route recommendation. The companion notebook was left for
independent exploration. Project presentation and observer guidance followed.
The schedule records optional project and course questions on November 19 in
PH 109. The single Illinois Tech Calendar occurrence is verified in Apple
Calendar and Fantastical. Project presentations follow November 23–24 and
course review resumes after Thanksgiving. See the
[lecture ledger](LECTURE-UPDATES.md#november-17-recording-evidence).

The SGD opener and detailed toy-objective picture now use mini-batches
of ten and start at (-3.2,1.0), so the initial GD direction does not point
toward the minimizer. Keep that start throughout the notebook's quadratic
path, equal-work and noise-floor comparisons. Single-observation SGD remains
in the batch/noise comparisons. Two restored Rosenbrock slides show the
banana valley, GD versus BFGS and actual late GD zigzags; keep these concrete
curvature/conditioning illustrations in the main lecture.

The November 17 clarity audit moves “Where MCTS is used” directly after the
first substantive MCTS slide. The UCT formula has a bullet glossary for
s, a, N(s), N(s,a), W(s,a), Qbar and c. Iteration 3's notes contrast
parent A at 2/2 with child A–0 at 1/1. The rollout explanation covers
selective storage, bookkeeping costs and retained return statistics.
Use **MCTS iteration** for one four-phase cycle, **search run** for the whole
budget, and **rollout** for the temporary continuation. The numbered slide
titles, SVG accessibility titles and generator use that vocabulary; existing
public anchors remain available. Captions use W(s)/N(s) for the named node,
with more space below rollout nodes; UCT uses the same child counts indexed
by the parent/action pair. Iterations 3–10 now show all 12 scored decisions
in combined Child / W(s,a) / N(s,a) / UCT tables. Parent visit totals appear
above each table; deeper choices A–0/A–1 or B–0/B–1 appear in the same table.
The UCT formula appears above each table, with c=1 substituted. The first
score column states “c=1 for this example”; the repeated parameter/color/tie
legend is removed. Gold identifies the selected score per
parent; ties use action 0. Separate “Select …” statements were removed.
The tables carry the per-child W and N values without duplicate bullets;
parent visit totals remain above them. Iterations 1–2 explicitly bypass UCT while
an action remains untried. All changed panels pass both lecture-size checks.
This audit is included in the November 17 checkpoint; instructor walkthrough
and lecture coverage remain separate. Remote deployment/live verification
remain pending.

The November 18 walkthrough uses one slide per iteration, with one tree
showing the full stored state, the temporary rollout and the backup updates.
Scored slides use 52%/44% diagram/text columns with a 4% gutter. Iterations
1–2 use 64%/32%. Prior anchors for split phases open the combined slides.

The One tree-search iteration slide explicitly says to keep the selected
path and any newly expanded node, discard the rollout suffix, and retain
its return in the counters. Keep the complete-route special case in presenter
notes only; Fred requested the essential four-step rule on the visible
slide. Select follows highest-scoring stored choices only while every action at
the current node has been tried; stop at a node with an untried action or a
complete plan. Backup updates only the selected stored nodes and the one new node.
Keep “Back up” as the phase label in the example, with updating counters and
discarding the rollout suffix stated as its two parts.
Every iteration restarts at Start. At a node with untried actions, stop
selection and store exactly one new child; the remaining rollout suffix is
sampled and discarded, with its return retained in the stored-path counters.
New nodes are green, rollout-only edges/nodes dashed, and selected/updated
stored paths gold. Keep this distinction visible even for failed trips.
UCT is defined visibly as Upper Confidence Bounds applied to Trees;
keep the Hoeffding/UCB1 probability-bound explanation and UCT theorem
assumptions in presenter notes. The illustrative
c=1 is not a confidence level. UCT score ties favor action 0, and untried action choices are
declared separately (iteration 10 chooses untried action 1 at B–0).
Counts and trip times are illustrative, separate from the notebook model.
Iteration 10 explicitly stores B–0–1, which iteration 7 sampled temporarily.
The earlier return is already in the stored ancestor counts. The new node
starts its own counters in iteration 10. At budget exhaustion, UCT would
select B for another trial, while the most-visited-child convention starts
with A (6 visits versus 4). The four-choice table applies visits, average
return, then action order, with action 0 filling an unstored remainder.
It shows why the convention recommends A–0–0–0 after its one late trip.
Regenerate the initial tree and ten iteration SVGs with
`tools/generate_mcts_walkthrough.py` in qmcpy. The generator checks UCT
choices, single-node expansions and final counts. The November 18 revision
passed arithmetic, layout and legacy-link checks locally. Verify the live
walkthrough and route table once GitHub Pages deploys this checkpoint.

The Applications notebook uses 96 complete plans, an 80-minute
deadline, 4,096 simulations and 20 retained seeds. Exact probabilities are
benchmarks only. Section 6 now defines uniform allocation as balanced cycles
through all routes and keeps the full budget curves. Matched-scale paired
plots and labeled win/gap/time summaries compare 512 and 4,096 simulations,
declared before running. MCTS wins 17/20 at 512 (uniform 3/20, no ties);
at 4,096 uniform wins 11/20, MCTS 8/20 and one ties. Cumulative checkpoint
timings exclude IID generation and exact evaluation and include search
overhead. The guide below the figures explains exact recommendation quality,
medians/middle-50% bands, paired-run coordinates and the diagonal. The full
qmcpy run and invariants pass with saved outputs; both new figures are
visually checked. The search and recommendation rules are unchanged.
Do not claim universal MCTS superiority. The November 12 lecture
previewed the route/game trees and four search phases. Review the remaining
model, statistics, UCT, backup and notebook details with Fred before teaching
them; their coverage has not been established.

The November 12 classroom notebook walkthrough covered the logistic model,
penalty and gradient in Part 5, then Part 6's **one fixed dataset and several
accuracy targets**, including work/time comparisons, declared rates and
monitoring. The main SGD teaching sequence is complete; the unresolved
signal/noise correction and optional Parts 3–4 remain follow-ups below.
The matching slides derive the Bernoulli likelihood, negative logarithm,
logistic data loss, regularization and gradient. Selected Topics now has 28
instructional SGD slides plus the opener; the four cumulative challenge
and response tables and existing anchors remain intact.

Part 6 generates one N=262,144, m=20, lambda=0.02 dataset once. Every method
uses those observations and the same zero start. Five SGD streams assess
update variability; GD repeats assess timing. Predeclared gaps are .01,
.001, .0001, .00001 and .000001. **Beats means reaching the same useful
accuracy with less gradient work or measured time**, rather than having the
smallest final loss. At .001, saved median contributions are 524,288 for GD,
15,360 for fixed mini-batches and 17,408 for decay; saved median update times
on M3 are about 10.3 ms for GD, 1.5 ms for fixed mini-batches and 2.0 ms for decay. At .0001,
decay uses fewer contributions than GD but is slower; only GD reaches .000001 within eight passes. All
success counts remain visible. The smaller N=16,384, b=64, twelve-pass
experiment is explicitly optional Part 7, a different problem. The main
classroom route needs only Parts 5–6 for the accuracy-dependent comparison.

Parts 3–4 use exactly the same m=2, N=1,000 quadratic: 250 repetitions of
each integer center (+/-1,+/-1), A=[[2,1],[1,2]], common start and 45,000
component-gradient budget. First compare full GD and b=1,10,100 at the
**same fixed rate .5**. Then hold b=10 and compare .5, .1 and decay from .5.
The path picture displays the first 60 of 4,500 b=10 moves, or 600
contributions; all updates appear in the realized-error versus component-work
comparison, alongside the b=1 and b=100 runs. Exact
two-direction moment recurrences and 256 repeated runs show RMSE separately. The fixed-rate
MSE floor is 10/(3b) at .5, versus about .229102/b at .1. The quadratic is
reducible and illustrates noise rather than a practical speed advantage.

The opening is Part 0. Part 2 has one row per condition number and explicitly
explains dimension-independent contraction/iteration bounds versus
per-update work. All displayed tables omit automatic row indices and retain
meaningful run/seed data. Shared guidance is published in
HickernellAcademicLib as `1fb8d7b` and intentionally adopted only by 565.
The local shared-library propagation workflow now matches the global
Checkpoint rule, keeping broad arrive/depart synchronization separate.

Every logistic optimizer still stops at its work budget. Target attainment
is retrospective and includes the numerical reference's residual-gradient
bound. Fixed-rate SGD can later leave a target region. Update time, curvature
setup, subset selection/checks, reference solving, full-loss benchmarking and
endpoint certification remain separate; a phase-time sum does not implement
an online accuracy-based stop.

November 12 validation: the complete SGD notebook passes all 14 code cells
and 11 figures; the affected path, error and noise-floor figures were inspected.
The larger-data logistic work and accuracy results are preserved; saved
timings were refreshed on M3 and the matching slide notes updated. The MCTS
notebook passes all ten code cells and four inspected figures; alternate
depth/budget and fractional-deadline checks pass. Reload the open SGD
notebook from disk before Run All. Instructor content review remains open.
The complete website and all five decks render; changed layouts were checked
at classroom and ordinary browser sizes, and the notebook listing at desktop
and phone widths. All 384 local links/assets and 235 anchors on the changed
pages pass. These changes are in `c3feafc`; its publishing workflow succeeded
and the live MCTS slides and notebook listing are verified. The new comparison
summary, monitoring-cost refinements, MCTS opener and use-cases slide, and
alt-text correction are included in this checkpoint; their remote deployment
remains to be verified.

[Issue #5 — Demonstrate SGD reaching useful accuracy with less component work](https://github.com/fjhickernell/MATH565Fall2026/issues/5)
was closed at Fred's direction on November 12 after verification of the
larger-data comparison in `d4b71bf`; broader instructor review remains open.
Issue #2 remains open. Issues #3 (Keister
prose) and #4 (November 3 cleanup) are closed at Fred's direction. The Keister
correction changes explanation only, preserving every code cell and output.

## Project scheduling — final live assignments saved November 11

Fred approved the private draft and authorized applying its missing presenter
and observer assignments. The live workbook now contains the approved additions,
with every pre-existing signup preserved. A fresh saved-workbook export passes
the private roster audit: all 20 students included under the instructor's
enrollment instructions have one presentation and two distinct observations.

The student-facing workbook contains no amber assignment highlights or private
review table. Its body text is uniformly Carlito 14 pt, including the previously
smaller project titles; row heights fit the text. The title and instructions
identify final assignments. Rechecked permissions retain 21 student `Can view`
entries, instructor Owner, and no group access or sharing links. Excel is left
showing the synchronized live workbook. Detailed additions, source/final
snapshots, audit, enrollment checks and remaining topic exceptions stay in
private OneDrive. Canvas membership was checked directly; preserve the
instructor's enrollment instructions when interpreting that evidence.

The Project and Schedule pages now identify final assignments, a view-only
workbook and instructor-managed corrections, preserving the existing scheduling
anchor. The complete website and all five decks render; 1,379 local links/assets
and 469 anchors pass. Both changed pages pass desktop/phone layout checks.

Fred published [Final project presentation and observation schedule](https://iit.instructure.com/courses/25777/discussion_topics/110202)
to **All Sections** on **November 11 at 12:33 PM CST**. The posted three
paragraphs, audience and both course-page links are verified. The
[HTML reference](drafts/2026-11-11-final-project-schedule-announcement.html)
preserves the published text. Do not repost. Remaining individual topic,
accommodation and enrollment follow-ups are on the private Dashboard.

## November 12 teaching and November 17 continuation

The [November 12 recording](https://iit.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=f3b3b921-e222-43e1-9dc6-b500012cc9e6)
confirms the optimization/SGD recap, similar component gradients, and a
substantive [Stochastic Gradient Descent notebook](../notebooks/performance/StochasticGradientDescent.ipynb)
Parts 5–6 walkthrough. Logistic probabilities, likelihood-based loss, the
separate penalty and gradient, useful-accuracy work/time comparisons, declared
learning rates and monitoring costs were discussed. The notebook was run in
class; its eight-pass budget and retrospective target assessment were stated.
The GD/SGD comparison and brief Beyond SGD perspective closed the main sequence.
The toy path was discussed, but detailed Parts 3–4 calculations and the
signal/noise subtraction question were not resolved.

MCTS route/game-tree motivation and the four search phases were introduced
only as a high-level preview. Detailed traffic modeling, returns and visit
statistics, numerical UCT and worked backup followed on November 17. The
MCTS companion notebook was left for independent exploration.
The November 12 lecture reconciliation is complete. On November 16 the
November 17 continuation was saved with Only This Event, reopened in Apple
Calendar and independently read back in full in Fantastical, resolving the
earlier synchronization gap. The verified occurrence remains Illinois Tech
Fred → Calendar, PH 109, 10:00–11:15 AM CST. Its note names the planned Deck 05 MCTS
pickup and distinguishes November 12's completed SGD/logistic notebook
work from the MCTS preview. No other planning note was present; only this
occurrence's notes changed. Reuse the recording evidence rather than repeat
the lecture audit.

### Condensed SGD teaching sequence — November 11

The SGD section was condensed from 50 to 21 instructional slides; the new
larger-data comparison adds one continuation and the logistic-loss derivation adds two,
for 24 plus the section opener.
Keep all four cumulative challenge-and-response tables.
The main story is method cost → many cheap sampled moves → noise near the
solution → periodic monitoring → an explicitly chosen stopping tolerance.
Detailed contraction proofs, expected-descent algebra, signal/noise correction
and scalar noise-floor calculations are in presenter notes or optional
notebook Parts 1–4. The fully regularized logistic example, implemented rates,
Jordan perspective and Parts 5–6 demonstration remain in the main sequence.

Notation is consistent: `g_k` is the full gradient, `G_k` its sampled estimate,
and `\widetilde{\boldsymbol g}_{\boldsymbol\theta}(u)` the selected-observation
gradient integrand. Repeat compact reminders, particularly at stopping.
The full gradient can vanish while individual component gradients remain
nonzero. Choose a full-gradient norm tolerance; a sampled check needs justified
uncertainty as well as a small norm. The strong-convexity loss-gap calibration
and statistical-check details are in notes, rather than additional main slides.
Existing slide anchors are retained at the corresponding combined slides.
The detailed path plot now uses m=2 and N=1,000, comparing 45 GD moves and
45,000 single-observation SGD moves at 45,000 component-gradient contributions
each. Integer centers and A make the exact component variance 10; the variance
tables use b=1,10,100 on the same dataset.

Both affected decks render with the `qmcpy` kernel. The complete condensed
sequence passes visual review at 1600×1000, with key slides rechecked at
1280×800; all four cumulative tables fit. The glossary Hessian link opens
its combined slide correctly. All 224 local slide-anchor links checked pass;
the unchanged shared Policies-page link is outside standalone deck output.
Source punctuation/emphasis checks, anchor-preservation checks and
`git diff --check` pass; no console warnings/errors were reported.

Review the shortened sequence with Fred before class. The notebook now matches
the revised slides: `PARAMETER_DIM` controls m and `DIAGNOSTIC_SIZE` controls s
(default 1,024); the same random diagnostic subset is reused across checkpoints
and methods. Update, sampled-loss monitoring, full-loss benchmarking and final
full-gradient checking have separate timers, with curvature setup also timed.
All runs still stop at equal component-work budgets. An endpoint full-gradient
check reports whether the lambda-strong-convexity loss-gap target is certified;
it is not an online stopping implementation. Notebook Part 3 now uses 45 GD
and 45,000 SGD moves for equal work, with a common fixed rate 0.5 and a separate
b=10 rate comparison. Parts 1–4 remain optional supporting detail.

The earlier 12-code-cell comparison executed successfully with `qmcpy`,
preserving its experiment and the final runtime cell. Its seven figures were
reviewed, including the diagnostic-loss plot. A separate complete run with
m=2, N=4096, s=256 and b=30 validates a partial final batch without replacing
default outputs. In that original smaller-problem run, full GD was fastest
and the only method to pass the final gradient-norm certificate at epsilon=1e-4; a failed certificate
alone does not establish that the objective gap exceeds that target.
The notebook remains in Performance, with an Applications cross-link to the
logistic example. The revised slides and notebook page render, and the page
passes desktop/390-pixel visual review. These changes are included in this
Checkpoint; remote CI/deployment must be checked separately. Reload an open notebook before Run All.

### Follow-ups from November 10

- Clarify why $\|\boldsymbol G_k\|^2-S_k^2/b$ subtracts the noise contribution
  to estimate squared full-gradient signal, and why a realized estimate can
  be negative. This question was raised November 10 and remained unresolved
  in the November 12 recording.
- The original scalar recurrence, noise-floor and target-floor examples, and the
  then-four-component quadratic walkthrough were not substantively developed.
  The current replacement uses 1,000 observations of those four center types.
  The current noise-floor replacement uses the same m=2 quadratic as Part 3; no
  detailed notebook Parts 3–4 walkthrough is verified through November 12.
  The toy path discussion does not establish coverage of those calculations.
- The coordinate-contraction and best-constant-rate proofs were left for
  self-study. General instructor content review remains open.

## Thanksgiving invitation — published November 10

[Please join me for Thanksgiving lunch and prayer — November 19](https://iit.instructure.com/courses/25777/discussion_topics/110139)
was published to **All Sections** on **November 10 at 4:31 PM CST**.
The posted six bullets and November 13 RSVP date were verified. Do not repost.
The [local HTML reference](drafts/2026-11-19-prayer-service-announcement.html)
retains the announcement text and flyer links.

The November [Selected Topics](../slides/05-selected-topics.qmd) deck opened
with the flyer and invitation. For December review, the deck opens with its
course title and Course Map. The archived flyer remains in
`slides/assets/announcements/` and retains its existing resource URL.

## November 10 coverage and November 12 continuation

The recording confirms the generic optimization and scalar local-model recap,
convexity and multiple starts, multidimensional Hessian costs, GD and
conditioning, then nonlinear finite-sum motivation. Single-observation and
mini-batch SGD, the index-vector dimension $d=b$, gradient variance and its
sample estimator, smoothness, expected descent, and practical tuning were
substantively discussed. Logistic probabilities, covariates and regularization
were introduced at the end; numerical optimization and cost comparisons were
explicitly deferred. No notebook execution or walkthrough is verified.

The November 10 schedule row now records this coverage, and November 12
continues with the logistic example and notebook Parts 5–6. The November 12
Illinois Tech Fred → Calendar occurrence was saved and reopened in Apple
Calendar, then independently checked in Fantastical with its full pickup
note, original title, PH 109 and 10:00–11:15 AM CST preserved. Recording and
calendar evidence are in `notes/LECTURE-UPDATES.md`. These changes are included
in this Checkpoint; remote CI/deployment remain pending. The Schedule passes
visual checks at 1280×900
and 390×844: all six monthly tables fit the viewport without horizontal overflow.

## Assignment 6 — published November 6

Owen Exercises **15.1 and 16.4** are published on the
[assignment page](https://fjhickernell.github.io/MATH565Fall2026/assignments/assignment_6.html)
and [Assignments page](https://fjhickernell.github.io/MATH565Fall2026/pages/homework.html).
The deadline is **November 13, 2026, 11:59 PM America/Chicago**; grading is
due **November 19**. Website commit `aedac15` has successful publishing and
Pages deployment runs; the live links and Improving Efficiency reminder are verified.

Canvas [Assignment 6 (106679)](https://iit.instructure.com/courses/25777/assignments/106679)
is published for Everyone: 20 points, unlimited file uploads, one shared
submission and grade through **Assignment 6 Groups (1837)**. The group set
has 20 self-sign-up groups limited to two students. Reopened settings verify
the saved group set, shared grade, submission type, attempts and due time.
Its description links only to the two authoritative course pages.

[Assignment 6 is available](https://iit.instructure.com/courses/25777/discussion_topics/109886)
was published to **All Sections** on **November 6 at 8:38 PM CST** under
Fred's explicit publication instruction. Reopened settings verify the audience;
posted text and both links are verified. Do not repost.

The assignment detail and Assignments pages pass 1280- and 390-pixel visual
review. All six Schedule tables stay within the viewport at both widths;
the updated November row and the Deck 04 title notice are verified. The
website and five decks render, all 1,333 canonical link/asset references and
`git diff --check` pass. Dashboard publication closeout preserves the grading
task; native reminder reconciliation remains unverified.

Canvas confirmed all Assignment 6 grades were posted on December 4.
[Assignment 6 grades are posted](https://iit.instructure.com/courses/25777/discussion_topics/111799)
was published to **All Sections** at **4:04 PM CST** and verified in the
course announcement list. The Dashboard grading task is closed. Private
grading records hold the detailed verification.

## Canvas Welcome — published November 9

The published [Canvas Welcome page](https://iit.instructure.com/courses/25777/pages/welcome)
now places **Instructor** after the introduction and before **Course resources**,
with both sections using level-two headings. Existing instructor contact
details are retained, with an **Office hours: Book an office-hours appointment**
link to the existing Bookings page. The saved published page is verified;
classroom, meeting time and other course content are retained.

## Project observer announcement — published November 10

[Choose your project observation slots by November 11](https://iit.instructure.com/courses/25777/discussion_topics/110140)
was published to **All Sections** on **November 10 at 4:40 PM CST**.
The final three paragraphs and Project-page link were verified. Do not repost.
The [local HTML reference](drafts/2026-11-11-project-observer-signup-announcement.html)
retains the published wording, including the November 11, 11:59 PM Chicago
Time deadline. Student editing was closed November 11 under Fred's direction;
the approved final assignments are now saved and verified in the live workbook.

## Project administration — November 8 closeout

The live topic-approval workbook was refreshed from the saved instructor
decisions. Older resubmissions were already marked `SUPERSEDED`; prior feedback
and all response history remain intact. The deployed course-page link opens
the updated November 8 view, and Manage Access retains view permission for
the verified active roster. This checks permissions, not a student-account login.

The live approval workbook remains at the Illinois Tech OneDrive root as
`MATH565 Project Topic Approval Fall 2026.xlsx`. At the instructor's request,
an identical separate copy is now in the private course `Projects/` folder.
That copy is a snapshot; continue updating the root file linked from the
course page. The older underscore-named Projects export is historical.

The instructor-directed morning presentation assignments and observation
accommodation are saved and verified in the shared live signup workbook.
Current approved proposals have been cross-checked against presentation
bookings; remaining individual follow-ups and enrollment uncertainty are on
the private Dashboard. Observer registration is due November 11. Detailed
cell changes, student identities and grading records remain in private OneDrive.
No new announcement was sent. Matching Academic reminder state is unverified
under the existing access restriction.

## Stochastic gradient descent — instructor review

The revised [SGD slides](../slides/05-selected-topics.qmd#gradient-descent)
begin with a general vector loss, then explicitly take m=1 for a nonquadratic
quartic example. The true curve, tangent and local quadratic show that exact first and second
derivatives help choose a step without describing the whole loss. Scalar
quadratic construction uses three distinct loss values or the value, slope
and second derivative at one point. The multidimensional gradient/Hessian,
quadratic coefficient count, Hessian storage and Newton solve costs precede
GD's first-order update. O(m) refers to gradient size/update arithmetic;
its evaluation cost still depends on the loss.

Nonlinear exponential regression first appears at “Why cheap gradients matter,”
where averaging squared prediction errors motivates SGD. Unlike linear least
squares, this objective has no fixed normal-equation solve; fitting logarithms
would change the objective. The dense-model table now separates full
loss and gradient O(Nm), mini-batch gradient O(bm), and dense Hessian formation
O(Nm^2). Large N and large m motivate different choices: sampling reduces
data-pass work, while large m increases dense curvature costs. At m=2,
Newton uses a tiny solve even when its full derivative pass is expensive.
Linear least-squares precomputation remains an explicit exception. Four cumulative
tables carry the same earlier rows forward: scalar nonquadraticity/nonconvexity,
then Hessian cost/conditioning before expensive gradients, full-gradient cost before SGD, then gradient
noise only after sampling is developed. Consequences and responses occupy
56% of each table; the challenge and description columns use 20% and 24%.
Multiple starts are a practical nonconvex strategy, not a global certificate.

Single-observation sampling uses one scalar index ($d=1$). One mini-batch
draw uses a vector of $b$ independent indices ($d=b$); the code's scalar
uniform stream is grouped into these vectors. Batch variance, a one-batch variance
estimator, smoothness and the expected-descent derivation precede practical
learning rates and the scalar noise floor. The explanatory upper-bound step
is distinguished from practical tuning and the best constant quadratic step.
The practical rate-selection procedure is explicit: known-L scale or short
independent pilot comparisons, followed by accuracy-based decay/batch choices.
A worked scalar target MSE of .01 gives the exact limiting-rate constraint.
The logistic continuation records the implemented 1/L full-GD step and .3
fixed/work-based decaying SGD schedules, including untimed L-bound setup.
Pre-draw information and fresh IID sampling assumptions remain explicit.
Existing slide anchors and notebook Parts 1–6 are preserved; the
Introduction terms index links the new substantive concepts.

The [SGD notebook](../notebooks/performance/StochasticGradientDescent.ipynb)
adds the nonquadratic scalar introduction, both quadratic-model constructions,
and an actual fixed-iterate sample-variance diagnostic, separate from exact
enumeration. Exhaustive with/without-replacement
checks and repeated-batch checks validate its noise formulas. It retains
equal component-gradient budgets, with optimization and full-loss diagnostic
times measured separately. The saved M3 comparison favors vectorized full GD;
it does not establish a general SGD speedup.

All 12 code cells execute cleanly in the qmcpy kernel (6.8 seconds), all six
figures are inspected, and notebook mathematical markup and schema checks pass.
The website and all five decks render locally; all 1,581 local link/asset
references across 22 canonical outputs pass. Revised slides and affected terms-index pages are checked at
1600×1000 and 1280×720, including MathJax, continuation navigation and footer
clearance; no browser console errors or warnings. Instructor review remains
open. The expanded sources are preserved in commit `63114aa`. Remote
deployment is not checked by that lecture update. The November 10 recording
review established the then-planned November 12 pickup, without verifying a
notebook walkthrough. The November 12 recording now confirms the Parts 5–6
classroom walkthrough and the MCTS preview recorded above; optional detailed
Parts 3–4 remain unverified.

## November 5 makeup

The November 5 makeup sitting has been administered, confirmed by the
instructor November 8. Grade it and update Canvas/Best Test by November 9
for return on November 10; the six-day grading deadline remains November 11.
The prepared answer copy remains private until grading is complete.

## November 3 teaching follow-up

The new [Multilevel Beam companion](../notebooks/performance/MultilevelBeam.ipynb)
is ready for instructor review alongside Multilevel Option Pricing. It uses a
simple Python beam model, shared material inputs, charged allocation pilots,
and exact approximation-bias references; no external model service is needed.
The strengthened default has 16 material regions, log stiffness uniform on
$[0,2]$, and a $2^{25}$ panel-work budget per design; its 24 estimator
repetitions take about 20 seconds on Mini. Accuracy is also shown as a
percentage of the target mean.
Part 3 now generates a direct single-level/optimal-MLMC comparison: exact and
empirical RMSE improvement factors at the same total-work budget, including
the pilot, alongside measured seconds and the clock-time ratio. The Selected
Topics practical takeaways explain why cheap evaluations and overhead can
make MLMC slower despite lower evaluation work.
Its nine code cells, five figures, and eight independent model checks pass
locally. The notebook page and Selected Topics link it; these source changes
are included in this Checkpoint. Remote deployment and live verification
remain pending. The beam now explains every level, table, and plot, includes
single-level IID in its allocation comparison, and reports final/pilot/total
work and seconds separately. Option Pricing uses factor-four refinement:
four levels through 256 steps by default (about 22 seconds on Mini), with
`L=5` through 1,024 steps validated at about 2.5 minutes. Its fixed-grid
comparisons reuse native QMCPy fine/coarse payoffs on the same path; the
optional native adaptive algorithms retain their own factor-two hierarchy.
Part 3 explains the default levels, table columns, and both plots. Part 4 also compares
single-level IID at the same budget and reports `total_work = final_work +
pilot_work` in time-step proxy units. Parts 4 and 7 use `proxy_cost` in the
work definition; Part 7 now explains each method, table column, and plotted
point, with a comparison generated from the current results. Notebook single-equation
displays use `$$`, and plot/table labels use the standard term “Level.” The
final option audit adds a roadmap and generated level guide, uses log scales
for both allocation-bar axes in Parts 4 and 7, and distinguishes the modest
larger-budget MLQMC accuracy benefit from its greater elapsed time.

[Clean up November 3 teaching](https://github.com/fjhickernell/MATH565Fall2026/issues/4)
is closed at Fred’s direction on November 11. Pacing is reconciled; broader
instructor/visual review remains open independently. Earlier November 3
preparation plans below are historical where superseded by the continuation
above.

## Earlier preparation and continuing instructor review

This Checkpoint includes the all-deck accuracy/clarity corrections and the
bundled MathJax setting. Source review is complete; remote CI/deployment,
live verification and instructor/visual review remain pending.
Continue instructor review of Selected Topics, then move to SGD. Keep the
concrete two-level development and derivative intuition; teach the many-level
case through quoted results and general ideas rather than further derivations.
For the next offering, motivate two-level Monte Carlo by estimating an
unknown control mean on a separate cheap batch. Use coefficient one to
derive the paired correction, compare work at the same RMSE, and then extend
the construction to a telescoping hierarchy. The two linked glossary
slides are at the end of the section. Method-specific amplitudes are
introduced locally; geometric-rate symbols stay in notes.

The many-level flow keeps six visible slides: coupled hierarchy, sampling error
and approximation bias, the quoted IID allocation, why coupling can control sampling cost,
concrete cost-versus-accuracy examples, and practical guidance. “Cost versus
accuracy: IID” retains `#multilevel-random-cost-exponent` and states the
$\varepsilon^{-2}$ and $\varepsilon^{-3}$ examples with numerical refinement
factors, without logarithms or new rate symbols. The limiting target, remaining
bias, and bias-plus-variance MSE are now visible; the fixed-grid sampling-cost
formula reserves a separate sampling tolerance within the total RMSE budget.
General IID/RQMC and deterministic QMC allocations, detailed bias budgets, and
exponent derivations remain in presenter notes. Existing slide anchors are preserved.
Review the shorter sequence and local layout with the instructor; lecture
coverage is unchanged. Broader browser layout review remains pending; the
two-level random cost slide has been checked through a local HTTP preview.
The root website and all five decks render successfully; the assembled site
passes its relative link, asset, and slide-anchor checks. The stray
presenter-note footnote is removed from the rendered deck.

The two-level material keeps the $f_{d_1}$/$f_{d_2}$ Brownian-bridge example,
uncorrelated level sample means, $n=\sum_\ell n_\ell$, IID allocation weights,
and derivative interpretation of MSE decrease per unit work. The direct-fine
comparison and original single-slide correlation/cost explanation remain.
SGD uses an average loss, an unbiased-gradient identity, and actual gradients
from four quadratic component losses in its path figure.

`notebooks/performance/MultilevelOptionPricing.ipynb` now accompanies the
allocation/hierarchy sequence, with course-page and Selected Topics links
included in this Checkpoint. All thirteen code cells run
cleanly with the pinned `qmcpy` dependencies. Review its coupled paths,
equal/optimal allocation, fixed-grid direct/MLMC/MLQMC comparisons, and
separate bias diagnostics with the instructor. Pilots are charged to designs
that use them; the numerical reference is an approximation, not an exact
price. Adaptive/continuation methods are optional later material. Instructor
review remains open; this addition does not change lecture coverage.
All seven figures are inspected, notebook mathematics passes the TeX/MathML
conversion check, and all four optional native solvers execute without
warnings. The default run takes about 21 seconds on M5. The updated notebook
page and deck render successfully; broader browser layout review remains
pending.

October 29 lecture reconciliation is complete through “What two levels
accomplish” in Selected Topics. The November 3 plan and verified calendar note
resume at “Deriving the two-level allocation,” followed by cost versus error,
the allocation exercise, and the many-level hierarchy. The new derivation/cost
slides and exercise were not taught on October 29. Improving Efficiency is
finished in class; its outline now records about 9 classroom hours, while
Selected Topics then projected 13 hours including the eight remaining regular
instructional meetings; the November 17 reconciliation above supersedes that
projection with eight taught hours and about 35 lecture hours in total.
Project presentations add about 1 hour of student
class time per student (present once and observe twice), separately from
the then-projected roughly 40 lecture hours. These schedule, outline, and MLMC revisions are
included in the teaching Checkpoint; its website publishing workflow succeeded.

The remaining instructor review follows the simplified many-level sequence
above, then Stochastic Gradient Descent. Two-level random and deterministic
estimation/allocation still lead to the numerical points-versus-work exercise
and notebook. Use the detailed many-level presenter notes only as a reference;
the general rate derivations are no longer part of the visible teaching flow.

The Deck 04 IID recap uses an independent pilot SD, optional inflation, and
pilot-based Student-t degrees of freedom. The same-RMSE table is vertically
centered, and its closing preview follows Deck 05's actual topic order.
Deck 05's same-time accuracy slide uses explicit time/error notation and
the factor $s^{-p}$, with the common time budget grouped by a right brace.

All five decks' Course Maps and section indexes now match their main topics;
supporting derivations and examples are marker-free continuations. Generating
Samples separates Random Vectors from Stochastic Processes and Option Pricing.
Introduction's cumulative index has 146 terms on seven alphabetic slides;
existing range anchors and every deck's Big Ideas exception are preserved.
The hierarchy/index audit does not establish instructor approval of pending
mathematical content; continue the MLMC review above.
Improving Efficiency now connects the antithetic correlation formula to the
uncorrelated even/odd variance decomposition, retaining $n=2m$ evaluations
for $m$ independent pairs. The continuations display the derivations: pair
variance and averaging, parity under the pairing, zero odd/product
expectations, the expanded covariance definition, variance addition, and the
four-term covariance of the sum/difference pair. The correlation formula then
reduces explicitly to the even-part variance formula.

All five decks execute and render with the qmcpy kernel under the live watcher;
changed layouts and links pass local review. Allocation/cost formulas pass
independent minimization checks at $p=1/2,1,3/2$. Instructor review remains
open; these revisions do not establish lecture coverage or grading completion.

## All-deck accuracy and clarity audit — November 2

Source review of all five decks is complete, including worked examples,
exercise answers, theorem conditions and embedded code. Corrections and
verification are recorded in [the deck audit](DECK-AUDIT.md). The root website
and all five decks render with all 18 Python cells executed; 634 local deck
links/assets, the bundled MathJax paths, computational and source-style checks
pass. These corrections and the audit record are included in this Checkpoint;
remote CI/deployment and live verification remain pending.

Instructor/visual review remains open; the November 3 continuation and the
simplified many-level/SGD plan above are unchanged. Check the revised slides
before teaching. The companion-notebook prose follow-up,
[align the Keister stopping narrative with the saved run](https://github.com/fjhickernell/MATH565Fall2026/issues/3),
is corrected locally and issue #3 is closed: the green band refers to
`tolerance`, and each row's requested tolerance, reported radius and independent
reference error remain distinct. Code and saved outputs are unchanged.
The prose correction is included in this Checkpoint.

## Take-home final — November 25 release

The Tests page now mirrors the prior course's take-home rules: AI and other
inanimate resources are permitted; human help is prohibited; students must
verify and justify their own work and sign the integrity statement. Fred moved
Canvas release to November 25, 2026, the day before Thanksgiving, and requested
assignment-style submission: individual Canvas file uploads, with no hard-copy
hand-in. The take-home deadline is December 9, 2026, at 8:00 AM
America/Chicago (CST), the start of the in-class final. The Tests page and
Schedule reflect these directions.

Both Canvas items use the existing Final Exam group (40% of the course):

- Take-Home Final Exam: [108492](https://iit.instructure.com/courses/25777/assignments/108492),
  published November 25 for everyone. Verified 35 points, individual file
  uploads, unlimited attempts, November 25 midnight availability, and the
  December 9, 8:00 AM America/Chicago (CST) deadline. The student exam and
  companion data file both open in Student View.
- In-Class Final Exam: [108493](https://iit.instructure.com/courses/25777/assignments/108493),
  configured October 30 for 65 points, on-paper submission, and a December 9
  10:00 AM due time. The examination is 8:00–10:00 AM America/Chicago (CST),
  PH 109.

Reuse these IDs. The points preserve the published 35%/65% split. The live
Tests page links to the released take-home assignment, and the live Schedule
shows the release and deadline. Grading is due December 15.

The [take-home final announcement](https://iit.instructure.com/courses/25777/discussion_topics/111203)
was posted November 25 at 12:45 PM CST to **All Sections**. The published
announcement links to the assignment and gives the December 9, 8:00 AM
Chicago-time submission deadline.

On December 6 at 8:36 PM CST, Canvas posted
[Take-home final submission requirements](https://iit.instructure.com/courses/25777/discussion_topics/111888)
to **All Sections**. The saved announcement links to the existing assignment
and requires both executable code and a PDF containing all code and output.
The [announcement reference](drafts/2026-12-06-take-home-final-submission-announcement.html)
preserves the posted text. The clarification is live on the
[Tests page](https://fjhickernell.github.io/MATH565Fall2026/pages/tests.html).
Both submission requirements and the Canvas assignment link were verified.

## Final-examination schedule — October 28 update

The Schedule and assessment page now list the Registrar-confirmed in-class
final: Wednesday, December 9, 2026, 8:00–10:00 AM America/Chicago (CST),
PH 109. The full website and all 5 decks render without warnings; assembled
local links resolve and schedule tables pass desktop/phone checks. These changes
are included in this Checkpoint; remote deployment and live verification remain
pending.

## October 29 lecture continuation

The [October 29 instructor brief](INSTRUCTOR-BRIEF-2026-10-29.md) is saved and
pushed for access from another machine. It includes proposed pacing, existing
exercises and answers, the Deck 05 transition, stopping points, and unresolved
review items. Use it for the remaining instructor review; it does not establish
lecture coverage or close the deferred notebook comparisons.

October 22 recording is reconciled through the worked IID/RQMC cost comparison and its tighter-RMSE exercise. Resume Deck 04 at “Big Ideas (continued),” then “Choose the Method for the Task” and transition to Deck 05. October 27 is Test 2; preserve its announced coverage. October 29 single-occurrence note is saved and reopened in Fantastical on Illinois Tech Fred → Calendar, PH 109, 10:00–11:15 AM Chicago. Schedule and ledger updates are included in the teaching Checkpoint; remote deployment and live-page verification remain pending. Earlier preparation notes below are historical where superseded by this recording evidence.

The Keister companion retains the instructor’s `0.0005` stopping tolerance.
A clean qmcpy-kernel run refreshes its saved tables and plot together; the
IID rule exhausts its sample budget while the replicated Sobol and Walsh
rules report tolerance met under their respective assumptions.

## Earlier preparation — October 22 lecture

October 22 instructor plan: first revisit the new self-normalized importance
sampling material, then move to Stopping criteria. That lead is now a short
route outline highlighting assumptions on both the sampling design and h. An
IID recap continuation covers Student-t intervals (exact at fixed n for normal
outputs) and CLT intervals (large enough n and a representative sample SD). A
Berry–Esseen continuation states the known kurtosis-bound assumption and
`CubMCG` parameterization. The IID recap names `CubMCCLT`; the replication
slide names `CubQMCRepStudentT`; the stopping slide explicitly states that
small R relies on nearly normal run estimates, which may not be established.
Fixed-design QMC coefficient bounds and Bayesian intervals follow the RQMC
development on a separate continuation, with all four matching QMCPy classes.
Continue with RQMC replication-based error assessment and stopping, then pilot
limitations as time permits. The schedule records this intended plan; it does
not establish lecture coverage.

Deck 04 and the schedule render successfully. Changed slide layouts and
equations pass visible review; the schedule fits desktop and 390-pixel widths.
All seven named QMCPy stopping classes and their integrate methods are verified
in the pinned implementation; no dependency changes were made.

The ledger remains reconciled through October 20. The existing October 22
calendar note was verified previously and has not been changed to this revised
plan. See `notes/LECTURE-UPDATES.md` for recording evidence.

## Immediate actions

### Lecture preparation — October 21 revisions

Deck 04's instructor review clarified exact transport with an unknown target
normalizer, self-normalized IS as weighted empirical integration, and its
kernel-discrepancy error bound. The estimator identity retains finite-sample
bias and almost-sure convergence; g_n depends on the sample normalization.
Deck 03's centered-discrepancy example now uses h on uniform inputs, matching
Deck 04's f(X), g(Z), h(U) roles. MSE/RMSE are uppercase throughout the decks.

RQMC stopping and notebook examples now precede low-discrepancy cost models.
The lead separates RQMC replication/sample variances from fixed-design
coefficient bounds and Bayesian credible intervals, including the assumptions
and sequence/kernel matching needed for fast calculations. The replication
allocation slide stays with stopping and uses sigma_n rather than later rate
notation. A worked IID/RQMC cost example follows the same-RMSE comparison,
with a large-n variance model, 16 replications, explicit power-of-two rounding,
and a tighter-tolerance exercise with answers in notes. The cumulative recap
now connects the earlier applications to representation, design, and cost.

Decks 01, 03, 04, and 05 render; focused browser checks cover the stopping
introduction, centered-kernel variation, expanded recap, and Deck 05 map/UCT.
The full Checkpoint build and link audit provide final validation. Keep these
as prepared material without advancing the lecture ledger. Remote deployment
of the current revisions remains pending.

### Selected Topics and notebook trial

`notebooks/performance/GPU_MonteCarlo_Demo.ipynb` now has a complete saved M3
Max execution: the October 29 classroom run refreshed all fourteen code cells
successfully, with 16 logical CPU cores, 40 GPU cores, MPS, and total runtime
2 min 1.2 sec. Its saved benchmark outputs are preserved in this Checkpoint.
The October 22 interpretation pass preserves all code and saved measurements,
and lightly extends the prose: same-time accuracy improves by the square root
of speedup, generation can dominate, and the many-output error plot is not an
accuracy rate. Deck 05 now carries these takeaways on three continuation slides,
with M3 timing examples in presenter notes. Instructor content review remains
open; the notebook is linked from the October 29 schedule. After a kernel restart,
include the first setup cell. Deck 05 renders with the qmcpy kernel; all three
new slides pass visible layout review, including the rendered accuracy formula.
Notebook code is unchanged; JSON/Python and saved-output checks pass.

The expanded workload reaches 2**24 samples and 512 simultaneous
expectations, with bounded sample/center batches and eight replications for
the single expectation. Speedup graphs for both sample count and number of
expectations compare GPU32 with NumPy CPU64/CPU32 and Torch CPU32.
Run-specific takeaways interpret the ratios, accuracy, and overhead.
Generation/evaluation diagnostics and the fixed-total batch-size sweep
separate costs. Evaluation alone shares NumPy-generated inputs; complete
runs and generation timings use each backend's native generator, the
documented hardware-benchmark exception.

Full Mini and M5 MPS executions and reduced CPU-only/missing-PyTorch checks pass,
including partial batches; CUDA, Windows, and Linux execution remain untested.
Apple Silicon uses MPS with float32. Optional PyTorch installation:
`python -m pip install -r requirements-gpu.txt`. Local plotting expects LaTeX;
set `use_tex=False` if it is unavailable. Student-facing links await instructor
review. Keep the historical 2025 notebook read-only.

Deck 05 section order is Parallel Computing, Multilevel Monte Carlo
(starting with a two-level subsection), Stochastic Gradient Descent, then
Monte Carlo Tree Search. The expanded MCTS introduction and executable
`applications/MonteCarloTreeSearch.ipynb` use a route-plan tree and simulated
traffic, with selection, expansion, rollout, backup and an equal-budget
uniform baseline. Instructor content review remains open.

### Test 2 — solutions release

November 2 layout revision: the anonymous score distribution now shares the
last solution page in the verified five-page answer PDF. The archive revision
is published as `bd9fabf`; the identical current-assessment copy and archive
pointer are published in course commit `db9211c`. The publishing and Pages
deployment workflows succeeded; both live course-site PDFs match the checked
five-page PDF byte for byte.

The Test 2 solutions and anonymous score distribution are published on the
[Tests page](https://fjhickernell.github.io/MATH565Fall2026/pages/tests.html)
and in the test archive. Deployment succeeded; the live course and archive
PDFs match the inspected release byte for byte. The class notice was sent
through Canvas Inbox to all current students in both sections, individually,
and Canvas confirmed “Message sent!” Further instructor follow-up is tracked
privately.

### Assignment 5 — published and verified

Owen Exercises **8.4 and 8.20** are published on the course website and in
[Canvas 106678](https://iit.instructure.com/courses/25777/assignments/106678),
verified **October 12, 2026**. Due **October 21, 2026, 11:59 PM
America/Chicago**; 20 points. Live assignment and Assignments pages verified.
Canvas uses file uploads, unlimited attempts, and one shared submission/grade
with `Assignment 5 Groups` (group set 1784): 20 self-sign-up groups, limit two.
The description links to both live course pages without duplicating details.
The all-sections [Assignment 5 is available announcement](https://iit.instructure.com/courses/25777/discussion_topics/107879)
was posted and verified October 12. No further publication steps remain.
The assignment-publication task and matching Academic reminder are complete.
The original grading deadline was **October 27, 2026**. Preserve Owen's
analytical-work or simulation option for Exercise 8.4.

Instructor-reviewed grades and feedback were posted to Everyone on October 31;
Canvas confirms “All grades posted,” and released feedback visibility was
verified. The approved all-sections
[grades-posted announcement](https://iit.instructure.com/courses/25777/discussion_topics/109427)
was published and its saved text and audience verified the same day. Dashboard
grading/review actions are closed. Keep the private grading materials outside
this public repository; no grade reload or duplicate announcement is needed.

### Asian-option cost and stopping follow-up

- Review the saved SD-squared-times-seconds tables alongside the SD plots.
  The product compares independent complete runs at a fixed main sample size;
  it includes input generation, payoff evaluation, and each control pilot.
  It does not infer how error changes when the main sample size changes.
- The current price stopping example remains `CubQMCRepStudentT` with an
  independently fitted fixed control. It has not been replaced.
- Verified in pinned QMCPy `143dcdeb`: `CubQMCNetG` exposes native controls
  and coefficient updates. `CubQMCLatticeG` currently passes empty controls;
  consider its Fourier bound on an explicitly controlled cube integrand.
- Next implementation: [compare coefficient-based stopping with controls,
  issue 2](https://github.com/fjhickernell/MATH565Fall2026/issues/2), including
  Walsh versus Fourier coefficients, total work, and bound assumptions.
  Preserve the pinned dependencies and existing examples during that review.
- The instructor refreshed the Asian-option notebook outputs on October 14.
  All 11 code cells have successful saved executions; code and prose are
  unchanged. Preserve those timings as machine-specific measurements.

1. The October 20 continuation in Deck 04 is prepared, confirmed by the
   instructor October 19. Begin with the digital-sequence
   board exercise (points 6 and 7, using c0=(1/2,1/2), c1=(1/4,3/4),
   c2=(1/8,3/8)), then “Construct with new generators” and “Randomized low
   discrepancy sampling.” October 15 completed copulas/Gaussian-copula
   sampling, the IID accuracy/cost model and equal-accuracy comparison,
   van der Corput recap, lattice and Kronecker examples, and digital XOR
   construction through point 5. The recording explicitly leaves the final
   two points for the next meeting. The board extension is now a Deck 04
   continuation before “Construct with new generators,” with points 4–5
   worked, points 6–7 left as an exercise, and answers in presenter notes.
   The Asian-option SD² × time interpretation remains deferred; Latin
   hypercube sampling remains skipped. The earlier
   four-method lookback saved-output comparison remains incomplete.
   The lookback notebook now repeats the Asian-call comparison: plain,
   drift, control, and both for IID and the selected Sobol', lattice, or
   Halton sampler, with its own pilot-fitted coefficients and an SD plot.
   Full clean-kernel runs pass for all three samplers; the saved Sobol'
   plot is visually checked and the payoff agrees with QMCPy.
   Review this expanded comparison with the instructor; the interrupted
   in-class comparison still remains to be taught.
   Four additional starred continuations now cover transport versus importance
   sampling, one control's variance and cost, conditional density for two
   uniforms, and interpretation of stopping decisions. Presenter notes contain
   answers; local rendering and visible layout checks pass. Review these with
   Deck 04. Keister and Asian Option remain the two stopping companions;
   Bayesian credible intervals are labeled as a further approach.
   The efficiency audit refinements are implemented: consistent antithetic
   evaluation counts, IID antithetic comparisons for both options, timed
   accuracy/work tables (with fresh independent pilots charged to controlled
   estimates), empirical-distribution notation, and shorter teaching prose.
   Asian density/CDF evaluation now uses blocks, preserving n_finance=2**18.
   All five companions pass fresh pinned-kernel execution; Asian Sobol',
   lattice, and Halton variants are verified. The Course Outline is reconciled
   through October 6: Introduction 5 hours, Generating Samples 5 hours,
   MCMC/discrepancy about 8 hours, with projected allocations of 16 hours
   for Improving Efficiency and 6 for Selected Topics (40 hours total).
   The first three allocations are independently rounded mixed-meeting
   estimates, excluding Test 1. Efficiency remains in progress; LHS is optional.
   Source and saved outputs are included in October 8 checkpoint 5f4f94b;
   its publishing and Pages workflows succeeded. The four additional starred
   exercises are included in checkpoint `c930827`; its publishing and Pages
   deployment workflows succeeded.
   The schedule and lecture ledger are reconciled through October 15. The
   October 20 single-occurrence Illinois Tech calendar note is saved and
   verified in Fantastical for PH 109, 10:00–11:15 AM Chicago.
   The October 18 pacing changes are deployed; the live October 20
   continuation was verified October 19.
   The schedule renders successfully and passes desktop and phone layout
   checks. Its date columns now stay separate from topics; phone dates wrap
   within their cells. The October 8 schedule/pacing publication and the latest
   pinned-dependency update have successful publishing and Pages deployment
   runs, verified October 9.
   The low discrepancy constructions companion and deferred Asian-option
   cost comparison remain separate follow-ups, not prerequisites for October 20.
   A main cost-model slide introduces `C(epsilon; g)` after choosing a
   transformation, immediately before Control Variates and Conditioning;
   its equal-accuracy comparison is a continuation. The section outline links
   the main cost slide, before the control-cost exercise.
   They compare IID variance times complete-contribution cost, including
   separate setup/pilot cost, which simple hand calculations may explicitly
   omit. The October 19 instructor review revised the deterministic LD and
   RQMC cost/stopping sequence. The opening defines f(X), g(Z), and
   h(U)=g(S(U)); construction now precedes randomization. RQMC variance
   uses its own amplitude A_RQMC(h), separate from deterministic variation,
   with an approximate power law rather than an upper bound. The replication
   slides distinguish run averages, their mean and sample variance, pilot
   limitations, CLT approximation, and adaptive-stopping coverage. Confidence
   uses 1-alpha; rate orders use p_QMC and p_RQMC. The same-RMSE table uses
   one IID average and fixed R only for RQMC, showing its replication factor
   and epsilon^{-1/p_RQMC} work law. Detailed conventions are in
   docs/slide-style.md; retain these distinctions in future revisions.
   The Keister stopping cell exposes d=6, tolerance=0.05, replications=32,
   alpha=0.01, and budgets. All three standard rules meet their reported
   tolerance; the separate tight-budget case has radius 0.054 and fails
   even the 0.05 criterion. The explanation below its graph distinguishes
   the benchmark's green band from interval widths. Complete pinned-kernel
   execution and nondefault R/alpha checks pass; slide timings match the
   current saved notebook run. October 20 lecture preparation is complete.
   Deck 03 first defines variation as
   the full RKHS norm in the worst-case bound, then sharpens it to distance
   to constants after the discrepancy identity when constants belong to the
   space and the rule integrates them exactly. It includes the target
   L2/standard-deviation analogy and centered-kernel example; Deck 04 recalls
   it and Deck 01 links it from the terms index, whose last range is now
   split into P–R and S–Z for room. Per-contribution costs explicitly include
   generating inputs and evaluating the complete integrand with transforms. Selected
   Topics reuses this notation after the multilevel bias decomposition.
   The cost/stopping edits incorporate the October 19 instructor review;
   the broader course-material reviews below remain separate follow-ups.
   The changed decks render locally; changed equations and slide layouts were
   checked at 1600×1000 and 1200×800. Live deployment of these additions has
   not yet been verified.
   Importance sampling now includes a weighted empirical-distribution
   continuation using the discrepancy notes' notation, with normalized
   weights, consistency, and finite-sample bias distinguished from ordinary
   unbiased importance sampling in presenter notes. The triangular-target
   comparison now includes acceptance–rejection, linked to Generating
   Samples, with the average proposal cost for a fixed accepted sample size.
   Control Variates and Conditioning now has three main slides: control
   variates, conditional Monte Carlo, and conditioning an Asian average;
   supporting derivations and examples are marker-free continuations.
   A closing continuation before Structured Random Sampling explains that
   compatible methods can usually be combined, but their gains need not
   add or multiply; it links the Asian-option comparisons. A closing gold-border
   synthesis organizes method choice by task, total cost for accuracy, and
   intended output, including gamma quantile versus sums of exponentials
   and the distinction between a mean contribution and a target distribution.
   The IID variance comparison now includes conditional Monte Carlo and
   method-specific outputs Y_IS, Y_CV, Y_CMC, Y_Anti, and Y_T. The opening
   uses Y_g for a general alternative; no tilde-Y notation remains.
   Control variates now derive the optimal coefficients from the control
   covariance matrix and response–control covariances, complete the square,
   give the one-control case, and connect population covariances to the pilot
   least-squares fit. All affected slides pass typesetting, internal-link,
   and layout checks at 1600×1000 and 1200×800. These refinements are included
   in the October 7 efficiency checkpoint; its publishing and Pages workflows
   succeeded. Instructor review remains in progress.
   Generating Samples offers lattice/Sobol' (saved lattice outputs). Asian
   Option defaults to Sobol' with lattice/Halton alternatives throughout the
   plain/drift/control/both, lookback, and stopping comparisons; preserve d=52,
   n=2**14, and tolerance=0.05. All choices passed clean-kernel execution.
   Conditional Monte Carlo now compares histogram, KDE, IID CMC, and Sobol'
   CMC, including 16-run weighted-sum errors and the weekly Asian-average
   density. Its saved finance sample size is the instructor's n=2**18.
   Factorization, CDF/density, and right-endpoint QMCPy payoff checks pass;
   the call's zero atom is separate from its positive density. Four figures
   were reviewed. Deck 04 has matching estimator and Asian-density formulas;
   Deck 01 links histogram/KDE terms. Local renders and changed layouts pass.
   Instructor review remains; rerun all cells after changing a sampler.
2. Review `notebooks/sampling/LowDiscrepancyConstructions.ipynb` with the
   instructor. It is constructed and linked from Deck 04 and the notebook page:
   early-point lattice/digital generator recovery, Kronecker increments, prefix
   ambiguity, Gray ordering, shifts, projections, and a fixed two-dimensional
   Keister comparison (32 independent runs per method). All code runs in a clean
   `qmcpy` kernel with the pinned dependencies; five saved figures were checked.
   Kronecker uses an isolated formula helper until the forthcoming QMCPy
   generator is pulled in and intentionally pinned by this course. Replace the
   helper with that API, verify indexing and shift behavior, and reexecute/review
   the complete notebook after that update. Existing stopping demonstrations are
   cross-linked rather than duplicated. Notebook and course links pass local
   execution, rendering, and visible review; verify deployment after publication.
3. Add the seminar link, then review Deck 04 followed by Deck 05 with the
   instructor, including their companion-notebook plans. Include the revised
   Deck 04 opening and the cross-deck notation pass in that review. The new
   opening recap links the named Generating Samples and Markov Chain Monte
   Carlo decks, then distinguishes changing the contribution from changing
   how samples are chosen. Check its density during the visible-layout review.

## September 30 follow-ups

The Keister companion now demonstrates IID CLT, replicated Sobol', and
Walsh-decay stopping, including an explicit budget-exhaustion case. The
Asian-option companion demonstrates a price tolerance with drift and a
pilot-fitted control. Deck 04's stopping-rule continuation and the notebook
page link these examples. Review them with the instructor during Deck 04
review. These source changes are included in the September 30 checkpoint;
the latest build/publication and Pages workflows succeeded, verified October 3.
Live notebook and slide content was not rechecked in that workflow-status check.

The final notation follow-up is complete: all nine companions were audited,
remaining labels and formulas corrected, and all nine executed in clean
`qmcpy` kernels using the pinned dependencies. See
`notes/NOTEBOOK-NOTATION-AUDIT.md` for scope, corrections, and validation.
Preserve the earlier slide refinements in commit 281a2ff.

## Current verified state

The instructor authorized retrospective notation alignment across Decks 02–04
and their nine linked companions. Uniform inputs are U, proposal/source draws
Z, target samples X, and scalar outputs Y=f(X). Vector-valued maps are bold;
T denotes a general change-of-variable map; exact transport is the special
case with correction weight w_T=1. A denotes an antithetic map.
Deck 04 now opens with equal-mean f(X) versus g(Z), distinguishing unchanged
IID variance under exact transport from density-weighted alternatives. Cube
integrands use h. Discrepancy uses target-space x nodes; MCMC uses conditional
proposals; queue durations and event states have separate symbols. The durable
conventions are in AUTHOR_WORKFLOW.md and docs/slide-style.md.
All three decks render successfully, and all nine companions execute cleanly
with the qmcpy kernel. Deck 04 also has overlaid exact-transport and
importance-sampling contribution plots, selective keyword highlighting, and
larger-index van der Corput exercises. Practical stopping demonstrations
and their notebook links are now implemented and locally validated.

All instructional recordings from August 18 through October 6 have been
audited or reconciled. October 6 completed conditional Monte Carlo and
conditional density examples; the lookback comparison remains incomplete.
The October 8 calendar continuation note was saved and verified.
September 15 remains assessment-only, and the historical recording audit
supersedes the accepted September 10 baseline.

Deck 04 now opens with separate IID variance-reduction and low discrepancy
variation-reduction slides. Its opening section now lists only four main slides;
supporting examples and bridges are marker-free continuations. Navigation
trees now select the MC tree's topic-specific labels. Instructor review of
Deck 04 remains in progress.
LHS remains available as optional material, with two main headings and three
continuation slides so it can be skipped in favor of low discrepancy sampling.
The Deck 04 low discrepancy section now concentrates on sequence constructions,
randomization, and stopping criteria. It calls back to Deck 02 for coverage
and coordinate order and to Deck 03 for discrepancy as integration error;
the repeated kernel formula and separate interpretations/why-randomize slides
were removed, with their needed points retained in the randomization slide
or its notes. Existing Deck 03 links to the old headings still resolve. The
section has hand-calculation examples for lattice, Kronecker, and digital
sequences, followed by new-generator and shift exercises. It links the existing
Discrepancy notebook as a sample-comparison callback and the new constructions
companion for generator recovery and randomized integration comparisons.
Stopping demonstrations now live in the
Keister and Asian-option companions; reuse their links rather than duplicate
those demonstrations in the construction notebook.

The three Deck 04 companions—Keister transformations, conditional Monte Carlo,
and Asian-option variance reduction with a discretely monitored lookback
call—are in the 2026 repository and pass clean local `qmcpy` execution.
The Keister companion now also compares randomized lattice samples and tests
$a=1.6$ as an unbounded, finite-variance example in 20 dimensions; its current
saved execution has no errors.
Their saved figures were inspected. All three are linked from the matching
Deck 04 slides and the notebook page at the instructor's request. Content
review continues as part of the Deck 04 review; use the established Colab
setup if a problem is reported.

Homework 2 grading is complete. All 19 real Canvas grading rows were checked
against the private workbook; grades, text comments, and the two annotated
feedback PDFs were released on September 18. The all-sections Canvas
announcement is published. Student-specific grading details and files remain
outside this public repository.

Decks 01–03 and their companions have completed instructor review; Decks
04–05 remain drafts for instructor review. Remaining deferred notebook,
QMCPy mixture, and MCTS work stays in `notes/TODO-LATER.md` and the
Blue Dashboard, without reopening completed Deck 02–03 work.

Deck 03 introduces kernel discrepancy, then its worst-case and average-case
integration-error interpretations (GP first, then the zero-mean stochastic-process
generalization), then KL/relative entropy, Stein
discrepancy, and their comparison. Preserve that order and the
Hickernell–Kirk–Sorokin Section 5 citation.
The error representer derivation now explicitly applies the reproducing
property to $\zeta$, then uses $f=\zeta$ to obtain squared discrepancy.
Preserve the sufficient diagonal-integrability assumption and the unit-norm
integrand attaining the worst-case bound.
The revised Decks 01–03 readings and seven-notebook audit are recorded in
`notes/OWEN-COVERAGE-AUDIT.md`.

## Completed Deck 03 review

The instructor confirmed on September 10, 2026 that Deck 03 and all four
companions are reviewed, and that the September 10 lectures are prepared:

- `notebooks/sampling/MetropolisHastings.ipynb`: compare with the already taught
  acceptance--rejection method; study trapping and then parallel tempering.
- `notebooks/applications/BayesianMCMC.ipynb`: retain the 2025 inference example
  with exact posterior benchmarks, multiple-chain diagnostics, and tempering.
- `notebooks/performance/Discrepancy.ipynb`: compare empirical distributions
  using MMD, kernel scales, and the witness function.
- `notebooks/applications/QueueSimulation.ipynb`: SimPy single-server and
  drive-through models, finite-run accounting, independent replications, and
  blocking comparisons.

All four companions pass clean local `qmcpy` execution without warnings.
The queue notebook has saved outputs and four inspected figures, and its eight
deterministic model tests pass. Existing MCMC notebook outputs were preserved. Mathematical checks cover target normalization, rejected-state
retention, swap ratios, exact posterior algebra, and kernel identities. The
source map and corrections are recorded in `notes/MCMC-MIGRATION.md`.

Deck 03 and `pages/notebooks.qmd` now link all four companions, with their
sources and helpers included in the same checkpoint. Instructor content review is complete.
By instructor decision, separate clean-Colab execution is no longer a publication
prerequisite: rely on the established setup and address problems when reported.
Keep `notebooks/mcmc_examples.py` published with the notebooks. The official
PyMC API quickstart is an optional external Bayesian supplement. SimPy 4.1.2
is the queueing engine; course-specific process definitions and exact finite-run
accounting live in `notebooks/queue_examples.py`. No PyMC/NUTS or emcee dependency
is required to finish the current Deck 03 preparation.

The Deck 03 discrepancy section and its companion notebook now clarify that
the off-diagonal IID estimator targets the nonnegative population MMD squared:
its expectation is zero when the two distributions agree, but a more negative
realization is only a larger downward sampling fluctuation, not a better match.
The deck includes a starred roman-numbered exercise on these properties and
on the dependence obstruction for successive Metropolis states. Shared
`classlib` exercise subparts now support documented `.lettered`, `.numbered`,
and `.roman` modifiers while retaining the default en-dash marker.
`MetropolisHastings.ipynb` now also reports consecutive-repeat counts,
transition denominators, and percentages throughout, distinguishes whole-run
from retained-state summaries, and explains why repeated states must remain in
the empirical distribution.

Deck 03 review is complete. The September 8 schedule names
Markov chain Monte Carlo and links Deck 03. Recent slide revisions include the
global construction/local decision contrast, gold-border Markov definition,
asymptotic-distribution motivation, compact martingale note, joint-density
acceptance interpretation, and separated-mode trapping demonstration. The
applications section now opens with a gold-border comparison of direct finance
sampling, Bayesian MCMC, and event-driven queue simulation; detailed
qualifications and optional examples remain in speaker notes.

The instructor-approved inference transition distinguishes frequentist,
Fisherian/likelihood, and Bayesian perspectives using the shared Efron–Hastie
reference. MLE is not a prerequisite for Bayes, and normal observations are
only a worked example in speaker notes. Bayesian and queueing topics each
retain one level-two heading with supporting continuation slides. The queue
notebook now highlights residual times, finite-run averages, blocking, and
capacity versus service rate. The instructor has now confirmed review of the
full deck and all four companions.

## Latest slide refinements

Decks 02–03 closing summaries now link the developed applications: travel
time, option pricing, Bayesian inference, and queueing. Keep Deck 03's
applications with their methods on one cumulative recap; Deck 02's application
recap stays in Big Ideas. Applications mentioned only as motivation remain omitted until
they are developed. The convention is recorded in `docs/slide-style.md`.

All five decks now link callbacks and forward references to the relevant
slides and consistently distinguish multidimensional vectors from scalar
coordinates and time arguments. The Keister companion is migrated and locally
validated; its scale-family comparison now distinguishes proposal contributions g_a from cube integrands
h_a. The a=1.6 comparison uses an unbounded cube integrand with finite variance;
the slides and notebook distinguish the boundedness threshold a^2=2 from
the infinite-variance threshold a^2=4.

The September 10 lecture follow-up now includes parallel tempering and a
before/after product-density swap explanation. Discrepancy proceeds from
distributions to empirical samples, then unbiased population estimation and
normalization. The worst-case and GP average-case error interpretations precede
KL and Stein. Stein now has explicit supremum and pairwise-kernel formulas,
using true integral minus sample average. Notebook algorithms are unchanged.

Decks 02–05 have larger Course Map trees at lower right and **This deck** links
at lower left; all five decks use bold, larger current-deck links. Deck 01's
Course Map remains tree-free because the Monte Carlo tree has not yet been
introduced. Tree selections reflect substantive coverage: no Discrepancy
Measures or Estimation/Statistics in Deck 02, no finance in Decks 03 or 05,
and Error Assessment on Deck 03's error derivations. Course-specific
conventions are in `docs/slide-style.md`.
Decks 04–05 also now have Course Map themes; their full content review remains
pending. All five decks render, the revised slides and maps have been visually
checked, and their local navigation links are validated.

Deck 02 now groups mixture sampling and acceptance--rejection under
“Reframing Sampling as Unit-Cube Integration,” with matching Course Map and
section-outline links. The first $d$ uniform coordinates generate a proposal;
$V=U_{d+1}$ selects a component at a fixed threshold or accepts the proposal
at a threshold determined by the other coordinates. Both target expectations
are explicit integrals over $[0,1]^{d+1}$ (a ratio for rejection), followed by
written-out sample-mean approximations using zero-based point indices. Rejection
uses the same points in both means and equals the average over accepted
proposals when at least one is accepted. Preserve this
bridge to later low discrepancy performance: uniform inputs are shared, while
the resulting integrand and its decision boundary determine integration error.
The revised section and formulas render cleanly and have been visually checked.
The original scalar mixture slides and `GeneratingSamples.ipynb` now use the
same order: normal quantile first, component decision last; worked example
inputs are swapped to preserve their results. This ordering is documented in
`docs/slide-style.md`.

The Bayesian, queueing, Metropolis--Hastings, discrepancy, and transport/rejection
companions now pair mathematical plot labels with descriptions, including queue
population, mean parameters, chain states, coordinates, and decision values.
All five notebooks execute with the `qmcpy` kernel and refreshed saved plots;
labels and units have been visually checked. SimPy >=4.1.2 is now recorded in
course `requirements.txt`, installed by local setup and CI, and matched by the
queue notebook's Colab setup. ArviZ remains supplied by QMCPy's `class` extra.

The September 21 Bayesian and queueing refinements are deployed. Queueing now
distinguishes full interarrival and service inputs $U_k,V_j$ from event-state
residual clocks $A_i,S_i$, states the event-driven update sequence explicitly,
defines the event-epoch Markov chain $X_i=(A_i,N_i,S_i)$, and presents the
first four-event trace as a completed example followed by a starred
continuation exercise. The queue helper and companion use the same notation
and accounting conventions. The revised deck renders successfully.

The September 22 queueing pass makes the Markov interpretation explicit: at
event 47, $X_{47}=(A_{47},N_{47},S_{47})$ plus independent future inputs is
enough to continue without the earlier states. Customer clocks $W_j$ remain
separate performance bookkeeping, their updates now accompany the next-event
rules, and the redundant customer-time continuation slide has been removed.
The worked example and all three exercise answer tables were rechecked, and
Deck 03 renders successfully.

## Other pending MATH 565 work

1. Review Deck 04 and then Deck 05 using the instructor-led process, including
   their companion-notebook plans in `notes/TODO-LATER.md`.
2. Complete the remaining Fall 2026 logistics and student-facing page details,
   including assignments, tests, project dates, and visible browser review.

Deck 02 polish and its companion-notebook review are complete for the current
stage. Deck 03 and its four companions are reviewed. Do not reopen those tasks
from older handoff instructions below. Separate presenter/observer Bookings
pages, the QMCPy mixture feature, MCTS, and other deferred extensions remain
in `notes/TODO-LATER.md`; Bookings, mixture support, and MCTS retain their Blue
Dashboard status.

## Deck 02 notebook work — closed September 10, 2026

The instructor confirmed that the remaining companion-notebook task is done,
including review of the Gaussian-mixture and IID/Sobol' sections in
`GeneratingSamples.ipynb`. The combined transport/acceptance--rejection
companion is already reviewed, validated, and linked. The previously planned
separate `FinancialOptionPayoffs.ipynb` does not exist; its creation is no
longer an outstanding requirement for this completed task. Do not reopen the
task solely because that planned file is absent.

## QMCPy acceptance--rejection state

Both the Beta$(2,1)$ and bounded banana examples now use
`qmcpy.AcceptanceRejection` from the course's recorded QMCPy dependency,
with IID uniform drivers, ordinary densities, and the required density
integrals. All ten code cells pass local clean-kernel execution with the
recorded dependencies; all six saved plots have been inspected. Fixed-proposal
experiments retain the acceptance diagnostics without confusing batching
overhead with intrinsic acceptance probability.

The course notebook-page link is included with the validated notebook source.
Separate clean-Colab validation is no longer required. API choices and maintenance details are recorded in
`notes/TECHNICAL-NOTES.md`; the more general classlib sampler remains unchanged.

## Machine handoff — Deck 02 notebooks

The notebook organization is decided:

- Keep `GeneratingSamples.ipynb` as the broad survey and add only the Gaussian
  mixture already taught in Deck 02: $p=0.3$,
  $(\mu_1,\sigma_1)=(-2,0.5)$, and
  $(\mu_2,\sigma_2)=(1,1)$. Place it immediately after the zero-inflated
  exponential. Aim for one short explanatory cell and one executable cell
  showing generated samples against the analytic mixture density.
- Create one focused
  `notebooks/sampling/TransportMapsAndAcceptanceRejection.ipynb`; do not create
  the previously proposed `MixturesAndTransportMaps.ipynb` or a standalone
  `AcceptanceRejection.ipynb`.
- Use the recurring $\operatorname{Beta}(2,1)$ target and
  $\operatorname{Unif}(0,1)$ proposal to compare the exact transport
  $T(z)=\sqrt z$ with acceptance--rejection using $M=2$ and $U\le Z$.
  Continue with the Deck 02 triangular flow, then adapt one bounded nonlinear
  target, its proposal, and its diagnostics from the read-only Fall 2025
  `AcceptanceRejection.ipynb`. Both rejection examples now use
  `qmcpy.AcceptanceRejection`. Do not copy the inherited sampler into the
  course notebook.
  The scalar example makes the method transparent; omit the inherited
  half-normal/exponential example unless instructor review establishes that it
  adds something distinct.
- Treat the triangular-flow target on $\mathbb R^2$ and the bounded
  banana-shaped acceptance--rejection target as different examples, with
  explicit names and domains.
- In the acceptance--rejection explanation, allow the desired density to be
  $c\varrho_{\mathrm{tar}}$, use $U$ for the independent uniform decision
  draw and $W$ for the acceptance indicator, and use the 2025 Bayes
  conditional-density derivation rather than a small-$dz$ argument.
- Use $f$ for a function of the sample, not $h$. Write density evaluations
  with ordinary or sized parentheses, such as
  $\varrho_{\mathrm{tar}}(x)$, never braces around the argument.
- Let Deck 03 call back to the combined notebook instead of repeating its
  inherited acceptance--rejection review. Let Deck 04 return to the same
  scalar pair for the importance weight $2z$.

The detailed content sequence, inherited-source inventory, and validation
order are authoritative in `notebooks/NOTEBOOK_INVENTORY.md`. Use
`slides/02-generating-samples.qmd` as the source of truth for the current
mixture, transport, and acceptance--rejection exposition; use
`slides/04-improving-efficiency.qmd` for the later transport/importance
sampling comparison; use the sibling Fall 2025 repository only as a read-only
source for inherited notebook code. When later editing slides, retain punch
points rather than prose sentences and omit terminal periods. Do not add
student-facing links until a notebook exists, runs from a clean kernel, and
has been reviewed.

If the QMCPy sampler exposes a genuine reusable QMCPy defect, report it
for upstream repair rather than hiding a workaround in course-only code. Do
not remove or alter the more general `classlib` utility merely because this
notebook no longer needs it.

For Deck 03, the three course-owned notebooks retain the non-queueing MCMC
material. Parallel tempering is implemented. The Bayesian notebook uses ArviZ
and links the external PyMC quickstart as an optional supplement; a course-owned
PyMC/NUTS example is only a possible later extension. Do not add emcee now.

The discrepancy notebook's current saved parameters are 1,000 candidate states,
10,000 independent AR reference points, and 1,000 burn-in states. Kernel sums
use exact blocks and cache the reference self-comparison for each length scale.
The candidate/reference draws are independent. A scatter plot can hide repeated
states, and a single-run MMD ranking does not establish an optimal proposal scale.

Before handing back the notebook work, restart and run every edited notebook
with the `qmcpy` kernel, inspect saved output size and warnings, retain the
recorded-commit Colab setup, and render affected pages and
decks after adding links.

## Current state

- The regular classroom is PH 109, as confirmed September 10, 2026. The
  Schedule source is updated and rendered for publication with this checkpoint.
  The published Canvas Welcome page now displays PH 109 and
  the Tuesday/Thursday 10:00 AM meeting time; the saved page is verified.
- `AreWeThereYet.ipynb` and `GeneratingSamples.ipynb` now have consistent
  Colab badges and conditional setup cells. In Colab they clone the current
  course and install the repository's exact recorded `classlib` and `qmcpy`
  commits through public HTTPS submodule URLs; they do not depend on PyPI or a
  moving QMCPy `develop` branch. This preserves access to newer QMCPy work and
  interim `nbviz` support recorded by the course. Both notebooks execute
  cleanly with the local `qmcpy` kernel, and the root site, all five decks, and
  assembled site render cleanly. The shared lazy-import fix is tested and
  published in HickernellAcademicLib commit `615b402`. The current `classlib`
  pin includes the published MathJax 3
  loader from the 332 checkpoint, retains the shared repairs, guides,
  heading-hierarchy convention, and RevealJS `\mLambda` and `\mV` macros, and
  records the standalone-`amsmath`, punch-point, terminal-period, and
  function-delimiter guidance, together with the shared Course Map theme
  guidance. The instructor reports successful Colab
  execution of both current notebooks.
- Assignment 1 is published in Canvas for 20 points, due September 2 at 11:59
  PM. It uses a 20-group self-sign-up set with at most two students per group.
  Its Owen Exercises 1.2 and 2.1, due date, and links appear on the Assignments
  page, Schedule, and Lecture 1. Its title-slide reminder appears only on Deck
  01 because that deck contains the assignment's coverage. The course-hosted
  detail page is authoritative; Canvas links to it and the course Assignments
  page without repeating the exercise details, and a Canvas announcement has
  been posted.
- Assignment 2 is published in Canvas for 20 points, due September 11 at 11:59
  PM Chicago Time. It uses 20 self-sign-up groups limited to two students, one
  shared group grade, and unlimited file-upload attempts. Its Canvas description
  links only to the assignment detail page and Assignments page. Its detail
  page, Assignments entry, Schedule entry, and Deck 02 reminder are live, and
  its all-sections Canvas announcement has been posted.
- Test 1 was administered September 15 in **PH 109** and covered
  **Introduction** and **Generating Samples**. Grading is complete. Canvas
  grades were posted September 20, and the published 100-point **Best Test**
  item will later repeat each student's higher score so that the better of
  Test 1 and Test 2 counts twice within the Tests group. The released answer
  key includes the anonymous score distribution and is linked from the Tests
  page; the same PDF is in the canonical test archive. The Canvas announcement
  remains a draft pending instructor review.
- Test 2 is scheduled for Tuesday, October 27, 2026, in PH 109. Published
  Canvas On Paper assignment `95838` is due at the 11:15 AM class end for
  Everyone in the Tests group. Coverage is Markov Chain Monte Carlo and
  Improving Efficiency (Decks 03 and 04). The all-sections
  [coverage announcement](https://iit.instructure.com/courses/25777/discussion_topics/108092)
  was posted and verified October 15. Schedule, Tests page, and Deck 04's
  title-slide notice are deployed and were verified live October 19.
  Grading is due November 2, 2026. Earlier all-sections announcement
  `106296` is posted. That announcement and the Tests page state that final-exam
  dates will be posted when scheduled by the Registrar and that the cumulative
  examination will emphasize material not covered by Test 1 or Test 2.
- The Fall 2026 project-selection deadline is Friday, September 18. A live
  Illinois-Tech-only Microsoft Form records students' names, A-numbers, project
  type, article citation and PDF or proposed QMCPy feature, and optional QMCPy
  teammate. The course page links the form, the Schedule records its deadline,
  and the page correctly states that a review article must have been published
  less than fifteen years ago. Presenter and
  observer scheduling now uses one Excel sign-up workbook in the private
  Fall 2026 MATH 565 OneDrive Projects folder. It has 30 twenty-minute slots
  on November 23–24, with one morning and one afternoon break each day. The
  roster-based checker is `tools/check_project_bookings.py`; see
  `AUTHOR_WORKFLOW.md` for the repeatable export and audit steps. The 21
  active MATH 565 students initially received editing access to the live
  schedule and view access to the separate approval workbook. Schedule access
  became view-only November 11; see the current final-assignment handoff above.
  A combined all-sections Canvas
  announcement was published September 25. The course-page changes are
  deployed; its live project-page links were verified October 3, 2026.

### Project scheduling handoff — September 25, 2026

- The workbook is `MATH565_Project_Presentation_Signup_Fall2026.xlsx` in the
  private OneDrive `MATH 565 Fall 2026/Projects/` folder. It synced to OneDrive
  and opened in Excel for the web. It has 15
  bookable 20-minute slots each day (30 total): 9:00 AM–noon, excluding
  10:20–10:40 AM; 2:20–5:00 PM, excluding 3:40–4:00 PM. Dates and times,
  headers were checked in the saved workbook.
  The saved workbook now uses the current six-column layout, with 30 bookable
  slots and four explicit, nonbookable break rows. The updated private OneDrive
  copy was uploaded through the browser and checked in Excel for the web on
  September 23. On Mini, the workbook is now visible directly in `Projects/`;
  the temporary `outputs/` folder and generated preview files were removed.
- Student-facing columns are `Presenter(s)` (one name per row), `Project title`,
  and two observer spaces. Teammates use adjacent rows and repeat the same title.
  Team observers use either row once and attend the full 40 minutes; the pair
  counts as one observed project. No A-number or project ID appears in the
  sheet. The project page and `AUTHOR_WORKFLOW.md` describe these rules.
- `tools/check_project_bookings.py` compares a CSV export with a private
  roster CSV (`Name` column). Six synthetic tests pass. It reports quota
  counts and team/observer errors; do not put real student exports or reports
  in Git. A November 11 private draft now passes the actual-roster audit under
  the instructor's enrollment instructions; its approved additions are now
  applied and verified in the live workbook.
- Both workbooks were initially shared only with the 21 active students:
  `Can edit` for scheduling, `Can view` for topic approvals. Scheduling access
  was changed to `Can view` November 11. No broad sharing link exists.
  The updated course page links both workbooks and lists the confirmed Galvin
  Tower 14th Floor West Side Conference Room, October 2 topic deadline,
  November 4 presenter deadline, and November 11 observer deadline. Live-page
  verification completed October 3, 2026.
- The private Forms response workbook is authoritative for approvals and
  comments. The student-facing approval workbook is a manual copy of current
  A-number, status, and comment; see `AUTHOR_WORKFLOW.md` for resubmissions
  and `SUPERSEDED` handling. The combined Canvas announcement is published at
  `https://iit.instructure.com/courses/25777/discussion_topics/106540`.
- October 3 maintenance pass: the live approval workbook was refreshed from
  saved instructor decisions, older resubmissions were marked `SUPERSEDED`
  with earlier feedback retained, and the saved roster view and live course-page
  link were verified. The matching Dashboard task and Academic reminder are
  complete. Use `Update 565 project topics` for subsequent maintenance passes;
  the complete repeatable procedure is in `AUTHOR_WORKFLOW.md`.
- October 3 student-access check: followed the deployed project's approval
  link to the current workbook and verified Manage Access lists the owner
  plus 21 students, each with `Can view`. No group access or broad sharing
  link exists. The web workbook shows the October 3 as-of date. This verifies
  permissions and the website route; no student-account login was tested.
- October 20 maintenance: refreshed the live approval view from saved
  instructor decisions and verified the complete latest-response mapping;
  19 approved topics and two students without submissions remain. All 21
  active students retain `Can view` permission. Two individual project-update
  emails are saved, unsent, in Illinois Tech Mail Drafts for instructor review.
  Student identities, addresses, and assessment records remain private.
- `quarto render pages/project.qmd --to html` succeeded on Mini on September
  25; `git diff --check` and the six Python tests also passed. No completed
  render was obtained on Intel.
- Deck 01 is complete and instructor-approved. Its cumulative Terms to Know
  index links terminology introduced in Decks 02–05, and its approved closing
  transition previews Generating Samples using the transformation
  $\vX=T(\vU)$.
- Deck 02 has completed its initial instructor-led content and visible-layout
  review. Its multivariate-normal development now compares Cholesky and PCA
  factorizations for the same covariance matrix and explains why PCA places
  dominant variance in early coordinates for low discrepancy sampling. Its
  geometric-Brownian-motion sequence now distinguishes mean from median
  growth before specializing to risk-neutral paths. Its option-payoff section
  now includes QMCPy's right and trapezoidal
  arithmetic-Asian discretizations together with discretely monitored lookback
  and barrier payoffs, plus an American-put optimal-stopping formulation. The
  preceding material now separates general geometric Brownian motion from its
  risk-neutral discrete asset-path specialization. Transport maps no longer
  sit under low discrepancy; transport and acceptance--rejection are the two
  children of More Advanced Direct Sampling. The transport sequence now uses
  a \(\operatorname{Beta}(2,1)\) target with a
  \(\operatorname{Unif}(0,1)\) proposal before the triangular flow.
  Acceptance--rejection reuses the same pair by keeping \(Z\) with probability
  \(Z\). Its general derivation follows the 2025 acceptance-indicator \(W\)
  and Bayes' theorem argument and explicitly allows an unnormalized target.
  Deck 04 returns to the pair to contrast the exact transport
  \(T(z)=\sqrt z\) with the varying importance weight \(2z\). Deck 03 uses the
  same target/proposal roles in Metropolis--Hastings.
  The notation $\varrho_{\mathrm{tar}}$ and $\varrho_{\mathrm{prop}}$ is
  intentionally course-wide even where the literature uses other symbols.
  Shrinkage now immediately follows Deck 01's first bias--variance and random
  sampling development, where it demonstrates that accepting bias can reduce
  MSE. Deck 04 refers back to that lesson while keeping its opening sequence
  focused on variance reduction. The revised sequence awaits instructor
  review.
- `notebooks/applications/AreWeThereYet.ipynb` is instructor-approved, executes
  cleanly, and is linked from the notebook page and both travel-time slides.
  Its multiline displays use standalone `align` environments, and its
  standard-deviation results use rich mathematical display rather than
  printing visible dollar-sign delimiters.
- `notebooks/sampling/GeneratingSamples.ipynb` has been migrated with current
  QMCPy distribution, stochastic-process, and financial-option APIs. It
  now presents separate Asian arithmetic-mean and floating-strike lookback
  call subsections, including an IID replication diagnostic for each. It
  executes cleanly, has inspected saved outputs, and is linked from the
  notebook page, the quantile-transform portion of Deck 02, and Deck 02's Big
  Ideas slide. Its simulations are intentionally unseeded so reruns produce
  different realizations.
- `notebooks/NOTEBOOK_INVENTORY.md` now records the deck-to-notebook plan. It
  keeps `GeneratingSamples.ipynb` as a survey with a compact mixture section,
  combines transport maps and acceptance--rejection in one focused companion,
  originally proposed a separate financial-payoff companion, and splits the inherited
  Asian-option and MCMC omnibus material across Decks 02--04 by teaching
  purpose. Deck assignments identify previews, main developments,
  continuations, and retrospective calls rather than exclusive ownership;
  topics and notebooks may span decks.
- The compact Gaussian-mixture section has been added immediately after the
  zero-inflated exponential in `GeneratingSamples.ipynb`, with a component
  choice, conditional normal transform, and sample histogram against the
  analytic density. Its low discrepancy section now compares IID and
  randomized Sobol' sampling using CDF errors and 32 independent repetitions,
  with fitted power-law trends for the median maximum CDF errors.
  Instructor review is complete; the instructor reports successful Colab
  execution of the notebook.
- `TransportMapsAndAcceptanceRejection.ipynb` is now drafted with transport
  first: the Beta(2,1) map, the unbounded triangular flow, the Bayes
  acceptance-indicator derivation, and the same Beta target by rejection.
  Both rejection examples use `qmcpy.AcceptanceRejection` with uniform
  proposals. The bounded 2025 banana example has a proved envelope;
  quadrature supplies the API's density integral, marginal densities, and
  acceptance-probability benchmarks. Local clean-kernel validation of the
  revised notebook is complete, and the instructor has approved the draft.
  The Colab badge now
  targets its Fall 2026 repository path.
  Deck 02 links it from More Advanced Direct Sampling and the scalar
  acceptance--rejection comparison. The course-page link is included with the
  notebook source; separate Colab validation is no longer required.
- `slides/03-markov-chain-monte-carlo.qmd` is a full first-pass conversion of
  the Fall 2025 Keynote deck. It preserves the Markov-chain examples,
  Metropolis–Hastings practice, discrepancy development, MLE and Bayesian
  material, and queueing example; it adds a reproducible random-walk
  Metropolis figure.
- `slides/04-improving-efficiency.qmd` is a full first-pass conversion covering
  transformations, importance sampling, control
  variates, conditional and antithetic Monte Carlo, Latin hypercube sampling,
  low discrepancy methods, randomization, and stopping criteria. It now gives
  exact transport and importance sampling a common correction-weight formula
  and compares them with the recurring \(\operatorname{Beta}(2,1)\) scalar
  example, including a reversal in their variance ranking for two choices of
  \(f\). It adds an executable IID/LHS/Sobol' comparison.
- `slides/05-selected-topics.qmd` is a full first-pass conversion covering
  parallel computing, gradient and stochastic-gradient descent, and two-level
  and multilevel Monte Carlo. It adds an executable gradient-path comparison.
- Deck 03 and its four companions are instructor-reviewed as of September 10,
  2026. Decks 04–05 remain first drafts awaiting instructor review.
- MCTS is developed as a separate introductory section in Deck 05; instructor review remains pending.
- The root website and all five decks render with the `qmcpy` kernel, and the
  assembled site's local links resolve.
- Fall 2025 dates, tests, assignments, Mentimeter prompts, feedback responses,
  and other semester-specific logistics were omitted during conversion.
- The M5 batch-conversion commit has been incorporated on the Mini together
  with the Mini's Deck 01 transition, PH 108 schedule correction, MCTS
  decision, and deferred-work notes. A read-only Intel audit found no
  unpublished work, commits, stashes, or dirty submodules there.

## Optional later reference work for Deck 03

- Should the Hickernell (1998) and Gretton et al. (2012) discrepancy references
  be added to shared `classlib` metadata and cited in Deck 03?

## Constraints

- Treat Decks 04–05 as first drafts for individual instructor review. Deck 03
  and its four companions have completed instructor review.
- Use Decks 01 and 02 as the local presentation and navigation prototypes
  without reopening their approved lecture content during Deck 03 review.
- Strip out Fall 2025-specific logistics, including references to that
  semester's assignments, tests, announcements, and dated events.
- Keep course-specific content in this repository and promote only genuinely
  reusable infrastructure to `classlib` after demonstrated reuse.
- In Colab, install the course's recorded `classlib` and `qmcpy` commits rather
  than assuming PyPI or a moving QMCPy branch contains every required feature.
- Keep `qmcpy`, the test archive, and reference repositories read-only.
- Preserve the Fall 2025 examples while improving notation, mathematical
  layout, semantic emphasis, and gaps in visual explanation.
- Keep MCTS in Deck 05, Selected Topics, rather than the MCMC deck.

## Deck 03 notebook handoff — complete September 10, 2026

- All four Deck 03 companions are instructor-reviewed; local validation is complete.
- Their notebook-page links are rendered and published. Separate clean-Colab
  validation is not required.

## Deck 02 maintenance and later polish

- Preserve the recorded-commit Colab setup and address reported runtime problems;
  separate clean-Colab execution is not a publication prerequisite.
- `GeneratingSamples.ipynb` is instructor-approved.
- Every retained Deck 02 companion notebook is migrated, validated with the
  `qmcpy` kernel, and linked appropriately; decisions to combine or omit other
  inherited notebooks are recorded.
- Deck 02 has received its polish pass for the current stage, renders cleanly,
  independently of the completed Deck 03 review; later decks may add calls to the
  same notebooks or motivate coherent extensions.

## Assignment 3 Canvas closeout

- September 17, 2026: verified both deployed course-page links and published
  Canvas Assignment 3 (104697), 20 points, due September 25 at 11:59 PM Chicago,
  unlimited file uploads for Everyone. Assignment 3 Groups (1738) has 20
  self-sign-up groups limited to two students; submission and grade are shared.
- Instructor approved publication. All-sections announcement 105901,
  “Assignment 3 is on the course website,” was posted and verified at 10:30 PM.
  https://iit.instructure.com/courses/25777/discussion_topics/105901
- The schedule Date column keeps each weekday, month, and day on one line;
  verified at 639- and 1400-pixel browser widths.

## Assignment 4 Canvas closeout

Assignment 4 (Owen Exercises 11.5 and 11.6) and its all-sections announcement
were published and verified on September 30, 2026 after instructor approval.
The assignment is 20 points, due October 7 at 11:59 PM America/Chicago,
assigned to Everyone, with file uploads and unlimited attempts. Saved settings
confirm shared group submissions and grades using Assignment 4 Groups
(group set 1757): 20 self-sign-up groups, limit two students per group.

- Assignment: https://iit.instructure.com/courses/25777/assignments/105796
- Announcement: https://iit.instructure.com/courses/25777/discussion_topics/106931
- Group set: https://iit.instructure.com/courses/25777/groups#tab-1757

Website checkpoint `e9906ca` is pushed to `origin/main`; deployment succeeded
and both public course links were verified. The full website and all five
decks render successfully; all new assignment links resolve. The Assignment 4
page, schedule tables, and Deck 03 reminder passed visible browser review.
Only the pre-existing standalone shared bio snippet image-path issue remained
in the whole-site link scan; the welcome-page image resolves.

The Dashboard and handoff are reconciled. The automatic announcement-closeout
rule is recorded in `AGENTS.md` and `AUTHOR_WORKFLOW.md`.

## Canvas homework and quiz setup — October 9, 2026

All six numbered homework assignments are 20 points. The Assignments group
drops one lowest score and excludes the unchanged 10-point Diagnostic Survey
with Never Drop. No quizzes are listed in the MATH 565 schedule.

Assignment 5 has completed publication and grading release; its current record
appears above. Assignment 6 [106679](https://iit.instructure.com/courses/25777/assignments/106679)
was subsequently configured and published November 6; see **Assignment 6 —
published November 6** above for the verified settings and announcement.
Do not recreate its group set, assignment, or announcement.

The student-facing Assignments page now records the 20-point homework and
lowest-score-drop policy, including the Diagnostic Survey exception.
Affected pages render successfully and pass desktop/390-pixel browser layout
checks. The policy updates have successful publishing and Pages deployment runs,
verified October 9.

## Copula sampling addition — October 9, 2026

Generating Samples now includes four slides after the PCA factorization:
copulas and marginal quantile transforms, Gaussian-copula sampling, a
reproducible dependent-exponential Python example, and three transformation
scatterplots. The latent-normal versus target Pearson correlation distinction
is explicit. Introduction's cumulative terms index links Copula and Gaussian
copula to their first substantive treatment.
October 15 refinements highlight possible dependence of the uniform marginals,
credit Abe Sklar with a biographical link, and distinguish Gaussian latent
normals from freely chosen target marginals. The three supporting slides
are marker-free continuations; the section outline lists the copula overview.
Low Discrepancy Sampling in Deck 04 now keeps five main outline entries;
component-by-component construction, RQMC variance, randomized cost, cost
comparison, and the same-RMSE IID/RQMC comparison are continuations with their
existing anchors preserved. The
stopping section develops replication intervals, pilot limitations, and
allocation/coverage tradeoffs before the comparison. The website Related
menu now links to MATH 332 Fall 2026.

October 19 refinements explicitly connect the independence copula to the
ordinary coordinatewise quantile transport. The Gaussian algorithm recalls
the standard-normal input distribution and explains uniformity using
$R_{jj}=1$; any target marginals are allowed, with continuity ensuring a
unique copula representation. The transformation plots compare Gaussian
and independence copulas using the same 400 seeded normal draws, blue and
orange dots at 70% opacity, and exponential targets on log-log axes with
common sample-based limits. The instructor reviewed these plots. The new
Deck 04 digital-sequence continuation passes visible layout review; its
final two points remain an in-class exercise with answers in presenter notes.

Both affected decks render successfully with the qmcpy kernel. The numerical
example and visible slide, outline, index, and Big Ideas layouts pass review.
This addition prepares future teaching; it does not change the recorded 2026
lecture coverage. An optional Selected Topics extension remains a later
decision in `notes/TODO-LATER.md`. These slide changes are included in the October 9 teaching Checkpoint.

## Assignment 3 grading release — October 9, 2026

The instructor-reviewed Assignment 3 grades and individual feedback are posted
to Everyone in Canvas. Shared group grades were verified. The all-sections
announcement was published and its saved text verified:
[Assignment 3 grades and feedback are posted](https://iit.instructure.com/courses/25777/discussion_topics/107709).
The matching Dashboard grading task and Academic reminder are complete.
Private grading records remain in the private course homework workspace.

## Assignment 4 grading release — October 21, 2026

The instructor-reviewed grades and individual feedback are posted to Everyone.
Current groups, group propagation, saved comments, and “All grades posted”
were verified. Test Student remains ungraded. The approved all-sections
announcement is published and its saved text and audience are verified:
[Assignment 4 grades and feedback are posted](https://iit.instructure.com/courses/25777/discussion_topics/108622).
The Dashboard grading task and matching Academic reminder are complete;
announcement review is closed. Private grading records contain the detailed
verification. The instructor's Gradebook view is preserved, and the published
announcement is available in its own tab. No grade reload or duplicate
announcement is needed.

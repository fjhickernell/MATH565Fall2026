# MATH 565 Fall 2026 Construction Status

This checklist is the durable record of how the repository was built.
Completed items remain checked and visible. Unfinished tasks remain ordered
approximately by intended execution, and new work should be inserted into the
appropriate phase rather than appended indiscriminately.

## 1. Repository foundation

- [x] Create the authoritative course repository.
- [x] Establish the root Quarto website skeleton.
- [x] Add the `classlib` and `qmcpy` submodules.
- [x] Create the core `pages/`, `slides/`, and `assets/` directories.
- [x] Add the course landing page and basic website navigation.
- [x] Add `README.md` with the course purpose and local setup instructions.
- [ ] Confirm that a fresh clone with recursive submodules installs all
  documented dependencies successfully.

## 2. Project governance and durable memory

- [x] Add `AGENTS.md` with repository boundaries, safeguards, and completion
  behavior.
- [x] Add `PLAN.md` with the project vision, target architecture, and durable
  development strategy.
- [x] Add `AUTHOR_WORKFLOW.md` with author setup, preview, render, and
  publishing procedures.
- [x] Document the minimal-input assignment workflow, standing Canvas defaults,
  consolidated publication confirmation, and end-to-end verification steps.
- [x] Document the private assignment-grading preparation workflow, including
  Canvas download fallback, submission reconciliation, and tracker setup.
- [x] Add `STATUS.md` as the permanent phase-organized construction record.
- [x] Reconcile project documentation and style guides after establishing the
  prototype course conventions.

## 3. Website framework

- [x] Configure the root Quarto website project.
- [x] Create initial course-page source files.
- [x] Verify that GitHub Actions renders the site successfully.
- [ ] Complete student-facing website pages, see `_quarto.yml`
  navbar:
  - [ ] Welcome (`index.qmd`)
    - [x] Verify course title, semester, and course identity.
    - [x] Review and update the course description.
    - [x] Verify instructor information, photograph, and links.
    - [x] Publish and verify the live Canvas Welcome page's Instructor and
      Course resources sections, retained contact details and office-hours
      booking link (November 9, 2026).
    - [x] Add a public-safe Math Tutoring Center notice that routes enrolled
      students through Canvas to the live coordinator-maintained schedule.
    - [x] Review textbook and recommended resources.
    - [x] Add Nuyens’s 2026 lattice-rule lecture notes to recommended resources
      using the shared papers registry and public arXiv link.
    - [x] Review prerequisites and requirements.
    - [x] Review course objectives and outline.
    - [x] Match the Course Objectives to the syllabus and show them before the
      Course Outline.
    - [x] Reconcile the outline with coverage through October 6 and projected
      remaining units, totaling about 40 lecture hours; condense subtopics and
      use Improving Efficiency consistently (October 8, 2026).
    - [x] Reconcile Improving Efficiency completion and October 29 pacing:
      about 9 classroom hours for the completed unit and 13 projected for
      Selected Topics; align its outline order with the developed deck.
    - [x] Reconcile Selected Topics' November 17 classroom conclusion and
      optional November 19 Q&A: record about 8 taught classroom hours for
      Selected Topics and 35 across the five units; leave the MCTS companion
      for independent exploration and count project presentations separately.
    - [x] Count project presentations separately as about 1 hour of student
      class time per student: present once and observe twice.
    - [x] Verify “Where to Find It” and other internal course links.
    - [x] Review assessment categories, percentages, and links.
    - [x] Correct Markdown and Quarto formatting issues.
    - [x] Validate Quarto rendering and generated page structure.
    - [ ] Inspect the visible page layout in a browser.
  - [ ] Stats Qs (`classlib/classlib/quarto/pages/stats-qs.qmd`)
    - [x] Verify navbar link.
    - [x] Verify page renders correctly.
    - [ ] Inspect visible browser layout.
    - [x] Confirm no course-specific customization is presently required.
  - [x] Schedule (`pages/schedule.qmd`)
    - [x] Create the Fall 2026 Tuesday/Thursday meeting calendar.
    - [x] Verify the August 18 start date and December 3 final regular
      meeting.
    - [x] Mark Thanksgiving Day, November 26, as no class.
    - [x] Record the classroom as PH 109 (room change September 10, 2026).
    - [x] Add a TBA final-exam entry for the following week.
    - [x] Replace the final-examination placeholders in the Schedule and
      assessment page with Wednesday, December 9, 2026, 8:00–10:00 AM
      America/Chicago (CST), PH 109, confirmed by the Registrar.
    - [x] Reserve Assignment 4, 5, and 6 due dates on October 7,
      October 21, and November 13 with details pending.
    - [x] Leave unknown topics, materials, and additional dates blank.
    - [x] Audit all nine instructional Panopto recordings from August 18
      through September 17; reconcile actual coverage and covered-deck links,
      preserving assessment and deadline entries.
    - [x] Record the historical audit and September 22 continuation in
      `notes/LECTURE-UPDATES.md`; the next calendar occurrence is annotated.
    - [x] Include the historical schedule audit in the September 17 Checkpoint
      and verify the resulting remote deployment.
    - [x] Reconcile the remaining lecture rows through the December 3 final
      review against the recordings in the [lecture ledger](notes/LECTURE-UPDATES.md).
    - [x] Validate Quarto rendering and generated page structure.
    - [x] Inspect every monthly table at desktop and phone widths; correct
      cramped Week/Date columns and phone wrapping.
  - [ ] Notebooks (`pages/notebooks.qmd`)
    - [x] Introduce the role of notebooks in MATH 565.
    - [x] Organize future links under Sampling, Applications, and
      Performance.
    - [x] Clearly mark notebook migration as in progress without adding
      placeholder links.
    - [x] Record the detailed Fall 2025 inventory, target paths,
      dependencies, concerns, and migration order in
      `notebooks/NOTEBOOK_INVENTORY.md`.
    - [ ] Create the target directories and migrate notebooks incrementally
      according to `notebooks/NOTEBOOK_INVENTORY.md`.
      - [x] Create the Sampling, Applications, and Performance directories.
      - [x] Migrate the Deck 04 Keister and conditional Monte Carlo notebooks,
        and create the Asian option variance-reduction companion with a
        discretely monitored lookback call; execute all three in clean local
        `qmcpy` kernels and review their saved figures (September 28, 2026).
      - [x] Use QMCPy IID/Sobol' sampling and Gaussian/Brownian transformations
        in the three Deck 04 companions; use FinancialOption for the lookback
        payoff and European reference price. Preserve the Asian-call model,
        execute all three with pinned dependencies, check native-integrand
        agreement, and inspect all four figures (October 1, 2026).
      - [x] Build and link the Deck 04 low discrepancy constructions companion:
        early-point generator recovery, randomization, projections, and a fixed
        Keister comparison; clean `qmcpy` execution and five figures checked
        (October 5, 2026).
      - [x] Audit the efficiency companions: expand lookback to the eight-method
        Asian comparison, add equal-cost IID antithetic comparisons, charge
        independent control pilots and sample generation in timing tables,
        block Asian density calculations, and align empirical-distribution
        notation. All five affected notebooks execute cleanly with pinned
        dependencies; Asian Sobol', lattice, and Halton variants pass
        (October 8, 2026).
      - [x] Add a lattice/Sobol' chooser to Generating Samples and Asian Option
        Variance Reduction; compare low discrepancy sampling plain, with drift,
        with control, and with both. Both complete notebooks execute cleanly
        with each choice; changed figures checked (October 5, 2026).
      - [x] Default Asian Option Variance Reduction to Sobol' with lattice and
        Halton alternatives; preserve weekly d=52, n=2**14, and tolerance=0.05.
        All three choices execute cleanly and meet the tolerance; saved Sobol'
        figure checked (October 5, 2026).
      - [x] Compare CMC density estimates with histograms and KDE; add weekly
        arithmetic-Asian average and call-payoff distributions, including the
        zero-payoff atom. Clean execution, mathematical consistency checks,
        and four-figure review passed (October 5, 2026).
      - [x] Add histogram/KDE/CMC formulas and Asian-density conditioning,
        density, and payoff-atom math to Deck 04; align notebook formulas and
        update Deck 01 terms index. Both decks rendered and changed slides
        visually checked (October 5, 2026).
      - [ ] Complete instructor review of the constructions companion; replace
        its isolated Kronecker helper after the new QMCPy API is pulled in and
        intentionally pinned, then revalidate.
      - [x] Migrate `AreWeThereYet.ipynb` to Applications with modern minimal
        `classlib`/`nbviz` initialization and validate clean execution.
      - [x] Complete instructor review of `AreWeThereYet.ipynb` and finalize
        its mathematical explanations, plots, and method previews.
      - [x] Migrate `GeneratingSamples.ipynb` to Sampling using current QMCPy
        distribution, stochastic-process, and financial-option APIs; validate
        clean execution and saved outputs.
      - [x] Record a cross-deck notebook plan that keeps survey, sampling
        method, application, and performance narratives coherent while
        allowing topics and notebook calls to span multiple decks.
      - [x] Decide the Deck 02 notebook split: a compact Gaussian-mixture
        addition to `GeneratingSamples.ipynb` and one combined
        `TransportMapsAndAcceptanceRejection.ipynb` companion.
      - [x] Add and validate the compact Gaussian-mixture section in
        `GeneratingSamples.ipynb`.
      - [x] Draft and locally validate
        `TransportMapsAndAcceptanceRejection.ipynb` from the Deck 02 transport
        sequence and a narrowed migration of the inherited
        acceptance--rejection notebook.
      - [x] Close the remaining Deck 02 companion-notebook task, including
        GeneratingSamples mixture and IID/Sobol' review (September 10, 2026).
        The proposed separate financial-payoff notebook was not created; it
        is no longer an outstanding requirement for this task.
      - [x] Complete instructor review of the combined transport/acceptance--rejection
        notebook and add its Colab badge and Deck 02 links.
      - [x] Use pinned QMCPy-native acceptance--rejection for both targets;
        validate all ten code cells locally and inspect all six saved plots.
      - [x] Add the combined notebook’s course notebook-page link; the instructor
        waived separate clean-Colab validation as a publication prerequisite.
      - [x] Confirm successful Colab execution of `AreWeThereYet.ipynb` and
        `GeneratingSamples.ipynb` (reported by the instructor).
      - [x] Migrate the complete non-queueing 2025 MCMC material into
        `MetropolisHastings.ipynb`, `BayesianMCMC.ipynb`, and `Discrepancy.ipynb`.
        Include the existing acceptance--rejection comparison, separated-mode
        trapping, parallel tempering, exact posterior benchmarks, and MMD.
        Validate all three in clean local `qmcpy` kernels and inspect saved figures.
      - [x] Link the three locally validated MCMC notebooks from their matching
        Metropolis--Hastings, discrepancy, and Bayesian sections in Deck 03.
      - [x] Highlight MH consecutive-repeat counts and their acceptance-rate
        complement; validate whole-run, retained-run, and tempering accounting.
      - [x] Clarify negative off-diagonal MMD estimates in Deck 03 and its
        companion notebook, with an exercise distinguishing IID and MCMC pairs.
      - [x] Add the three MCMC notebook-page links under the instructor’s
        policy accepting the established Colab setup without separate validation.
      - [x] Complete instructor content review of the three MCMC notebooks.
      - [x] Migrate `QueueSimulation.ipynb` using SimPy for single-server and
        drive-through blocking models, with finite-run accounting and benchmark
        comparisons; add its notebook-page and Deck 03 links.
      - [x] Add eight deterministic checks for queue paths, blocking, accounting,
        and stopping rules; validate all four Deck 03 companions in clean local
        kernels without warnings and inspect the queue notebook’s four figures.
      - [x] Complete instructor content review of the queueing companion.
      - [x] Add descriptive text and units to mathematical plot labels across
        the Bayesian, queueing, Metropolis--Hastings, discrepancy, and
        transport/rejection companions; execute and visually check all five.
      - [x] Record SimPy >=4.1.2 in course requirements and install the course
        requirements during local setup and CI.
    - [ ] Add notebook links only after each target exists and passes
      validation.
      - [x] Link the validated `AreWeThereYet.ipynb` from the Applications
        section.
      - [x] Link the validated `GeneratingSamples.ipynb` from the Sampling
        section and Deck 02.
    - [x] Validate Quarto rendering and generated page structure.
    - [ ] Inspect the visible page layout in a browser.
  - [ ] Assignments (`pages/homework.qmd`)
    - [x] Prepare Assignment 6 as Owen Exercises 15.1 and 16.4, due November 13
      at 11:59 PM Chicago; update its detail page, Assignments table, Schedule,
      existing Canvas metadata (106679), and Improving Efficiency reminder.
      Website and all five decks render; all 1,333 canonical link/asset
      references pass. Live assignment pages pass desktop/phone review;
      Schedule table bounds and Deck 04 title notice are verified November 6.
    - [x] Deploy and verify Assignment 6's public links; publish Canvas 106679
      with unlimited file uploads, shared submission/grade and 20 self-sign-up
      groups limited to two (group set 1837). All Sections announcement 109886
      posted and verified November 6 at 8:38 PM CST after explicit approval.
      Reopened assignment settings and announcement audience are verified;
      Dashboard publication action closed, grading deadline November 19 retained.
    - [x] Verify the Assignment 6 grade release and publish
      [Assignment 6 grades are posted](https://iit.instructure.com/courses/25777/discussion_topics/111799)
      to All Sections, December 4 at 4:04 PM CST. The Canvas announcement
      and its audience are verified. Dashboard grading action closed.
    - [x] Post the saved Assignment 6 feedback and verify each comment in the
      intended student's Canvas Grades view (December 5, 2026).
    - [x] Prepare Assignment 5 as Owen Exercises 8.4 and 8.20, due October 21
      at 11:59 PM Chicago; add course-page links, metadata for existing Canvas
      item 106678, and the Improving Efficiency title-slide reminder.
      Full website/slide rendering, assembled links, and desktop/mobile layout
      checks pass (October 12, 2026).
    - [x] Verify Assignment 5's live public links and publish Canvas 106678:
      20 points, October 21 at 11:59 PM Chicago, file uploads, unlimited
      attempts, and shared group submission/grade with 20 self-sign-up groups
      limited to two (group set 1784). All Sections announcement 107879 posted
      and verified October 12, 2026. Dashboard/reminder publication task closed;
      original grading deadline October 27.
    - [x] Complete private Assignment 5 grading preparation and current Canvas
      reconciliation (October 31, 2026).
    - [x] Load and verify the instructor's completed Assignment 5 grades and
      feedback under manual posting (October 31, 2026); prepare an unpublished
      grades-posted announcement from the workbook's general comments.
    - [x] After instructor review and explicit approval, post Assignment 5
      grades/feedback to Everyone and verify “All grades posted” and released
      feedback visibility (October 31, 2026). Publish and verify the approved
      all-sections [grades-posted announcement](https://iit.instructure.com/courses/25777/discussion_topics/109427);
      close Dashboard grading/review actions and preserve the private records.
    - [x] Record the 20-point homework and lowest-score-drop policy, protect
      the 10-point Diagnostic Survey from dropping, and save unpublished
      Canvas placeholders for Assignments 5–6 (October 9, 2026).
    - [x] Prepare Assignment 4 as Owen Exercises 11.5 and 11.6, due October 7
      at 11:59 PM Chicago; save unpublished Canvas draft 105796 and its metadata.
    - [x] Deploy and verify the public Assignment 4 and Assignments pages
      after checkpoint `e9906ca` on September 30, 2026.
    - [x] Configure Assignment 4's 20 self-sign-up groups (limit two), shared
      submission/grade, and unlimited file uploads; publish assignment 105796
      and all-sections announcement 106931 after instructor approval on
      September 30, 2026; verify saved settings and publication.
    - [x] Load, verify, and post the instructor-approved Assignment 4 grades
      and feedback to Everyone on October 21, 2026. Verify current groups,
      group propagation, saved comments, and “All Grades Posted”; preserve
      private grading records. Publish and verify the instructor-approved
      all-sections [grades-posted announcement](https://iit.instructure.com/courses/25777/discussion_topics/108622)
      on October 21; close the Dashboard grading/review tasks and matching
      Academic reminder.
    - [x] Create the initial Fall 2026 assignments-page structure.
    - [x] Create the `assignments/` source directory and an Assignment 1
      Quarto template based on the architecture and course-material
      references.
    - [x] Record the currently established assignment ground rules.
    - [x] Require every submitted filename to identify all group members and
      every file's contents to include each member's full name and A-number.
    - [x] Leave assignment details and due dates pending rather than inventing
      them.
    - [x] Finalize Assignment 1 as Owen Exercises 1.2 and 2.1, due September
      2; publish it in Canvas with its assignment-specific pair group set and
      website-only linked description; add the deadline to the assignments
      page, Schedule, and Lecture 1; and post the Canvas announcement.
    - [x] Finalize Assignment 2 as Owen Exercises 4.5 and 4.19, due September
      11, and add the deadline to its detail page, the assignments page,
      Schedule, and Lecture 2.
    - [x] Publish Assignment 2 in Canvas for 20 points with its
      assignment-specific pair group set and a description linking only the
      assignment detail page and Assignments page, then post its Canvas
      announcement after the course website changes are live.
    - [x] Prepare Assignment 3 locally as Owen Exercises 5.4 and 5.13, due
      September 25; save unpublished Canvas draft 104697 for 20 points and
      unlimited file uploads.
    - [x] Commit and push Assignment 3 website sources (`fcbb207`).
    - [x] Verify the deployed Assignment 3 links, configure its separate pair
      group set, and publish its Canvas assignment and announcement after
      instructor approval. Verified September 17; announcement 105901 posted
      to All Sections at 10:30 PM.
    - [ ] Add assignment entries and due dates as they are finalized.
    - [x] Validate Quarto rendering and generated page structure.
    - [ ] Inspect the visible page layout in a browser.
  - [ ] Tests (`pages/tests.qmd`)
    - [x] Create the initial Fall 2026 tests-page skeleton and provisional
      instructions.
    - [x] Add and initialize `HickernellTestArchive` at
      `assets/tests/archive`.
    - [x] Leave test dates, coverage, rooms, final-exam details, and current
      PDFs marked TBA.
    - [x] Connect the shared archive-search instructions and dynamic MATH 565
      archive listing.
    - [x] Adopt the established test and examination instructions.
    - [x] Add the take-home final's AI and nonhuman-resource permissions,
      individual-work and submission rules, and November 25 Canvas release
      date to the Tests page and Schedule; take-home submission is due
      December 9 at 8:00 AM, the start of the in-class final.
    - [x] Require individual Canvas file-upload submission for the take-home
      final, with no hard-copy hand-in, following the October 30 instruction.
    - [x] Create and verify both unpublished Canvas final items in the 40%
      Final Exam group: 35-point take-home with individual file uploads,
      November 25 availability and December 9 at 8:00 AM deadline; 65-point
      in-class with on-paper submission and December 9 at 10:00 AM due time.
    - [x] Publish the November 25 take-home final in Canvas and verify both
      student files in Student View.
    - [x] Post and verify the take-home final availability announcement for
      both sections, with the assignment link and submission deadline.
    - [x] Complete and review the private Test 2 draft.
    - [x] Publish Test 2 solutions and anonymous score distribution on the
      Tests page and test archive; verify successful deployment and identical
      live PDFs. Send the class notice through Canvas Inbox to all current
      students in both sections and verify “Message sent!”
    - [x] Schedule Test 2 for October 27 in PH 109; set the published
      On Paper Canvas item for 11:15 AM; add the date to the course
      website sources; and post the all-sections announcement.
    - [x] Confirm Test 2 coverage as Markov Chain Monte Carlo and Improving
      Efficiency; update Schedule, Tests page, and Deck 04 title-slide notice;
      post and verify all-sections Canvas coverage announcement `108092`
      (October 15). Local renders pass; live deployment verification remains pending.
    - [x] State that final-examination dates will be posted when scheduled by
      the Registrar and that the cumulative examination will emphasize
      material not covered by Test 1 or Test 2.
    - [ ] Finalize remaining assessment coverage and current PDF links.
    - [x] Validate recursive submodule initialization and archive enumeration.
    - [x] Validate Quarto rendering and generated page structure.
    - [ ] Inspect the visible page layout in a browser.
  - [ ] Project
    - [x] Configure the Project navbar entry as a dropdown.
    - [x] Add Topic Selection & Presentation Scheduling linking to
      `pages/project.qmd`.
    - [x] Add Project Assessment linking to
      `pages/project-assessment.qmd`.
    - [x] Use the MATH 563 project page as the structural reference.
    - [x] Carry forward relevant MATH 565 Fall 2025 project content.
    - [x] Replace unavailable Fall 2026 links and scheduling resources with
      TBA.
    - [x] Separate topic-selection and presentation-scheduling guidance from
      assessment criteria.
    - [x] Validate Quarto rendering and generated page structure.
    - [x] Verify both Project dropdown links in the generated navigation.
    - [x] Finalize Fall 2026 links, dates, deadlines, scheduling tools, and
      presentation logistics.
      - [x] Set the November 23–24 presentation windows, four 20-minute
        breaks, and 30 bookable 20-minute slots; prepare an Excel
        sign-up workbook and a roster-based quota checker.
      - [x] Grant active students editing access to the schedule and view
        access to the approval sheet; finalize the room, sign-up deadlines,
        and immediate assessment hand-in procedure; publish the combined
        Canvas announcement.
      - [x] Deploy the updated project page and verify both restricted
        workbook links on the live site.
      - [x] Refresh the October 3 topic approvals, preserve resubmission
        history with `SUPERSEDED`, and verify student view permissions.
      - [x] Close student editing under instructor direction and prepare a
        private roster-audited schedule-completion draft preserving all
        existing signups (November 11).
      - [x] Apply the instructor-approved draft to the live workbook, verify
        complete quotas and read-only student permissions, and standardize
        body fonts without assignment highlights (November 11).
      - [x] Update and validate the Project and Schedule wording identifying
        final presentation and observation assignments (November 11).
      - [x] Verify the instructor-published All Sections final-schedule
        announcement and its course-page links (November 11).
    - [ ] Inspect the visible page layout and dropdown behavior in a browser.
  - [ ] Policies (`classlib/classlib/quarto/pages/policies.qmd`)
    - [x] Add a detailed instructor statement describing how ChatGPT and Codex
      support course preparation, verification, and maintenance, and link to it
      from an abbreviated early slide in Deck 01.
    - [ ] Verify that institutional offices, personnel, contact details, and
      policy links are current for Fall 2026.
  - [ ] Accessing repo
    (`classlib/classlib/quarto/pages/git-clone-update-with-submodules.qmd`)
    - [x] Confirm that generic `REPO_URL` and `MATHXXXSpring20YY` placeholders
      are intentional because this is a reusable `classlib` page.
  - [x] Interesting articles & links
    (`classlib/classlib/quarto/pages/interesting-articles-links.qmd`)
  - [x] IMS Student Membership
  - [x] SIAM Student Membership
  - [x] MATH 476 — Statistics
  - [x] MATH 563 — Mathematical Statistics
  - [x] QMCPy
- [x] Create the initial project-assessment page
  (`pages/project-assessment.qmd`).
- [x] Configure course-page metadata.
- [x] Confirm that shared website styling and resources are sourced from
  `classlib` where appropriate.

## 4. Validation and deployment

- [x] Complete the November 2 source accuracy/clarity audit of all five decks,
  including examples, exercise answers, conditions, notation and embedded code.
  Full website/five-deck renders, all 18 Python cells and 634 local deck
  links/assets pass; findings are in `notes/DECK-AUDIT.md`. Instructor/visual
  review remains separate and open.
- [x] Correct the December 1 accuracy, clarity and coverage findings across all
  five decks and both affected notebooks. Verify every rendered screen at two
  presentation sizes, all 713 local references and all 22 embedded Python
  cells. [Findings and verification](notes/DECK-AUDIT.md#verification-of-the-corrected-decks)
- [x] Render the complete website successfully from a clean local setup.
- [x] Render the complete slide project successfully.
- [x] Stage slide output beneath the website output and verify the combined
  site.
- [ ] Validate internal links, external links, navigation, assets,
  mathematical notation, and executable examples.
- [x] Verify that generated output remains excluded from `main`.
- [x] Correct the GitHub Pages workflow to retain the parent-recorded recursive
  submodule commits without moving-branch overrides.
- [x] Validate GitHub Pages using the parent-recorded recursive submodule
  commits.
- [x] Establish and validate automated GitHub Pages deployment.
- [x] Validate shared tree asset paths in the staged output and published
  GitHub Pages slides.
- [ ] Confirm that the published site matches local validated output.

## 5. Slide framework

- [x] Create an independent RevealJS Quarto project under `slides/`.
- [x] Add slide-project configuration and metadata.
- [x] Add the initial numbered slide source and metadata entry.
- [x] Register the five Fall 2026 decks using the Fall 2025 lecture titles.
- [x] Add placeholder Quarto sources for decks awaiting conversion.
- [x] Connect previous/next deck navigation across all five decks.
- [x] Establish the Course Map and per-section outline conventions.
- [x] Audit heading levels and section indexes across all five decks; group
  supporting material as continuations, split Random Vectors from Stochastic
  Processes and Option Pricing, and preserve the Big Ideas exceptions
  (October 31, 2026).
- [x] Expand Introduction's cumulative Terms to Know index to 134 entries on
  seven alphabetic slides; correct substantive destinations, preserve old range
  anchors, and verify rendered links and layouts (October 31, 2026).
- [x] Derive the antithetic variance formulas in visible continuation slides:
  distribution preservation, parity, uncorrelated parts, independent-pair
  averaging, and the covariance of the sum/difference pair (October 31, 2026).
- [x] Standardize all Course Maps at 36% course decks, 4% gutter, and 60%
  deck contents; add Teaser Trailer to Introduction and the sampling pipeline
  to Generating Samples beneath In this deck.
- [x] Add the vector uniform-input, conditional-proposal, and accept-or-stay
  theme to the MCMC Course Map, identifying the target law at stationarity.
- [x] Add larger whole-deck topic trees to Course Maps in Decks 02–05, with
  substantive topic selections, lower-left This deck links, and bold current
  deck emphasis; add themes to Decks 04–05 and validate layouts.
- [x] Audit Decks 02–03 navigation markers against taught content, including
  Error Assessment for the worst-case and GP error derivations.
- [x] Add the independence sampler after Deck 03's general MH acceptance-ratio
  explanation, with the ideal-proposal exercise and presenter notes. Place
  the three-way importance-ratio comparison in Deck 04 after the ordinary IS
  examples and self-normalization sequence, preserving the teaching order.
  Update the section outline and Deck 01 terms index. All three affected decks render; source
  and link checks pass. Visual inspection and instructor review remain in
  `notes/NEXT.md`.
- [x] Develop self-normalized IS in Deck 04 after the ordinary IS examples,
  including posterior means by likelihood weighting, bias and consistency,
  fixed-proposal acceptance–rejection conditional on a nonempty accepted set,
  and exact transport with an unknown normalizer. Use `\varrho` for densities
  and `\rho` for correlation. Keep the normalization additions out of Decks
  02–03; update the Deck 01 index and closing Big Ideas. Affected renders,
  local slide-fragment links across all five decks, and exact finite-example
  checks pass.
  Instructor and visual review remain in `notes/NEXT.md`.
- [x] Add cumulative closing slides to the developed decks: Big Ideas and
  What Comes Next throughout, How Far We Have Come from Deck 03 onward, and
  a gold-bordered Big Ideas continuation in Deck 02; keep only Big Ideas in
  each Course Map's closing links.
- [x] Connect Decks 02–03 closing summaries to developed applications, keeping
  Deck 03's methods and applications together on one cumulative recap slide.
- [x] Load course-wide slide styling consistently across every deck.
- [x] Link callbacks and forward references across all five decks and audit
  multidimensional vector notation, including Keister and discrepancy formulas.
- [x] Align Decks 02–04 and nine companions with uniform U, proposal/source Z,
  target X, scalar Y=f(X), bold vector-valued maps, and normalized/unnormalized
  density notation. Reframe Deck 04 around equal-mean f(X) and g(Z), distinguish
  exact transport from weighted changes of variables, and use h for cube
  integrands. Align discrepancy nodes, MCMC proposals, observed data, queue
  durations, and antithetic maps; preserve existing slide anchors. All three
  decks render successfully and all nine companions execute cleanly with qmcpy.
- [x] Add Deck 04 overlaid exact-transport/importance-sampling contribution
  plots for two functions, audit keyword highlighting, and add larger-index
  van der Corput exercises.
- [x] Complete the final nine-companion notation audit against Deck 04:
  identify exact transport and importance contributions, clarify correction
  weights and cube maps, align observed-data labels, lowercase variance and
  covariance, and repair the MCMC autocorrelation formula. Execute all nine
  companions with pinned dependencies and inspect their figures.
- [x] Demonstrate practical stopping in the Keister and Asian-option companions,
  including tolerance, estimate, reported interval or bound, sample count,
  pilot cost, budget exhaustion, and accuracy assumptions. Add the Deck 04
  continuation links and update the notebook page; validate execution and rendering.
- [x] Add four starred Deck 04 exercises in the sparsest sections: transport
  versus importance sampling, control variance and cost, conditional density,
  and stopping decisions. Include presenter-note answers, retain the three
  main control/conditioning headings, and check rendering and visible layouts
  (October 8, 2026).
- [x] Add a staged cost-to-accuracy model: IID variance times complete-sample
  cost before the control-cost exercise; error-rate and same-RMSE cost
  comparisons after low discrepancy randomization; multilevel cost with
  a separate bias budget in Deck 05. Use `C(epsilon; g)` and named contribution
  functions; keep instructor review open with the remaining Deck 04–05 review.
- [x] Define RKHS variation first by the full norm, then sharpen it to distance
  to constants for constant-exact rules in Deck 03 and
  connect it to standard deviation in target L2 and the centered-kernel norm.
  Recall it in Deck 04; develop deterministic LD cost, RQMC estimator
  variance, RQMC cost, replication/stopping continuations, and a shared-design
  representation comparison. Link variation from the Deck 01 terms index.
- [x] Validate shared slide styling, metadata, navigation, and assets from
  `classlib`.
- [x] Add reusable Monte Carlo overview-tree rendering and named course tree
  marker presets.
- [x] Document the GitHub Pages asset-path convention for shared tree images.
- [x] Confirm that rendered slides are linked correctly from the website.

## 6. Prototype lecture conversion

- [x] Select the introductory lecture from the course-material reference as
  the prototype.
- [x] Convert the introductory lecture to a maintainable Quarto RevealJS
  source deck.
- [x] Migrate its mathematical notation, examples, and pedagogical sequence
  to native Markdown, LaTeX, tables, and RevealJS fragments.
- [x] Verify the website link, slide navigation, and Quarto rendering.
- [x] Inspect the rendered lecture slide by slide and compare it with the
  Fall 2025 PDF.
- [x] Establish prototype conventions: numbered course-specific sources,
  metadata-driven deck titles and navigation, native Markdown and LaTeX,
  native tables and layouts, and RevealJS fragments for staged builds.
- [x] Link the companion `AreWeThereYet` notebook after it has been migrated
  and validated.
- [x] Link the companion `GeneratingSamples` notebook after it has been
  migrated and validated.
- [x] Reassess possible reusable `classlib` improvements after Lecture 2;
  promote precomputed-replication median/IQR bands and optional fitted log--log
  trends to `cl.nbviz.plot_replication_band`.
- [x] Confirm that the prototype requires no change to the documented author
  workflow.

## 7. Remaining course-content migration

- [ ] Inventory remaining lectures, assignments, policies, schedules,
  assessments, and supporting resources in the course-material reference.
- [x] Convert remaining lecture decks in coherent teaching units.
  - [x] Draft Lecture 02, Generating Samples, from the Fall 2025 Keynote deck.
  - [x] Add the copula introduction, Gaussian-copula algorithm, dependent-
    exponential Python example, transformation plots, and cumulative terms-
    index links to Generating Samples (October 9, 2026).
  - [x] Clarify Gaussian-copula uniformity and arbitrary target marginals,
    connect the independence copula to coordinatewise quantile transport,
    and compare both copulas using shared draws and log-log exponential
    plots (October 19, 2026).
  - [x] Complete instructor review of Lecture 02 and refine its scope,
    narrative, and mathematical presentation.
  - [ ] Extend Lecture 02 with additional instructor-directed examples and
    transformation context.
    - [x] Add a one-dimensional Gaussian mixture example with analytic PDF and
      CDF formulas, hierarchical sampling, and a density plot.
    - [x] Add CDF and quantile plots for the zero-inflated exponential.
    - [x] Compare Cholesky and PCA factorizations for one covariance matrix and
      explain the importance of coordinate ordering for low discrepancy
      sampling.
    - [x] Add lookback and barrier option-payoff examples.
    - [x] Separate general geometric Brownian motion from risk-neutral discrete
      asset paths and add American-put optimal stopping.
    - [x] Distinguish geometric-Brownian-motion mean and median growth through
      a student exercise and paired-shock explanation.
    - [x] Add separate Asian and lookback call subsections to the
      `GeneratingSamples` survey notebook and link it from the quantile
      transform material as well as the closing summary.
    - [x] Recast transport maps and acceptance--rejection as two advanced
      direct-sampling methods, add a reusable $\operatorname{Beta}(2,1)$
      scalar example and a triangular-flow transport example, and connect
      exact transport to acceptance--rejection and importance sampling
      through the common target/proposal pair and correction weight. Use
      densities denoted by $\varrho_{\mathrm{tar}}$ and
      $\varrho_{\mathrm{prop}}$ across Decks 02--04, and retain the 2025
      acceptance-indicator and Bayes' theorem explanation for an unnormalized
      target.
    - [x] Complete instructor review of the revised transport-map sequence and
      its companion notebook treatment.
    - [x] Reframe mixture sampling and acceptance--rejection as unit-cube integrals
      over a $(d+1)$-dimensional uniform input after transporting the first
      $d$ coordinates to the proposal distribution; write out the mixture
      sample mean and the rejection ratio of sample means explicitly.
  - [x] Draft Lecture 03, Markov Chain Monte Carlo, from the Fall 2025
    Keynote deck, including its discrepancy, Bayesian, and queueing material.
  - [x] Add a gold-border applications comparison of direct finance sampling,
    Bayesian MCMC, and event-driven queue simulation, with a multilevel Monte
    Carlo preview and qualifications in speaker notes.
  - [x] Clarify the frequentist–Fisherian–Bayesian transition with the shared
    Efron–Hastie citation; distinguish general likelihood from the normal
    worked example and demote supporting Bayesian/queueing headings.
  - [x] Add four queue-notebook callouts emphasizing residual times, finite-run
    averages, blocking, and the distinction between capacity and service rate.
  - [x] Refine the Bayesian and queueing materials; distinguish full
    interarrival and service inputs from event-state residual clocks, align the
    simulation helper and companion, and add worked four-event queue practice.
  - [x] Compare ordinary kernel discrepancy, KL/relative entropy, and
    score-based Stein discrepancy, including normalizing constants and
    limitations; place alternatives after the integration-error development and cite the
    Hickernell–Kirk–Sorokin tutorial for the kernel/error development.
  - [x] Expand parallel-tempering swap explanations and normalize discrepancy;
    organize distribution, empirical, and unbiased formulas; make Stein's
    supremum and kernel formulas explicit with true-integral-minus-sum order.
  - [x] Audit all seven notebooks through MCMC against Owen's available
    chapters, update Decks 01–03 title readings, and record the detailed
    mapping in `notes/OWEN-COVERAGE-AUDIT.md`.
  - [x] Draft Lecture 04, Improving Efficiency, from the Fall 2025 Keynote
    deck, including executable comparisons of sampling designs.
  - [x] Add the eight-point digital-sequence board continuation with
    points 6–7 left as an exercise and answers in presenter notes
    (October 19, 2026).
  - [x] Audit the low discrepancy cost and stopping flow: define f/g/h
    input roles in the opening big picture, group construction before
    randomization, distinguish error-bound planning from data-based
    assessment, develop replication variance and intervals, and compare IID
    with fixed-replication RQMC at the same RMSE target. Parameterize the
    six-dimensional Keister stopping example, explain its graph, and include
    elapsed times in the slide comparison (October 19, 2026).
  - [x] Draft Lecture 05, Selected Topics, from the Fall 2025 Keynote deck,
    including parallel computation, stochastic gradient descent, and
    multilevel Monte Carlo.
  - [x] Expand stochastic gradient descent around Rosenbrock geometry,
    conditioning versus dimension, data size and gradient cost, conditional
    unbiasedness, mini-batch variance, expected descent, and learning-rate
    noise floors. Add the consolidated Stochastic Gradient Descent companion
    with GD/BFGS, finite-sum quadratics, and regularized logistic regression;
    equal gradient budgets and separate optimization/diagnostic timings.
    The Rosenbrock comparison labels the minimizer and the accepted cross-valley
    jump, with a separate close-up of GD's later zigzags.
    Ten code cells and five figures validate in the local qmcpy kernel;
    instructor content review remains open (November 5, 2026).
  - [x] Derive the best constant quadratic GD step by balancing the two extreme
    eigenvalue directions and derive the Euclidean norm contraction from the
    orthonormal coordinate updates; distinguish conditioning $\kappa$,
    dimension $m$, and data size $N$ with diagonal-gradient examples and dense-model
    full-gradient $O(Nm)$ versus mini-batch $O(bm)$ work. Instructor review
    remains open.
  - [x] Condense the expanded SGD lecture from 50 to 21 instructional slides,
    preserving the four cumulative challenge tables. Move technical proofs and
    noise-floor algebra to presenter notes/optional notebook follow-up; retain
    cheap-update cost, periodic monitoring and tolerance-based stopping as the
    main narrative. Standardize full gradient `g_k`, sampled estimate `G_k` and
    the tilde-gradient integrand, with repeated notation reminders (November 11).
  - [x] Align SGD notebook Parts 5–6 with the revised slides: use m for
    parameters and s for fixed diagnostic subset size; separate update,
    sampled/full-loss and final-gradient-check timings; report budget stops
    separately from the strong-convexity accuracy check. Align the toy path
    comparison at equal component work and add an Applications cross-link.
    All 12 code cells execute with saved outputs; default and m=2/partial-batch
    configurations pass, seven figures reviewed (November 11).
  - [x] Compare GD and SGD on one fixed larger logistic dataset at five
    predeclared accuracy targets, with five update/timing repeats per method.
    Report work and measured time to the same target and separate setup,
    monitoring and benchmark costs. Distinguish retrospective attainment from
    budget stops and endpoint certification. Mark the original smaller-data
    problem as optional Part 7. All 14 code cells and 11 figures validate in
    default and m=2/partial-batch configurations (November 11).
    Issue #5 closed at Fred's direction after verification of the completed
    comparison (November 12); broader instructor review remains open.
  - [x] Correct the Keister stopping explanation to use the configured
    `tolerance`, each rule’s own reported radius and the separate independent
    reference error. All code and saved outputs are unchanged; issue #3 closed,
    included in this Checkpoint (November 11).
  - [x] Simplify the quadratic-gradient illustration to m=2, N=1,000,
    integer centers and curvature matrix, and batches b=1,10,100. Align
    notebook and slide pictures, equal component-work accounting and the
    exact variance 10/b; retain the explicit reducible-toy qualification.
  - [x] Add parameter-error norm versus component work for full GD and
    b=1,10,100 at the common fixed rate .5. Separately hold b=10 and compare
    .5, .1 and decay from .5. Use the same model, rates, start and work budget
    in the noise-floor section, with exact two-eigenvalue moment recurrences
    and 256 repeated runs; distinguish realized error from RMSE.
  - [x] Derive the logistic data loss from Bernoulli label probabilities
    through likelihood and negative logs, then add regularization separately
    and derive the gradient. Add matching notebook explanations and two
    slide continuations; instructor review remains open.
  - [x] Distinguish single-observation SGD from its mini-batch generalization,
    explicitly label both gradient estimates unbiased but noisy, and state
    that $b=1$ recovers single-observation SGD; preserve the existing anchors
    and update the section outline.
  - [x] Expand the optimization-to-SGD introduction from a general vector loss
    through scalar nonquadratic local models, quadratic construction, and
    multidimensional Hessian costs before motivating first-order GD. Introduce
    regression only at the finite-sum/SGD transition; distinguish gradient size
    from evaluation cost, conditioning, changing curvature and nonconvexity.
    Explain the sampled index-vector dimension ($d=b$ per mini-batch), one-batch gradient-noise estimation, expected
    descent, practical learning-rate limits and the exact scalar noise floor.
    Align the companion notebook, preserve Parts 1–6 and existing slide anchors,
    and extend the Introduction terms index. Twelve notebook code cells and
    six figures validate locally; instructor review remains open (November 10).
    Clarify large-N sampling versus large-m curvature costs, small-m Newton
    usefulness, least-squares reuse, and multiple starts without a global
    optimality guarantee; notebook code and saved results are retained.
    Stage four cumulative challenge tables (2, 4, 5 and 6 rows), with wider
    consequence/response columns and noise introduced only after sampling.
    Motivate the finite sum with nonlinear exponential regression; retain
    linear least-squares precomputation as an explicit contrasting case.
    Add practical learning-rate selection, a scalar target-floor calculation,
    and the notebook's actual logistic schedules for the full SGD lecture.
    Distinguish known iterates and computed batch estimates from costly exact
    quantities and the unknown minimizer; motivate the descent lemma and
    its limits as a practical learning-rate guide.
  - [x] Clarify two-level mean and error notation, keep the random allocation
    derivation consecutive, and distinguish finite-grid sampling error from
    limiting-target approximation bias in the multilevel development.
  - [x] Link the control-variate and two-level slides, derive the optimal
    coefficient for an estimated control mean, and compare IID work at the
    same RMSE including the cost of estimating that mean.
  - [x] For the next offering, open two-level Monte Carlo with an unknown
    control mean, then use coefficient one to motivate telescoping. Keep the
    same-RMSE comparison and cite the weighted extensions in the hierarchy.
  - [x] Add a concrete Brownian coarse/fine coupling example, make the
    November 3 allocation continuation consecutive, and align SGD's average
    loss and unbiased-gradient identity with an actual finite-component
    sampling example and path plot. Instructor review remains open.
  - [x] Build the separate Multilevel Option Pricing companion from QMCPy's
    Asian-option example: coupled paths, level variance and cost, equal and
    optimal allocations, direct fine versus IID MLMC and Sobol' MLQMC,
    charged pilots, finite-target sampling error, and separate refinement-bias
    diagnostics. All thirteen code cells execute cleanly with pinned
    dependencies; instructor review remains open.
  - [x] Add a simple Multilevel Beam companion with same-material coupling,
    pilot-based allocation, exact approximation bias, and native QMCPy MLMC.
    Its Python model needs no external service; nine notebook code cells,
    five figures, and eight independent model checks pass locally. The default
    now uses 16 material regions, wider stiffness uncertainty, a larger work
    budget, and relative RMSE; course links are prepared. Instructor review
    remains open.
  - [x] Audit the MLMC companions for explicit level maps, table/plot guidance,
    single-level comparisons, and total-work accounting. Option Pricing now
    uses factor-four refinement, with a validated four-level default and
    optional fifth level. Its roadmap, generated level guide, and plot notes
    distinguish the MLQMC accuracy and timing comparisons; allocation bar
    charts use log scales. The beam separates panel work from clock time and
    verifies reference variances by independent quadrature. The beam quantifies
    its RMSE improvement and longer clock time at equal total work; Selected
    Topics explains how overhead can dominate when evaluations are cheap.
  - [x] Clarify the independent-pilot IID interval and optional SD inflation;
    center the IID/RQMC comparison table and align the Selected Topics preview.
  - [x] Generalize same-time accuracy to $s^{-p}$ and the multilevel sequence
    to IID/RQMC error-rate models and deterministic QMC bounds. Motivate
    two levels by dimension-dependent work, show the $f_d$/$Y_\ell$
    correspondence, and state the uncorrelated-level-means condition.
    Allocation formulas and changed layouts are validated; instructor review
    remains open.
  - [x] Audit MLMC flow: introduce the coupled hierarchy before many-level
    formulas, put the work-per-level explanation before detailed cost budgets,
    add a two-level points-versus-work exercise, and expose practical pilot,
    deterministic-bound, and bias-assessment guidance.
  - [x] Introduce MLMC notation in the two-level case, add a linked symbol
    glossary, and show both tolerance exponents explicitly for random and
    deterministic methods. Use indexed independent sample sets and distinguish
    total work, per-contribution work, and point-count weights.
  - [x] Simplify the many-level teaching flow to five slides of main ideas
    and quoted IID results, retaining the concrete two-level details. Reduce
    the common glossary to two slides; move general method-dependent rate
    derivations to presenter notes and show the two IID cost exponents through
    numerical refinement examples without geometric-rate notation.
  - [x] Complete instructor review of Lecture 03 and its four companions
    (September 10, 2026).
  - [ ] Review Lectures 04–05 individually with the instructor and refine
    their scope, narrative, examples, and visible layout.
  - [x] Add an introductory Monte Carlo tree search (MCTS) section in Deck 05, separate from parallel computing and stochastic optimization; instructor review remains pending.
  - [x] Expand MCTS around an airport itinerary tree, binary on-time returns,
    successes/visits, a consistent UCT-and-backup example and final plan choice.
    Add the executable Applications companion with actual search-tree plots,
    exact benchmarks and all 20 equal-budget comparisons; instructor review
    remains open (November 12).
  - [x] Add an unlabeled search tree beside the MCTS section outline and
    a sourced use-cases slide: AlphaGo/AlphaZero, UCT sailing and AlphaTensor.
    Distinguish learned policy/value guidance from the notebook's uniform
    rollouts (November 12).
  - [x] Explain the declared synthetic traffic inputs and the distinction
    between random search and random travel times. Add an opponent-reply
    tree for deterministic games; align notebook prose while preserving
    its code and outputs. Narrow the iteration table's step column and
    restore navigation markers on regular SGD/MCTS slides (November 12).
  - [x] Organize MCTS into three main headings and seven continuations,
    preserving all ten slides and their anchors. Define the traffic deadline,
    UCT symbols and notebook indices/recommendation at first use; move
    returns directly after the simulator and retain all code/outputs.
  - [x] Add a fixed-layout, four-decision MCTS teaching tree with initial
    trials, separate selection/expansion/rollout/backup views, a failed
    simulation and a later deeper selection. Keep c=1 and every intermediate
    count consistent, distinguish stored nodes from sampled continuations,
    and align the final recommendation with the ten-trial snapshot.
    Preserve the six-segment notebook model and existing anchors;
    instructor walkthrough remains open (November 15).
  - [x] Show all ten MCTS teaching simulations and the complete stored A
    subtree, including its four early expansions and simulation-nine path.
    Distinguish the one kept expansion from its discarded rollout suffix;
    widen the tree column and show UCT/untried-action decisions explicitly
    (November 16; instructor walkthrough remains open).
  - [x] Extract the ten-trial recommendation A–0–0–0 with explicit ties and
    default completion; note its limited evidence. Repair the deterministic
    game slide's footer overlap and verify all 31 MCTS slides at 1600×1000
    and 1280×720 (November 16).
  - [x] Audit Selected Topics for clarity and completeness; move MCTS use cases
    after its first substantive slide, explain selective rollout storage,
    define every UCT symbol with concrete node/branch counts, and label the
    walkthrough by iteration. Lower the tree captions and label their node
    counts W(s)/N(s). Clarify SGD loss gaps, equivalent passes,
    retrospective target crossings and curvature-based GD rates (November 17).
  - [x] Add adjacent UCT formula reminders and all 12 pre-selection W/N
    comparisons to iterations 3–10; combine deeper choices into the same table,
    shorten the UCT header, and shade the selected score per parent. Preserve
    the action-0 tie rule and verify every input and both display sizes
    (November 17).
  - [x] Consolidate the worked MCTS trace to one slide per iteration, preserve
    its deep links, and distinguish UCT's next simulation from the final
    visit-count recommendation. Explain rollout storage and traversal order
    using the trace, and add the traveling salesperson example (November 18).
  - [x] Define balanced uniform allocation and explain both Section 6
    notebook plot types beside their saved results. Compare 512 and 4,096
    simulations using matched-scale paired plots and labeled wins, gaps and
    cumulative search timings; retain all seeds and the full budget curve.
    Execute with qmcpy and inspect saved figures (November 16).
  - [x] Put an explicit main-idea explanation on the Parallel Computing,
    Multilevel Monte Carlo, SGD and MCTS section openers before their outlines.
    Clarify that MLMC couples fine/coarse outputs to reduce the variance of
    their difference, and that high dimensionality describes the random input.
  - [x] Restore Rosenbrock's banana valley and actual GD zigzags to the main
    SGD lecture. Use b=10 in the introductory and detailed quadratic path
    pictures, with the same nonradial start (-3.2,1.0) throughout the slide and
    notebook toy comparisons; retain b=1/10/100 noise comparisons (November 12).
  - [x] Add a concise GD/SGD recap after the useful-accuracy comparison:
    learning-rate selection, direction, per-update and total work, persistent
    fixed-batch noise and monitoring. Narrow the feature column; distinguish
    practical rate selection from the notebook's declared settings in notes.
    Include the toy's gradient MSE 10/b, qualify convergence in
    notes, and verify the slide and outline link at both lecture sizes.
    Final SGD/MCTS consistency checks pass; instructor review remains open.
  - [x] Add a visible SGD continuation explaining exact GD iterates for
    identical component losses and small sampling noise from similar gradients.
    Distinguish equal loss values from gradient agreement in the following
    quadratic example; retain the fuller presenter notes. The deck renders
    and both affected slides pass lecture/browser-size review (November 12).
  - [x] Prepare the CPU/GPU notebook with bounded batches and clean Mini MPS execution; initial instructor trials on Mini and M5 are complete. The expanded notebook adds diagnostics, both speedup graphs, and machine labels, including macOS GPU core counts. The current saved M3 Max run has all fourteen code cells completed without errors. A light interpretation pass and three Deck 05 continuation slides explain timing baselines, same-time accuracy, and correlated outputs; instructor content review remains pending.
- [ ] Adapt course pages and policies to the authoritative repository.
- [ ] Migrate assignments, notebooks, examples, and required static assets.
- [ ] Review migrated material for obsolete dates, links, software
  instructions, and legacy Jekyll or Keynote assumptions.
- [ ] Move only genuinely reusable improvements into `classlib`.

## 8. Course readiness

- [ ] Verify the complete lecture sequence and course schedule.
- [ ] Confirm that assignments, notebooks, assessments, policies, and project
  materials are current for Fall 2026.
- [ ] Perform an accessibility and mobile-layout review.
- [ ] Perform a final mathematical and pedagogical review.
- [ ] Test the documented workflow on another machine or a fresh clone.
- [ ] Confirm that all student-facing pages and downloads are ready for the
  course launch.
- [ ] Announce the course website on Canvas.

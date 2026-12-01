# MATH 565 deck accuracy and clarity audit

## December 1, 2026 — all five Fall 2026 decks

### Corrections for the December review

| Deck | What changed for students |
|---|---|
| [Introduction](../slides/01-introduction.qmd) | The CDF and quantile definitions fit on screen. The exponential example uses valid Python. The travel-time example and notebook use the inverse empirical CDF and distinguish trip variability from simulation uncertainty. The model gives a mean of 65 minutes and a 90th percentile of 79.41 minutes, so allow 80 whole minutes. The terms index links to the bias and effective sample size explanations. |
| [Generating Samples](../slides/02-generating-samples.qmd) | The quantile example distinguishes fixed nodes from uniform random inputs. The raw Gaussian inverse is infinite at zero. The pinned QMCPy Gaussian transform clips the input and gives about −8.126 there. The notebook explains independence for IID mixture inputs. The payoff table identifies floating-strike lookbacks. A payoff depending only on the second principal component illustrates why ordering by eigenvalue is a heuristic. The fitted-map example links to the weight needed to correct a mismatch. |
| [Markov Chain Monte Carlo](../slides/03-markov-chain-monte-carlo.qmd) | The acceptance ratio compares target-weighted proposal flows. A two-state example gives uphill acceptance 0.09. The discrepancy discussion identifies the worst-case criterion and the finite diagonal-moment assumption. A worked chain average gives effective sample size 225 and standard error 0.20 from 900 observations with sample SD 3. The queue recap assigns blocking to the two-window extension. |
| [Improving Efficiency](../slides/04-improving-efficiency.qmd) | The exact-transport takeaway states which outputs have the same law. The conditional density derivation states absolute continuity, the almost-everywhere conclusion and how to handle atoms. The uncertainty slides distinguish analytic bounds, empirical replications and the main-sample SD in `CubMCCLT`. The QMC examples distinguish linear scrambling from a digital shift and identify the one randomized sequence required by each of four QMCPy stopping routines. The even–odd covariance proof ends with a visible zero. |
| [Selected Topics](../slides/05-selected-topics.qmd) | The standard title and course map open the deck. The multiple-output example derives per-output standard errors from the sample covariance matrix. The GPU and SGD comparisons use the saved M3 measurements. The multilevel examples give the sign of the omitted tail and distinguish continuous allocations from integer minimum counts. The schedule’s expected-descent link leads to a visible worked quadratic and its notebook derivation. |

### Verification of the corrected decks

The website and all five decks rendered with the pinned course dependencies.
The final decks contain 56, 53, 59, 98 and 87 screens respectively. The new
chain-average example and the retirement of the dated invitation leave the
total at **353**. Chrome visited every screen at **1600 × 1000** and
**1280 × 720**. Text, displayed math and images fit inside the slide frames.
All slide images loaded, and MathJax reported no visible errors. The corrected
title, quantile definitions, glossary, covariance proof, stork illustration
and Beyond SGD table were also checked in screenshots.

All **713** local link and asset references resolved, including **382**
references to HTML fragments. The **33** GitHub/Colab links to course files
resolved to **22** distinct URLs with corresponding repository targets.
The approximation-bias, chain-standard-error, transport-weight and
expected-descent links were checked against their visible destinations.

All **22 embedded Python cells** ran. The tree-search calculations reproduced
all **11** walkthrough SVGs. The travel-time notebook ran all **21 code cells**
with the revised quantile estimator. Each of the four one-design QMC stopping
routines integrated the two-dimensional Keister example with its documented
randomized input and rejected the unrandomized and replicated alternatives.
All ten quoted GPU measurements and eight SGD timings matched the saved
tables to the stated rounding. All **22 repository tests** passed.

### Original findings and proposed corrections

The tables below describe the November 24 render and link to its source revision.

#### Correctness and reproducibility

| Where | Finding and proposed correction |
|---|---|
| **02 and 04 · Gaussian quantiles and digital scrambling** | Deck 02 defines the inverse on $0<u<1$ and then applies it to fixed low discrepancy nodes. In the pinned QMCPy, both unrandomized Sobol′ and linear matrix scrambling (LMS) alone start at $(0,0)$. Applying the normal quantile gives $(-\infty,-\infty)$. A linear scramble fixes zero, so it also fails Deck 04’s claim of uniform point marginals. For deterministic quadrature, specify a construction or endpoint extension justified for the integrand. For the randomized example, use LMS **with an independent uniform digital shift** or nested uniform scrambling, and distinguish the ideal randomization from its finite-precision implementation. [Quantile transform](https://github.com/fjhickernell/MATH565Fall2026/blob/53914d528ca26774e20843fdd3f5a1f8ac28b7e5/slides/02-generating-samples.qmd#L119) · [Randomization](https://github.com/fjhickernell/MATH565Fall2026/blob/53914d528ca26774e20843fdd3f5a1f8ac28b7e5/slides/04-improving-efficiency.qmd#L2305) · [Pinned digital-net examples](https://github.com/QMCSoftware/qmcpy/blob/60fa6060ac1d50b63f2217e77199716fe822ee48/qmcpy/discrete_distribution/digital_net_b2/digital_net_b2.py#L96) · [SciPy Sobol′ documentation](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.qmc.Sobol.html) |
| **03 · Metropolis–Hastings acceptance** | The displayed formula is correct. Its gloss calls $\pi(x)q(z\mid x)$ the joint density of the current state and proposal even when the chain starts at a fixed point. Label the terms as target-weighted forward and reverse proposal flows. Restrict the density-only interpretation to symmetric proposals. For example, if $\pi(A)=0.1$, $\pi(B)=0.9$, $q(B\mid A)=1$ and $q(A\mid B)=0.01$, the uphill move is accepted with probability $0.09$ and the reverse with probability $1$. [Algorithm](https://github.com/fjhickernell/MATH565Fall2026/blob/53914d528ca26774e20843fdd3f5a1f8ac28b7e5/slides/03-markov-chain-monte-carlo.qmd#L152) · [Interpretation](https://github.com/fjhickernell/MATH565Fall2026/blob/53914d528ca26774e20843fdd3f5a1f8ac28b7e5/slides/03-markov-chain-monte-carlo.qmd#L175) · [Hastings (1970)](https://doi.org/10.1093/biomet/57.1.97) |
| **04 · Error assessment for one fixed QMC design** | All four listed classes reject `randomize=False` in the course pin. This was reproduced for the net and lattice versions of both the coefficient-bound and Bayesian routines. Explain deterministic error analysis first, then show the actual QMCPy setup: one *realized randomized* design, with the coefficient-decay assumptions or Bayesian model appropriate to that routine. A single realized design and a set of independent replications support different analyses. [Slide and class table](https://github.com/fjhickernell/MATH565Fall2026/blob/53914d528ca26774e20843fdd3f5a1f8ac28b7e5/slides/04-improving-efficiency.qmd#L2705) · [Coefficient-bound implementation](https://github.com/QMCSoftware/qmcpy/blob/60fa6060ac1d50b63f2217e77199716fe822ee48/qmcpy/stopping_criterion/abstract_cub_qmc_ld_g.py#L117) · [Bayesian implementation](https://github.com/QMCSoftware/qmcpy/blob/60fa6060ac1d50b63f2217e77199716fe822ee48/qmcpy/stopping_criterion/abstract_cub_bayes_ld_g.py#L81) |
| **01 · SciPy exponential example** | The inline expression `scale=1/lambda` raises a Python syntax error because `lambda` is a keyword. Use a defined variable such as `rate = 2.0` followed by `scipy.stats.expon(loc=0, scale=1/rate)`. This example appears in prose, so executing the slide cells misses it. [Exponential distribution](https://github.com/fjhickernell/MATH565Fall2026/blob/53914d528ca26774e20843fdd3f5a1f8ac28b7e5/slides/01-introduction.qmd#L765) |
| **01 · Empirical quantiles** | The deck teaches the inverse empirical CDF. The travel-time notebook calls NumPy’s default interpolating estimator. For observations $[0,10]$ at probability $0.9$, students obtain 10 using the slide and 9 using the notebook. Specify the same method in both places, or label the two estimators and explain why the notebook uses the other one. [Slide](https://github.com/fjhickernell/MATH565Fall2026/blob/53914d528ca26774e20843fdd3f5a1f8ac28b7e5/slides/01-introduction.qmd#L1038) · [Notebook calculation](https://github.com/fjhickernell/MATH565Fall2026/blob/53914d528ca26774e20843fdd3f5a1f8ac28b7e5/notebooks/applications/AreWeThereYet.ipynb#L933) |
| **02 · Mixture draws** | Deck 02 correctly preserves independence across IID input pairs. Its linked notebook calls the resulting mixture samples dependent for both the IID and randomized low discrepancy designs. Applying the same deterministic map separately to independent rows preserves independence. Correct the notebook caption so students can interpret the comparison. [Slide](https://github.com/fjhickernell/MATH565Fall2026/blob/53914d528ca26774e20843fdd3f5a1f8ac28b7e5/slides/02-generating-samples.qmd#L135) · [Notebook explanation](https://github.com/fjhickernell/MATH565Fall2026/blob/53914d528ca26774e20843fdd3f5a1f8ac28b7e5/notebooks/sampling/GeneratingSamples.ipynb#L1337) |
| **03 · Interpreting relative discrepancy** | $D_{\rm rel}^2<1$ improves the unit-ball worst-case integration error, or the prior RMS error in the stated random-function model. An individual integrand can still fare worse. For a uniform target on $[-1,1]$, kernel $1+xy$, and one node at $1/2$, the squared relative discrepancy is $1/4$. For $f(x)=x$ the zero rule is exact and the sample rule errs by $1/2$. Also state the finite diagonal moment $\mathbb E[K(X,X)]<\infty$ alongside the IID RMS rate. [Normalization](https://github.com/fjhickernell/MATH565Fall2026/blob/53914d528ca26774e20843fdd3f5a1f8ac28b7e5/slides/03-markov-chain-monte-carlo.qmd#L795) · [IID formula](https://github.com/fjhickernell/MATH565Fall2026/blob/53914d528ca26774e20843fdd3f5a1f8ac28b7e5/slides/03-markov-chain-monte-carlo.qmd#L1099) |
| **04 · Exact transport** | The opening takeaway attributes $h(U)\stackrel d=g(Z)$ to exact transport, although the preceding definitions $Z=S(U)$ and $h=g\circ S$ give equality pointwise. The informative conclusion is $g(Z)\stackrel d=f(X)$ when $T(Z)$ has the target law and $g=f\circ T$. At the fitted-map example in Deck 02, link the correction-weight discussion so students know which distribution an unweighted average estimates after an approximate fit. [Deck 04 takeaway](https://github.com/fjhickernell/MATH565Fall2026/blob/53914d528ca26774e20843fdd3f5a1f8ac28b7e5/slides/04-improving-efficiency.qmd#L84) · [Fitted map](https://github.com/fjhickernell/MATH565Fall2026/blob/53914d528ca26774e20843fdd3f5a1f8ac28b7e5/slides/02-generating-samples.qmd#L1303) · [Correction discussion](https://github.com/fjhickernell/MATH565Fall2026/blob/53914d528ca26774e20843fdd3f5a1f8ac28b7e5/slides/04-improving-efficiency.qmd#L845) |
| **04 · Conditional density** | The visible derivation assumes strict increase and then differentiates the inverse CDF to recover a density. Strict increase alone allows a singular component. Move the absolute-continuity assumption on the clipped conditional inverse onto the slide, state that the identity holds almost everywhere, and retain the separate treatment of atoms. The presenter notes already supply these qualifications. [Conditional density estimation](https://github.com/fjhickernell/MATH565Fall2026/blob/53914d528ca26774e20843fdd3f5a1f8ac28b7e5/slides/04-improving-efficiency.qmd#L1355) |
| **05 · Multilevel cost table** | The $\varepsilon^{-2}$ and $\varepsilon^{-3}$ powers check out. “Most work” in the first row describes the continuous optimal allocation. When each refinement halves bias and quadruples cost, at least one finest evaluation already costs order $\varepsilon^{-2}$. It can consume a majority of the realized budget even when correction variance falls eightfold. Label the column “Continuous allocation favors” and retain the minimum-count qualification. Also identify $b_L=\mu-\mu_{d_L}$ as the omitted tail, the negative of the signed estimator bias defined in Deck 01. All squared-error budgets keep their existing values. [Cost table](https://github.com/fjhickernell/MATH565Fall2026/blob/53914d528ca26774e20843fdd3f5a1f8ac28b7e5/slides/05-selected-topics.qmd#L1312) · [Tail definition](https://github.com/fjhickernell/MATH565Fall2026/blob/53914d528ca26774e20843fdd3f5a1f8ac28b7e5/slides/05-selected-topics.qmd#L1014) · [Bias convention](https://github.com/fjhickernell/MATH565Fall2026/blob/53914d528ca26774e20843fdd3f5a1f8ac28b7e5/slides/01-introduction.qmd#L918) |
| **05 · Error bars for many outputs** | Common inputs *can* correlate different estimates. For IID sample rows with finite second moments, estimate the covariance matrix of the vector of sample means by the sample covariance of the output vectors divided by $n$. Its diagonal yields per-output standard errors from one run. The spread across different output means has another interpretation. Reserve the independent-whole-run requirement for the replication-based procedure, such as the course’s RQMC example. [Slide and presenter notes](https://github.com/fjhickernell/MATH565Fall2026/blob/53914d528ca26774e20843fdd3f5a1f8ac28b7e5/slides/05-selected-topics.qmd#L205) |

#### Clarity and completeness

| Where | Revision that would help students |
|---|---|
| **01 · Travel-time decision** | Close the example with the model’s mean of **65.00 min**, 90th percentile of **79.41 min**, and a whole-minute allowance of **80 min**. Ask students which number answers the departure question. Explain separately how they would estimate uncertainty in the percentile across simulation runs. This distinguishes variation in a future trip from uncertainty in its estimated percentile. [Travel-time revisit](https://github.com/fjhickernell/MATH565Fall2026/blob/53914d528ca26774e20843fdd3f5a1f8ac28b7e5/slides/01-introduction.qmd#L1045) · [Notebook benchmark](https://github.com/fjhickernell/MATH565Fall2026/blob/53914d528ca26774e20843fdd3f5a1f8ac28b7e5/notebooks/applications/AreWeThereYet.ipynb#L914) |
| **02 · PCA and option payoffs** | Label descending eigenvalue order as a heuristic. The first principal component explains 85.4% of the input variance in the example. A payoff equal to the projection onto the second eigenvector depends entirely on the other component. Tell students to compare accuracy for their payoff. In the payoff table, identify $S_d-m_d$ and $M_d-S_d$ as **floating-strike** lookbacks. [PCA ordering](https://github.com/fjhickernell/MATH565Fall2026/blob/53914d528ca26774e20843fdd3f5a1f8ac28b7e5/slides/02-generating-samples.qmd#L1239) · [Payoff table](https://github.com/fjhickernell/MATH565Fall2026/blob/53914d528ca26774e20843fdd3f5a1f8ac28b7e5/slides/02-generating-samples.qmd#L1158) |
| **03 · Error in a posterior mean** | Connect the posterior averaging formula to a usable error estimate. For stationary output $Y_i=f(X_i)$ with summable autocovariances, the large-$n$ variance of its mean is approximately $(\gamma_0+2\sum_{k\ge1}\gamma_k)/n$. Define $\gamma_k=\operatorname{Cov}(Y_i,Y_{i+k})$, give one batch-means or observable-specific effective-sample-size example, and distinguish Monte Carlo error from posterior spread. A worked example already exists in the companion. [Diagnostics](https://github.com/fjhickernell/MATH565Fall2026/blob/53914d528ca26774e20843fdd3f5a1f8ac28b7e5/slides/03-markov-chain-monte-carlo.qmd#L452) · [Posterior summaries](https://github.com/fjhickernell/MATH565Fall2026/blob/53914d528ca26774e20843fdd3f5a1f8ac28b7e5/slides/03-markov-chain-monte-carlo.qmd#L1516) · [Companion](https://github.com/fjhickernell/MATH565Fall2026/blob/53914d528ca26774e20843fdd3f5a1f8ac28b7e5/notebooks/sampling/MetropolisHastings.ipynb#L708) · [Flegal and Jones](https://arxiv.org/abs/0811.1729) |
| **03 · Queueing recap** | The in-deck single-server queue admits all arrivals. Identify downstream blocking in the recap as the finite-capacity, two-window extension and point to that part of the notebook. The event timings in the worked case and all three exercises checked out. [Recap](https://github.com/fjhickernell/MATH565Fall2026/blob/53914d528ca26774e20843fdd3f5a1f8ac28b7e5/slides/03-markov-chain-monte-carlo.qmd#L1767) · [Queueing notebook](https://github.com/fjhickernell/MATH565Fall2026/blob/53914d528ca26774e20843fdd3f5a1f8ac28b7e5/notebooks/applications/QueueSimulation.ipynb#L506) |
| **04 · What supplies an uncertainty estimate** | Narrow the Latin hypercube claim to the empirical replication-based variance estimate. In one dimension the deck already gives an analytic RMS bound with a known derivative bound. On the IID interval slide, distinguish the illustrated independent-pilot $t$ interval from `CubMCCLT`: the implementation sizes the main batch with the pilot SD and reports its normal-quantile radius using the inflated **main-batch** SD. [Latin hypercube limitations](https://github.com/fjhickernell/MATH565Fall2026/blob/53914d528ca26774e20843fdd3f5a1f8ac28b7e5/slides/04-improving-efficiency.qmd#L2047) · [One-dimensional bound](https://github.com/fjhickernell/MATH565Fall2026/blob/53914d528ca26774e20843fdd3f5a1f8ac28b7e5/slides/04-improving-efficiency.qmd#L1958) · [IID interval](https://github.com/fjhickernell/MATH565Fall2026/blob/53914d528ca26774e20843fdd3f5a1f8ac28b7e5/slides/04-improving-efficiency.qmd#L2427) · [Pinned radius calculation](https://github.com/QMCSoftware/qmcpy/blob/60fa6060ac1d50b63f2217e77199716fe822ee48/qmcpy/stopping_criterion/cub_mc_clt.py#L287) |
| **05 · Benchmark provenance** | Some presenter notes attribute different figures to the saved M3 notebooks. For 512 GPU outputs, the saved run gives **68.1 ms** and speedups of **14.92×, 5.67×, 1.81×** against NumPy CPU64, NumPy CPU32 and Torch CPU32. The notes give 56.8 ms and 16.4×, 6.3×, 2.0×. The stage timings and fixed-$n$ batch sweep also differ. For the logistic $10^{-4}$ target, the saved GD and decaying-SGD update times are **15.78 and 49.63 ms**. Refresh the notes or identify the older run. The displayed work-to-target counts and method rankings agree. [GPU notes](https://github.com/fjhickernell/MATH565Fall2026/blob/53914d528ca26774e20843fdd3f5a1f8ac28b7e5/slides/05-selected-topics.qmd#L136) · [512-output example](https://github.com/fjhickernell/MATH565Fall2026/blob/53914d528ca26774e20843fdd3f5a1f8ac28b7e5/slides/05-selected-topics.qmd#L217) · [GPU results](https://github.com/fjhickernell/MATH565Fall2026/blob/53914d528ca26774e20843fdd3f5a1f8ac28b7e5/notebooks/performance/GPU_MonteCarlo_Demo.ipynb#L2023) · [SGD notes](https://github.com/fjhickernell/MATH565Fall2026/blob/53914d528ca26774e20843fdd3f5a1f8ac28b7e5/slides/05-selected-topics.qmd#L2760) · [SGD results](https://github.com/fjhickernell/MATH565Fall2026/blob/53914d528ca26774e20843fdd3f5a1f8ac28b7e5/notebooks/performance/StochasticGradientDescent.ipynb#L1898) |
| **01 and 05 · Review links** | Two links reach a valid slide with the promised explanation only in presenter notes. Point the terms index’s **Approximation bias** entry to the visible “Sampling error and approximation bias” slide. Point the schedule’s **Expected descent** link to the visible notebook subsection or add a direct notebook link on “Noise near the solution.” The existing compact lecture sequence can accommodate both changes. [Index entry](https://github.com/fjhickernell/MATH565Fall2026/blob/53914d528ca26774e20843fdd3f5a1f8ac28b7e5/slides/01-introduction.qmd#L422) · [Bias slide](https://github.com/fjhickernell/MATH565Fall2026/blob/53914d528ca26774e20843fdd3f5a1f8ac28b7e5/slides/05-selected-topics.qmd#L1009) · [November 10 schedule](https://github.com/fjhickernell/MATH565Fall2026/blob/53914d528ca26774e20843fdd3f5a1f8ac28b7e5/pages/schedule.qmd#L64) · [Expected descent notebook subsection](https://github.com/fjhickernell/MATH565Fall2026/blob/53914d528ca26774e20843fdd3f5a1f8ac28b7e5/notebooks/performance/StochasticGradientDescent.ipynb#L1178) |
| **05 · Opening slide for December review** | The deck still opens with a live RSVP invitation for the November 19 event and a November 13 RSVP date. Make the course title the landing slide again for review, keeping the dated invitation available in the course archive if desired. [Deck opening](https://github.com/fjhickernell/MATH565Fall2026/blob/53914d528ca26774e20843fdd3f5a1f8ac28b7e5/slides/05-selected-topics.qmd#L4) · [Invitation template](https://github.com/fjhickernell/MATH565Fall2026/blob/53914d528ca26774e20843fdd3f5a1f8ac28b7e5/slides/_partials/prayer-service/title-slide.html#L2) |

#### Rendered presentation before correction

Four slides cross the slide boundary at both 1600 × 1000 and 1280 × 720.
The 1600 × 1000 screenshots confirm what is obscured.

| Deck and slide | What students see | Suggested repair |
|---|---|---|
| **01 · 32/56** | The right edge cuts off “left-continuous” in the quantile definition. | Put the one-sided continuity properties on separate lines below the definitions. [Random variables and distributions](https://github.com/fjhickernell/MATH565Fall2026/blob/53914d528ca26774e20843fdd3f5a1f8ac28b7e5/slides/01-introduction.qmd#L660) |
| **02 · 5/53** | The companion notebook link overlaps the footer and runs below the slide. | Remove the blank spacer and move the link beside the example or onto the following slide. [The quantile transform](https://github.com/fjhickernell/MATH565Fall2026/blob/53914d528ca26774e20843fdd3f5a1f8ac28b7e5/slides/02-generating-samples.qmd#L124) |
| **03 · 1/58** | The end of the Owen citation runs into the right navigation arrow and past the slide edge. | Break the reading list before “selected topics.” [Title metadata](https://github.com/fjhickernell/MATH565Fall2026/blob/53914d528ca26774e20843fdd3f5a1f8ac28b7e5/slides/03-markov-chain-monte-carlo.qmd#L20) |
| **04 · 52/98** | The proof stops on screen before its conclusion. The second line of the final `multline*` display, which shows the covariance equals zero, is typeset beyond the right edge. | Use an aligned two-line derivation or two short displays and verify the final zero in presentation mode. [Even–odd covariance proof](https://github.com/fjhickernell/MATH565Fall2026/blob/53914d528ca26774e20843fdd3f5a1f8ac28b7e5/slides/04-improving-efficiency.qmd#L1724) |

The top-right course-tree illustration also covers part of the stork figure on
Deck 02, slide 4, and interrupts the top-right table border on Deck 05, slide
61. Both were visible at 1600 × 1000. Lowering the figure and table locally
would give the tree its own space. [Illustration](https://github.com/fjhickernell/MATH565Fall2026/blob/53914d528ca26774e20843fdd3f5a1f8ac28b7e5/slides/02-generating-samples.qmd#L76) · [Beyond SGD table](https://github.com/fjhickernell/MATH565Fall2026/blob/53914d528ca26774e20843fdd3f5a1f8ac28b7e5/slides/05-selected-topics.qmd#L2876)

#### Coverage and verification before correction

| Deck | Rendered slides | Coverage checked |
|---|---:|---|
| Introduction | 56 | Probability and estimators, IID intervals, conditioning, travel times, sampling designs and cumulative terms index |
| Generating Samples | 53 | Quantile and mixture sampling, Gaussian and copula constructions, Brownian paths, derivative payoffs, low discrepancy, transport and rejection |
| Markov Chain Monte Carlo | 58 | Metropolis–Hastings, tempering, kernel discrepancy and integration error, Bayesian inference, queueing and worked event traces |
| Improving Efficiency | 98 | Importance sampling, controls, conditional densities, antithetics, optional Latin hypercubes, randomized designs, stopping and cost |
| Selected Topics | 88 | Parallel computation, two-level and multilevel allocation, SGD and its logistic benchmark, ten-iteration tree search and recommendation |

The local assembled site contains **353** slide screens, including title and
invitation slides. Chrome visited each screen at both sizes. All slide images
loaded and the visible math produced no MathJax error nodes. All **708** local
link and asset references resolved, as did the repository targets of **30**
GitHub/Colab links to course files. This checks target existence, while the
review-link findings above concern what students see after following a link.
The browser checks used the existing assembled site from November 24. Its
render postdates the last slide-source change in this checkout. External
service availability and live deployment were outside this local check.

All **22 embedded Python cells** executed against the pinned QMCPy checkout.
The ten tree-search iterations reproduced all 11 checked-in walkthrough SVGs,
including the starting tree. The Metropolis exercise, queue event traces, four
Keister stopping rows, fixed-grid two-level allocation arithmetic, and the SGD
work-to-target counts checked out against the calculations or saved outputs.
The intentionally optional Latin hypercube unit and deferred CPU/GPU notebook
link were respected in the coverage comparison.

## November 2, 2026 — all five existing decks

Reviewed the complete current sources for Introduction, Generating Samples,
Markov Chain Monte Carlo, Improving Efficiency, and Selected Topics. Scope
includes mathematical claims and conditions, worked examples, exercise prompts
and presenter answers, embedded Python, notation, proof/teaching dependencies,
and consistency with the pinned software and cited saved notebook evidence.
The slides remain the authoritative exposition; this file records the audit.

### Findings and corrections

| Deck | Corrections |
|---|---|
| 01 — Introduction | State moment and fixed-size IID assumptions; define the CDF on all real arguments; distinguish empirical masses from density estimates; match the empirical generalized-inverse quantile with NumPy's inverted-CDF method; use a density histogram. Reserve n for sample size and align input/map notation. Add missing moment, covariance, shrinkage, quantile and conditioning answer notes; distinguish singular Gaussian laws from the displayed full-dimensional density. |
| 02 — Generating Samples | Distinguish individually uniform randomized inputs from fixed low discrepancy quadrature nodes; remove the claim that arbitrary quantile transforms preserve dependence structure. State distribution parameter ranges, specify the continuous-path Brownian version, and label the finite-grid American-put problem as a grid-restricted approximation. Add missing quantile, mixture and geometric-Brownian answer notes. |
| 03 — Markov Chain Monte Carlo | Make the finite-state Metropolis exercise use independent uniform proposals with replacement, matching its acceptance ratio. Add its answer notes, initialization/ergodicity conditions, and the unbiased-MMD answer explanation. Use the nonnegative Gram quadratic-form definition of positive definite kernels, distinguishing strictness and the characteristic property; state kernel moment and sample-size conditions. Clarify the all-coordinate-subset Sobolev norm and single-server FCFS queue scope; fix a multiline display environment. |
| 04 — Improving Efficiency | Replace the old Keister stopping table with the four rows of the actual saved run and correct its exercise answers: replicated Sobol' and the Walsh bound meet the reported tolerance, while IID CLT and tight-budget Sobol' do not. Qualify Brownian drift and monitoring times, inverse-based conditional-density regularity and atoms, and the Asian payoff's positive strike. Add the missing monotone-antithetic proof. Explain that arbitrary generators need not give low discrepancy and rational Kronecker hand examples eventually repeat. |
| 05 — Selected Topics | Clarify conditional unbiasedness of stochastic gradients at adaptive iterates, without implying unbiased minimizer estimates or descent at every step. Align numerical matrix/coordinate notation and separate variance reduction from the role of structured points in the recap. The existing multilevel allocation, cost/error models, worked counts and UCT scores pass independent verification; the instructor's simplified many-level teaching sequence is preserved. |

The shared slide metadata had a stale CDN MathJax override. It now references
the pinned bundled runtime, matching classlib guidance. The generated HTML
for every deck uses that local path and the runtime exists in the assembled
site. No shared dependency or pin was changed.

Updated the MCMC migration handoff to match the existing placement of KL,
Stein and comparison slides after centered discrepancy under Alternative
comparisons. No lecture dates, coverage, assignments, grades, notebook code,
or saved notebook outputs were changed by this audit.

### Validation and references

- All five decks execute and render with the existing qmcpy kernel; all
  18 embedded Python cells complete. The root website also renders. No
  warnings or errors are found in the complete build logs. Generated deck
  output is assembled locally beneath `_site/slides`.
- 19 focused analytic/numerical checks for Decks 01–02 cover quantiles,
  mixtures, covariance factors, Brownian constructions, shrinkage, transport
  Jacobians and rejection. All 13 Python cells in these decks were also
  checked independently against pinned QMCPy.
- Deck 03 checks include both plotted simulations and rejection counts,
  exact finite-state MH invariance and exercise states/acceptance values,
  whole-target tempering algebra, the negative unbiased-MMD example, and
  all queue exercise event/customer-time results.
- 51 exact/evidence checks for Deck 04 cover IS means/variances and Brownian
  weights, controls and their cost, self-normalized IS, antithetic identities,
  low discrepancy construction arithmetic, RQMC cost powers, and the actual
  saved stopping rows. Pinned QMCPy source confirms the stopping interfaces
  and formulas referenced in the deck.
- 43 exact/numerical checks for Deck 05 cover random and deterministic
  allocations at p=1/2, 1 and 3/2, optimized cost formulas, the IID exercise,
  same-time error powers, covariance, quadratic losses/gradients, and UCT scores.
- All 634 local links/assets emitted by the five decks resolve, including
  destination fragments. Generated IDs are unique and the bundled MathJax
  configuration/path is verified for every deck.
- All previous explicit anchors and exercise markers are preserved. Visible
  prose emphasis/terminal-period checks, Python syntax/execution and
  `git diff --check` pass. All three pinned dependencies and the historical
  reference checkout remain clean and unchanged; MATH 332 is untouched.

Primary-reference checks support the theorem qualifications already in the
slides: [Giles, Multilevel Monte Carlo methods](https://people.maths.ox.ac.uk/gilesm/files/acta15.pdf)
for allocation and complexity assumptions, and
[Kocsis and Szepesvari, Bandit based Monte-Carlo Planning](https://sites.ualberta.ca/~szepesva/papers/ecml06.pdf)
for the UCT setting and evolving rollout returns. The kernel Stein expression
and boundary conditions were checked against
[Liu, Lee and Jordan (2016), Section 2.2 and Theorem 3.6](https://proceedings.mlr.press/v48/liub16.pdf).
The primary abstracts of [Gorham and Mackey (2017)](https://proceedings.mlr.press/v70/gorham17a.html)
and [Liu, Duncan and Gandy (2023)](https://proceedings.mlr.press/v202/liu23i.html)
support the existing kernel-choice/nonconvergence and separated-mode
limitations; those two complete papers were not re-audited.

### Remaining work

The deck source/content review is complete. No further mathematical issue
was identified in this pass. This does not complete the instructor's review
of the later drafts or select the remaining enrichment coverage.

The Keister companion notebook has a separate stale Markdown explanation:
it still names a green band of 0.05 while its executed settings, saved table
and plot use 0.0005. The deck now matches the actual output. This notebook
prose follow-up is recorded in [issue 3](https://github.com/fjhickernell/MATH565Fall2026/issues/3),
assigned to fjhickernell; its code and saved outputs were left intact.

Visual layout, interactive navigation and browser MathJax typesetting remain
unverified under the existing local-file browser restriction; no alternate
route was attempted. Review the changed slides before classroom use,
especially the extra statistical-estimation table row, quantile explanation,
Metropolis prompt, kernel definition and four-row stopping table.

The November 3 Selected Topics continuation and the instructor's simplified
many-level/SGD review plan are unchanged. The source/documentation corrections
are included in the November 2 Checkpoint. Remote CI/deployment and live
verification remain pending.

## November 17, 2026 — Selected Topics clarity and completeness

Reviewed the complete Deck 05 source, with an independent second pass through
parallel computing, two-level/MLMC allocation and bias, and SGD. No material
formula error was found. The MCTS walkthrough's choices and all stored-node
counts were independently replayed against its SVG generator.

### Corrections

- Move “Where MCTS is used” immediately after the first substantive MCTS slide;
  retain the three main section headings and existing public anchors.
- Explain why this variant retains at most one new node per iteration:
  persistent storage and bookkeeping costs, selective growth on revisited
  branches, and retention of the rollout return in stored-path statistics.
  Distinguish this choice from the cost of generating/evaluating the rollout
  and from expansion policies that retain more nodes. The supporting primary
  reference is [Coulom (2006), Section 2](https://www.remi-coulom.fr/CG2006/CG2006.pdf).
- Put all UCT notation in a bullet glossary after the formula, then place the
  concrete Start-node example beside the later six-iteration tree. Distinguish
  N(s) from N(s,a) and explain why a node's first
  evaluation before child storage makes parent visits exceed summed child
  visits: after six iterations, N(A)=5=1+2+2. A new continuation immediately
  after Iteration 3 contrasts parent W(A)=2,N(A)=2 with action/child
  W(A,0)=W(A–0)=1,N(A,0)=N(A–0)=1. Iteration 3 shows its pre-selection
  N(Start)=2 above the table, with A successes/visits 1/1 and B successes/visits
  0/1 in the W(s,a) and N(s,a) columns. Omit duplicate count bullets and
  score-calculation algebra. Scored iterations
  use a 52%/4%/44% layout, combining all relevant child counts/scores and a
  formula reminder. Both display sizes pass the final layout checks.
- Use “MCTS iteration 1” and “Iteration 2” onward for four-phase cycles, “search
  run” for a complete budget, and “rollout” for the temporary continuation.
  Regenerate SVG accessibility titles, preserve tree geometry/statistics, and
  lower both captions 40 pixels with a taller viewBox. Label the stored counts
  W(s)/N(s) and connect child-node counts to the UCT action notation.
- Define SGD loss gap and equivalent passes visibly. State that the comparison
  records target crossings retrospectively while every run stops at its fixed
  eight-pass budget. Include curvature-based rates among the GD comparison's
  practical choices, matching the logistic experiment.

The CPU/GPU notebook's visible link remains intentionally deferred until
instructor review. No notebook code, outputs, course meeting coverage, assessment
content, dependency pins or MATH 332 sources changed. Instructor review of the
remaining Deck 04–05 material remains open.


### Validation of the November 17 changes

- The complete 98-slide deck renders successfully with all five embedded
  Python cells. No numerical algorithm or notebook output was changed.
- The SVG generator's assertions and an independent replay verify all ten
  expansions, UCT choices and stored-node backup totals. All 20 figures retain
  their node/edge coordinates and use the lower W(s)/N(s) captions.
- All 33 MCTS slides and the two revised SGD comparison slides pass rendered
  geometry checks at 1600×1000 and 1280×720. Subsequent checks cover the final
  Select text, combined W/N/UCT tables and consistent Back up instructions.
  The affected slides were visually inspected.
- The final browser checks have no missing images, MathJax errors, JavaScript
  errors, or unresolved internal fragments. All original heading anchors are
  preserved, and 122 assembled local links/assets resolve.
- Visible bold-prose and terminal-period checks and git diff --check pass.
  The three pinned dependencies remain clean at their recorded commits.

The current prose and captions are reflected in the ignored local preview
and included in the November 17 checkpoint. Remote deployment/live verification
and instructor walkthrough remain open.


### Score reminders and complete selection inputs — November 17

All 12 pre-selection UCT decisions in iterations 3–10 now expose their parent
visit totals and per-child W(s,a), N(s,a), and scores. Iterations 5, 6, 9 and
10 include both root and deeper comparisons in one table, separated by a row
rule. The tables carry per-child W and N values without duplicate bullets;
parent visit totals remain above them as the formula's N(s) inputs.
The formula reminder is above each table, with c=1 substituted. The first
UCT-table column states “c=1 for this example”; per-table metadata is removed.
Gold cells identify the actual selected score for each parent; ties choose
0. This replaces separate visible selection-result statements. Iterations
1–2 state why their untried actions bypass scoring.

The four-phase overview and all ten worked iterations retain “Back up” as
the phase label, explicitly grouping the stored-counter update and
rollout-suffix discard under it. Iteration 8's rollout panel says “One return
for this iteration” because backup is still to come.

A read-only generator replay independently verifies every input, score and
chosen action. All ten changed iteration panels pass at 1600×1000 and
1280×720, including cell backgrounds, inline count pairs, formula bounds,
images, MathJax and internal fragments. The course SCSS compiles; only
pre-existing Sass import deprecations were emitted. The source changes and
ignored local preview are reconciled; these changes are included in the
November 17 checkpoint. Remote deployment/live verification remain pending.

# Build Specifications: Q5–Q14, Track E, Track C

Q0–Q4, C4, and C6 are written. These are the specs for everything else.

---

# Track Q

## Q5. The Efficient Frontier and Why It Does Not Survive Contact With Reality

**Claim.** You will be able to derive mean-variance optimization from scratch and explain
why the people who understand it best use it least.

**Why this exists.** Every finance course teaches the frontier as the answer. It is more
usefully understood as a beautifully clear statement of a problem you cannot solve, because
its inputs are exactly the quantities Q3 proved you cannot estimate.

**Concept note.**
- Mean-variance optimization, the frontier, the tangency portfolio, the capital market line
- Two-fund separation, and what it means that everyone should hold the same risky portfolio
- Solve two-asset and three-asset cases by hand with Lagrange multipliers
- Then the dismantling: estimation error in expected returns dominates everything. Michaud
  (1989) called it an error maximizer. The mechanism is that the optimizer treats an
  estimate of 8% and an estimate of 6% as though the difference were known, when Q3 says the
  standard error on each is several percentage points.
- Covariance estimation: $N$ assets requires $N(N+1)/2$ parameters. For 100 assets that is
  5,050 parameters from a few thousand observations. The sample covariance matrix is
  singular or near-singular whenever $T < N$, and inverting a near-singular matrix amplifies
  noise without limit.
- Partial fixes: shrinkage (Ledoit–Wolf 2004), constraints as implicit shrinkage
  (Jagannathan and Ma 2003), risk parity, equal risk contribution, hierarchical risk parity
  (López de Prado 2016)
- The honest summary: the frontier is right about the *structure* of the problem and useless
  as a procedure with estimated inputs.

**Demolition.** Optimize on five years, hold out five years, compare against 1/N across
several universes. 1/N wins on most of them. Then perturb expected returns by 10% and show
the optimal weights swinging violently while the frontier itself barely moves — the
objective function is flat near the optimum, so the argmax is unstable even where the max is
not. That distinction is the whole unit in one picture.

**Interview.** "Why don't practitioners use mean-variance optimization?" / "How would you
estimate a covariance matrix for 500 assets with 3 years of data?" (shrinkage, factor
structure, or reduce the problem) / "When does 1/N beat optimization?"

**Citations.** Markowitz (1952) *JF*; Michaud (1989) *FAJ*; DeMiguel, Garlappi and Uppal
(2009) *RFS*; Ledoit and Wolf (2004) *JPM*.

**Est. hours: 5. Prereqs: Q0, Q3, Q4.**

---

## Q6. Is Your Idea Actually New?

**Claim.** You will be able to determine whether a strategy has alpha or has merely
rediscovered a documented factor, and you will hold a properly skeptical prior about the
published anomaly literature.

**Why this exists.** The most common outcome of a first research project is rediscovering
value or momentum without realizing it. The second most common is finding an effect that
does not replicate. Both are cheap to detect and expensive to miss.

**Concept note.**
- CAPM, then Fama–French three-factor (1993), Carhart (1997), Fama–French five-factor
  (2015), Hou–Xue–Zhang q-factor (2015)
- What a factor regression *means*: alpha is the intercept; the intercept is what remains
  after everything already known. Interpreting the t-statistic on alpha. Spanning tests.
- Getting the factor data: Ken French's data library is free and canonical. Use it.
- The replication crisis, stated at full strength:
  - Hou, Xue and Zhang (2020) replicated 452 anomalies; the large majority failed to clear
    conventional significance under value weighting with NYSE breakpoints
  - Harvey, Liu and Zhu (2016): given the scale of the collective search, a t-statistic
    hurdle near 3.0 is appropriate, not 2.0
  - McLean and Pontiff (2016): roughly 58% decline in predictability post-publication
- **Universe and weighting choices change conclusions more than signal choices do.** Equal
  versus value weighting, NYSE versus all-listed breakpoints, micro-cap inclusion. This is
  the practical lesson and it deserves more space than the factor models.

**Demolition.** Take a strategy the cohort built in Q1–Q4 and regress it on FF5 + momentum.
Most will show no surviving alpha. Then, the sharper half: take one *published* anomaly,
implement it three ways (equal-weight all-listed / value-weight all-listed / value-weight
NYSE breakpoints) and show the reported effect ranging from strong to nonexistent depending
only on choices the paper mentions in a footnote.

**Interview.** "How do you know your signal isn't just value?" / "What's your prior on a
published anomaly replicating?" / "Why does value weighting matter?"

**Citations.** Fama and French (1993) *JFE*; Hou, Xue and Zhang (2020) *RFS*; Harvey, Liu
and Zhu (2016) *RFS*.

**Est. hours: 5. Prereqs: Q3, Q4, E7.**

---

## Q7. Data Is Where Research Goes to Die

**Claim.** You will treat every dataset as guilty until proven innocent, and you will know
the specific ways WRDS data will mislead you.

**Why this exists.** This is the highest-value unit in the curriculum by expected impact and
the one people most want to skip. Look-ahead bias does not announce itself. It manifests as
unusually good results, which is exactly the outcome that suppresses scrutiny.

**Concept note.**
- Point-in-time versus restated data. Compustat's standard files are restated; you need
  unrestated/PIT versions to know what was knowable on a date.
- Taxonomy of look-ahead: restatement, index membership, universe construction,
  survivorship, and the subtle one — using a full-sample statistic (a mean, a standard
  deviation, a winsorization threshold) computed over data that includes the future.
- Survivorship and **delisting returns**. CRSP is survivorship-free only if you merge the
  delisting return file. Shumway (1997) documented the bias; it concentrates in small and
  distressed names, which is exactly where students look.
- **Universe definition as a versioned first-class research object**: price filter, ADV
  filter, exchange filter, share class handling, breakpoint source. Version it, name it,
  cite the version in every memo.
- Corporate actions, splits, ticker recycling, share class handling
- IBES adjustment issues: adjusted files can misrepresent historical estimate *levels*;
  unadjusted plus your own adjustment is safer
- The canonical loader. Nobody touches raw files. Everyone calls the same function. If two
  members' "monthly returns" disagree, all comparison across the club is meaningless and you
  will not notice for a year.
- The landmine registry, and the norm that finding a landmine is high status

**Demolition — the most memorable exercise in the curriculum.** Two parts.
(a) Take a working strategy and deliberately introduce look-ahead — use next day's close for
the signal, or normalize by full-sample volatility. Measure exactly how much fake alpha each
bug manufactures. Members are consistently shocked by how much a "small" leak produces.
(b) Provide a script with one planted look-ahead bug. Find it. Time-box it. Most will not
find it inside an hour, which is the lesson.

**Interview.** "What's survivorship bias and how would you check for it?" / "How do you
ensure your backtest only uses information available at the time?" / "Your backtest Sharpe
is 4. What do you check?"

**Citations.** Shumway (1997) *JF*; Hou, Xue and Zhang (2020) *RFS* (universe effects);
WRDS documentation on Compustat PIT.

**Est. hours: 6. Prereqs: E7.** *Highest-priority unit after Q3.*

---

## Q8. The Simulator Is Your Epistemology

**Claim.** You will understand that your backtester defines the boundary of what your
organization is capable of knowing, and you will be able to audit one.

**Concept note.**
- The thesis, stated directly and up front.
- **Three-stage separation, enforced in architecture:** alpha (a forecast, per name per
  time) → portfolio construction (forecast + risk model + constraints → target positions) →
  execution (targets → fills and costs). Most student backtesters fuse all three; when
  something fails they cannot tell whether the signal, the sizing, or the costs were at
  fault. Separated, each stage is independently testable and independently teachable. This
  single architectural choice does more for research quality than any statistical technique.
- The timing contract: signal computed with data available at $t$, traded at $t+1$ open or
  VWAP over a stated window, with a stated lag. Written once, enforced by the framework,
  never chosen by individuals.
- Vectorized for search, event-driven for validation, plus a test asserting the two agree on
  a reference strategy. When they diverge you have found a bug in one of them, which is the
  point.
- Determinism: seeds, pinned environments, run manifests capturing code commit, data hash,
  config, environment.
- **Calibration.** The simulator must reproduce published effect sizes for two or three
  canonical anomalies before anyone trusts it on anything novel. This is why we replicate
  crowded effects.

**Demolition.** Find the bugs in a provided backtester. There are three: one timing (signal
uses same-day close), one survivorship (universe built from the current index), one
accounting (returns compounded incorrectly across a rebalance). All three individually
produce plausible-looking output. Provide the archived correct answer so members can confirm
when they have found all three.

**Interview.** "Walk me through how you'd build a backtester." / "What's the difference
between vectorized and event-driven backtesting?" / "How do you know your backtester is
correct?"

**Est. hours: 6. Prereqs: E5, E6, Q7.**

---

## Q9. Costs, Capacity, and Friction

**Claim.** You will know that transaction costs determine the answer more often than signals
do, and you will be able to compute the turnover at which any strategy dies.

**Concept note.**
- Spread costs, and why quoted spread understates realized cost
- Market impact: $\text{impact} \approx k\,\sigma\,(Q/\text{ADV})^{\alpha}$ with $\alpha$
  near 0.5. Almgren et al. (2005) estimate somewhat above 0.5; the square-root law is
  documented extensively in the Bouchaud line of work. **The functional form matters far
  more than the constant**, because a linear cost assumption makes capacity look infinite and
  turnover look free.
- Borrow costs, hard-to-borrow flags, availability. A large share of published anomaly alpha
  lives in the short leg of small illiquid names where borrow is expensive or unavailable.
  Ignoring this is the second most common source of fake student results after look-ahead.
- Turnover and the alpha budget: how much signal decay you can afford per unit of turnover
- **Capacity curves**: Sharpe as a function of assumed AUM. Reframe for the cohort — a
  strategy that dies above $20mm is worthless to a pod and ideal for us. Capacity limits are
  our structural advantage, not a defect.

**Demolition.** Take a strategy that "works," layer realistic costs, watch it die. Then
solve for the turnover at which it breaks even, and separately for the AUM at which it
breaks even. Finish by showing that the *ranking* of three strategies reverses when costs
are included — the best gross strategy is not the best net strategy. That reversal is the
point.

**Interview.** "How do transaction costs scale with size?" / "What's the capacity of your
strategy?" / "Why is a high-turnover strategy riskier than its backtest suggests?"

**Citations.** Almgren, Thum, Hauptmann and Li (2005); Frazzini, Israel and Moskowitz on
realized institutional trading costs.

**Est. hours: 5. Prereqs: Q8.**

---

## Q10. How to Not Fool Yourself

**Claim.** You will be able to state how much of your result is explained by the size of
your search, and you will have the bookkeeping habits that make the calculation possible.

**Concept note.**
- Multiple testing, family-wise error, the garden of forking paths
- **The research log.** You cannot compute any adjusted statistic without knowing how many
  things you tried. Compute is worthless as a defense here; only bookkeeping is.
- Deflated Sharpe ratio (Bailey and López de Prado 2014): adjusts for trial count, sample
  length, skew, kurtosis
- Probability of backtest overfitting (Bailey, Borwein, López de Prado and Zhu 2014)
- Purged k-fold cross-validation with embargo (López de Prado 2018). Standard k-fold leaks
  with overlapping labels; most students do not know this and their CV is meaningless.
- Walk-forward analysis and its own failure modes
- **The parameter surface test.** Plateau versus spike. A broad plateau suggests a real
  effect with a fuzzy optimum. A narrow spike is noise, always, regardless of height. Reject
  spikes on sight. Cheap, fast, and enormously informative.
- Pre-registration: hypothesis, mechanism, prediction, kill criteria, committed to git
  before results exist
- White's Reality Check (2000) and Hansen's SPA test (2005). Computationally expensive,
  which is precisely why the HPC is an advantage here.

**Demolition.** The full overfitting pipeline on random data: search aggressively, produce a
beautiful equity curve, then compute the deflated Sharpe and watch it collapse to nothing.
Then the second half, which is harder and better: have members reconstruct their *own*
implicit trial count from a project they already did in Q1–Q9. They will find it is an order
of magnitude higher than they assumed.

**Interview.** "How do you avoid overfitting?" (the answer is bookkeeping and
pre-registration, not regularization) / "You tested 50 strategies and the best has a t-stat
of 2.5. What do you conclude?" / "What's wrong with k-fold CV on time series?"

**Citations.** Bailey and López de Prado (2014) *JPM*; Harvey, Liu and Zhu (2016) *RFS*;
López de Prado (2018) *Advances in Financial Machine Learning*, ch. 7 and 11.

**Est. hours: 6. Prereqs: Q3, Q8.** *Second-highest-priority unit.*

---

## Q11. Orthogonality Done Properly

**Claim.** You will stop using correlation as your measure of diversification and start
using exposure decomposition, and you will understand why screening on low correlation
actively selects for noise.

**Concept note.**
- Why correlation is not orthogonality. Two strategies at $\rho = 0.05$ can both be short
  convexity and die on the same Tuesday. Callback to Q0's demolition.
- **Exposure decomposition instead of correlation.** Regress each strategy on a common risk
  panel: market, size, value, momentum, quality, low-vol, plus $\Delta$VIX, term spread, HY
  OAS, the dollar, oil, a liquidity proxy. Read the *loadings*. Two strategies both loading
  negatively on credit spread widening are not orthogonal regardless of correlation. The
  correlation matrix summarizes the past; the loadings are a statement about mechanism.
- Conditional correlation and joint tail behavior. Correlations that rise in crises are not
  diversification.
- **The four axes** (this is the substantive core):
  1. **Convexity.** Concave — carry, mean reversion, short vol, liquidity provision, merger
     arb, credit: high hit rate, small consistent wins, rare catastrophic losses; you are
     paid an insurance premium. Convex — time-series trend, breakout, long vol: roughly
     35–40% hit rate, small frequent losses, rare enormous wins; you pay a premium for crisis
     payoff. These are anti-correlated **in the tail** as a mechanical consequence of payoff
     structure, not as a fitted relationship. **A book with no long-convexity leg is not an
     all-weather portfolio; it is a carry portfolio with good marketing.**
  2. **Horizon.** Information decays at different rates and the decay profiles are close to
     independent. A 3-day reversal and a 12-month momentum signal on the same universe have
     near-zero correlation. Three horizon bands on one idea gives more real diversification
     than one band on three ideas.
  3. **Mechanism.** The Q1 taxonomy revisited with teeth.
  4. **Asset class.** Different marginal investors, different constraints.
- **The screening bias.** This is the sharpest idea in the unit and it goes at the end.
  Pure noise is uncorrelated with everything by construction, so a screen on (high backtest
  Sharpe, low correlation to existing book) structurally *favors* statistical flukes and
  rejects real signals that share economic DNA with what you own. Then the optimizer levers
  into the flukes, because that is what optimizers do with uncorrelated high-Sharpe assets.
  **Orthogonality is a confirmation, never a criterion.** You hunt for independent
  mechanisms and then verify the correlation is low.

**Demolition.** Construct two strategies with measured correlation below 0.10 that are both
short convexity — for instance, an equity mean-reversion book and a short-vol overlay. Show
four years of beautiful diversification, then show the joint loss in a stress window. Then
run both through the exposure panel and show the loadings telling the truth that the
correlation matrix concealed.

**Interview.** "How do you measure whether two strategies are diversifying?" / "Why do
correlations rise in a crisis?" / "You have three strategies with pairwise correlations under
0.1. How comfortable are you?"

**Citations.** Moskowitz, Ooi and Pedersen (2012) *JFE*; Khandani and Lo (2007) on the
August 2007 quant event.

**Est. hours: 5. Prereqs: Q4, Q6, Q9.**

---

## Q12. The PM Layer

**Claim.** You will be able to build a portfolio-level allocator, and you will build it as a
risk manager rather than a return forecaster because you will understand why the second one
does not work.

**Concept note.**
- Volatility targeting: the highest-value and lowest-glamour operation in portfolio
  construction. Direct attack on the $\sigma^2/2$ term from Q2.
- Equal risk contribution, derived and implemented
- Correlation clustering and cluster-level caps
- Drawdown control, kill switches, de-risking rules, and the pre-commitment problem
- Hierarchical risk parity as a covariance-instability-tolerant alternative
- **The doctrine, stated explicitly with a pointer back to Q4 §7:** the allocator adds
  reliable value as a risk manager and unreliable-to-negative value as a return predictor.
  Evidence on strategy and factor timing is weak; Asness (2016) is the canonical skeptical
  piece and the burden of proof sits with the timers.
- Regime conditioning and why the sample is too small: roughly five or six independent
  high-volatility episodes since 2010. **You cannot fit a regime-conditional allocator on six
  observations.** You will fit noise and call it a regime model. This is the single most
  common way sophisticated-looking quant research fails.
- Capital allocation under parameter uncertainty; shrinkage toward equal weight

**Demolition.** Build an allocator over the club's actual strategy set. Compare to equal
weight and equal risk contribution out of sample. Be humbled a second time. The unit must
open by stating that it will end this way and close by pointing back at Q4 §7. The loop is
the pedagogy.

**Interview.** "How would you allocate across ten strategies?" / "Should you time your
factor exposures?" / "How would you handle a strategy in drawdown?"

**Citations.** Asness (2016) *JPM*; López de Prado (2016) *JPM*; Maillard, Roncalli and
Teïletche (2010) *JPM* on equal risk contribution.

**Est. hours: 6. Prereqs: Q4, Q5, Q11.**

---

## Q13. The Research Process

**Claim.** You will be able to write and review a memo to HQG standard, and you will
understand why the process constraints exist rather than merely following them.

**Concept note.**
- The nine-section memo template (see `governance/memo-template.md`)
- **Section 3 in detail: predictions must specify where the effect should be weakest or
  absent**, not only where it should be strongest. Confirming a predicted absence is far
  stronger evidence than confirming a presence, because data mining reliably manufactures
  effects but does not reliably manufacture effects that vanish exactly where theory says
  they should.
- Pre-registration workflow in git; why the timestamp is the whole point
- **Adversarial review.** Two reviewers. One reads for correctness. The second has an
  explicit assignment: *find the bug that makes this fake.* The red-team role rotates.
  Finding a fatal flaw is a celebrated outcome. If killing bad research is low-status, you
  will accumulate bad research.
- Pre-specified kill criteria
- The negative results database: schema, submission process, and why it is the club's most
  valuable long-term asset. Ten years of honest negative results is something most small
  funds do not have.
- The signal zoo: standard schema, registration, automatic correlation against club history
- **Default verdict is no.**

**Demolition.** Red-team an archived memo with a planted fatal flaw. Then red-team a real
archived memo with *no* planted flaw and resist the urge to invent one. The second half is
the harder skill and the one that matters: a reviewer who always finds something is as
useless as one who never does.

**Interview.** This unit is the source of the research story in C3. Also: "How would you
convince me your result is real?" / "Tell me about a project that failed."

**Est. hours: 4. Prereqs: Q10.**

---

## Q14. Capstone: The Replication Apprenticeship

**The promotion gate.** Not a lecture; a project.

- Assigned a published effect for which HQG holds an archived known answer
- Full pipeline: WRDS pull → universe construction → signal → backtest → costs → tearsheet →
  robustness → memo
- Result must match the archived answer within tolerance. **A mismatch means a bug, and
  finding it is the real assignment.**
- Adversarial review by two inner-ring members
- Deliverable: a memo that could be published publicly with light editing

**Leadership must complete the capstone before writing this unit**, because the archived
known answer is what makes the self-service model work. If you have not done it, you cannot
check anyone else's.

**Est. hours: 25–40 over 4–6 weeks. Prereqs: all of Q0–Q13, E1–E8.**

---

# Track E — Engineering

Ten units. E1–E4 must complete before Q3. E5–E6 before Q8. E7 before Q6.

| Unit | Content | Notes |
|---|---|---|
| **E1** | Environment, git, GitHub flow, repo structure, branch/PR conventions | Do not assume git literacy |
| **E2** | numpy and pandas idioms that matter: vectorization, `groupby`, merge semantics, **index alignment as a silent bug source** | The alignment section prevents more bugs than everything else combined |
| **E3** | Panel data: the shape of financial data, MultiIndex, wide vs long, resampling, the calendar problem | Trading calendars are harder than anyone expects |
| **E4** | Plotting and the standard tearsheet; reading a tearsheet before producing one | Output of E4 is used in every later unit |
| **E5** | Testing research code: pytest, fixtures, property-based tests for financial functions | Untested research code is a liability, not an asset |
| **E6** | Reproducibility: seeds, run manifests, environment pinning, content hashing | Enables the archive to mean anything |
| **E7** | **WRDS access and the canonical loader.** Registration, the Python API, what you may and may not touch directly | Gate to Q6 and Q7 |
| **E8** | Contributing to the library: PR process, code review norms, docstring standard | Required for promotion |
| **E9** | *(Advanced)* HPC: Slurm basics, job arrays, embarrassingly parallel patterns | See warning below |
| **E10** | *(Advanced)* SQL and storage: parquet, partitioning, query patterns | |

**E9 carries a mandatory warning, stated in the unit itself.** Compute without
multiple-testing accounting is an overfitting machine, and a university cluster in the hands
of enthusiastic undergraduates is the most efficient fake-alpha generator ever devised. The
ability to run ten million parameter combinations does not help you find real effects; it
guarantees you find spectacular fake ones, and the more compute you have the more convincing
they become.

**Invert the use. Compute raises the evidentiary bar; it does not widen the search.** High-
value uses: block bootstrap and permutation testing to generate the null distribution of your
own strategy; White's Reality Check and Hansen's SPA; **synthetic data validation** — generate
data with a known planted effect and verify the pipeline recovers it, then generate data with
no effect and verify the pipeline finds nothing. That last one tests the tester, is entirely
within reach, and almost no student organization does it.

---

# Track C — Career and Communication

Ten units, paced against recruiting calendars rather than the syllabus. Structured, not
ambient advice.

**C1. The landscape.** Firm taxonomy: HFT, multi-strat pod, systematic macro, quantamental,
sell-side quant, quant dev, exchange and market structure. What each actually hires for and
what the day looks like. Members self-route rather than "applying to quant" as an undifferentiated
category.

**C2. Why we replicate famous things.** The doctrine written out, with the three reasons from
the README. Include worked examples of a strong and a weak research story side by side.

**C3. The research story.** Required shape: hypothesis → mechanism → test → what failed →
why I believe the number after accounting for my search. Rehearsed, recorded, peer-critiqued.
**Tracked as a deliverable per senior member, not hoped for as a byproduct.**

**C5. Coding interviews.** Market-flavored rather than generic. Order book reconstruction,
rolling statistics, event processing, time-series joins.

**C7. Writing for publication.** The public writeup standard, editorial review, cadence.
Content strategy: honest replications of famous anomalies on updated samples, methodology
writeups, open-sourced components, **and negative results — which almost nobody publishes and
which is therefore our differentiated niche.** We have no capital to protect, so the usual
secrecy instinct is pure cost for us.

**C8. Portfolio and resume construction.** What each member exits with, made explicit: N
memos, X library contributions, one public writeup, one replication matching an archived
answer.

**C9. Alumni engine.** Placement tracking, referral norms, returning speakers, and the
obligation that placed alumni owe one hour per semester.

**C10. Mock interview program.** Scheduled, rubric-based, inner ring interviewing outer ring.
Recorded where members consent.

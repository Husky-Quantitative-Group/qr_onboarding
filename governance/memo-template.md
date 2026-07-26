# The HQG Research Memo

**The atomic unit of output at HQG is a memo, not a notebook.**

Notebooks are irreproducible, unreviewable, and unreadable six months later. They are fine as
scratch space and worthless as a record. Memos are what compounds, what survives turnover,
and what a member can show an interviewer.

---

## Workflow

```
research/memos/YYYY-MM-DD-short-slug/
├── memo.md              sections 1–9
├── prereg.md            sections 1–5, COMMITTED BEFORE RESULTS EXIST
├── analysis.ipynb       the work
├── tearsheet.html       standard output
├── reviews/
│   ├── correctness-<reviewer>.md
│   └── redteam-<reviewer>.md
└── manifest.json        code commit, data hashes, environment, seeds
```

### Pre-registration

**Sections 1 through 5 are committed to git before any results exist.** Not written before,
*committed* before — the git timestamp is the entire point, because it is the only thing
that distinguishes a hypothesis from a rationalization.

This is the cheapest, highest-impact process intervention available to us. It costs nothing.
It converts our entire research output from suggestive to credible. And it is necessary
because nobody is honest enough to skip it, including the people who wrote this document.
The human mind constructs a coherent story around whatever it observes, effortlessly and
without any sensation of dishonesty. Pre-registration is not a statement about your
character. It is a statement about how memory works.

### Review

Two reviewers, assigned by the research committee, with **different jobs**:

**Correctness reviewer.** Does the code do what the memo says? Is the math right? Are the
statistics appropriate?

**Red-team reviewer.** Explicit assignment: **find the bug that makes this fake.** Attack the
timing contract. Attack the universe construction. Attack the trial count. Assume the result
is an artifact and go looking for the artifact.

The red-team role rotates. **Finding a fatal flaw is a celebrated outcome**, recorded in the
reviewer's contribution log the same as producing a memo. If killing bad research is
low-status, you will accumulate bad research, and this happens to almost every organization
that does not deliberately prevent it.

---

## The nine sections

### 1. Hypothesis
One sentence. Falsifiable. If you cannot state it in one sentence, you have not decided what
you are testing.

### 2. Economic mechanism
Who is on the other side of this trade? Why do they persistently lose? What would make them
stop?

Name the counterparty archetype from Q1: risk transfer, constraint, behavioral, or
information/speed. If you cannot, this memo does not proceed past pre-registration.

### 3. Predictions
Specific and quantitative. **Must include where the effect should be WEAKEST or ABSENT, not
only where it should be strongest.**

This section is the difference between research and rationalization. A real mechanism implies
places the effect should not appear. Data mining reliably manufactures effects; it does not
reliably manufacture effects that vanish exactly where your theory says they should.
**Confirming a predicted absence is far stronger evidence than confirming a predicted
presence.**

If you cannot name a place the effect should be absent, your mechanism is too flexible to be
wrong, which means it is not doing any work.

### 4. Data
Datasets, versions, date ranges, **universe version**, content hashes. Known limitations.
Which landmines from the registry apply.

### 5. Method
Signal construction. **Timing contract stated explicitly**: what is known at $t$, when it is
traded, what lag applies. Portfolio construction. Cost assumptions. Which library functions
are used.

*— Everything above this line is committed before results exist. —*

### 6. Results
Standard tearsheet. Point estimates **with standard errors**. No bare Sharpe ratios; the
library will not produce one.

### 7. Robustness
- Subperiods
- Subuniverses
- **Parameter surface** — plateau or spike? A narrow spike is noise regardless of height.
- Cost sensitivity: at what assumed spread does this die?
- Factor regression: does alpha survive FF5 plus momentum?
- Baselines: the naive untuned version of itself, and the residual after the factor panel.
  **If the tuned version does not beat the naive one out of sample, the tuning is noise.**

### 8. Verdict
Against the kill criteria you pre-specified in section 5. Not against how you feel about the
result now.

Permitted verdicts: **dead** (fails kill criteria, goes to the graveyard), **inconclusive**
(state what would resolve it and what it would cost), **promising** (state what must happen
before it is trusted). "Promising" is not a soft yes; it is a request for more work with a
specified scope.

### 9. Trial accounting
- How many hypotheses did you test to get here?
- How many parameter combinations?
- How many universe or weighting variants?
- Deflated Sharpe ratio, if computable

**Count honestly.** You did not run 1,000 explicit backtests, but you tried a few lookback
windows, two universes, an excluded crisis period, value weighting, and a rebalance frequency
change. That is 80 implicit trials. Q3's demolition shows what 1,000 trials on pure noise
produces; 80 is not qualitatively different.

The research log makes this section possible. It has to start before you have results, because
afterwards nobody remembers.

---

## Standards

**Default verdict is no.** The prior on a randomly generated hypothesis being real alpha is
low, and our process should reflect that. A club where 60% of projects "work" has learned only
how to fool itself.

**Negative results are output.** A dead memo with sound methodology is a full contribution,
counts toward the promotion gate, and goes in the graveyard where it prevents someone from
rediscovering the same dead end in 2031. At our scale we generate few enough data points per
year that losing any of them is unaffordable.

**No memo, no result.** Work that is not written up did not happen. This is harsh and it is
correct: the graduating member takes the unwritten result with them, and the club is back at
year one.

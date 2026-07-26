# The Evaluation Standard

A fixed, non-negotiable definition of what counts as evidence at HQG.

**The standard is external to the researcher.** It is written down here, in advance, because
the alternative is that the bar moves to accommodate whatever was found — silently, every
time, without anyone noticing they are doing it.

---

## Minimum evidence

A result is not reportable unless all of the following hold.

| Requirement | Threshold | Source |
|---|---|---|
| Sample length | t-statistic ≥ 3.0 on the primary claim | Harvey, Liu & Zhu (2016) |
| Standard errors | Reported on every point estimate. No bare Sharpes. | Q3 |
| Trial accounting | Stated count; deflated Sharpe where computable | Q10 |
| Parameter surface | Plateau, not spike | Q10 |
| Cost model | Nonlinear impact applied; breakeven turnover reported | Q9 |
| Factor residual | Alpha survives FF5 + momentum, or the memo says it does not | Q6 |
| Timing contract | Stated explicitly and enforced in code | Q8 |
| Naive baseline | Tuned version beats untuned version out of sample | Q10 |

**Why t ≥ 3.0 and not 1.96.** The conventional threshold assumes you tested one thing.
Given the scale of the collective search in this field, Harvey, Liu and Zhu argue the
appropriate hurdle is around 3.0. We adopt it. A result at t = 2.2 is not "weakly
significant"; it is what noise looks like when you have been searching.

---

## The parameter surface test

Cheap, fast, and enormously informative. Plot performance across the parameter grid.

- **Broad plateau** — a real effect with a fuzzy optimum. The signal does not care whether
  your lookback is 18 or 22 days, because the underlying phenomenon does not have a sharp
  edge either.
- **Narrow spike** — noise. Always. Regardless of height. **Reject on sight.**

A member who reports "I optimized the lookback and 19 days works best" has reported a
warning sign, not a finding.

---

## The standard tearsheet

Every strategy, every time, the same panels. Non-negotiable, because a variable reporting
format lets people show the flattering view.

1. Cumulative and rolling performance
2. Drawdown profile
3. Sharpe **with confidence interval**, skew, kurtosis, AR(1) — displayed together so nobody
   sees one without the others
4. Turnover
5. **Capacity curve** — Sharpe as a function of assumed AUM
6. **Decay curve** — IC by forecast horizon
7. Factor loadings against the standard risk panel
8. Regime breakdown
9. **Cost sensitivity** — at what assumed spread does this die
10. **Parameter surface**

Panels 5, 6, 9 and 10 are the ones student research omits, and they are the ones that
determine whether a result is real and usable.

---

## Kill criteria

**Pre-specified, in `prereg.md`, before results exist.** Written as: "this dies if X."

Examples of well-formed kill criteria:
- Dies if the effect does not appear in the first half of the sample
- Dies if alpha does not survive FF5 at t ≥ 3.0
- Dies if breakeven turnover is below the strategy's actual turnover
- Dies if the absence prediction in section 3 fails
- Dies if the parameter surface is a spike

Examples of ill-formed criteria: "dies if the results are bad," "dies if it doesn't work."
These are not criteria; they are the absence of one.

---

## Cross-validation

Standard k-fold leaks in time series with overlapping labels. Use **purged k-fold with an
embargo period** (López de Prado 2018). Most students do not know this and their
cross-validation is meaningless — it is measuring how well the model memorizes data it has
partially seen.

Walk-forward is acceptable and has its own failure mode: repeated walk-forward runs with
different configurations is itself a search, and every run counts toward the trial total.

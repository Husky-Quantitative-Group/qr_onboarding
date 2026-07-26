# The Landmine Registry

Every data trap, silent bug, and misleading convention discovered at HQG. **Append-only.**
Never pruned, never reorganized into something tidier.

This document is worth more than any single strategy in the archive. A landmine costs one
member a week to discover and costs every future member nothing once it is written here.

**Finding a landmine is high status.** Add it, link it from the relevant curriculum unit,
and mention it in the next meeting.

## Format

```
L-NNN | YYYY-MM-DD | discoverer | severity: low/medium/high/fatal
Title
What it is. How it manifests. How to detect it. What to do instead.
Units affected: QX, EY
```

---

## Statistics and inference

**L-001 | severity: high | Correlation is not independence**
Zero correlation with a deterministic relationship is trivially constructible ($y = x^2$).
Never report a correlation as evidence of independence. Use exposure decomposition.
*Units: Q0, Q11*

**L-002 | severity: high | "Not significant" is not "zero"**
A t-statistic of 1.6 means your data cannot distinguish the effect from zero. It does not
mean the effect is zero. Conflating the two is the most common statistical error in first
memos.
*Units: Q0, Q3*

**L-003 | severity: medium | High R² in return prediction is a bug signal**
Genuine return predictability is tiny. An R² above a few percent on daily returns almost
always means future information leaked into the features.
*Units: Q0, Q7*

**L-031 | severity: high | Sharpe without a standard error**
Every HQG tearsheet reports both. `hqg.perf.sharpe()` returns a named tuple and there is no
code path returning a bare float. This was a deliberate API decision.
*Units: Q3*

**L-033 | severity: medium | Optimizing on max drawdown or Calmar**
One observation of a high-variance extreme-value statistic. You will fit path luck.
*Units: Q3*

**L-036 | severity: high | Overlapping windows inflate apparent sample size**
Ten years of rolling 12-month returns is roughly 10 independent observations, not 108.
*Units: Q3, Q10*

**L-037 | severity: fatal | Lo's Sharpe SE stated in the wrong units**
The $S^2/2$ correction applies to the **per-period** Sharpe. Converting to annual units
divides it by the number of observations per year, so at daily frequency it nearly vanishes
and $\text{SE} \approx 1/\sqrt{\text{years}}$. Applying the correction directly to an
annualized Sharpe overstates the standard error by up to 70% — in the direction of making
your evidence look weaker than it is, which sounds conservative but corrupts every
power calculation you run off it. Caught by the Monte Carlo check in Q3 §5.
*Units: Q3*

## Data

**L-021 | severity: high | Adding log returns across assets, or simple returns across time**
Silent. The numbers stay plausible. Log aggregates across time, simple across assets.
*Units: Q2*

**L-023 | severity: high | Annualizing by √k without checking autocorrelation**
Positive AR(1) means the √k rule understates true annual volatility and inflates Sharpe. This
is the mechanism behind implausibly smooth reported returns on illiquid assets.
*Units: Q2*

**L-051 | severity: fatal | CRSP delisting returns not merged**
CRSP is survivorship-free only if you merge the delisting return file. Shumway (1997)
documented the bias; it concentrates in small and distressed names, which is where students
look. Check that your loader does this and verify on a known delisted name.
*Units: Q7*

**L-052 | severity: fatal | Compustat restated data used as point-in-time**
Standard Compustat files reflect restatements. Using them means your backtest knows what the
company reported *after* correcting an error. Use the PIT/unrestated files.
*Units: Q7*

**L-053 | severity: high | Index membership treated as point-in-time**
"S&P 500 constituents" from a current snapshot applied to a historical backtest is
survivorship bias with extra steps.
*Units: Q7*

**L-054 | severity: high | Full-sample normalization**
Winsorizing, z-scoring, or ranking using statistics computed over the whole sample leaks the
future into every date. Use expanding or rolling windows.
*Units: Q7*

**L-055 | severity: medium | IBES adjusted files misstate historical estimate levels**
Split adjustments in the adjusted files can distort the level of historical estimates. Prefer
unadjusted files plus your own adjustment.
*Units: Q7*

**L-056 | severity: high | Ticker recycling**
Tickers are reassigned. Join on PERMNO/GVKEY, never on ticker.
*Units: Q7*

## Portfolio construction

**L-041 | severity: medium | Counting positions as breadth**
500 stocks on one macro view is one bet, not 500.
*Units: Q4*

**L-044 | severity: high | Ignoring the transfer coefficient**
A theoretical IR you cannot implement after constraints is not an IR. Long-only managers
commonly run TC of 0.3–0.6.
*Units: Q4*

**L-045 | severity: high | Optimizing weights on in-sample IR estimates**
See Q4 §7. The allocator lands below equal weight in the large majority of samples.
*Units: Q4, Q5, Q12*

**L-046 | severity: high | Diversifying across labels rather than mechanisms**
Three flavors of mean reversion are one strategy with three parameterizations.
*Units: Q4, Q11*

## Process

**L-011 | severity: high | "It works across many assets, so it's real"**
Testing on 500 assets *is* the multiple testing problem. Breadth of testing is not breadth of
evidence.
*Units: Q1, Q10*

**L-012 | severity: fatal | Mechanism written after the result**
A sentence composed to explain a number you already saw is a rationalization. This is why we
pre-register.
*Units: Q1, Q13*

**L-013 | severity: high | Mechanism too flexible to be falsified**
"Investor sentiment" explains any result in any direction. If it cannot be contradicted it is
not doing work.
*Units: Q1*

**L-014 | severity: medium | "Nobody has published this" ≠ "nobody knows this"**
Firms do not publish. Absence from the literature is weak evidence of absence from the market.
*Units: Q1*

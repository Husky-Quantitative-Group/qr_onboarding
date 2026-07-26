# Q1 Exercise 1.1 — Mechanism Audit: Answer Key

**Instructor note.** Grade the reasoning, not the verdict. A member who defends #5 or #9 with
explicit reasoning about durability has done the exercise correctly even if they land
differently from this key. A member who accepts #6, #10, or #11 has not.

The three with no defensible mechanism: **#6, #10, #11.** The genuinely marginal one: **#5**.

---

**1. Buy and hold the S&P 500** — DEFENSIBLE
*Mechanism:* Investors demand compensation for bearing undiversifiable risk that somebody
must hold. *Counterparty:* nobody — this is beta, positive-sum, no one is being outsmarted.
*Archetype:* risk transfer. *Absence prediction:* should not appear in an asset with no
systematic risk exposure.
*Teaching point:* the only item on the list where the honest answer is "no counterparty."
Members who force a counterparty here have not internalized the beta/alpha distinction.

**2. Sell 10-delta index puts** — DEFENSIBLE
*Mechanism:* institutions and individuals overpay for crash insurance, so implied volatility
persistently exceeds subsequent realized volatility. *Counterparty:* hedgers buying
protection. *Archetype:* risk transfer. *Absence:* should be weakest where demand for
protection is lowest — far out-of-the-money calls rather than puts, and in markets without
concentrated institutional hedging.
*Teaching point:* durable but violently concave. High Sharpe until it is not. Sets up Q11.

**3. Cross-sectional momentum (12-1)** — DEFENSIBLE, CONTESTED
*Mechanism:* underreaction to information plus delayed diffusion, with a competing
risk-based story. *Counterparty:* slow-updating investors and constrained rebalancers.
*Archetype:* behavioral, contested. *Absence:* should be weakest in the largest, most
heavily covered names where information diffuses fast.
*Teaching point:* the honest answer includes "the mechanism is disputed and momentum crashes
are a known feature, not a bug." Members who state momentum works without mentioning crashes
have read a summary rather than the literature.

**4. S&P 500 index additions** — DEFENSIBLE, DECAYED
*Mechanism:* index funds must buy on the effective date regardless of price. *Counterparty:*
index trackers. *Archetype:* constraint. *Absence:* should be weak or absent in indices with
little tracking capital.
*Teaching point:* the mechanism predicted its own decay, and the decay happened. Worked
example in the unit.

**5. Golden cross on SPY** — MARGINAL
*Mechanism candidates:* time-series momentum has a real literature behind it, but a single
50/200 crossover on a single index is a specific parameterization of it with essentially no
breadth. *Counterparty:* unclear. *Absence:* the honest problem is that the rule generates
so few independent signals that it could not be distinguished from noise even if the
underlying effect were real — Q3's arithmetic applies directly.
*Accept either verdict with reasoning.* Reject "it works, I've seen the chart."

**6. Buy stocks with early-alphabet tickers** — NO MECHANISM
No counterparty, no reason anyone loses.
*Note for the instructor:* there is genuine research on alphabetical ordering effects in
retirement plan menus and broker listing order, which is a real constraint mechanism about
*display order*. A sharp member may raise it. Credit them, then point out that this is a
different claim from the one as stated, and that "there exists a nearby real effect" does not
rescue a mechanism-free rule.

**7. Buy 10-year Treasury futures in the last three days of the month** — DEFENSIBLE
*Mechanism:* pension funds and duration-matching investors rebalance on a calendar, creating
predictable month-end demand. *Counterparty:* calendar-constrained institutions.
*Archetype:* constraint. *Absence:* should be weaker in months with no index duration
extension and in markets without large mandate-driven ownership.
*Teaching point:* the archetype best suited to HQG. Capacity-limited, erodes through capital
not knowledge.

**8. Post-earnings announcement drift** — DEFENSIBLE
*Mechanism:* underreaction to earnings news, sustained by limits to arbitrage in the names
where it is largest. *Counterparty:* slow-updating investors. *Archetype:* behavioral plus
limits to arbitrage. *Absence:* should be weakest in large, liquid, heavily covered names
and strongest where the correction is expensive to trade.
*Teaching point:* **the most durable behavioral effects are the ones that are annoying to
trade.** That is the whole lesson of the archetype.

**9. Buy equities before scheduled FOMC announcements** — DEFENSIBLE, CONTESTED
*Mechanism:* documented pre-announcement drift; candidate explanations include resolution of
uncertainty and a risk premium for holding through the event. *Counterparty:* investors
reducing risk into a scheduled uncertainty event. *Archetype:* risk transfer, arguably.
*Absence:* should be weaker around unscheduled announcements, since anticipation is the
proposed mechanism.
*Teaching point:* a case where the effect is well documented and the mechanism genuinely
unsettled. That is an acceptable state to be in, provided you say so.

**10. Gradient-boosted tree on 200 technical indicators, Sharpe 3.2** — NO MECHANISM
Not a strategy. A description of a fitting procedure.
*Push the member:* "what would you need to believe about the world for this to be real?"
The honest answer requires naming a counterparty and an economic reason, and no such answer
is available from the description. Then point at Q3's demolition: 200 indicators searched
over some number of hyperparameters produces a best-of-N result whose magnitude is a
function of N, not of truth.

**11. Super Bowl indicator** — NO MECHANISM
The canonical example of a spurious correlation that survived because it is entertaining.
*Teaching point:* it "worked" for decades on real data. Duration of apparent success is not
evidence. If a member's instinct is "but it worked for 30 years," that instinct is the
target of this entire unit.

---

## Exercise 1.2 — Inversion

The point of steelmanning #6, #10, #11 is that constructing the strongest wrong argument is a
harder and more useful skill than rejecting a weak one. Strong responses will find the real
adjacent effect for #6, invoke "the model found something a human couldn't articulate" for
#10, and reach for a proxy story (AFC/NFC composition correlating with economic cycles) for
#11 — and then explain why each fails: the claim is different from the one made, unarticulable
mechanisms are unfalsifiable and therefore unmanageable, and the proxy story is
unfalsifiable post hoc with a sample of roughly sixty observations.

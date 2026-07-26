# Husky Quantitative Group — Research Onboarding

This repository is the curriculum, the standards, and the institutional memory of HQG
Quantitative Research. It is the thing that outlives any individual member.

---

## Read this first

You are joining a research organization, not a trading club. The distinction is not
cosmetic. A trading club looks for things that work. A research organization looks for
things that are **true**, which is a much harder standard, and the difference between the
two is the entire reason this repository exists.

Four ideas run through every unit here. Learn them now; you will meet them repeatedly.

**1. Every trade has a counterparty, and you must be able to name them.**
If you cannot say in one sentence who is on the other side of your trade and why they are
structurally willing to lose money to you, you do not have a strategy. You have a
backtest. These are different objects. A backtest is a statement about the past. A
mechanism is a statement about the future.

**2. The simulator is your epistemology.**
Whatever your backtest cannot represent, you cannot learn about. Whatever it misrepresents,
you will believe. Most of the effort in serious quantitative research goes into making the
measuring instrument honest, not into having clever ideas. Clever ideas are cheap.

**3. The default verdict is no.**
Most hypotheses are wrong. Most backtests that look good are wrong. A research group where
60% of projects "work" has not discovered anything except how to fool itself. Killing your
own idea is the highest-status act in this organization. We keep a graveyard, and
contributing to it counts as output.

**4. One more mediocre uncorrelated signal beats a perfect allocator.**
You will derive this in Q4. It is the mathematical foundation of how HQG allocates effort:
we hunt for *independent economic mechanisms*, not for better optimization. Take it on
faith for three weeks, then prove it yourself.

---

## Structure

```
curriculum/     Track Q (quant concepts), the intellectual spine
                _TEMPLATE.qmd defines the shape every unit must take
                SPECS.md holds build specifications for units not yet written
exercises/      Scaffolded notebooks. Where you actually work.
solutions/      Answer keys. Access-gated. Do not open before submitting.
archive/        known_answers/ — replication targets with data hashes.
                The calibration set. The most valuable directory here.
governance/     Promotion gate, memo template, evaluation standard, landmine registry.
research/       memos/ — pre-registered research memos, one directory each
                graveyard/ — the negative results database
                signal_zoo/ — every signal ever tested, standard schema
schedule/       Semester plan and pacing
```

Live scheduling, meeting times, cohort roster, and assignment deadlines live in **one
Google Doc**, linked from the site homepage. That information changes weekly and does not
belong in version control. Everything else does.

---

## Three tracks, run in parallel

| Track | What it is | Units |
|---|---|---|
| **Q** — Quant Concepts | The intellectual spine. Mechanism, math, evaluation, portfolio construction. | Q0–Q14 |
| **E** — Engineering | The tooling that makes Q executable. Front-loaded. | E1–E10 |
| **C** — Career & Communication | The recruiting flywheel. Paced against recruiting calendars, not the syllabus. | C1–C10 |

Sequential-only does not work. You cannot do Q3's exercises without E1–E4, and Track C runs
on the recruiting calendar rather than ours. See `schedule/semester-plan.md`.

---

## The promotion gate

HQG has an outer ring and an inner ring. The outer ring does replication with known
answers. The inner ring does original research. Moving between them is governed by four
published, objective criteria. No vote, no subjective component, no politics. See
`governance/promotion-gate.md`.

This structure exists to resolve a real tension. Optimizing for research results means
concentrating work in a few strong people. Optimizing for member development means
spreading work across everyone. Most clubs resolve this implicitly, and implicit
resolution always ends badly: either a clique with a good book and a dozen spectators, or
a class with no research. The tier structure resolves it explicitly. The outer ring is
where member development happens, and replication is genuinely the highest-value training
available. The inner ring is where results happen.

---

## Why we replicate famous, crowded effects

This confuses people, so it is stated plainly here and again in C2.

**For the book, we avoid crowded spaces. For the curriculum, we seek them out.**

A replication of a well-known effect has a *known answer*. That gives you three things
nothing else gives you:

1. **It calibrates the infrastructure.** If your pipeline cannot reproduce post-earnings
   announcement drift within a plausible range, your pipeline is broken, and you now know
   that before you waste six months on a novel idea.
2. **It is falsifiable to a listener.** An interviewer knows what PEAD looks like. When you
   say "I found the effect has weakened substantially since 2004 and the residual sits in
   the illiquid tercile where costs eat it," they can evaluate your reasoning against
   ground truth. When you say "I found a novel signal in an obscure corner," they cannot
   evaluate anything, and it reads as noise.
3. **It teaches the failure modes.** The crowded literature is where the known landmines
   are documented.

---

## Contributing

If a question gets answered in Discord and the answer is not in the material, **the person
who answered opens a PR adding it.** This is not a suggestion. It is the mechanism by which
this repository stops being a document and becomes a compounding asset.

See `CONTRIBUTING.md`.

---

## Data

UConn has an institutional WRDS subscription. You register individually with your UConn
email at the WRDS site, selecting University of Connecticut as your institution. Do this
in week one; approval is not instant.

Two things to verify and record in `governance/landmines.md` before anyone builds on it:

- **Which datasets are in the UConn subscription.** CRSP and Compustat alone is a different
  curriculum from CRSP + Compustat + IBES + OptionMetrics + TAQ. The library's public page
  listing UConn's WRDS datasets is not currently visible, so someone must log in and
  enumerate it.
- **Whether student WRDS accounts remain active over the summer.** Some institutions
  restrict undergraduate access outside the academic year. If true here, summer research
  needs a different data plan, and you need to know that in April rather than in June.

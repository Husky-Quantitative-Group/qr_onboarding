# The Promotion Gate

## Why this exists

HQG has two objectives that pull against each other on nearly every operational decision.

**Results optimization** concentrates work in the strongest few members, tolerates high
barriers, kills projects fast, and cares about the output.

**Member development** spreads work across everyone, tolerates slow projects with
pedagogical value, and cares about the process each member goes through.

Clubs that resolve this implicitly resolve it badly, in one of two directions. Either a
five-person clique with a decent book and a dozen members who attend meetings and learn
nothing, or a class with sixty participants and no research. Neither serves anyone.

The tier structure resolves it explicitly. **The outer ring is where member development
happens**, and replication with known answers is genuinely the highest-ROI training
available — it teaches the stack, calibrates the member, validates the infrastructure, and
produces exactly the artifact interviews reward. **The inner ring is where research results
happen.** The gate between them is published, objective, and clearable by anyone.

This is not elitism. It is the only structure in which both objectives are actually served,
and the alternative is not equality — it is politics.

---

## The four criteria

Meet all four. No vote, no subjective component, no discretionary override.

### 1. Curriculum complete

Q0–Q14 and E1–E8 finished, with all auto-graded exercises passing.

*Verification: automated. `pytest tests/` on the member's fork.*

### 2. Replication matching the archived answer

One replication of a published effect, matching the value in `archive/known_answers/`
within the stated tolerance for that target.

*Why this criterion:* it is the only one that verifies the member's entire pipeline is
correct rather than merely producing plausible output. A mismatch means a bug. Finding it is
the assignment.

*Verification: automated comparison against the archived JSON.*

### 3. One memo passing adversarial review

**"Passing" means two reviewers could not find a fatal flaw. It does not mean the strategy
worked.**

Read that again, because it is the criterion most often misunderstood. A memo concluding
"this hypothesis is false and here is the evidence" passes if the work is sound. A memo
concluding "this strategy has a Sharpe of 1.4" fails if a reviewer finds look-ahead in the
signal construction. **We are gating on research quality, not on results**, because results
are mostly luck and quality is not.

*Verification: two signed reviews in the memo directory, one of which is an assigned
red-team review.*

### 4. One merged library contribution with tests

A function, a fix, a data check, a test. Merged to `main` with tests passing and a docstring.

*Why this criterion:* it forces the member to touch shared infrastructure and to have their
code read by someone else. It also builds the library, which is the point.

*Verification: merged PR, linked in the promotion request.*

---

## What the inner ring gets

- Original research projects rather than assigned replications
- Access to the research committee proposal process
- Compute allocation on the HPC
- Red-team reviewer eligibility (and the obligation that comes with it)
- Named ownership of a curriculum unit, with a successor to identify

## What the inner ring owes

- Two adversarial reviews per semester
- One curriculum improvement per year: a new unit, a rewritten unit, a new exercise, a new
  landmine entry, or a new archived known answer. **Non-optional.** This is the mechanism by
  which the material survives turnover, and attaching it to the inner ring is how it gets
  done.
- Mock interviews for outer ring members

---

## Timing and expectations

A committed member starting from zero should clear the gate in **two to three semesters**.
Faster is possible for someone arriving with a strong programming background. Slower is fine
and carries no stigma; the criteria do not expire.

**There is no cohort quota and no ranking.** If every member clears the gate, every member is
in the inner ring. If none do, none are. The gate measures the member against the standard,
never against each other, and the moment it starts measuring members against each other it
has become the political instrument it was designed to prevent.

---

## Notes on our specific staffing

With roughly four leaders and ten members, the ratio is around 1:2.5. That is unusually
favorable and it changes the correct design.

**At this ratio, human review is your primary assessment mechanism and you should lean on
it heavily.** Auto-grading still matters — it preserves attention for the things machines
cannot judge — but a club with forty members and four leaders would need to automate
nearly everything, and you do not. Read the memos carefully. Sit with people while they
debug. The apprenticeship model is available to you and it is far better than the
scaled-content model.

**The constraint you actually face is different: with ten members, a single cohort produces
a small number of memos, so the archive grows slowly.** That makes two things
disproportionately important. First, **leadership must produce archived known answers
themselves** rather than waiting for members to generate them, because the self-service
model does not function without them. Second, **every negative result must be recorded**, since
at this scale you cannot afford to lose any of the small number of data points you generate
per year.

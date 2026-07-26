# Contributing

## The Slack promotion rule

**If a question gets answered in Slack and the answer is not in the material, the person who
answered opens a PR adding it.**

This is not a suggestion. It is the mechanism by which this repository stops being a document
and becomes a compounding asset. A question in Slack is a member telling you exactly where a
hole is. Answering it once helps one person. Adding it helps every cohort forever.

## Unit ownership

Every unit has a named owner and a named successor in its metadata block. The successor is
identified **at least two terms before the owner graduates**, not on the way out the door.

Leadership transitions happen mid-year with overlap, never at year boundaries, and never all
at once. This is boring and it is decisive: a club with no knowledge infrastructure runs a
negative compounding rate, where each cohort rediscovers what the last one already knew. Most
student quant clubs are five years old and functionally three months old.

## Annual review cycle

One unit reviewed per week, so every unit is reviewed once a year. The reviewer reads the
cohort feedback notes at the bottom of the unit and works the log.

## Every cohort owes one improvement

A new unit, a rewritten unit, a new exercise, a new landmine entry, or a new archived known
answer. Non-optional; it is criterion 4 of what the inner ring owes.

## The archive is append-only

`archive/known_answers/`, `research/graveyard/`, and `research/signal_zoo/` are never pruned.
A negative result from 2026 is exactly as valuable in 2031, and probably more so.

## Style

- **Concept notes cap at 2,000 words.** A ceiling, not a target. If it does not fit, it is
  two units.
- **Never hardcode a number in prose that a code block could compute.** Prose numbers rot.
  Computed numbers fail the build instead of lying.
- **Three papers maximum in "Going deeper."** A twelve-item reading list is a way of avoiding
  the decision about what matters.
- **The demolition slot is mandatory.** If you cannot find a way for the unit's content to
  fail, you do not understand it well enough to teach it.
- Define every symbol on first use. Show the intermediate line in every derivation.

## Building the site

```bash
quarto render          # full build
quarto preview         # live reload while writing
```

Code blocks execute at build time. **A unit whose code fails will fail the build.** This is
intentional: it is how the curriculum practices the reproducibility it preaches, and how a
stale unit announces itself instead of quietly lying to a new member.

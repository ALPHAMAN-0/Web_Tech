---
status: accepted
date: 2026-02-17
decision-makers: project maintainers
---

# Keep each exercise folder self-contained

## Context and Problem Statement

The repository holds many small exercises: numbered mid-term lab folders, a portfolio, a student
page, PHP lab folders and two copies of the session demo. A student changes one lab at a time, and
a change in one folder must not break another. Should exercises share code, or should each folder
carry everything it needs?

## Considered Options

* Each exercise folder carries its own files, even when code is repeated
* A shared folder of common scripts and styles used by all exercises
* One combined application for all exercises

## Decision Outcome

Chosen option: "Each exercise folder carries its own files, even when code is repeated", because a
student can work on one lab without touching the others, and the rule is written in the root notes
(inferred for the original reason).

### Consequences

* Good, because a change in one folder cannot break another folder.
* Good, because each lab can be copied, submitted and read on its own.
* Bad, because shared behaviour is written more than once, for example the theme code in the
  student page and in the portfolio page (see [arc42 section 11](../02-arc42/11-risks-and-technical-debt.md)).
* Bad, because a fix must be made in each copy.

### Confirmation

`CLAUDE.md` and `ARCHITECTURE.md` state the rule. No lab folder imports a file from another lab
folder, and the lab index pages load only their own style sheet and script. A review of a change
that adds a shared file to several labs should reject it or write a new ADR.

## Pros and Cons of the Options

### A shared folder of common scripts and styles

* Good, because a fix is made once.
* Bad, because a change to the shared code can break several labs at once, and each lab then depends on the others.
* Bad, because it breaks the rule that each lab opens on its own (inferred).

### One combined application for all exercises

* Good, because one build and one structure serve every exercise.
* Bad, because it hides the separate lab tasks, and each lab needs its own run setup (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`CLAUDE.md` and `ARCHITECTURE.md` (the rule; first added 2026-09-06), `MID TERM/Lab_Task_1.1/index.html`
(first numbered lab folder, added 2026-02-17), `MID TERM/Student_Management/app.js` and
`MID TERM/Lab_Task_Portfolio/script.js` (two copies of the theme code),
`Final Term/Lab Task (Understand Session cokkiee)/` (two copies of the session demo). This ADR is
new in the migration to the five-pillar layout; it records a decision that the code already shows
and that was not an ADR before. The original reasoning was not recorded; points marked (inferred)
are reconstructed.

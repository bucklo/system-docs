# Diátaxis, condensed

Source framework: Daniele Procida, <https://diataxis.fr>. This file is a short
working summary. Read the original pages when a classification is unclear.

Diátaxis sorts documentation by what the reader is trying to do at that moment.
Two questions decide the mode:

- Is the reader **acting** (doing something) or **thinking** (building understanding)?
- Is the reader **learning** (new to this) or **working** (using it for a task)?

| | Learning | Working |
|---|---|---|
| **Acting** | Tutorial | How-to guide |
| **Thinking** | Explanation | Reference |

## The four modes

### Tutorial (learning by doing)

- Purpose: give a newcomer a first success and confidence.
- Shape: one fixed path, ordered steps, a visible result after each step.
- The writer chooses for the reader. No options, no "alternatively".
- Keep explanation to one sentence and link to the explanation page.
- In system docs: an onboarding path such as "get access, deploy a test app to
  the dev cluster, find its logs and metrics".

### How-to guide (doing a task)

- Purpose: help a reader who already knows the basics to get a specific job done.
- Shape: goal in the title ("Rotate the ingress certificate"), prerequisites,
  steps, verification, rollback.
- Assume competence. Skip teaching.
- In system docs: runbooks. Use `runbook-template.md`.

### Reference (looking something up)

- Purpose: accurate, complete, quick to scan.
- Shape: tables and lists in a consistent structure. Mirror the structure of
  the thing described (one section per cluster, per VLAN, per API).
- No narrative, no opinions, no instructions.
- Generate it from the source where possible (for example a script that lists
  clusters and versions) so it does not drift.

### Explanation (understanding)

- Purpose: give the bigger picture: how parts fit together, why it is designed
  this way, what the trade-offs and alternatives were.
- Shape: prose plus diagrams. It can discuss history and opinion.
- In system docs: the system overview and ADRs.

## Common mistakes

- **Explaining inside a how-to.** The reader is mid-task. Move the why to
  explanation and link to it.
- **Instructions inside reference.** Reference says what exists. Put the
  procedure in a how-to.
- **A "tutorial" that is really a how-to.** If it offers choices or assumes
  prior knowledge, it is a how-to.
- **Building four empty folders first.** Diátaxis is a way to improve pages one
  at a time. Classify and fix one page, then the next.
- **Expecting Diátaxis to make docs correct.** It fixes structure only. Accuracy
  needs the claim check in `verification.md`.

## Quick classification test

Read the page and ask: "What is the reader doing right before and right after
reading this?"

- About to start learning the system → tutorial
- In the middle of a task and stuck → how-to
- Needs a value, a name or a limit → reference
- Trying to understand or decide something → explanation

If the answer differs between sections of one page, split the page.

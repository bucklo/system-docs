# Architecture Decision Records

An ADR records one significant decision: the context, the choice, and the
consequences. For onboarding, ADRs answer the question newcomers ask most and
code answers least: "why is it built like this?"

Format based on Michael Nygard's original ADR proposal
(<https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions>),
with an alternatives section added.

## When to write one

- Choosing a platform, product, distribution, CNI, storage backend or major tool.
- Choosing a topology (for example hosted control planes instead of standalone
  clusters, or one cluster per tenant instead of namespaces).
- Accepting a known limitation or risk on purpose.
- Anything a capable newcomer would likely want to "fix" without knowing the reason.

## Rules

- File name: `decisions/NNNN-short-title.md`, numbered in order, never reused.
- One decision per ADR.
- Status: `Proposed` → `Accepted` → later `Superseded by NNNN` or `Deprecated`.
- Do not edit the decision of an accepted ADR. When the decision changes, write
  a new ADR and update the old one's status line only.
- Write the context as it was at the time, including constraints that may no
  longer apply (licensing, staff skills, hardware on hand, deadlines).
- **Retroactive ADRs**: for an existing system, write ADRs for past decisions
  only with facts the user confirms. Mark them `Accepted (recorded
  retroactively on <date>)`. If the reason is unknown, write that, and keep
  the ADR. "We do not know why" is useful information.

## Template

```markdown
# NNNN. <Decision in a short active phrase, e.g. "Use hosted control planes for tenant clusters">

Status: <Proposed | Accepted | Superseded by NNNN | Deprecated> · Date: <YYYY-MM-DD> · Deciders: <names or team>

## Context

<The situation and the forces at play: requirements, constraints, risks,
skills, cost, timelines. Facts, not the solution. 1–3 short paragraphs.>

## Decision

<What we decided, in one or two sentences starting with "We will ...".
Then any details needed to apply it.>

## Alternatives considered

| Option | Why not chosen |
|---|---|
| <option> | <main reason> |

## Consequences

<What becomes easier, what becomes harder, what new work or risk this
creates, and what would make us revisit the decision.>
```

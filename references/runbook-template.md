# Runbook template (how-to)

A runbook helps someone who knows the basics finish one task safely, often
under time pressure. Follow the procedure rules in `writing-rules.md`.

Rules:

- Title = the goal, as a verb phrase: "Rotate the API server certificate".
- One task per runbook. Link related runbooks instead of adding branches.
- Every step that changes something has a way to verify it, and the runbook has
  a rollback section, or states "No rollback: <reason>".
- Commands are copy-pasteable. Mark values the reader must replace as
  `<UPPER_CASE>` and list them under "Inputs".
- Prefer the change path the team actually uses (PR to the GitOps repo) over
  imperative commands. If an imperative command is needed (emergency), say
  why, and say how to make Git match afterwards.

```markdown
# <Goal as a verb phrase>

Owner: <team> · Last verified: <YYYY-MM-DD> · Time needed: <estimate> · Risk: <low | medium | high>

## When to use this

<1–2 sentences: the trigger, such as an alert name, ticket type or schedule.
Link the alert rule if there is one.>

## Before you start

- Access needed: <roles, VPN, break-glass account>
- Tools: <oc 4.x, kubectl, ansible>
- Inputs:
  - `<CLUSTER_NAME>`: <where to find it>
- Tell: <who to notify before you start, if anyone>

> **Warning:** <impact on users, if any, and the maintenance window rule.>

## Steps

1. <Imperative verb + object.>

   ```bash
   <command>
   ```

   Expected result: <what the reader sees>.

2. <...>

## Verify

<How to confirm the whole task worked: commands, dashboards, alerts clearing.>

## Roll back

<Steps to undo, or "No rollback: <reason>" and what to do instead.>

## If it goes wrong

| Symptom | Do this |
|---|---|

## Background

<Optional. One short paragraph or a link to the explanation page. Keep the
why out of the steps.>
```

# System overview template

Use this for `docs/<system>/README.md`. Keep the section order: the first three
sections answer most readers' questions. Delete a section only if it truly does
not apply. Do not leave headings with "TBD"; if information is missing, use the
`Unverified` marker or omit the section and tell the user.

Target length: what a reader can take in within 15 minutes. Move detail to
reference pages and runbooks.

---

```markdown
# <System name>

Owner: <team or person> · Last verified: <YYYY-MM-DD> · Audience: <default: new team members>

## Summary

<One paragraph, 3–5 sentences. What the system is, who uses it, what it
provides, and one sentence on how it is built. A reader who stops here should
be able to explain the system to a colleague.>

## Context

<Context diagram (C4 level 1 or equivalent): the system as one box, its users
and the external systems it depends on or serves. See diagrams.md.>

<Short list: each external dependency and what the system needs it for.>

| Depends on | What for | What happens if it is down |
|---|---|---|
| <e.g. Keycloak> | <OIDC login for console and API> | <existing sessions continue; no new logins> |

## How it is built

<Container/deployment diagram: the main parts and where they run.>

<For each main part, 2–4 sentences: what it does, where it runs, where its
config lives (link).>

## Key flows

<2–4 flows that matter most for understanding or operating the system, each as
a sequence diagram plus a few sentences. Choose flows a newcomer will meet in
their first month, for example: a user logs in, a change goes from Git to the
cluster, a new tenant is created, an alert reaches on-call.>

## Failure modes and limits

<What breaks, how it shows, and where to look. This is the section newcomers
need most and docs most often lack.>

| Symptom | Likely cause | First check | Runbook |
|---|---|---|---|

<Known limits: capacity, versions that cannot be upgraded yet, single points
of failure, quotas.>

## Operating it

- Access: <how a new team member gets access, who approves>
- Changes: <how changes are made, e.g. PR to repo X, reviewed by Y, synced by Argo CD>
- Monitoring: <dashboards and alert routes, with links>
- Runbooks: <links to runbooks/>
- Backups and restore: <what is backed up, where, restore runbook link>

## Design decisions

<Links to ADRs, one line each: decision and status. If a key decision has no
ADR and nobody knows the reason, say so.>

## Where things live

| What | Where |
|---|---|
| Config repo | <link> |
| IaC | <link> |
| Secrets | <vault path, never the secret> |
| Dashboards | <link> |
| Tickets / backlog | <link> |

## Glossary

| Term | Meaning in this system |
|---|---|
```

---

## Guidance per section

- **Summary**: write it last, after the facts are verified, then move it to the top.
- **Context**: focus on boundaries. What is in scope is as useful as what is not.
- **How it is built**: describe responsibilities, not every resource. "The hub
  cluster runs the HyperShift operator and hosts the control planes of all
  hosted clusters" beats a list of namespaces.
- **Key flows**: a sequence diagram plus numbered sentences that match the arrows.
- **Failure modes**: get these from the user, incident history and alert rules.
  Ask "what broke last time, and how did you notice?"
- **Glossary**: include internal nicknames and old names that people still use.

---
name: system-docs
description: Write, restructure or review documentation that explains how a technical system is designed, how it works and how to operate it, so that new team members can onboard and contribute. Use for system overviews, architecture docs, onboarding guides, runbooks, ADRs and docs reviews for platforms, clusters, networks, storage, pipelines or services, including requests like "document this system", "write an architecture overview", "help newcomers understand X" or "our docs are confusing".
---

# System documentation

Produce documentation that lets a competent engineer who is new to *this* system
understand it, operate it and change it safely. Correctness comes first, then
findability, then prose quality.

## Default reader

Unless the user says otherwise, write for this reader:

- Knows the general technology (Kubernetes, Linux, networking, Git, IaC).
- Knows nothing about this system, its history, its names or its people.
- Reads in short sessions and searches more than they read top to bottom.

If the real audience differs (managers, customers, on-call from another team),
state the audience at the top of each page and adjust depth.

## Workflow

Follow these steps in order. Do not skip step 1, step 7 or step 8.

### 1. Gather facts from sources of truth

Before writing prose, build a fact list. Each fact has a source.

- Read the actual configuration: IaC (Terraform, Ansible), GitOps manifests
  (Argo CD / Flux apps, Helm values, Kustomize), CI pipelines, network config,
  existing docs, READMEs and ADRs.
- Record each fact with its source as a relative path, a URL or "stated by <person>".
- Ask the user for what code cannot tell you: purpose, owners, users, the reasons
  behind design choices, known pain points, and what newcomers usually get wrong.
  Ask these together, in one message, before you draft. If the user does not
  answer yet, continue and keep the questions for step 8.
- Record each open question and ambiguity in the fact list as you find it:
  a gap, two sources that disagree, a decision that the config does not show,
  or a name or statement that has two possible meanings.
- Do not fill gaps from general knowledge of how such systems are "usually" built.
  A gap stays a gap until it is confirmed.

### 2. Decide the document set

Classify every page by reader need before drafting. Read
`references/diataxis.md`. A typical set for one system:

| Page | Mode | Template |
|---|---|---|
| `README.md`: system overview | Explanation | `references/system-overview-template.md` |
| `runbooks/*.md`: how to do X | How-to | `references/runbook-template.md` |
| `reference/*.md`: inventories, endpoints, config keys, versions | Reference | tables, no narrative |
| `decisions/NNNN-*.md`: why it is built this way | ADR | `references/adr-template.md` |
| `onboarding.md`: first-week path (optional) | Tutorial | ordered steps with a visible result per step |

Do not mix modes on one page. Link to the other mode instead.
Do not create empty sections or placeholder pages for completeness.

Default layout inside a repository: `docs/<system-name>/` with the files above.
If the repo already has a docs convention, follow it instead.

### 3. Draft the overview

Use `references/system-overview-template.md`. Start with the one-paragraph
summary and the context diagram, because they are what most readers need.

### 4. Draw the diagrams

Follow `references/diagrams.md`. Each diagram answers one question, has a
title that states that question, and stays small. Use Mermaid in Markdown so
the diagrams are versioned with the text and render on GitHub and GitLab.

### 5. Capture decisions

Where the design looks surprising, or where a newcomer would ask "why not just
use X?", write or link an ADR using `references/adr-template.md`. If the reason
is unknown, say so in the doc and ask the user. Do not invent a rationale.

### 6. Edit the prose

Apply `references/writing-rules.md`. Runbook steps use the stricter
procedure rules in that file.

### 7. Verify

Follow `references/verification.md`:

1. Claim check: every factual statement traces to a source in the fact list.
2. Reader test: a fresh agent with no context answers onboarding questions using
   only the docs.
3. Fix the gaps, then repeat the reader test until it passes.

Report to the user what was verified, what is marked unverified, and which
questions the reader test could not answer.

### 8. Resolve open questions with the user

Do not call the docs done, and do not publish them, until the user sees all open
questions. Collect them from:

- every `Unverified` marker in the draft,
- every contradiction between sources (for example, a decision record that the
  config does not implement),
- every ambiguity: a name, a term or a statement that has two possible meanings,
- every reader-test question that only the user or the team can answer.

Ask them in one message. Number each question and give:

- the question, in one sentence,
- the page and section that it affects,
- what you found so far, with sources,
- possible answers, when you can see them, and the one you recommend.

If your environment has a tool for structured questions to the user, use it.

When the user answers:

1. Add each answer to the fact list with the source "stated by <person>, <date>".
2. Replace the `Unverified` marker or the ambiguous text with the confirmed fact.
3. Run the claim check again on the changed statements. If an answer changes
   the structure or a procedure, run the reader test again with a new tester.

If the user does not know an answer, keep the `Unverified` marker and add who
can know it. Publish with open markers only when the user says so.

## Rules that always apply

- **Ask, do not guess.** When sources disagree or a statement has two possible
  meanings, do not choose one. Write down the question and ask the user (step 8).
- **Never invent facts.** Mark anything unconfirmed visibly, on its own line:
  `> **Unverified:** <claim>. Source needed: <what would confirm it>.`
  This marker renders everywhere and is easy to find with grep.
- **Link sources.** Put the config file or repo path next to the statement it
  supports, for example "Hosted clusters get their etcd on the hub
  ([`hub/hcp/values.yaml`](../../hub/hcp/values.yaml))."
- **Names are reference data.** Define every hostname, cluster name, VRF, team
  name and acronym once, in the glossary or an inventory table. Use it the same
  way everywhere.
- **No secrets.** Never copy passwords, tokens, private keys, internal-only customer
  data or full kubeconfigs into docs. Point to where they are stored (for example
  the vault path) instead.
- **Date and owner on every page.** Add a header line:
  `Owner: <team or person> · Last verified: <YYYY-MM-DD>`.
- **Prefer links to copies.** Do not paste large config blocks. Show the 3 to 10
  lines that matter and link the file.
- **Document the why and the what-breaks.** Readers can find *what* exists in the
  code. They cannot find *why* it exists or *what happens when it fails*.

## Reviewing existing docs

When asked to review instead of write:

1. Classify each page by Diátaxis mode and list pages that mix modes.
2. Run the claim check against the current config and list statements that are stale or have no source.
3. Run the reader test and list the questions it failed.
4. Propose changes in priority order: wrong facts, then missing failure modes and
   ownership, then structure, then prose.

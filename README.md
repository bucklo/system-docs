# system-docs

A [Claude skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) for
writing, restructuring and reviewing documentation that explains how a technical system is
designed, how it works and how to operate it: system overviews, architecture docs, onboarding
guides, runbooks, ADRs and docs reviews.

The skill's entry point is [`SKILL.md`](SKILL.md). It loads the files in
[`references/`](references/) as needed:

| File | Used for |
|---|---|
| [`diataxis.md`](references/diataxis.md) | Choosing the page type (tutorial, how-to, reference, explanation) |
| [`system-overview-template.md`](references/system-overview-template.md) | The system overview page |
| [`runbook-template.md`](references/runbook-template.md) | How-to pages and runbooks |
| [`adr-template.md`](references/adr-template.md) | Architecture decision records |
| [`diagrams.md`](references/diagrams.md) | Mermaid diagram rules and examples |
| [`writing-rules.md`](references/writing-rules.md) | Prose and procedure style |
| [`verification.md`](references/verification.md) | Claim check and reader test before calling docs done |

## Install

- **Claude Code:** copy or clone this repository to `~/.claude/skills/system-docs/` (personal) or
  `.claude/skills/system-docs/` in a project.
- **Claude apps:** zip the repository contents inside a `system-docs/` folder and upload the
  archive as a skill.

# Verification

Two checks, both required before you call the docs done. Claim check finds
wrong statements. Reader test finds missing ones.

## 1. Claim check

1. List every factual statement in the draft: names, versions, counts,
   topology, dependencies, behaviour ("X retries 3 times"), ownership.
2. For each statement, find its entry in the fact list from workflow step 1.
3. Open the source again and confirm the statement still matches. Configs
   change during long sessions and across branches.
4. Result per statement:
   - **Confirmed**: keep, with a source link where useful.
   - **Contradicted**: fix the text.
   - **No source**: delete it, or mark it
     `> **Unverified:** <claim>. Source needed: <what would confirm it>.`
5. Check every diagram box and arrow the same way. A wrong arrow misleads more
   than a wrong sentence.
6. Check every command in runbooks for syntax and for flags that exist in the
   tool version the team uses. If you cannot run it, say so in the report.

Never mark something confirmed because it is "how this product usually works."

## 2. Reader test

Simulate the newcomer. The tester must not share your context.

### Set-up

- **If you can start a subagent or fresh agent session**, give it only the
  docs (the files, nothing from this conversation) and the instructions below.
- **If not**, give the user the prompt below and ask them to paste it, with the
  docs, into a new chat with no history. They then return the answers.

### Tester prompt

```text
You are a competent platform engineer who joined this team today. You know
Kubernetes, Linux, networking and Git in general, but nothing about this
system. Use ONLY the attached documentation. Do not use outside knowledge
about how such systems are usually built.

For each question:
- Answer it from the docs, citing the file and section.
- If the docs do not answer it, or answer it ambiguously, say "NOT ANSWERED"
  or "AMBIGUOUS" and explain what is missing.

Then list:
- Terms you met that were not defined.
- Places where two parts of the docs disagree.
- The three things you would most want to ask a colleague.
```

### Question set

Use these, plus 3–5 questions specific to the system (ask the user what
newcomers usually ask):

1. In two sentences, what is this system and who uses it?
2. What does it depend on, and what happens to it if each dependency is down?
3. How do I get access, and who approves it?
4. How do I make a change to it, from my laptop to production?
5. Where are its config, dashboards, logs and alerts?
6. What are the most likely failures, and how would I notice each one?
7. Why is it built this way rather than the obvious alternative?
8. Who owns it, and who do I contact when it breaks out of hours?
9. What must I never do with this system?
10. Which parts of the docs are probably out of date?

### Pass criteria

- Questions 1–8 answered correctly, with citations, and no wrong answers.
- No undefined terms that a newcomer needs.
- No contradictions between pages.

Compare the tester's answers with the fact list. A confident but **wrong**
answer is worse than "NOT ANSWERED": it means the docs mislead. Fix those first.

Fix the gaps, then run the test again with a **new** tester. Stop when it passes
or when the remaining gaps need information only the user has. In that case,
ask the user those questions (SKILL.md step 8).

## 3. Report to the user

End with a short report:

- Pages written or changed.
- Claims: number confirmed, number marked Unverified (list them).
- Reader test: pass or fail, and questions not answered.
- Questions only the user or the team can answer, asked as SKILL.md step 8
  describes. The docs are done only when the user answers them or tells you
  to publish with the `Unverified` markers.
- Suggested re-verification trigger, for example "re-run the reader test when
  the hub cluster is upgraded or a new tenant type is added."

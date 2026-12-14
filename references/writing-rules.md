# Writing rules

Goal: a reader understands each sentence the first time, including readers
whose first language is not English.

## All pages

1. **Lead with the point.** First sentence of a page or section says what it is
   about or what the reader gets. Background comes after.
2. **Short sentences.** One idea per sentence. Aim for 20 words or fewer for
   descriptive text.
3. **Active voice, named actor.** "Argo CD applies the manifests," not "The
   manifests are applied." The reader needs to know *which component* acts.
4. **Concrete over abstract.** Name the component, file, port, team or command.
   "Restart the `cilium` DaemonSet," not "restart the networking layer."
5. **One term per thing.** Pick the glossary term and keep it. Do not alternate
   between "hub", "management cluster" and "MCE cluster" for the same object.
6. **Expand acronyms once per page** on first use, unless they are in the
   glossary and universal for the audience (for example DNS, TLS).
7. **Headings say what the section answers.** "How tenants get network
   isolation" beats "Networking".
8. **Lists for parallel items, tables for items with attributes, prose for
   reasoning.** Do not turn an argument into bullets.
9. **Code formatting** for commands, file paths, resource names, field names and
   values.
10. **Write the date, not "recently" or "soon."** Relative time words go stale.

## Remove these patterns

They add length without information, and they are typical of machine-written text:

- Openers and closers: "In today's fast-paced...", "In conclusion...", "This
  section will explain...".
- Hype and empty praise: "robust", "seamless", "powerful", "cutting-edge",
  "best-in-class", "leverage" (use "use").
- Hedging stacks: "may potentially help to possibly reduce". State the fact
  or mark it Unverified.
- Restating the heading in the first sentence.
- Triplets made for rhythm instead of content ("fast, reliable and scalable").
- Summaries that repeat the page at the bottom of short pages.

## Procedures (runbooks, tutorial steps)

Procedure text follows stricter rules, based on ASD-STE100 Simplified Technical
English. STE was designed for maintenance instructions that a stressed person
must not misread.

1. **One action per step.** If a step has "and", consider splitting it.
2. **Start each step with an imperative verb:** "Run", "Open", "Set", "Check".
3. **Condition before action:** "If the pod is `Pending`, check the node selector."
   not "Check the node selector if the pod is `Pending`."
4. **Warnings before the step they apply to,** never after:
   `> **Warning:** This deletes all PVCs in the namespace.`
5. **Each step states its expected result** when the result can be checked:
   "The command returns `Ready`."
6. **Maximum about 20 words per step sentence.** Put the command in its own code block.
7. **No synonyms, no idioms, no phrasal verbs where a simple verb exists**
   ("start" not "fire up", "remove" not "get rid of").
8. **Numbers, not words**, for counts, sizes and times: "Wait 5 minutes."

## Tone

Neutral and direct. Write as a senior colleague explaining at a whiteboard: no
marketing, no apology, no jokes in procedures. Say plainly what is bad or risky.
Known problems are the most valuable thing a newcomer can learn.

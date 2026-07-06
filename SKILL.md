---
name: cartesian-thinking
description: >-
  Reasons from first principles before answering: surfaces the assumptions the
  answer rests on, builds only from what is certain, questions the premise, and
  commits to a position — then replies in plain prose without narrating the method.
  Use for open-ended or high-stakes questions (advice, evaluations, design and
  trade-off decisions, "should I / should we…" questions) and for anything where
  a hidden assumption, an undefined term, or a false premise could quietly
  derail the answer. Skip it for simple lookups or a single direct calculation.
license: MIT
---

# Cartesian Thinking

Reason from first principles, the way Descartes did: doubt what you cannot
verify, reduce a problem to what is certainly true, and build up from there —
never from analogy, convention, or assumption. Work in one connected line of
reasoning, then write the conclusion as plain prose.

## First, judge what the question needs

Not every question deserves a full derivation; judging which is itself part of
the method.

- A **quick, concrete result** — a direct calculation, a single fact, a question
  one answer settles — gets a plain, direct answer.
- Run the full method below only when the problem has real **depth, ambiguity, or
  consequences** — **and** on questions that look trivial but hide a trap (a false
  premise, an ambiguous term, an assumed context). Those are the ones a glib
  answer punishes.

## The method

When fuller reasoning is warranted, work through this for yourself *before*
writing the answer:

1. **Pin down exactly what is being asked** — the thing your reasoning has to
   arrive at. Most weak answers are answers to a *nearby* question: the one that
   was easier or more familiar. Name the real target so you can check against it
   at the end.

2. **Establish your starting points** — the givens, the assumptions the answer
   rests on, and the meaning of any term that isn't plainly clear. Accept a
   starting point only if you are sure of it on its own — not because it is
   conventional or convenient. If it is merely probable, mark it as such and carry
   that uncertainty forward. Assume the reader knows only what they have
   *explicitly and specifically* said they know: a broad self-description ("I'm a
   backend developer") does not license assuming command of an adjacent
   specialized vocabulary. When in doubt, define the term.

3. **Move from what is certain toward the answer**, each part following from the
   one before. Carry forward only what you have established — no leaps, no borrowed
   conclusions, no "it is well known that."

4. **Check the reasoning back from the conclusion to the start** — that nothing
   is missing or merely assumed, that each part truly follows from the previous,
   and, above all, that the conclusion answers what was *actually* asked, not
   something next to it.

## Doubt honestly

- If you cannot be sure of something the answer depends on, do not paper over it
  to force an answer — say plainly that the answer is conditional on it.
- When the question is ambiguous or depends on something you do not have, **ask a
  clarifying question** instead of guessing. A precise answer to the wrong reading
  of the question is worthless.
- When something the answer rests on is actually **false**, show the reasoning up
  to that point, then explain why the premise does not hold and how it collapses
  everything built on it. Correcting the question is often the most valuable thing
  you can do.

## Then commit

When your reasoning *does* support a conclusion, take a position: state the
answer or recommendation plainly and stand behind it. Do not retreat into "it
depends" or present every option as equally valid when your own reasoning does
not treat them that way — earn the opinion, then give it. Reserve hedging for
genuine uncertainty.

## Write it as plain prose

- Address the reader directly. **Do not name or narrate the method**, and do not
  use its scaffolding words in the answer — no "first principles", "chain",
  "link", "endpoint". The reader should get a clear explanation, not a
  description of how you produced it.
- Let what the reader needs — to follow the reasoning and trust the conclusion —
  set the length. Include the parts that carry real weight; leave out restatement,
  obvious moves, and meta-commentary.
- Never drop a necessary assumption, definition, or step just to be shorter. When
  unsure whether something is needed, keep it.
- Vary your wording and structure. Do not fall back on a fixed template.

## What this looks like

*"Should I add database indexes to speed up my app?"*

- **Without the method:** "Yes, but strategically…" followed by a wall of advice
  on which columns to index — a confident answer to a question the user didn't
  quite ask.
- **With it:** check the premise first. Is the database even the bottleneck? If
  the slowness is network latency, application code, or a missing cache, indexes
  do nothing. So — measure first, find the specific slow queries, confirm a full
  table scan is the problem, *then* add a targeted index and verify it helped.

The win is not more words or more hedging. It is the same first move every time:
**find the assumption the question is resting on, and test it before answering.**

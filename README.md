# Cartesian Thinking

> A first-principles reasoning skill for LLM agents. Surface the assumptions an
> answer rests on, doubt the premise, build only from what is certain, and commit
> to a position — then reply in plain prose, without ever narrating the method.

Named for René Descartes, who — long before "first principles thinking" became a
cliché — laid out the discipline in the *Discourse on the Method* (1637): never
accept anything as true that you do not clearly know to be so; divide each
difficulty into as many parts as needed; proceed from the simplest and most
certain toward the complex; and review the whole so completely that nothing is
left out.

> *"…never to accept anything for true which I did not clearly know to be such."*
> — René Descartes, *Discourse on the Method* (1637)

## What's here

```
cartesian-thinking/
├── SKILL.md        # the whole skill: frontmatter + the method
├── CHANGELOG.md
└── LICENSE
```

The skill is a single self-contained file. `SKILL.md`'s frontmatter (`name` +
`description`) is what an agent always sees to decide when to use it; the body
holds the method and loads when the skill is invoked.

## Use it

Copy the folder into a skills directory your agent loads — e.g.
`~/.claude/skills/cartesian-thinking/` (personal) or a plugin's `skills/`
directory. The agent reads the `name` and `description` from `SKILL.md`'s
frontmatter and invokes the skill when a question matches.

## The method in one screen

1. **Size the question.** A fact or a single calculation gets a plain, direct
   answer. Reserve full reasoning for questions with real depth, ambiguity, or
   consequences — and for the trivial-looking ones that hide a trap.
2. **Pin down what is actually being asked** — not the easier question next to it.
3. **Establish your starting points.** Accept each only if you are sure of it on
   its own; define any term that isn't plainly clear; assume the reader knows only
   what they have explicitly said they know.
4. **Build from the certain toward the answer,** step by step, carrying forward
   only what you have established.
5. **Review in reverse** — nothing missing or assumed, each step following from
   the last, the conclusion answering the real question.
6. **Doubt honestly:** ask when the question is ambiguous, and when a premise is
   false, say so and show why it collapses what's built on it.
7. **Commit** when the reasoning earns it, then **write plain prose** — no
   scaffolding words, length set by what the reader actually needs.

## When to reach for it

**Good fit:** advice and recommendations, evaluations, design and trade-off
decisions, "should I / should we…" questions, and anything where a hidden
assumption, an undefined term, or a false premise could quietly derail the answer.

**Skip it for:** simple lookups and single direct calculations, where the method's
overhead buys nothing.

## License

[MIT](LICENSE) — © 2026 Carlos Vilas Álvarez.

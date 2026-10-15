# say-less

A Claude skill that bridges the context gap between a designer and everyone else — in both directions.

The name is borrowed from designer slang. *"Say less"* means "I got it, no need to keep explaining." This skill cuts both ways: **say less of what doesn't translate, more of what does.**

## The problem

The words on the page are legible. The shared context underneath isn't.

- A backend teammate sends a message full of concepts you can't map.
- A post on X says "context engineering" and "the bitter lesson" — you can read every word and still not place it.
- An indie animator's caption says "thumbnail pass" and "plein air".
- A book skips background it assumes you have.
- You need to explain a Figma-native idea to someone who has never opened Figma.

Ask Claude something technical as a designer and you get a CS lecture:

> Hydration is the process by which server-rendered HTML becomes interactive on the client side. When using SSR or SSG, the initial HTML is delivered as static markup, and the JavaScript bundle then "hydrates" the DOM by attaching event listeners and reconciling the React component tree…

You don't need the lecture. You need to know whether it affects your design.

## What this skill does

With say-less installed, the same question comes back like this:

> What you're seeing is the *hydration gap* — the page renders visually, but buttons stay un-clickable for 0.5–2 seconds. The server ships the look first; the browser wires up interactivity after. That wiring step is *hydration*.
>
> Analogy: a prototype where you drop the static screen first, then bind each button's tap action one by one.
>
> Design move: during hydration, buttons look clickable but aren't — bad affordance. Two levers: (a) `disabled` / `loading` state on critical CTAs until hydration completes; (b) put non-interactive content above the fold and lazy-load the interactive blocks below.

Same accuracy. Different entry point.

## Two directions

**Input — "translate this for me."** Content written for another circle → something you can judge, decide, or act on. Works on engineering talk, AI-circle posts, subculture captions, foreign-language industry articles, screenshots.

**Output — "translate this for them."** What you want to say → a version the receiver can act on without coming back to ask. Backend engineer, stakeholder, investor, recruiter, family member. The analogy comes from *their* weekly toolchain, not yours. If you don't say who the receiver is, the skill asks.

**Reading mode.** Paste a passage from a book or long article and get side-notes, the way a classical-text annotation works: the original stays intact, only the spans that block you get annotated, and each note gives you a designer-world foothold to re-engage with the text.

## Persona memory

Every bridge is aimed at someone — a *persona*. Two kinds:

- **Role personas** — backend engineer, investor, recruiter… They care about vocabulary and work concerns.
- **Subculture personas** — the AI-engineering circle on X, indie animation on Instagram, a festival scene… They care about inside jokes, canonical references, and what's high- or low-status.

When a term gets aligned with someone ("*frame* = a container for a set of references"), the skill can save it to that persona's vocabulary file so it isn't re-derived next time. Shared team vocabulary lives in a base persona; individuals inherit from it. The schema is universal; the content is yours — no starter pack of personas ships with the skill.

## Principles

1. **Map to what the receiver touches every week.** Figma, design systems, prototypes for you; API contracts and logs for a backend engineer; deck slides for an investor.
2. **Native terms stay native; explanations adapt to your language.** `state`, `hydration`, `RAG`, `the bitter lesson`, `plein air` stay as searchable anchors. Write in Chinese, French, Spanish — the explanation follows.
3. **Bridge to the receiver's floor, not to zero.** Everyone has *some* context. Build on it.

## Coverage

Three reference files load on demand for input-direction technical topics:

- `references/frontend-web.md` — React, CSS, components, state, SSR / CSR / hydration, performance
- `references/mobile.md` — iOS / Android, native vs H5 vs Hybrid, platform conventions, gestures, release flow
- `references/ai-llm-agent.md` — context window, tool use, RAG, MCP, agent loops, prompt engineering, common AX (AI Experience) design challenges

## Install

### Claude desktop (Cowork)
Build the `.skill`:

```bash
cd path/to/say-less
zip -r ../say-less.skill SKILL.md references/
```

Then drag `say-less.skill` into Cowork and click **Save skill**.

### Claude Code (CLI)
Clone into your skills directory:

```bash
git clone https://github.com/josiezhangruo/say-less.git ~/.claude/skills/say-less
```

Restart Claude Code.

### Verify it's working
Ask any technical question. The reply should lead with what it means for your design, not with architecture. If you see "Let me first explain how X works…", the skill is not active.

## Customize

The skill is plain Markdown. Edit `SKILL.md` for the principles or `references/*.md` for term mappings. Add a new domain by creating `references/<domain>.md` and listing it in `SKILL.md`'s "When to read the references" section.

- **Your design system terms** — replace the generic "Figma component variant" examples with your own naming.
- **Your people** — persona vocabulary files live wherever you keep Claude memory; the skill reads them before bridging.
- **Your language** — output mirrors your input language with native-term anchors. Ask for pure English and Claude will follow.

## When not to use it

Designer-to-designer conversations, deliberately learning how something works under the hood, writing precision documents (specs, PRDs, legal copy), and plain language translation with no context gap.

## Why this exists

Most "AI for designers" content is hype reels, prompt tips, or tutorials on thinking more like an engineer. This skill is the inverse: it asks Claude to think like a designer's colleague — and to help that designer be understood in return.

Built by [Josie Zhang](https://github.com/josiezhangruo) — design lead, Montréal. PRs welcome from anyone hitting the same wall.

## License

MIT — see `LICENSE`.

## Spreading the word

[`X-THREAD.md`](./X-THREAD.md) has the original launch thread draft (v1, input direction only).

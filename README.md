# say-less

A Claude skill that switches Claude's voice from "CS professor" to "senior designer's collaborator" — globally, in whatever language you're working in.

The name is borrowed from designer slang. *"Say less"* means "I got it, no need to keep explaining". This skill is what you put on Claude when you want it to skip the CS-101 detour and get to the design-relevant point.

## The problem

Ask Claude something technical as a designer and you get:

> Hydration is the process by which server-rendered HTML becomes interactive on the client side. When using SSR or SSG, the initial HTML is delivered as static markup, and the JavaScript bundle then "hydrates" the DOM by attaching event listeners and reconciling the React component tree…

You don't need a CS lecture. You need to know whether this affects your design.

## What this skill does

Flips the framing so design implications come first, English terms stay as anchors, and the rest adapts to your working language. Same question, with this skill installed:

> What you're seeing is the *hydration gap* — the page renders visually, but buttons stay un-clickable for 0.5–2 seconds. The server ships the look first; the browser wires up interactivity after. That wiring step is *hydration*.
>
> Analogy: a prototype where you drop the static screen first, then bind each button's tap action one by one.
>
> Design move: during hydration, buttons look clickable but aren't — bad affordance. Two designer-side levers: (a) `disabled` / `loading` state on critical CTAs until hydration completes; (b) put non-interactive content (images, copy) above the fold and lazy-load the interactive blocks below.

Same accuracy. Different entry point.

## Three principles

1. **Impact → term → mechanism.** Always in that order. Design implication first, then the English term, then the mechanism (only if asked).
2. **Borrow design-world mental models.** Figma component variants, prototype links, design tokens, hand-off flow, WCAG. Faster than building up from CS fundamentals.
3. **English terms stay English; explanations adapt to your language.** Write to Claude in Chinese / French / Spanish / Russian / Arabic — get back fluent prose with `state`, `hydration`, `RAG`, `MCP`, `agent loop` preserved as anchors.

## Coverage

Three reference files load on demand:

- `references/frontend-web.md` — React, CSS, components, state, SSR / CSR / hydration, performance
- `references/mobile.md` — iOS / Android, native vs H5 vs Hybrid, platform conventions, gestures, release flow
- `references/ai-llm-agent.md` — context window, tool use, RAG, MCP, agent loops, prompt engineering, common AX (AI Experience) design challenges

## Install

### Cowork mode (Claude desktop)
Build the `.skill`:

```bash
cd path/to/say-less
zip -r ../say-less.skill SKILL.md references/
```

Then drag `say-less.skill` into Cowork — click **Save skill**.

### Claude Code (CLI)
Clone into your skills directory:

```bash
git clone https://github.com/josiezhang1130-art/say-less.git ~/.claude/skills/say-less
```

Restart Claude Code.

### Verify it's working
Ask any technical question. The reply should lead with user-facing behavior and design implication, not architecture. If you see "Let me first explain how X works…", the skill is not active.

## Customize

The skill is plain Markdown. Edit `SKILL.md` for the principles or `references/*.md` for term mappings. Add new domains by creating a new file under `references/` and listing it in `SKILL.md`'s "When to read the references" section.

A few useful customization moves:

- **Your team's design system terms** — replace the generic "Figma component variant" examples with your own naming (`Surface/Elevated`, `ButtonGroup/Primary`).
- **Your domain** — if you work on legal, medical, or finance products, add a `references/<domain>.md` and the skill covers it.
- **Your language preferences** — the skill defaults to mirroring your input language with English term anchors. If you want pure-English output, say so and Claude will follow.

## Languages

Skill instructions are written in English so the trigger fires reliably across global deployments. Output adapts to whichever language you write in. Tested workflows: English, Chinese (Simplified), French. Spanish / Russian / Arabic should work — feedback welcome.

## Why this exists

Most "AI for designers" content is either (a) hype reels, (b) prompt-engineering tips, or (c) tutorials on how to think more like an engineer. This skill is the inverse: it asks Claude to think more like a designer's colleague.

Built by [Josie Zhang](https://github.com/josiezhang1130-art) — UX designer / AX-in-progress, Montréal. PRs welcome from anyone hitting the same wall.

## License

MIT — see `LICENSE`.

## Spreading the word

If you want to tell people about this, see [`X-THREAD.md`](./X-THREAD.md) for a draft thread (10 posts) including before/after framing and call-to-action.

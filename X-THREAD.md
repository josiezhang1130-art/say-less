# X / Twitter Thread Draft — say-less

10 posts. Punchy where I could be, restrained where being too clever would dilute the point. Adjust the voice — these are starting drafts, not final.

---

## 1/10 — Hook

> Every time I asked Claude something technical as a designer, it answered like a CS professor.
>
> "Hydration is the process by which server-rendered HTML becomes interactive on the client side. When using SSR or SSG, the initial HTML is delivered as static markup..."
>
> No. Just tell me if it'll affect my design.
>
> So I built a Claude skill called `say-less`.

**Visual:** Screenshot of the long, jargony Claude reply. Heavy redaction or highlight on "Let me first explain how the virtual DOM…" so the painfully familiar AI stall is visible at a glance.

---

## 2/10 — The actual problem

> Default Claude voice is engineer-first: architecture before impact, terms before metaphor, "let me first explain…" before the actual answer.
>
> For a senior designer (or anyone non-coding), you lose half the conversation to translation in your head.

---

## 3/10 — Introduce the skill

> The skill is called `say-less` — borrowed from designer slang for "I got it, you can stop explaining now".
>
> It tells Claude:
> 1. Lead with what the user *experiences*.
> 2. Drop the English term as an anchor.
> 3. Then (only if asked) the mechanism.

---

## 4/10 — Before / after, the headline example

> Same question: "What is hydration?"
>
> Before vs after `say-less`:
>
> [side-by-side screenshot]
>
> The second one is what a designer needs to make a decision. The first one is performative depth.

**Visual:** This is the post that carries the thread. Two screenshots side by side, one labeled "default Claude", one labeled "with say-less". The contrast in length, tone, and where the design implication lives is the whole pitch. If only one screenshot makes it onto the thread, this is it.

---

## 5/10 — Three rules

> The skill is built around three rules:
>
> 1. **Impact → term → mechanism.** Never the other way.
> 2. **Borrow design-world mental models.** Figma component variants, prototype links, design tokens — way faster than building up from CS fundamentals.
> 3. **English terms stay English. Explanations adapt to your language.**

---

## 6/10 — Multilingual matters

> Bonus: it's not English-only.
>
> Skill instructions are in English so it triggers globally. Output mirrors whatever language you chat in.
>
> Shanghai designer reads in Chinese. Paris designer reads in French. Same English term anchors. Same mental models.

**Visual (optional):** Three small screenshots — same question, three languages, three identical replies in structure.

---

## 7/10 — Coverage

> Three reference files load on demand:
>
> • Frontend / web: React, CSS, components, state, hydration, perf
> • Mobile: native vs H5, platform conventions, gestures, release flow
> • AI / LLM / Agent: context window, RAG, MCP, tool use, agent loops, AX challenges
>
> Add your own — it's plain Markdown.

---

## 8/10 — Install

> Install:
>
> • Cowork (Claude desktop): drag the .skill file in, click Save
> • Claude Code (CLI): `git clone` into ~/.claude/skills/
> • Customize: edit SKILL.md, send a PR
>
> 🔗 github.com/josiezhang1130-art/say-less

---

## 9/10 — The bigger point

> This is small but it points at something bigger:
>
> AI shouldn't have one default voice.
>
> The "CS professor" framing is fine for engineers. But the same model talking to a designer / lawyer / doctor / kid should swap the entry point.
>
> Skills are how you do that.

---

## 10/10 — CTA

> If you're a designer using AI products, `say-less` saves you ~30% of every technical conversation.
>
> If you're an AI builder, it's a tiny example of skills as "voice modifier" — easily forkable to legal, finance, medical, education.
>
> Try it. Fork it. Tell me what doesn't land.
>
> 🔗 github.com/josiezhang1130-art/say-less

---

## Posting strategy notes (delete before posting)

- **Best day to post:** Tuesday or Wednesday morning Eastern time (your Montréal advantage — you can hit both NA and Europe in one window).
- **The visual on post 4 is non-negotiable.** Without the side-by-side screenshot, the thread sounds abstract. Mock it in Figma, two columns, label clearly. Take 20 minutes.
- **Pin post 1.** When the thread climbs, pin post 1 to your profile until the next thing.
- **Reply to your own thread** with one extra example a few hours later (e.g., a RAG before/after) to nudge the algo.
- **Tag bait, light touch:** quote-tweet someone who recently complained about AI explaining things badly. Don't @ Anthropic — sounds desperate.
- **Don't over-claim.** This skill works *for you, with this Claude version, today*. AI moves fast. The thread is more valuable as a "here's a technique" than "here's the definitive solution".

---

## Alternative cold opens (in case the main one doesn't grab)

A. "I've been a designer for 11 years. AI is finally changing how I work. But it took me 6 months to figure out one thing: it's not the model — it's how I'm asking it."

B. "Built a small thing this weekend that's already saving me 30 min/day in technical conversations with Claude. Sharing it because it might save you the same."

C. (More provocative — only if you want to court engagement) "AI is supposed to democratize technical knowledge. Then why does Claude still talk to me like I'm interviewing for a backend role?"

D. (Plays on the name) "Designers say 'say less' when someone's over-explaining. So I built a Claude skill called `say-less` that does that to AI's habit of explaining everything from first principles. 1/"

Pick the cold open that matches your usual voice. A = measured, B = tactical, C = playful, D = on-name pun.

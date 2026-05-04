# AI / LLM / Agent — Engineering → Designer Reference

Each entry is three parts: **user-facing behavior → English term + design analogy → design constraint or opportunity**.

> Language note: render the explanations in the user's working language. Keep all English terms (LLM, token, RAG, MCP, agent loop, etc.) in English regardless of conversation language.

This is the most important reference for AX (AI Experience) designers — most design leverage in AI products lives behind these terms.

## Index

- Model basics: LLM, token, temperature, latency, streaming
- Context & memory: context window, system prompt, chat history, RAG, embedding
- Tools & external capabilities: tool use / function calling, MCP, agent
- Prompt & control: prompt engineering, few-shot vs zero-shot, structured output / JSON mode
- Agent architecture: agent loop / ReAct, multi-agent, handoff / orchestration
- Common AX challenges: hallucination, confidence calibration, human-in-the-loop, guardrail, eval

---

## Model Basics

### LLM (Large Language Model)
- **User-facing**: the AI that chats, writes, and answers questions.
- **Analogy**: a hyper-knowledgeable intern who occasionally fabricates with a straight face.
- **Design implication**: it doesn't "know" — it predicts the most likely next token. That's why hallucination happens. Always design assuming the output might be wrong; high-stakes outputs need verification surfaces.

### token
- **User-facing**: the smallest unit the AI processes — smaller than a word ("hello" ≈ 1 token, "unbelievable" ≈ 2–3, one Chinese character ≈ 1–2).
- **Analogy**: the smallest grain of resolution in the model.
- **Design implication**: speed, cost, and memory all measure in tokens — affects pricing models, conversation length limits, performance budgets. Designers should know roughly how many tokens a feature burns per use.

### temperature
- **User-facing**: how "loose" the AI gets. 0 = deterministic, fixed answers; 1+ = creative, varied.
- **Analogy**: a creativity slider.
- **Design implication**: code, summaries, extraction → low (deterministic, repeatable). Naming, brainstorming, casual chat → high. In AX, this is often a knob that should be exposed to users (e.g., a "precise / creative" toggle).

### latency
- **User-facing**: the wait between hitting send and the AI starting (or finishing) its reply.
- **Analogy**: prototype transition delay, but uncontrollable.
- **Design implication**: AI waits routinely exceed 1s; long outputs can exceed 10s. You must design the waiting state — streaming, skeleton, placeholder, cancel button. The screen cannot just sit empty.

### streaming
- **User-facing**: the AI types out one token at a time instead of dumping the whole answer at once.
- **Analogy**: a typewriter animation, except it really is computing as it types.
- **Design implication**: perceived speed is much higher than batched return — but design mid-stream cancellation, error handling (what if it fails halfway?), and scroll behavior (auto-scroll to bottom? what if the user scrolled away?).

---

## Context & Memory

### context window
- **User-facing**: the total amount of content the AI can "see" in one shot (system prompt + chat history + current question + the answer it generates).
- **Analogy**: short-term memory capacity — overflow means it starts forgetting the earlier parts.
- **Design implication**: long conversations or large-document features need explicit "memory management" design: auto-summarization, surfacing what the AI still remembers, gracefully handling overflow. This is a core AX information-architecture problem.

### system prompt
- **User-facing**: invisible "role + rules" the AI reads before each session.
- **Analogy**: an employee onboarding handbook plus code of conduct.
- **Design implication**: drives tone, capability boundaries, refusal behavior, default formats. A lot of AX "personality" lives here. Designers should — and must — co-author the system prompt with PM and engineering.

### chat history / conversation memory
- **User-facing**: the AI remembers what was said earlier.
- **Analogy**: a customer-support history view.
- **Design implication**: long sessions force IA decisions: keep everything? summarize? cross-session memory? cross-device sync? multi-account behavior? No standard answer — driven by product positioning.

### RAG (Retrieval-Augmented Generation)
- **User-facing**: before answering, the AI quickly checks your documents / knowledge base / fresh data.
- **Analogy**: a support agent who consults the knowledge base before replying.
- **Design implication**: lets the AI cite up-to-date or private info — but you must design the visibility of "what did it find?" (citations, snippet previews, clickable sources). Citation UI is the most important design surface in a RAG product.

### embedding
- **User-facing**: text gets converted into a numerical coordinate; semantically similar things land close together.
- **Analogy**: laying out all your content on a map by similarity.
- **Design implication**: powers search, recommendation, clustering, memory retrieval. Most "find related content", "semantic search", "auto-grouping" features in AX ride on this. Note: embeddings are not keyword matches — they can return things that read similar but mean different things.

---

## Tools & External Capabilities

### tool use / function calling
- **User-facing**: the AI can do things — search, check the calendar, edit a doc, send email, query a database — not only chat.
- **Analogy**: a prototype CTA that triggers a flow, except the AI decides on its own when and which CTA to fire.
- **Design implication**: the core mechanism of "AI does things for me". Design must answer: which tools are exposed? Does the AI call autonomously or ask first? What is shown before / during / after the call? What's the fallback when a tool fails? How does the user revoke it?

### MCP (Model Context Protocol)
- **User-facing**: a standard interface that lets the AI plug into tools and data sources (Slack, Gmail, Notion, internal systems).
- **Analogy**: a design system token standard — everyone agrees to the same naming so things just connect.
- **Design implication**: decides whether a product can plug into the AI ecosystem and vice versa. AX must consider: when AI enters, what permissions does it get? What data does it see? How is "the AI is using X tool" surfaced?

### agent
- **User-facing**: instead of one reply, the AI loops: think → act → observe → think → act, until the task is done.
- **Analogy**: an automatic-running prototype where each step branches based on the previous step's result.
- **Design implication**: the hardest AX problem. Visibility (users get anxious when they can't see intermediate steps; overwhelmed when shown too much), interruptibility (can stop actually stop?), correctability (can the user nudge mid-run?). For 0–1 AX projects, this is the highest-leverage design surface.

---

## Prompt & Control

### prompt engineering
- **User-facing**: how you "ask" the AI to get the answer you want.
- **Analogy**: writing a design brief — the more specific, with examples and constraints, the better the result.
- **Design implication**: many "AI output is unstable" problems are not model problems — they're prompt problems. This is a place designers can directly intervene, especially on user-facing output format, tone, and length.

### few-shot vs zero-shot
- **User-facing**: giving the AI 0 or several example outputs in the prompt.
- **Analogy**: handing engineering 0 or several reference files at hand-off.
- **Design implication**: any output that needs strict format (classification, extraction, structured output, specific tone) should be few-shot — examples beat rules. The designer's ability to write good examples directly drives output quality.

### structured output / JSON mode
- **User-facing**: the AI returns specific fields in a fixed format, not free-form text — so downstream systems can parse it directly.
- **Analogy**: filling a form vs. writing an essay.
- **Design implication**: when the AI feeds a downstream system (form fill, card render, API call, database write), structured output is mandatory. Design must specify which fields are required, their types, max lengths — and these constraints feed back into the UI.

---

## Agent Architecture

### agent loop / ReAct loop
- **User-facing**: the AI thinks, takes a step, observes the result, thinks again, until done — or gives up.
- **Analogy**: a `while` loop in a prototype.
- **Design implication**: every loop iteration is a potential visibility / intervention point. Show the AI's thinking? Force confirmation at which step? Cap how many no-progress loops before stopping? This is the central AX information-density decision — too much vs. too little are both failures.

### multi-agent
- **User-facing**: several AI roles collaborating (one writes code, one tests, one reviews; or one researcher + one writer).
- **Analogy**: a team where each role specializes.
- **Design implication**: does the user see "one AI doing things" or "a team collaborating"? Both a brand and an AX decision. Multi-agent visibility is hard — too simple and the user has no idea what's happening; too detailed and it looks like project-management software.

### handoff / orchestration
- **User-facing**: a task moves from one AI / flow to the next.
- **Analogy**: design hand-off to engineering — clarity of the transition determines smoothness overall.
- **Design implication**: handoff points are where users get most confused. Design must signal "now we're switching" or "still in the same flow" — otherwise the user thinks they restarted or lost context.

---

## Common AX Challenges

### hallucination
- **User-facing**: the AI confidently makes things up.
- **Analogy**: an intern who doesn't admit when they don't know.
- **Design implication**: always design "trust verification" surfaces: high-risk outputs (medical, legal, financial, irreversible operations) must show sources, allow comparison, support undo. The copy itself should not let the AI sound over-confident — that's a designer-controllable lever.

### confidence calibration
- **User-facing**: how certain the AI is about its answer.
- **Analogy**: marking a design as "proposed" vs. "approved", or a weather forecast as "40% chance".
- **Design implication**: design how the AI expresses uncertainty — copy ("I'm not sure…" vs. "Here's how:"), visual weight (muted vs. solid CTA), action button hierarchy (suggested / recommended / default). Users should be able to tell at a glance whether the AI is confident or guessing.

### human-in-the-loop
- **User-facing**: the AI pauses at key checkpoints to wait for user confirmation.
- **Analogy**: an approval step in an automated workflow.
- **Design implication**: the most important design lever in AX. Which steps require human confirmation (irreversible? high-risk? cross-account? involves money?), what the confirmation UI looks like, what the default is when no confirmation comes, whether the user can opt into "always default to this". These rules decide whether the product feels reassuring or out of control.

### guardrail
- **User-facing**: the AI refuses to do certain things (against policy, dangerous, unauthorized, beyond capability).
- **Analogy**: the disabled state + error state + empty state, combined.
- **Design implication**: the tone of the refusal, the clarity of the explanation, whether there's an alternative offered, whether the user can be redirected to something the AI can do — all design. A blunt "I can't help with that" is a failed refusal. A good refusal both holds the line and offers a way forward.

### eval / evaluation
- **User-facing**: how do we know whether this AI feature is "good enough" to ship?
- **Analogy**: a hybrid of usability testing, A/B testing, and design review.
- **Design implication**: AI quality cannot be eyeballed once and called done — it requires a batch of test cases (an eval set) scored over time. Designers should help build the eval set, because "what counts as a good output" is a design / product question, not an engineering one.

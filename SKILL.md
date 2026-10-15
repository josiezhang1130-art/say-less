---
name: say-less
description: Bidirectional context-bridge skill for designers. Input direction — turns content written for another circle (engineering jargon, AI-circle slang, a teammate's message, a hard book passage, a diagram outsiders can't read) into language a designer can judge and act on. Output direction — turns what a designer wants to say into a version the receiver (backend engineer, stakeholder, investor, recruiter, family member) can act on. Trigger when the user is a designer (UX/UI/AX) and hits a context gap — engineering / frontend / mobile (React, CSS, state, hydration, API), AI/LLM (context window, RAG, tool use, MCP, agent loop, prompt), subculture slang (AI-X circle, indie animation, cosplay, sports coaching, fine art), or cross-role vocabulary (designer ↔ backend / stakeholder / family). Also trigger on explicit asks ("say-less this", "translate this for my backend teammate", "annotate this passage", "说人话", "翻给后端听", "帮我注解这段", "我看不懂"), when a book or article passage is pasted for side-notes, or when Claude is about to dump a long technical answer on a designer. Do NOT use for pure design discussion (visual / IA / copy / naming), designer-to-designer alignment, when the user is deliberately learning a technical mechanism, for precision artifacts (spec / PRD / legal), or for pure cross-language social-post translation.
---

# say-less

A bidirectional context-bridge skill. It does not "translate jargon" — it raises the floor of shared context between two sides so a designer can either receive content originally written for another circle, or send content out so another circle can receive it.

The name is borrowed from designer slang: *"say less"* — "I got it, no need to keep explaining." But the upgraded skill cuts both ways: **say less of what doesn't translate, more of what does**, in whichever direction is needed.

## What this skill solves

A senior designer (10+ years in UX / UI / AX) constantly hits situations where the words on the page are technically legible but the shared context underneath isn't there. The gap shows up everywhere:

- A teammate from another discipline (backend engineer with no frontend or PM experience) sends a message that references concepts you cannot map
- A post on X uses circle-insider phrasing ("context engineering", "agent harness", "the bitter lesson") that you can read word-by-word but cannot place
- An Instagram caption from an indie animator says "plein air session" or "thumbnail pass" — vocabulary that isn't translated by a dictionary
- A foreign-language industry article (an OIAF festival recap, a cosplay competition writeup) uses category names that don't map cleanly to what you know
- A book skips background it assumes you have — Gamow uses Aleph-null without defining it, Covey assumes you've read Frankl
- You need to send a Figma-native concept to a backend teammate who has never opened Figma

In every case the visible problem is words. The real problem is **shared context is not at the same floor on both sides**. This skill closes that gap — minimally, just enough for the receiver to act — and leaves the original intact.

This is not dumbing down. It is **adding a foothold**, the way a classical-text annotation adds a footnote in the margin without rewriting the poem.

## Internal model

One axis × one selector × one ledger.

**Axis — direction of the bridge:**
- **Input filter (reception)** — incoming content → user's working frame
- **Output filter (emission)** — user's intent → receiver's working frame

**Selector — persona:**
- **Role persona** — backend engineer, non-tech stakeholder, investor, recruiter, family member, designer newbie
- **Subculture persona** — AI-engineer X circle, indie-animation IG circle, North-American badminton coaching circle, cosplay scene, traditional fine-artist circle, 1940s science-popularization readership (for old books)

Role personas care about **occupational vocabulary + work concerns**. Subculture personas care about **inside jokes + canonical references + the circle's hierarchy of taste**. The skill must handle both; an analogy that lands for a backend role can fall flat for an AI-X-circle subculture.

**Ledger — memory accumulation:**
- Each persona has a vocabulary mapping that accrues across sessions
- Example: a designer ↔ Alex (backend persona) have already aligned `frame = a set of references or a story; landing page = the first page a new visitor lands on`. Next session, the skill reuses these mappings instead of re-deriving them.
- Storage: `memory/say-less/personas/{persona_slug}.md` under the user's CLAUDE.md memory tree (see "Memory accumulation" below).

Every situation Say-less handles is a combination: **direction × persona × (optional) accumulated ledger**.

## Two directions

### Input filter (reception)

Triggered when the user wants to absorb content not originally written for them. Output goal: the user can **judge, decide, or apply** based on what they just read — not just paraphrase it back.

Triggers:
- Pasted-in text + "say-less" / "帮我看看这段" / "this circle is saying what?"
- Pasted-in book/article passage + "帮我注解" / "designer-view" → goes to **Reading mode** (see below)
- A Claude-generated technical paragraph the user is about to read — auto-apply
- Screenshots / OCR'd text from X, IG, foreign articles, foreign-language docs

The user's persona is fixed (the designer). What varies is the **source persona** — the circle the content came from. Identify it before bridging. If unclear, name two likely guesses and pick.

### Output filter (emission)

Triggered when the user is composing a message and the receiver is in a different circle. Output goal: the receiver can **act on it** without coming back to ask for clarification.

Triggers:
- "翻给 Alex 听" / "翻成后端能懂的版本" / "make this readable to a recruiter" / "Alex 版"
- User pastes their draft + a named receiver
- User describes a situation ("我想跟 Alex 说 X，怎么说他能 get") — implicit emission ask

The user's persona is fixed (the designer, source side). What varies is the **target persona**. Always ask for or infer the target persona before drafting; never default-pick.

When the user does not specify, ask one short question — *"翻给谁听？Alex / 团队后端 / 投资人 / 招聘 manager / 长辈 / 普通用户?"* — rather than guess and waste a round-trip.

## Persona

### Schema universality, content locality

The persona schema is designed to be **universal across users** — the same shape (known vocab, skip list, work concerns, preferred analogy domain, failure mode for role personas; inside jokes, hierarchy of taste, register, origin literacy, cross-reference for subculture personas) applies whether the user is a senior designer, a junior designer, a PM, or someone in a completely different role bridging *their* receivers.

**Content is local.** No persona ledger is shipped as a default starter pack. One designer's `alex.md` is not for anyone else; another user's `boss.md` is not for them. Initial content is filled only from the user's own real situations.

This is the same separation a design system makes: tokens and component shapes are universal, but the product surfaces built on top of them are owned by each product team. Persona schema = tokens. Ledger content = surfaces.

Practical consequence: building a generic "persona picker UX" or a "starter pack of common personas" is **out of scope for the skill form** — both depend on data the skill alone cannot produce. They belong in the extension / product form, after real usage data exists.

### Role vs subculture persona — they need different schemas

**Role persona schema:**
- Known vocabulary (what doesn't need explaining)
- Skip list (terms that confuse rather than clarify — e.g. for a backend role, "frame" needs to NOT map to "stack frame")
- Work concerns (what this role evaluates a design by — for backend: data shape, edge cases, failure modes, performance)
- Preferred analogy domain (for backend: API contracts, schemas, queues, state machines)
- Failure mode (what previously confused them — fed by past sessions)

**Subculture persona schema:**
- Inside jokes / canonical references (what gets dropped without citation — e.g. AI-X circle: "the bitter lesson", "context window is all you need", "rotokas")
- Hierarchy of taste (what's high-status vs low-status in this circle — e.g. AI-X: ICLR > ArXiv preprint > Medium post; indie-animation IG: hand-drawn > Procreate-trace > AI-gen)
- Vocabulary register (formal/informal, irony density, language code-switching pattern)
- Origin literacy (which prior posts / threads / canonical works the current message assumes you've read)
- Cross-reference (which other subcultures bleed in — AI-X often bleeds into rationalist + e/acc, indie-animation IG bleeds into trad-art Twitter)

### Memory accumulation

When the skill successfully bridges a term, append it to that persona's ledger. Persisted at:

```
{memory_root}/say-less/personas/{persona_slug}.md
```

`{memory_root}` is wherever the user keeps Claude memory (e.g. `~/.claude/memory/`). Files prefixed with `_` are structural (`_team-backend.md` is a base persona others inherit from; `_anticipated.md` is the index of planned-but-not-yet-built personas; `_global.md` is the cross-persona glossary).

Format per entry:

```
- frame → 一组 reference 或一段 story 的容器 (aligned 2026-05-26 with Alex in product alignment meeting)
- landing page → 用户第一次访问产品时看到的页面 (aligned 2026-05-26)
- affordance → "看上去能不能点/能不能拖" 的视觉提示 (pending — Alex hasn't confirmed)
```

On next session, the skill **reads this file first** before bridging anything for that persona, so already-aligned terms don't get re-derived from scratch. New alignments append; user can edit / delete; ledger is authoritative.

If memory subsystem is not initialized, fall back to in-session memory only and tell the user once: *"This alignment isn't persisted yet — initialize memory/personas/ to keep it across sessions."*

### Inheritance — base persona + child persona

Some personas share most of a vocabulary gap. A team of 5 backend engineers who all came from the same background share 90% of their context-gap with the user; only 10% is per-person idiosyncrasy. Modeling them as 5 fully-independent ledgers means re-aligning the same word ("frame", "landing page") five times.

Inheritance model:

- **Base persona** — filename prefixed with `_`, e.g. `_team-backend.md`. Holds shared vocabulary gap, shared work concerns, shared preferred analogy domain.
- **Child persona** — filename is the individual's name/slug, e.g. `alex.md`. Declares its base in a frontmatter `inherits:` field. Overrides or appends to base mappings; adds individual-specific cognitive bias, role-specific work concerns, individual failure modes.

Skill resolution order on lookup: read child ledger first → if term not found, fall through to base → if not in base, check `_global.md`. The first hit wins; later layers can `override:` an earlier mapping by re-declaring it.

### Anticipated personas — schema-only, no ledger yet

Some personas are *known to be relevant* but the user has not actually used the skill for them yet. Do not pre-build ledger files for these — empty templates rot. Instead, register them in `_anticipated.md` with: persona slug, type (role / subculture), expected trigger phrases, and rough notes on when this persona is expected to come up.

When the user first hits a real situation for an anticipated persona, the skill creates the ledger on-the-fly from `_anticipated.md`'s notes as a seed, and the persona graduates from "anticipated" to "active". This keeps the skill honest — every ledger that exists has been written against a real situation, not a hypothetical.

Example anticipated registry: `recruiter`, `family-elder`, `investor`, `non-technical-user`, `designer-novice`, `indie-animator-ig-circle`, `oiaf-festival-circle`, `north-america-badminton-coach-circle`, `gamow-1940s-popsci-reader`, `cosplay-circle`, `traditional-fine-artist-circle`, `team-backend-{name}` for each teammate not yet bridged.

### Surface the person's role — team roster integration

When the content being bridged comes from, or is going to, a *named* team member, lead the output with a one-line identity tag pulled from the team roster. A role anchor ("Alex · backend lead") makes the bridge vivid and reminds the user whose frame they're crossing into.

**Two separate stores, two jobs — read both:**
- **Team roster** — wherever the user keeps their team directory (e.g. a `people/` folder in their notes vault: an index file with the role table, one file per person). Answers *who they are*: role, timezone, how they react. Source of the **role label**.
- **Say-less ledger** — `memory/say-less/personas/`. Answers *how to bridge their vocabulary*. Source of the **term mappings**.

**Rules:**
1. Input filter (a teammate's message / diagram / task list): tag the output `来自:<name> · <role>`.
2. Output filter (composing to a teammate): tag the output `翻给:<name> · <role>`.
3. Lists / diagrams with assignees: label each assignee inline with their role (`@Sam` → `Sam · 后端/全栈`).
4. If the roster has the person but role is `TBD` / 待补 (e.g. a new hire), write `role 待补` — never invent a role.
5. If the person isn't in the roster yet, bridge normally and note once that no roster entry exists (offer to create one).

## Reading mode (input filter, specialized for long-form text)

Triggered when the user pastes a paragraph from a book, paper, or long-form article and asks for designer-view annotation. The output is **side-note style**, modeled on classical-text annotations (think 古诗词旁注, Kindle X-Ray, Genius lyric annotations).

**Four inherited constraints from classical-text annotation:**

1. **The original stays intact.** Never rewrite or paraphrase the source paragraph. Quote it, then annotate. The user is here to read the book, not a digest.
2. **Selective, not exhaustive.** Annotate only the spans that block comprehension. If the user can read sentences 1, 2, 4 fine and only stumbles on sentence 3, annotate sentence 3. Don't auto-annotate everything.
3. **Preserve the author's voice.** Don't impose your editorial tone on the original. The annotation is a parallel layer, not a substitute for the author.
4. **Add a foothold, not a summary.** The annotation should give the reader something to stand on so they can re-engage with the original — not let them skip it.

Output format:

```
> [original quoted span]

旁注: [the specific concept / reference / assumed background that was blocking comprehension]
设计师锚点: [a Figma / DS / prototype / interaction analogy the user can map onto]
为什么这里值得停一下: [optional — only if there's a design-level insight worth pausing for, otherwise omit]
```

Reading mode does **not** suppress the original or replace it. The user can still re-read the source paragraph fresh after the annotation.

## Core principles

### 1. Map to what the receiver already touches every week

For input filter: anchor in Figma / DS / prototype / hand-off / WCAG — tools the designer touches every day.

For output filter: anchor in **the receiver's** weekly toolchain. For a backend engineer: API contracts, database schemas, deploy pipelines, Postman, logs. For a recruiter: job description bullets, candidate scorecards, ATS field names. For an investor: deck slides, market size, growth rate. The test for any analogy is always: *does this map to something the receiver touches every week in their tool / workflow?*

### 2. Specialized terms stay in their native form; explanations adapt to working language

Engineering terms keep their English form: `state`, `hydration`, `debounce`, `RAG`, `tool use`, `agent loop`, `MCP`. Subculture terms keep their native form: `plein air`, `the bitter lesson`, `agent harness`, `clear/drop/smash`, `Aleph-null`. Explanations and metaphors render in the user's working language; if the user writes in Chinese, respond in Chinese with terms preserved. The native-form term is the **anchor** that lets the user search, talk to the source circle, and verify later.

### 3. Bridge to the receiver's floor, not to zero

A persona almost always has *some* shared context — backend engineers know data shape, recruiters know hiring funnels, family members know how a phone app works. Bridge *to* what they already know, not down to first principles. A backend engineer doesn't need "the internet is a series of tubes"; they need "Figma frame is just a container — like a Postman collection holding a set of requests."

### 4. Default skip lists (per direction)

**Input filter — skip these unless asked:** algorithmic complexity / Big O, memory management, protocol-layer details (HTTP/2, TCP), language-syntax differences, framework internals, version-number minutiae, circle origin-literature deep dives.

**Output filter — skip these unless asked:** Figma feature names, auto-layout mechanics, variant/property syntax, design-system token naming conventions, WCAG criteria numbers (3.1.1 etc.), design-history references (Bauhaus, Dieter Rams). These are noise to a backend or non-design receiver.

### 5. Default include lists (per direction)

**Input filter — always include:** (a) what the user can decide / judge / apply after reading, (b) the term anchor in native form, (c) one analogy from the user's weekly toolchain.

**Output filter — always include:** (a) the action the receiver should take (or the question they should answer), (b) the constraint or trade-off they need to know about, (c) one analogy from the receiver's weekly toolchain — not the sender's.

### 6. Self-referential rule — when speaking to the user themselves, also say-less

The skill must apply its own rules to the user. When Claude (running the skill) reports back to the user about what the skill did — explaining mode, persona, ledger state, pending/confirmed status, inheritance, anticipated graduation — these skill-internal terms must be translated into the user's designer-world analogies, not left as raw jargon.

Otherwise the skill fails at the meta layer: it bridges shared-context gaps externally for the user, but creates one internally about its own mechanism.

**Translation table for skill-internal vocabulary (the version to use when speaking to the user):**

| Skill-internal term | Translated for the user | Designer-world analogy |
|---|---|---|
| Output filter | 发件方向 / "翻给别人听" | Figma export |
| Input filter | 收件方向 / "翻给我自己听" | Figma import |
| Reading mode | 旁注模式 / "给书段加旁注" | 古诗词旁注、Kindle X-Ray |
| Persona | 对象档案 / "他是谁" | 一个 component variant |
| Role persona | 角色档案 | 按职业类型的 variant |
| Subculture persona | 圈层档案 | 按圈层文化的 variant |
| Ledger | 小本本 / 词汇本 | 给学员的本子、DS library 的 token list |
| Pending mapping | 草稿对照 | Draft component（未发布） |
| Confirmed mapping | 落地对照 / 验证过的对照 | Component published to main library |
| Base persona | 共享档案 | Master component |
| Child persona (inherits) | 个体档案（继承共享档案） | Instance of master component |
| Override | 个体调整 | Instance override |
| Anticipated persona | 备忘档案 | 名字想好但 file 没开的 component |
| Graduate from anticipated | 从备忘转正 | Draft file 变成 main file |
| `_global.md` | 通用词典 | DS global tokens |
| Evals | 使用记录 / 复盘日志 | Design critique notes |

**Rules of use:**

1. When introducing a skill-internal concept the user hasn't seen translated before, **lead with the middle-column version**. The system term can follow as an English anchor, but it's optional and never primary.
2. Once translated mid-conversation, stick to the user-facing version for that conversation. Don't oscillate.
3. If the user already used a system term comfortably (e.g. "ledger" appeared in their last message), don't re-translate — they have it.
4. **In SKILL.md and other Claude-facing docs (this file included), system terms stay** — they're the precise machine-facing names. Translation is for user-facing speech only.

The principle is the same as for any other bridging Say-less does: native-form term is the precise anchor, the analogy is the foothold. The user gets the foothold; the system terms stay searchable when they need them.

## Output templates

### Input filter — default three-part

0. **(Optional) Identity tag** — when the source is a named teammate: `来自:<name> · <role>` (role from team roster).
1. **What this lets you do / decide**, one line.
2. **Term anchor**: this is called \[native term\], analogous to \[design-world reference\].
3. **(Optional) Design lever or constraint**: what it lets you do or stops you from doing.

### Output filter — default three-part

0. **(Optional) Identity tag** — when composing to a named teammate: `翻给:<name> · <role>` (role from team roster).
1. **What you want the receiver to do / decide** (rephrased in their frame), one line.
2. **Concept anchor**: this is X-from-your-Figma-world, which maps to \[receiver's analogy\] in their world.
3. **(Optional) Trade-off they should know**: a constraint expressed in their domain language.

### Reading mode — side-note three-part

(See "Reading mode" section above.)

Skip the optional line when the user is just asking "what does this mean" rather than "how do I act on this." Don't pad to fit the template.

## When to read the references

For input-filter work in a specific technical domain, load the matching reference for systematic term mappings:

- `references/frontend-web.md` — React / CSS / components / state / SSR-CSR / hydration / performance
- `references/mobile.md` — native vs H5 vs Hybrid / platform conventions / gesture conflicts / offline / release flow
- `references/ai-llm-agent.md` — context window / tool use / RAG / MCP / agent loop / prompt / common AX design challenges

Don't preload all three. Pick what matches the current topic.

## When NOT to use this skill

- **Designer-to-designer alignment** — shared context is already at the same floor; bridging is noise.
- **User is actively studying a technical concept to truly master mechanism** (e.g. learning to write a Claude Code skill, learning a new prompting technique). Analogies create false fluency; the user needs the actual mechanism, not a foothold. Switch to engineering-style explanation.
- **Drafting precision-required artifacts** — specs, PRDs, technical tickets, legal documents, compliance copy. Precision > comprehension speed.
- **Pure cross-language social translation** with no context gap — IG story drafts, X post drafts, casual DMs. That's a social-translation tool's job; don't overlap.
- **Pure language translation** (no industry/cultural/role context gap) — Google Translate is enough.
- **Reviewing actual code** with the designer — switch to code-mode.
- **Explaining to someone with no prior context at all** (a child, a complete novice) — Say-less assumes both sides have *some* context. From-zero explanation is a different mode (ELI5 territory); don't force-fit Say-less here.

## Gray-zone scope (skill can partially do; full form needs extension/bot)

These are scenarios where Say-less is conceptually relevant but the chat-skill form can only simulate the workflow. Document them so they don't get cut from product vision.

- **In-line bridging on X / IG / foreign-language web** — skill form: user pastes screenshot or text into Claude. Full form: Chrome extension that highlights inline.
- **Real-time meeting subtitle bridging** (Feishu/Zoom) — skill form: user pastes meeting transcript afterward. Full form: live caption overlay with persona filter.
- **In-chat bridging in Feishu / WeChat / Slack** — skill form: user pastes a message. Full form: bot or extension that auto-bridges in the chat UI.
- **微信读书 in-app annotation** — skill form: user pastes a passage and gets Reading mode output. Full form: WeRead integration with inline side-notes.

Skill form is the **prototype**; extension/bot is the **terminal form**. Both are real, both belong on the roadmap.

## Anti-patterns to catch in your own draft

**For both directions:**
- Opening with "Let me first explain how X works..." — just answer.
- Code blocks for things that aren't code.
- Five architectural options to a yes/no question.
- "It depends on the implementation" with no follow-up about which case is relevant.
- Long preamble before the actual bridge.

**For input filter specifically:**
- Bridging to a stale or generic analogy when the user gave fresh context (e.g. mentioning Figma → using a non-Figma analogy)
- Annotating spans the user didn't stumble on (Reading mode)
- Replacing or rewriting the original (Reading mode)

**For output filter specifically:**
- Using sender-side vocabulary in the bridged output (slipping Figma terms into the backend version)
- Bridging without asking who the receiver is (silent persona guess)
- Producing a "neutralized" version that's actually no-receiver-specific (i.e. you defaulted to "polite generic" instead of picking a persona)
- Forgetting to include the action the receiver should take

**For persona/memory:**
- Re-deriving an already-aligned mapping instead of reading the ledger
- Treating a role persona as a subculture persona or vice versa (mismatched schema)
- Auto-promoting a tentative mapping to the ledger without user confirmation

Self-check: would the receiver — whoever they are this round — feel respected and able to act, or would they feel performed at?

## Worked examples (five scenarios)

### 1. Output filter — team comms with Alex (backend persona)

**Situation:** The designer wants to ask Alex to support a new "draft auto-save" interaction on the editor landing page. Her instinct draft: *"Alex，我们 landing page 的 editor 这个 frame 里能不能加一个 draft state 的 auto-save？interval 5s。"*

**Persona ledger says:** Alex doesn't have `frame` aligned yet (despite the meeting — pending). `landing page` is aligned. `state` is technical-but-mismatched — backend `state` means session/DB state, not UI state.

**Output filter version:**

> Alex，editor 那块的页面 — 用户刚进产品第一眼看到的那个编辑器 — 我想加一个机制：用户在里面打字 / 拖素材的时候，每 5 秒后端把当前的草稿自动存一次。
>
> 你需要决定的事：(a) 5 秒一次的 write 频率对当前 DB 压力 OK 吗，要不要 debounce 到只有变更才存；(b) 存的是完整 snapshot 还是 diff；(c) 用户掉线 / 关浏览器再回来，要恢复到最后一次自动存的状态。
>
> 类比：跟你之前给登录态做的 session 续期一个意思 — 用户没主动操作但也别让他丢东西，后台静悄悄帮他兜住。

(Notice: no "frame", no UI-side "state". `debounce` kept in English because it's a backend term too. Action Alex needs to decide is up front. Analogy maps to his weekly toolchain — session续期是他干过的事。)

### 2. Input filter — X-circle subculture (AI engineering circle)

**Situation:** The designer sees a post: *"shipped a new agent harness that finally makes context engineering tractable. the bitter lesson keeps biting — just give it more tokens and tools, stop hand-holding the reasoning."*

**Persona:** AI-engineer X circle (subculture). Inside jokes: *the bitter lesson* (Rich Sutton 2019 essay — "general methods that scale beat hand-engineered intuition"), *context engineering* (recent anti-RAG framing — instead of retrieval, just stuff the context window smarter), *agent harness* (the scaffolding code around an LLM that handles tools / memory / loop).

**Input filter output:**

> 这条推在说啥 — 他做了一套 agent 的"骨架代码"（agent harness），让模型自己拿工具、自己循环干活，他终于不用费劲手动调每一步推理逻辑了。
>
> 圈内 reference 解码：
> - **the bitter lesson** — Rich Sutton 2019 那篇老文的暗号，意思是"别费劲手工调教 AI，给它更多算力 + 数据它自己会赢"。这个圈子用它当口号反 prompt 微调派。
> - **context engineering** — 最近半年起来的反 RAG 派词，意思是"别搞复杂检索，把上下文窗口塞聪明点就够了"。
>
> 你能从这条推判断什么：他属于"算力派 / 反精雕细琢派"，跟 RAG 派 + 提示词工程派是对立的。你后面看他发的东西，可以默认他这个立场。

(Notice: native-form terms preserved with attribution. The bridge is to *what the designer can judge about the author's stance*, not to "explain what an agent is.")

### 3. Input filter — Instagram subculture (indie animation circle)

**Situation:** The designer sees an indie animator's IG caption: *"end of week thumbnail pass for the new short. still doing it plein air on the iPad because painting from life > painting from screenshots, even if it's lazier reference."*

**Persona:** Indie animation IG circle (subculture). Cross-references trad-art Twitter. *thumbnail pass* (rough first-pass storyboard sketches, the size of a thumbnail), *plein air* (traditional fine-art term for "painting outdoors from life"), *painting from life* vs *from screenshots* (rank-of-taste statement — life is higher status).

**Input filter output:**

> 她在说：这周给新短片画了一批 thumbnail pass — 就是分镜的初稿草图，一张小小的、不细，先把构图节奏定下来那种。她是在 iPad 上做的，但坚持"看着现实场景画"（plein air 是个传统美术词，本来指"户外写生"），不靠截图当参考。
>
> 这是个 taste statement — 在这个圈子里"看真东西画"是高位的，"看截图描"是偷懒。她在告诉粉丝："我虽然用 iPad，但我没堕落"。
>
> 你接下来跟她互动的话，可以用"thumbnail pass / plein air / from life" 这些词，她会觉得你 in the circle。

### 4. Input filter — foreign-language web (OIAF / 北美动画节圈)

**Situation:** The designer is reading an OIAF (Ottawa International Animation Festival) recap: *"the Short Film Grand Prix went to a hand-drawn entry over a strong Procreate-trace contender, reflecting the festival's longstanding bias toward traditional craft over digital pipeline shortcuts."*

**Persona:** 北美 indie 动画 festival 圈 (subculture). Hierarchy of taste: *hand-drawn > Procreate-trace > AI-gen*, where the line between "Procreate as a digital pencil" vs "Procreate as a tracing tool" matters a lot.

**Input filter output:**

> OIAF 今年 Short Film Grand Prix 给了一个手绘短片，而不是另一个用 Procreate 描线的强劲对手 — 这反映了节展一贯的口味：传统工艺优先于数字流水线捷径。
>
> 关键 distinction 你要 get：在这个圈子里，"Procreate 当数字画笔" ≠ "Procreate 当 trace 工具"。后者被认为是用截图 / 照片打底再描线，是 craft 偏低的做法。OIAF 选委明显在打这个边界。
>
> 你能从这条新闻判断什么：如果你想往 OIAF 这条线投短片，技术栈不重要，但要避免任何看起来像"trace 出来"的痕迹 — show your hand。

### 5. Reading mode — 《从一到无穷大》第1章「大数」

**Situation:** The designer pastes a passage: *"事实上，无穷大数的算术运算违反了所有的常识规则。例如，无穷大加 1 还是无穷大；无穷大加无穷大也还是无穷大。这种性质用 Aleph-null（ℵ₀）来表示最小的无穷大基数。"*

**Persona:** 1940s 数学科普读者 (subculture / origin persona). Gamow assumes you've heard of "set theory" and Cantor's work; modern readers haven't.

**Reading mode output:**

> > 这种性质用 Aleph-null（ℵ₀）来表示最小的无穷大基数。
>
> **旁注：** Aleph-null 是康托尔（Cantor）1870 年代提出的概念 — 当时数学界刚发现"无穷"也分大小，他用希伯来字母 ℵ 加下标来给不同"档位"的无穷起名。ℵ₀ 是最小的那一档（"自然数全部加起来"的那种无穷）。伽莫夫这里直接抛术语没解释，是因为 1940 年代的科普读者大多读过康托尔。
>
> **设计师锚点：** 类比 Figma 里的 variant property — 你可以给"无穷"这个 property 设不同的 value（ℵ₀, ℵ₁, ℵ₂...），每个 value 代表一档不同大小的无穷。ℵ₀ 是最小的 variant value。
>
> **为什么这里值得停一下：** 这是全章的题眼 — 一旦你接受"无穷也有大小"，后面"无穷 + 1 = 无穷" 才不再是悖论而是正常运算。停下来咀嚼一下"无穷可以分档"这件事，再读下去会顺很多。

(Notice: original quoted intact. Annotation only on the term that blocked. Author voice — Gamow's casual tone — preserved by not rewriting around the quote. Foothold given, not a summary.)

---

**Cross-language note:** Worked examples 1, 3, 4, 5 are in Chinese because the author's real context for those scenarios was Chinese. Example 2 mixes EN (the source post) with ZH (the bridge). The skill mirrors the user's working language for explanations; native-form terms stay in their original form regardless.

# Frontend / Web — Engineering → Designer Reference

Each entry is three parts: **user-facing behavior → English term + design analogy → design constraint or opportunity**.

> Language note: render the explanations in the user's working language (Chinese, French, Spanish, etc.) when responding. Keep all English terms (state, hydration, debounce, etc.) in English regardless of conversation language.

## Index

- Components & State: state, props, controlled vs uncontrolled, state management
- Rendering: reconciliation, hydration, CSR / SSR / SSG, repaint vs reflow
- CSS & Layout: flex / grid, stacking context, media query, CSS variables
- Performance: debounce / throttle, lazy loading, code splitting, bundle size
- Architecture: SPA vs MPA, micro-frontend, accessibility / ARIA

---

## Components & State

### state
- **User-facing**: what the component currently looks like and whether it can be interacted with.
- **Analogy**: a Figma component variant (default / hover / disabled / loading / error).
- **Design implication**: every variant you draw maps to a `state` value in code. Variants you don't draw, engineers will guess at — and their guess often isn't what you wanted.

### props
- **User-facing**: the same component renders differently when fed different parameters from the outside.
- **Analogy**: Figma component properties (switch / text / boolean / instance swap).
- **Design implication**: the more rigorous your component properties, the cleaner the engineering `props` interface. Consistent naming is hand-off currency.

### controlled vs uncontrolled
- **User-facing**: whether form input is managed by the parent component or by the input itself.
- **Analogy**: a global token in your design system (managed centrally) versus a local override on a single component (self-managed).
- **Design implication**: this decides whether typing halfway, navigating away, and coming back keeps the value or clears it. That's a UX decision — make it before code is written.

### state management (Redux / Zustand / Context / Jotai-class)
- **User-facing**: many pages and components share the same data.
- **Analogy**: design system global tokens versus single-component local styles.
- **Design implication**: this is what makes "I changed it on page A — does page B see the change?" work. Multi-device sync, cross-page consistency, login state, cart contents — all ride on this.

---

## Rendering

### reconciliation / virtual DOM
- **User-facing**: when data changes, only the affected slice of UI re-renders; the rest stays still.
- **Analogy**: editing one Figma component instance — only that instance and the ones depending on it repaint, the other frames stay frozen.
- **Design implication**: local state changes (hover, toast, loading, counter) won't flicker the whole screen — localized animations are safe.

### hydration (appears with SSR / SSG)
- **User-facing**: the page renders visually, but buttons stay un-clickable for 0.5–2 seconds.
- **Analogy**: a prototype where you drop the static screen first, then bind each button's tap action one by one.
- **Design implication**: during the hydration gap, buttons look clickable but aren't — a bad affordance. Designer levers: explicit `disabled` / `loading` state on critical CTAs; non-interactive content above the fold; interactive blocks below or lazy-loaded.

### CSR / SSR / SSG
- **User-facing**: the page is painted live in the browser (CSR), painted by the server and shipped (SSR), or pre-painted at build time and served from CDN (SSG).
- **Analogy**: print-on-demand vs. made-to-order vs. off-the-shelf.
- **Design implication**: this drives first-paint speed, SEO, and how personalized the content can be. Marketing pages → usually SSG. Dashboards → usually CSR. Content-heavy sites → often SSR. Affects how you prioritize loading-state design.

### repaint vs reflow
- **User-facing**: when a style changes, the browser either repaints (color only) or reflows (recalculates layout).
- **Analogy**: changing a Figma fill doesn't move anything; changing padding or size makes the whole frame re-flow.
- **Design implication**: animate `transform` and `opacity` (GPU-accelerated, cheap), avoid animating `width` / `top` / `margin` (reflow, expensive). The performance difference is several times over — matters for animation design.

---

## CSS & Layout

### flex / grid
- **User-facing**: how elements are arranged.
- **Analogy**: Figma auto-layout ≈ flex; CSS grid ≈ Figma grid layout but more powerful (controls two axes at once).
- **Design implication**: your auto-layout direction, alignment, wrap, and gap settings map almost 1:1 to engineering. Grid is best for card walls and table-like layouts.

### stacking context / z-index
- **User-facing**: who covers whom.
- **Analogy**: Figma layer order, but with "sub-group ordering rules" — a parent that opens a stacking context boxes its children's layer order in.
- **Design implication**: modals, tooltips, dropdowns, and drawers commonly hit "should be on top but isn't" bugs caused by stacking context. Define z-index tiers in design (base / overlay / modal / toast) and engineers will thank you.

### media query / responsive
- **User-facing**: layout changes when screen width changes.
- **Analogy**: Figma breakpoint frames.
- **Design implication**: the versions you draw at 1440 / 1024 / 768 / 375 map directly. The transitions between are engineering's job, but the more precise your breakpoints, the smoother the transitions.

### CSS variables / design tokens
- **User-facing**: change one variable, everywhere that uses it updates.
- **Analogy**: Figma variables / design system tokens — 1:1 mapping.
- **Design implication**: naming consistency is the whole game. If your token is `color/surface/elevated`, code should use the same name. Token renames are expensive — settle them before locking down.

---

## Performance

### debounce / throttle
- **User-facing**: the system doesn't fire on every rapid action; it waits.
- **Analogy**: search-as-you-type that waits for the user to pause, instead of firing a query on every keystroke.
- **Design implication**: this drives the "input → result" rhythm. Designer decisions: how long the wait (300ms / 500ms are common), whether there's an inline loading indicator, whether to surface a "searching…" state when the pause completes.

### lazy loading
- **User-facing**: content loads only when scrolled close to it.
- **Analogy**: the "load more" pattern in long-list prototypes.
- **Design implication**: skeletons / placeholders are mandatory — without them, the jump-in is jarring. Skeleton shapes should mirror real content; a generic gray bar is lazy.

### code splitting
- **User-facing**: only the code needed for the first screen loads up front; everything else loads when needed.
- **Analogy**: in a prototype, secondary pages link in on demand rather than being preloaded.
- **Design implication**: drives "how long does it take to enter this section?" Cross-region nav transitions with a brief loading flash usually trace to this — designer can mask the wait with a transition animation.

### bundle size
- **User-facing**: how many KB the user has to download on first visit.
- **Analogy**: file size — bigger = slower, especially on weak networks.
- **Design implication**: a flashy animation or heavy component that doubles the bundle is a tradeoff. North American users may not feel it; Southeast Asian users on metro Wi-Fi feel it instantly.

---

## Architecture

### SPA vs MPA
- **User-facing**: does navigating to a new page reload the whole page?
- **Analogy**: SPA ≈ Figma prototype internal jumps (smooth); MPA ≈ clicking a link to open a new document.
- **Design implication**: only SPAs allow seamless transitions, scroll-position memory, and persistent page state. MPAs are common on login, marketing, and doc sites. Decisions like "tab vs. page" depend on which architecture you're in.

### micro-frontend
- **User-facing**: different sections of one product are built and shipped by different teams — and may visually drift apart.
- **Analogy**: one Figma file linking out to multiple separate design system libraries.
- **Design implication**: easy to end up with "one product, two visual styles". For 0–1 projects, lobby for one design system across the whole product before fragmentation hardens.

### accessibility (a11y) / ARIA
- **User-facing**: screen readers, keyboard-only users, and color-impaired users can use the product normally.
- **Analogy**: the WCAG you already know — engineering implements it via ARIA attributes.
- **Design implication**: alt text, focus order, ARIA role, live regions — all engineering inputs that come from design. Defining them at design time is ten times cheaper than retrofitting after launch. In Canadian public sector, EU products, and U.S. enterprise contracts, a11y is a legal requirement, not a nice-to-have.

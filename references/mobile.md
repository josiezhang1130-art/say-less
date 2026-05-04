# Mobile (iOS / Android / Native vs H5) — Engineering → Designer Reference

Each entry is three parts: **user-facing behavior → English term + design analogy → design constraint or opportunity**.

> Language note: render the explanations in the user's working language. Keep all English terms (native, WebView, hybrid, safe area, etc.) in English regardless of conversation language.

## Index

- Native vs H5 vs Hybrid: native, WebView / H5, Hybrid, React Native / Flutter
- Platform conventions: HIG vs Material, safe area / notch / dynamic island, back gesture
- Gestures & interaction: gesture conflict, haptic feedback, keyboard avoidance
- Performance: cold start vs warm start, offline / weak network
- Release flow: app store review, remote config / feature flag, hot update / OTA

---

## Native vs H5 vs Hybrid

### native
- **User-facing**: the smoothest, most-platform-native parts of an app.
- **Analogy**: built with the platform's native components, not as a webpage.
- **Design implication**: full access to platform animations, gestures, keyboards — but bound to platform conventions (HIG / Material). Best performance and the most complete capabilities (camera, biometrics, deep links).

### H5 / WebView
- **User-facing**: a webpage embedded in the app — usually distinguishable on close inspection (different fonts, scroll inertia, keyboard behavior).
- **Analogy**: in a prototype, linking out to a Figma web view.
- **Design implication**: cross-platform from one codebase, hot-updatable without releases — but gesture conflicts, performance, keyboard, and pull-to-refresh routinely break. Marketing pages, campaigns, long forms, and FAQs commonly use H5.

### Hybrid
- **User-facing**: mostly native, with some sections rendered in H5 — usually subtly different to the eye, gradually creating a sense of inconsistency.
- **Analogy**: a Figma file with Sketch links embedded.
- **Design implication**: you must ask which side a given screen runs on before designing — it determines what gestures, animations, and interactions are realistically deliverable. Hybrid accessibility and transitions are the most common design blind spots.

### React Native / Flutter (cross-platform frameworks)
- **User-facing**: looks native, but one codebase produces both iOS and Android.
- **Analogy**: shipping one prototype that exports to both platforms — platform differences must be patched manually.
- **Design implication**: cross-platform consistency is high; engineering cost is lower; but native "feels right" must be maintained intentionally. iOS sheets and Android bottom sheets behave differently; framework defaults often look wrong on at least one platform.

---

## Platform Conventions

### HIG (iOS) vs Material Design (Android)
- **User-facing**: the same product looks different across the two platforms.
- **Analogy**: two design guideline books — Apple is strict, Google is flexible.
- **Design implication**: drives nav patterns (iOS prefers tab + nav bar; Android historically prefers drawer + FAB), button placement, sizes, back behavior, fonts, animation curves. For 0–1 products, decide "how similar should the two platforms look?" early.

### safe area / notch / dynamic island
- **User-facing**: the top notch and bottom indicator are off-limits for important content.
- **Analogy**: Figma's safe area frame.
- **Design implication**: device sizes vary widely (iPhone mini → Pro Max; Android variants are even more diverse), so design to the smallest usable area. The most common trap: floating action buttons or bottom sheets clashing with the iOS home indicator.

### back gesture / back button
- **User-facing**: iOS swipe-from-left to go back; Android physical or gesture back.
- **Analogy**: a platform-level affordance — non-disable-able.
- **Design implication**: don't place important interactions in the leftmost 16pt strip on iOS (intercepted by back gesture). On Android, plan the back stack — does back return to the previous tab, or exit the app? That's a product decision.

---

## Gestures & Interaction

### gesture conflict
- **User-facing**: trying to swipe between tabs but accidentally triggering swipe-to-delete on a card; trying to pull-to-refresh but triggering page back.
- **Analogy**: two prototype interaction rules colliding.
- **Design implication**: in complex gesture zones (list items, carousels, maps, nested scroll), define the conflict-resolution priority. Engineering can implement it, but designers must specify which gesture wins — without that spec, behavior becomes a coin flip.

### haptic feedback
- **User-facing**: certain buttons or state changes produce a subtle vibration.
- **Analogy**: an additional feedback layer beyond visual.
- **Design implication**: actively spec which actions get haptics and at what intensity. iOS exposes light / medium / heavy / success / warning / error tiers. Overuse is annoying; well-placed haptics on key moments (payment success, delete confirmation, edge bounce) feel premium.

### keyboard avoidance
- **User-facing**: when the keyboard opens, the input field doesn't get hidden behind it.
- **Analogy**: not simulatable in a prototype, but a required design state.
- **Design implication**: long forms and chat inputs need a keyboard-up version designed explicitly — otherwise engineering will fall back to "push the whole page up", which clips content above. Chat inputs also need designs for emoji panel, attachment panel, and their height transitions.

---

## Performance & Loading

### cold start vs warm start
- **User-facing**: the speed difference between launching from scratch and resuming from background.
- **Analogy**: full boot vs. wake-up.
- **Design implication**: splash / launch screens only appear on cold start — that's the brand moment, but don't overuse it. Past 1.5–2s users get impatient; past 3s they suspect a freeze. Warm start should feel instant.

### offline / weak network
- **User-facing**: whether the app still functions when the network is down or slow.
- **Analogy**: your prototype only covers the happy path.
- **Design implication**: critical functions (payment, submit, local read, message send) must have offline states designed: error copy, retry mechanism, cached-data hints, "saved locally, syncing later" markers. These states are the most-skipped in design review and the most-encountered after launch.

---

## Release & Updates

### app store review
- **User-facing**: changes don't ship the moment you push — there's a review queue.
- **Analogy**: a publishing pipeline.
- **Design implication**: iOS native changes have 1–7 day review delays (worse in edge cases). Urgent fixes should go through H5 or remote config. This affects release plans, A/B test cadence, and holiday campaign timing.

### remote config / feature flag
- **User-facing**: features can be toggled on/off without a release.
- **Analogy**: a boolean property in a prototype that you can flip remotely.
- **Design implication**: gradual rollouts, A/B tests, holiday features, region- or cohort-specific flows all ride on this. Designers can pre-build the variants and trigger them by date or audience. Defining the flag granularity (per-user / per-region / per-version) at design time saves rework later.

### hot update / OTA
- **User-facing**: an update completes without going through the app store (Android in some cases, or H5 sections).
- **Analogy**: silent asset swap in the background.
- **Design implication**: iOS strictly limits this (essentially: H5, JSON config, and asset swaps only); Android is more permissive. Used for copy edits, image swaps, and small fixes that don't change interaction logic. Major behavior changes still need a normal release.

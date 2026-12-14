---
id: helms-design
description: "Helms Design tokens, themes and accessibility floor. Use when building, styling or reviewing any Helms interface: a website, a Swift or web app view, a plugin surface or a design mockup."
mode: on-demand
owner: ryan
rationale: "Every Helms product shares one visual vocabulary, but most work is not interface work, so agents load this only when they touch UI."
---

# Helms Design

- Helms Design is the one visual vocabulary. Use the `@helms-ai/tokens` role names: `bg-*`, `line-*`, `text-*`, `accent*`, `signal`, `success`, `warning`, `info`, `rose`/`danger`, `space-*`, `radius-*`, `size-*`, `font-*`, `dur-*` and `ease*`. Never invent a second set of roles.
- Read every colour, font, space, radius and duration from a token. Write a literal only inside the atom or theme file that defines the role. In Swift and other compiled code, generate token code from the token source; never copy a value by hand.
- Change a value at its source: the `@helms-ai/tokens` release, or the product's own theme sources. Never patch a generated file.
- Render dark first, and switch themes on the root (`data-theme` on `<html>`, or the app's theme environment). Check every view in every theme the product ships.
- Spend colour by meaning. `accent` fills the one primary action in a view. `signal` (and `focus-ring`) marks what is live and the keyboard focus, never decoration. State colours pair with words.
- Meet the accessibility floor in every theme: text 4.5:1 (3:1 at 24px and up, and for control borders and focus rings), a visible `focus-ring` outline on every interactive control, and a full `prefers-reduced-motion` fallback.
- Build with Atomic Design from the shared kit (`@helms-ai/ui` on the web). Promote a reusable part into the kit instead of copying it into a repo.
- For a website, page or mockup, also use the `helms-design` skill when it is installed.

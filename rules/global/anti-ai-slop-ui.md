---
description: "Prevent AI-generated UI slop: strict limits on badges, chrome stacking, identifier casing, clipping, floating overlays, forms, and micro-widgets across all UIs"
mode: always
priority: 15
locked: true
---

# Anti-AI Slop: UI, Form & Element Design

Every user interface (native desktop, web, or TUI) MUST look intentionally designed rather than generated from stacked component defaults. Complement Atomic Design and layout rules with these hard invariants:

## 1. Badge Discipline & Action/Metadata Separation
- **Hard badge cap:** At most **2 badges per list row** (e.g., 1 status + 1 category/tag) and **3 per card or header**. Render additional metadata as quiet plain text or key-value rows—never wrap every enum, ID, count, or metric in a bordered pill.
- **Distinct visual grammar:** Clickable actions MUST never share the silhouette of passive status/category tags. Never leave an orphaned tag floating alone on a row without context.
- **No duplicate counts:** Show result counts once (e.g., in the pagination bar or header), never repeated as a pill beside the search bar.

## 2. Identifier Fidelity & Zero Leaked Internals
- **Preserve technical casing:** Never uppercase case-sensitive identifiers (package/contract IDs, file paths, git refs, commit SHAs, CLI flags, branch slugs). Reserve uppercase strictly for short structural labels (≤ 3 words).
- **No leaked plumbing:** Never expose internal renderer tags, fixture/seed IDs, raw run IDs, or build stamps in default user chrome. Gate diagnostics behind a developer/debug mode or secondary inspector.
- **No destructive truncation:** Never end-truncate identifiers where the distinguishing suffix is lost; use full-width wrapping, secondary detail lines, or middle-truncation.

## 3. Chrome Ceiling & Single Canonical Control
- **One trigger per action/destination:** Never duplicate a navigation entry across adjacent bars (e.g., titlebar icon + breadcrumb button) or repeat the same action button twice inside one panel/inspector.
- **Stacked bar ceiling:** Keep at most **2 horizontal chrome/tool bars** above primary work content. Collapse overlapping layout/view controls into one menu rather than lining up redundant preset strips.
- **State-honest actions:** Disable, hide, or convert actions that no longer apply to the item’s current state (e.g., do not show an active primary `Verify & Ship` button on an already-shipped item).

## 4. Zero Silent Clipping & Honest Viewport Fill
- **No mid-word clipping in split panes:** Headers, action strips, counts, and titles MUST adapt to narrow columns via overflow menus, wrapping, or priority collapse—never slice text or buttons behind adjacent panel dividers.
- **No dead pagination space:** Derive page size from measured container height rather than hardcoded item counts so paginated lists do not leave > 25% blank space while hiding remaining items on page 2.

## 5. Non-Occluding Overlays & Geometry Consistency
- **No floating overlays over live content:** Composers, toolbars, and tooltips MUST claim layout flow (docked) or collapse to a non-occluding trigger—never hover over terminal lines, list rows, footers, or adjacent bar controls.
- **Consistent geometry:** Match the host design system’s corner radius and elevation grammar; never float rounded pill/circle overlays on top of a crisp square workbench.

## 6. Forms, Controls & Micro-Widget Hygiene
- **Proportional form footprint:** Do not give secondary or power-user inputs (e.g., manual URL/repo install) a full-width top banner above primary browsing; place them in a triggered dialog, popover, or dedicated tab.
- **Clean inputs:** Every field needs a clear label, a concise plain-language placeholder (**≤ 40 chars**, never a syntax or shortcut manual), and a reserved inline validation/error slot.
- **Truthful glyphs, locks & completion states:** Use `⌄` for dropdown menus (never `⇅` sort/reorder arrows). Render completed checklist items with a clean check and muted text—**never strikethrough**. Never render a protected/active system capability as an `Off` toggle or separate a lock reason from its control.
- **No mystery-meat icons or split CTAs:** Never cluster **> 3 unlabeled icon buttons** without visible grouping or labels. Never merge contradictory verbs (e.g., `Send a Message` + `Compose`) into one button, and never cram unlabeled micro-gauges into compact bars.

## 7. Scannable Narrow Rails & Logs
- **No inline telemetry walls:** In rails `< 360px` wide, render structured summaries with progressive disclosure rather than raw multi-paragraph commit dumps.
- **Link to logs instead of truncating them:** Never embed a 2–3 line log box where every line clips; show one clear status line and link to the dedicated log/process view.

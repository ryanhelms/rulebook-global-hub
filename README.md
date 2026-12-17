# rulebook-global-hub (Rulebook Hub)

Canonical global Rulebook hub consolidating shared rules, composable packs, and executable policies across organizations and harnesses.

## Packs

- **`base`** — Baseline shared engineering, security, OKF 0.2 documentation, and code-to-docs parity invariants for any repository. (extends: engineering-standards) (8 local rules)
- **`engineering-standards`** — Language-agnostic strict static typing, generics, Gang of Four, Enterprise Integration Patterns, Atomic Design, test coverage, and git worktree cleanup standards. (4 local rules)
- **`git-workflow`** — Git branching, Conventional Commits, lockstep release versioning, pre-commit docs-sync enforcement, and deterministic git-guardrails policy. (extends: base) (11 local rules, 1 policies)
- **`personal`** — Personal cross-harness authoring, plain-language writing (ISO 24495-1), CodeGraph, and local-dev helper conventions. (3 local rules)
- **`plugin-core`** — Multi-harness plugin authoring, manifest parity, OKF 0.2 documentation, and marketplace vendoring. (extends: git-workflow) (14 local rules, 1 policies)
- **`plugin-full`** — Alias for plugin-site-full pack. (extends: plugin-site-full) (18 local rules, 1 policies)
- **`plugin-site-full`** — Complete pack for plugin repositories shipping both a marketplace plugin and a synchronized Cloudflare static documentation website. (extends: plugin-core, plugin-site) (18 local rules, 1 policies)
- **`plugin-site`** — React + Vite + TypeScript plugin websites, Helms UI/docs stack, OKF 0.2 docs, Cloudflare static deploy, pre-commit checks, and rulebook CI sync. (extends: git-workflow) (16 local rules, 1 policies)
- **`plugin-website`** — Alias for plugin-site pack. (extends: plugin-site) (16 local rules, 1 policies)
- **`workstation`** — Complete global workstation pack combining engineering-standards, personal harness conventions, and git-guardrails executable policy. (extends: engineering-standards, personal) (7 local rules, 1 policies)

## Rules Catalog

| Rule | Mode | Paths | Policy | Description |
| :--- | :--- | :--- | :--- | :--- |
| `rules/global/anti-ai-slop-ui.md` | `always` | — | locked | Prevent AI-generated UI slop: strict limits on badges, chrome stacking, identifier casing, clipping, floating overlays, forms, and micro-widgets across all UIs |
| `rules/global/core.md` | `always` | — | — | Core engineering invariants across plugin and website repositories |
| `rules/global/docs-code-parity.md` | `always` | — | — | Keep OKF 0.2 documentation, code examples, and site/plugin.site.json synchronized with real architecture and code |
| `rules/global/documentation-standard.md` | `always` | — | — | Canonical OKF 0.2 documentation standard, protected plugin runtime boundary, and loose-doc prohibition |
| `rules/global/git-worktrees.md` | `always` | — | locked | Standardized ~/.worktrees path convention and immediate post-merge worktree cleanup across all repositories and agents |
| `rules/global/security-no-secrets.md` | `always` | — | — | Never commit credentials, account IDs, or private hosts into public repositories |
| `rules/global/strict-typing-and-design-patterns.md` | `always` | — | locked | Strict static typing, generics, Gang of Four, Enterprise Integration Patterns, and Atomic Design across all languages |
| `rules/global/test-coverage.md` | `always` | — | locked | Enforce TDD (Red-Green-Refactor), strict diff coverage, and a dynamic per-repo coverage baseline that ratchets upward on every merge |
| `rules/personal/claude-instructions.md` | `always` | — | — | ## CodeGraph |
| `rules/personal/codex-instructions.md` | `always` | — | — | Local development command authorization boundaries and accessibility testing preferences |
| `rules/personal/local-dev-helpers.md` | `always` | — | — | Automatic local development helper delegation workflow |
| `rules/stacks/helms-console-ui.md` | `glob` | `**/*.css`, `site/src/**`, `sites/**/src/**`, `src/**` | — | Helms design system (@helms-ai/tokens + @helms-ai/ui + @helms-ai/docs) and accessibility floor |
| `rules/stacks/plugin-authoring.md` | `glob` | `.claude-plugin/**`, `.codex-plugin/**`, `.antigravity-plugin/**`, `skills/**`, `vendor.json`, `scripts/**` | — | Multi-harness plugin structure, manifest parity, and strict validation rules |
| `rules/stacks/react-vite-plugin-site.md` | `glob` | `site/**`, `sites/**`, `src/**`, `index.html`, `vite.config.*`, `.npmrc`, `package.json`, `**/deploy.config.json` | — | React + Vite + TypeScript plugin website structure, @helms-ai packages, local deploy config, pre-commit hooks, and version contract |
| `rules/workflows/cloudflare-static-deploy.md` | `glob` | `**/wrangler.jsonc`, `**/deploy.config.json`, `.github/workflows/**` | — | Self-contained local Cloudflare Workers Static Assets deployment and pre-deploy config validation |
| `rules/workflows/git-branching.md` | `always` | — | — | Git branching strategy and Conventional Commits rules for automated releases |
| `rules/workflows/marketplace-vendoring.md` | `on-demand` | — | — | Publish plugins through reviewed pull requests in Helms-AI/marketplace |
| `rules/workflows/okf-documentation.md` | `glob` | `docs/**`, `**/docs/**`, `**/deploy.config.json` | — | OKF 0.2 authoring schema, read-only plugin mounts, and CI documentation verification |
| `rules/workflows/pre-commit-docs-sync.md` | `always` | — | — | Mandatory Git pre-commit checks enforcing docs-code parity, OKF 0.2 validity, version parity, and rulebook sync |
| `rules/workflows/release-and-versioning.md` | `on-demand` | — | — | How to bump plugin and website versions in lockstep and release cleanly |
| `rules/workflows/rulebook-sync-ci.md` | `always` | — | — | Keep canonical .rules/ and subscribed Rulebook hub projections synchronized |

## Executable Policies Catalog

| File | Policy ID | Rules | Lock | Description |
| :--- | :--- | :--- | :--- | :--- |
| `policies/git-guardrails.json` | `git-guardrails` | 2 | locked | Enforce pre-commit docs-sync and repository hygiene guardrails deterministically |

## Subscribe from a Project or Globally

```bash
rulebook hub subscribe --hub rulebook-global-hub --packs base
rulebook hub subscribe --global --hub rulebook-global-hub --packs base
```

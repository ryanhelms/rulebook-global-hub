# rulebook-global-hub

Canonical upstream **Rulebook** hub consolidating shared rules, composable packs, and executable security policies across **Claude Code**, **OpenAI Codex**, **Google Antigravity**, **Cursor**, **Windsurf**, and **GitHub Copilot**.

**Documentation:** [rulebook.helms.ai/docs/workflows/hub-and-packs](https://rulebook.helms.ai/docs/workflows/hub-and-packs)

Organization hubs (such as `ryanhelms/rulebook-hub` and `ByteDeskAI/rulebook-hub`) extend `github:ryanhelms/rulebook-global-hub` directly via cloneless streaming or local registration.

## Packs

| Pack | Extends | Rules & Policies |
| :--- | :--- | :--- |
| `engineering-standards` | — | `global/strict-typing-and-design-patterns.md` (locked), `global/test-coverage.md` (locked, >95% each for lines, statements, functions and branches), `global/git-worktrees.md` (locked), `global/helms-design.md` (loaded on demand for interface work) |
| `personal` | — | `personal/claude-instructions.md`, `personal/codex-instructions.md`, `personal/local-dev-helpers.md` |
| `workstation` | `engineering-standards`, `personal` | Policy: `git-guardrails` |
| `base` | `engineering-standards` | `global/core.md`, `global/security-no-secrets.md`, `global/documentation-standard.md`, `global/docs-code-parity.md` |
| `git-workflow` | `base` | `workflows/git-branching.md`, `workflows/release-and-versioning.md`, `workflows/pre-commit-docs-sync.md` · Policy: `git-guardrails` |
| `plugin-core` | `git-workflow` | `stacks/plugin-authoring.md`, `workflows/marketplace-vendoring.md`, `workflows/okf-documentation.md` |
| `plugin-site` (`plugin-website`) | `git-workflow` | `stacks/helms-console-ui.md`, `stacks/react-vite-plugin-site.md`, `workflows/cloudflare-static-deploy.md`, `workflows/okf-documentation.md`, `workflows/rulebook-sync-ci.md` |
| `plugin-full` (`plugin-site-full`) | `plugin-core`, `plugin-site` | Complete multi-harness plugin + Cloudflare documentation website suite |

## Cloneless Usage

```bash
# Browse directly in memory without cloning
rulebook hub catalog --remote github:ryanhelms/rulebook-global-hub

# Subscribe global workstation scope
rulebook hub subscribe --scope global --hub rulebook-global-hub --remote github:ryanhelms/rulebook-global-hub --packs workstation
```

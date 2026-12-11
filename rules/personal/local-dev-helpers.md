---
description: "Automatic local development helper delegation workflow"
mode: always
harnesses:
  - claude
  - codex
priority: 20
---

<!-- LOCAL_DEV_HELPERS_START -->
## Automatic local development workflow

For authorized software-development tasks across projects, proactively use the globally configured `local-dev-helpers` MCP server when installed. Prefer the coordinator/edit/test workflow for bounded implementation tasks with clear acceptance criteria; do not substitute a single read-only review for an editing-agent assignment. Respect user opt-outs, project restrictions, and client permissions.

1. At the first suitable task, discover deferred tools and call `helper_status` once. Read the target project's instructions, inspect relevant files and existing uncommitted changes, and identify a bounded subtask, non-overlapping task responsibility, and a focused noninteractive test command.
2. Call `launch_agent` with the actual absolute `project_dir`, detailed local `task`, short non-secret `routing_summary`, task requirements and acceptance criteria, and `test_command` as an argument array using the project's existing runtime. This launches coordinator and worker tmux panes in that same directory; the runner explicitly loads global, ancestor, project, and nested AGENTS.md/CLAUDE.md rules. Supply any relevant hook/skill/conditional-rule requirements yourself; the custom runner is not a full Codex/Claude client.
3. SubQ receives only the routing summary and test-state metadata. Keep source code, credentials, personal data, and confidential details out of the summary. Use `local_only=true` when cloud routing is prohibited; that uses local routing without SubQ.
4. Show the returned tmux attach command so the user can observe. Follow `agent_status(run_id)` at reasonable intervals until verified or handoff; do not end with an unattended run unless the user asks. Use `stop_agent(run_id)` when cancellation or a scope change requires it. Let the worker discover its files; omit `writable_files` unless the user requests a restriction. Coordinate responsibility with other workers and avoid editing files it is using. Independent work on other files may continue.
5. On completion, read the reported diff and actual test evidence, inspect the changed files, and run any additional required project checks. The lead retains final responsibility. On handoff, inspect partial changes and continue directly; no repeated blind relaunches, fabricated success, or silent rollback. Do not automatically commit, merge, or deploy.

Use `run_helper` for read-only analysis, diff review, test suggestions, or failure explanations. It cannot edit or execute tests; `launch_agent` can. Skip delegation for trivial edits, prose-only tasks, broad architecture, security-critical changes, destructive work, or when delegation overhead outweighs its value. Do not use delegation to bypass an instruction or approval requirement.

Worker verification commands have no network access and cannot write into the project. If a test/build needs installs, Docker, snapshot updates, or project output writes, do that part directly in the lead session rather than weakening restrictions. Choose a suitable check for the local task; never misrepresent a no-op command as validation.

The terminal fallback (when installed) is `~/.local/bin/local-agent` (`start`/`list`/`status`/`attach`/`stop`); workflow reference lives in `~/GitHub/local-llm/WORKFLOW.md`. If MCP tools are unavailable, this CLI may launch the same workflow within the authorized scope. This authorizes the scoped local worker, not unrelated cloud agents or arbitrary additional delegation.
<!-- LOCAL_DEV_HELPERS_END -->

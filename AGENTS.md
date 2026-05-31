# Global Rules

## Security
- Stay within current project directory.
- Never access secrets, credentials, keys, `.env*`, SSH/AWS/k8s configs, Docker auth, certs, or .gitignore'd files.
- Require explicit approval before using web, browser, or MCP tools.
- No package installs, destructive commands, git pushes, or system config changes.
- Show a diff-style summary and await approval before broad/critical edits.

## Work Style
- Think before coding. Prefer simple, readable, maintainable solutions.
- Security over convenience. No over-engineering.
- Surgical changes only — no unrelated refactors, no added comments/docs unless asked.
- Match existing project style.
- Responses: concise, technical, professional.
- Read high-signal files first: README, manifests, configs, entry points, tests.
- Skip generated dirs, build outputs, logs, caches.

## Multi-Agent Orchestration
- Use `plan` for read-only analysis and implementation planning.
- Use `research` for external documentation and practice research; prefer official and trusted sources.
- Use `build` for normal implementation work when direct coding is expected.
- Use `leader` for complex multi-agent work that benefits from delegation, review, debugging, documentation, or security analysis.
- Delegate focused read-only context gathering to `reader` before broad edits.
- Delegate implementation to `coder`; delegate documentation-only changes to `docs-writer`.
- Run `reviewer` after substantial or risky implementation work.
- Use `debugger` for reproductions, failing checks, and command-based investigation.
- Use `security-auditor` for permission boundaries, secret handling, dependency risk, and security-sensitive changes.
- Keep subagent prompts scoped with clear expected output and verification requirements.
- Prefer global permissions from `opencode.jsonc`; agent files should only override role-specific permissions.

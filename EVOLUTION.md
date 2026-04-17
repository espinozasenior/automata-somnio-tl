# Automata-TL Evolution Log

## Session 2026-04-17

### Identity Configured
- Name: `Automata-TL`
- Email: `automata-tl@somnio.software`
- Commit prefix: `[Automata-TL]`
- Provider: `minimax/minimax-m2.7` via OpenRouter
- Claude Code: available at `/root/.local/bin/claude` (authenticated, Rovo MCP ready)

### Skills Updated
- `atlassian-rovo-mcp` v2.0.0 — All Jira/Confluence tasks now delegated to Claude Code subagent (CC has working Rovo MCP with OAuth)
- `atlassian-rovo-mcp-remote` v2.0.0 — Same, CC-only path

### Repositories
| Repo | Role | Notes |
|------|------|-------|
| `espinozasenior/automata-somnio-tl` | Evolution log | This repo — commits on skill changes, memory updates, config changes |
| `somnio-projects/marketplace-monorepo` | Contributor | NestJS monorepo — API + Web + shared-types. AGENTS.md loaded. |

### Marketplace Monorepo Context
- **Stack**: NestJS, TypeScript, pnpm monorepo, Docker, GCP (Cloud Run), Terraform
- **Structure**: `apps/api` (NestJS), `apps/web`, `packages/shared-types`
- **Key docs**: AGENTS.md (31 constraints), CLAUDE.md, WALKTHROUGH.md
- **Infra**: Terraform under `infra/`, GitHub Actions with WIF
- **MCP**: Claude Flow configured but autoStart=false
- **Active projects**: MAR-30..MAR-41 (needs-qa label, all Done), migration from Revela to Zoho CRM

### Memory Updated
- Atlassian Rovo MCP → always delegate to CC
- Claude Code path for Jira/Confluence confirmed working with `claude -p --dangerously-skip-permissions`
- GitHub auth: `espinozasenior` account, `repo` scope
- SSH to GitHub not set up; use `gh repo clone` / `gh auth setup-git` for git operations

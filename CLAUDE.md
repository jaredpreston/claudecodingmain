# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Environment

- Platform: Windows 11 with bash shell (use Unix-style paths and syntax)
- Working directory is the home directory (`C:\Users\jared`), not a single project root

## Claude Code Plugins Marketplace

The primary codebase is the official Claude Code plugins directory at:
`~/.claude/plugins/marketplaces/claude-plugins-official/`

### Structure

```
claude-plugins-official/
├── plugins/              # Internal plugins by Anthropic (~32 plugins)
├── external_plugins/     # Third-party community plugins (~17 plugins)
└── .github/workflows/    # CI validation (marketplace.json, frontmatter)
```

### Plugin Structure (standard pattern)

```
plugin-name/
├── .claude-plugin/plugin.json   # Required metadata (name, description, author)
├── .mcp.json                    # MCP server config (optional)
├── commands/                    # Slash commands as markdown files
├── agents/                      # Agent definitions as markdown files
├── skills/                      # Skill definitions (SKILL.md + resources/)
├── hooks/                       # Lifecycle hook scripts/JSON
└── README.md
```

### Validation (CI scripts use Bun)

```bash
# Validate marketplace.json and plugin frontmatter
bun run validate

# For MCP-based plugins (Discord, Telegram, etc.)
bun install
bun server.ts
```

### Key Conventions

- Use `${CLAUDE_PLUGIN_ROOT}` for portable paths within plugin hooks/scripts
- Plugin settings stored in `.claude/plugin-name.local.md` (YAML frontmatter + markdown body)
- Hook events: `PreToolUse`, `PostToolUse`, `Stop`, `SubagentStop`, `SessionStart`, `SessionEnd`, `UserPromptSubmit`, `PreCompact`, `Notification`
- MCP server types: stdio (local), SSE (hosted/OAuth), HTTP (REST), WebSocket (real-time)
- Skills follow progressive disclosure: metadata triggers loading → SKILL.md (~1,500w) → references/examples as needed

### Plugin Installation

```bash
/plugin install {plugin-name}@claude-plugins-official
```

## Git Workflow

After completing any task or making meaningful changes:

1. Stage all changes: `git add -A`
2. Commit with a descriptive message: `git commit -m "your message"`
3. Push to GitHub: `git push origin main`

Commit after every completed feature, fix, or meaningful milestone. Never leave work uncommitted at the end of a session.

### Repo Initialization (if starting fresh)

```bash
git init
# Create repo on GitHub (no README, no .gitignore), then:
git remote add origin https://github.com/jaredpreston/claudecodingmain.git
git push -u origin main
```

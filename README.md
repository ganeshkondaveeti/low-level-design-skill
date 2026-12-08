# low-level-design

An [Agent Skill](https://agentskills.io/specification) that gives coding agents a structured workflow for low-level design: classes, interfaces, object models, concurrency, failure handling, and module boundaries across Java, Python, TypeScript, and Go.

Supports **Design**, **Extend**, **Review**, **Refactor**, **Interview**, and **Explain** modes in **Claude Code**, **Codex**, **Cursor**, and **OpenCode**.

## Install

Copy the whole `skills/low-level-design/` directory (not just `SKILL.md`, since it loads `references/` and `assets/` via relative paths).

### Using `skills` CLI

```sh
npx skills add https://github.com/ganeshkondaveeti/low-level-design-skill
```

### Manual install (macOS / Linux)

For one project:

```sh
git clone --depth 1 https://github.com/ganeshkondaveeti/low-level-design-skill.git /tmp/lld-skill
mkdir -p .claude/skills .agents/skills
cp -R /tmp/lld-skill/skills/low-level-design .claude/skills/
cp -R /tmp/lld-skill/skills/low-level-design .agents/skills/
```

For all projects on your machine, copy into `~/.claude/skills/` and `~/.agents/skills/` instead. Restart your agent client if it was already running.

### Manual install (Windows PowerShell, unverified)

```powershell
git clone --depth 1 https://github.com/ganeshkondaveeti/low-level-design-skill.git "$env:TEMP\lld-skill"
New-Item -ItemType Directory -Force .claude\skills, .agents\skills | Out-Null
Copy-Item -Recurse -Force "$env:TEMP\lld-skill\skills\low-level-design" .claude\skills\
Copy-Item -Recurse -Force "$env:TEMP\lld-skill\skills\low-level-design" .agents\skills\
```

### Client paths

| Client | Reads `.claude/skills/` | Reads `.agents/skills/` |
|---|---|---|
| Claude Code | Yes | No |
| Codex | No | Yes |
| Cursor | Yes (compatibility) | Yes |
| OpenCode | Yes | Yes |

## Usage

Clients load the skill automatically for new low-level design and machine-coding prompts. For work on existing code (reviewing, refactoring, extending, or explaining), name the skill explicitly:

- **Claude Code / Cursor:** `/low-level-design` or `"Use the low-level-design skill to review service.py for design problems."`
- **Codex:** `$low-level-design review service.py`

## Contents

- `skills/low-level-design/SKILL.md` — Core workflow, hard rules, tiering, and routing
- `skills/low-level-design/references/` — Forces, principles, patterns, archetypes, concurrency, failure handling, verification, modes, and language guides
- `skills/low-level-design/assets/` — Design record and review report templates
- `skills/low-level-design/CREDITS.md` — Source attributions
- `skills/low-level-design/LICENSE` — MIT License

## License

MIT — see [LICENSE](LICENSE).

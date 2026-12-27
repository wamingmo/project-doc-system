# Project Doc System

A documentation system for AI-assisted development, built around two files:

- **`AGENTS.md`** — stable project context: commands, file map, hard rules, change entry points, known pitfalls
- **`doc/HANDOFF.md`** — current status and next steps (Chinese version: `doc/交接.md`)

一套给 AI agent 用的项目文档体系，核心是两个文件：

- **`AGENTS.md`** —— 稳定上下文：常用命令、文件地图、硬约定、改动入口、已知坑
- **`doc/交接.md`** —— 当前状态与下一步（英文版：`doc/HANDOFF.md`）

The goal is simple: when a new session starts, the next agent should know what the project is, where it stands, what to do next, and where the traps are — without reading the whole repository.

目标很简单：新会话开始时，下一个 agent 不用通读整个仓库，就能知道项目是什么、现在到哪一步、下一步做什么、哪里有坑。

## Languages / 语言

| | README | Skill |
| --- | --- | --- |
| 中文 | [zh/README.md](zh/README.md) | [zh/SKILL.md](zh/SKILL.md) |
| English | [en/README.md](en/README.md) | [en/SKILL.md](en/SKILL.md) |

## Repository layout / 目录

```text
zh/ 中文版 skill + 模板
en/ English skill + templates
```

## Quick start / 快速开始

1. Copy the language folder you need into your agent tool's skills directory. Example for DSH, project-level:

   ```bash
   mkdir -p .dsh/skills/project-doc-system
   cp -r zh/. .dsh/skills/project-doc-system/
   ```

2. In a new session in the target project, say:
   - 中文：`用 project-doc-system 初始化这个项目的文档体系。`
   - English: `Use project-doc-system to initialize the documentation system for this project.`

The skill reads the project first, creates `AGENTS.md` and the handoff document (`doc/交接.md` or `doc/HANDOFF.md`), and marks anything it cannot verify as `待确认` / `TBD`. If the project already has docs, it merges first and does not overwrite.

## Documentation folder name / 交接目录

The target project's handoff directory is always **`doc/`** — not `docs/`, and the folder name is not translated. The handoff file itself follows the language of the package:

- 中文版 → `doc/交接.md`
- English → `doc/HANDOFF.md`

## Compatibility / 适用性

- Works with any coding agent that can read files.
- Tools that load `AGENTS.md` automatically (such as DSH) pick up the main context at session start. For tools that do not, tell the agent to read `AGENTS.md` and the handoff document at the start of a session.
- If a tool uses a different instruction filename (for example `CLAUDE.md`), reuse that filename with the same structure; do not keep two copies of the same content.

## Repository notes

- `templates/AGENTS.template.md` is intentionally not named `AGENTS.md`: some tools auto-load any file named `AGENTS.md`, including one inside a skill package. When generating docs for a target project, rename/copy it to `AGENTS.md` at the project root.
- Text files are UTF-8. The documentation folder name `doc` stays in English in every language version.

## License

MIT © wamingmo

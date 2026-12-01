# requirements-analyst

An Agent Skill for 6-phase requirements engineering: Discovery → Sort → Analysis → Clarification → Validation → Specification, plus two auxiliary commands (Reverse: extract requirements from an existing codebase; Prototype: generate a static HTML prototype).

## Source

This skill is converted from the Kiro Power `requirements-analyst` by catface996:

- Source directory: <https://github.com/catface996/powers/tree/main/requirements-analyst>
- Source commit: [`f11194655a54cd6f7aa95f8440c59e7155605a96`](https://github.com/catface996/powers/tree/f11194655a54cd6f7aa95f8440c59e7155605a96/requirements-analyst)

What changed in the conversion:

| Power | Skill |
|-------|-------|
| `POWER.md` | `SKILL.md`, with Agent Skill frontmatter (`name`, `description`, `metadata`). Power-only wording (steering paths, loading steps) is rewritten to read files from `references/`. The workflow itself is unchanged. |
| `steering/*.md` | `references/*.md`, byte-for-byte copies. Where they mention `POWER.md`, read it as `SKILL.md`. |
| `mcp.json` | Not included. It declares no MCP servers (`"mcpServers": {}`), so the skill needs none. |

The source repository has no license file.

## Install

The directory name must stay `requirements-analyst` to match the skill `name`.

Kiro (user-global):

```bash
git clone https://github.com/MarkLee0/requirements-analyst.git ~/.kiro/skills/requirements-analyst
```

Claude Code (user-global):

```bash
git clone https://github.com/MarkLee0/requirements-analyst.git ~/.claude/skills/requirements-analyst
```

For a single project, clone into `<project>/.kiro/skills/` or `<project>/.claude/skills/` instead.

## Usage

Ask the agent to work on requirements, for example "help me write a PRD for X", "prioritize these requirements with MoSCoW", "extract requirements from this codebase" or "生成原型". Outputs go to `.kiro/specs/<spec-name>/` in the current project.

# lucannan/skills

A collection of reusable AI agent skills for the [skills.sh](https://skills.sh/) ecosystem.

## Installation

```bash
npx skills add lucannan/skills
```

To install a specific skill:

```bash
npx skills add lucannan/skills --skill openspec-sdd-guide
```

## Available Skills

### openspec-sdd-guide

Conversational SDD (Spec-Driven Development) guide skill, powered by [OpenSpec](https://github.com/anthropics/openspec).

When a user describes a development need in natural language, the AI agent automatically triggers the full SDD workflow through conversation -- no manual commands required.

**Key Features:**

- Automatic intent recognition and SDD workflow activation
- Full lifecycle guidance: Explore -> Propose -> Spec -> Design -> Tasks -> Implement -> Verify -> Archive
- Document-first principle: specs before code, consensus before implementation
- Incremental specs with delta-based change management
- Built-in Chinese language support for all artifact documents

**Prerequisites:** Requires [OpenSpec CLI](https://github.com/anthropics/openspec) installed.

> For more details, see [`skills/openspec-sdd-guide/SKILL.md`](skills/openspec-sdd-guide/SKILL.md).

## Supported Agents

Works with any agent that supports the [Agent Skills specification](https://agentskills.io/), including:

- [Claude Code](https://claude.com/product/claude-code)
- [Cursor](https://cursor.sh/)
- [OpenCode](https://opencode.ai/)
- [Codex](https://openai.com/codex)
- [Windsurf](https://codeium.com/windsurf)
- [GitHub Copilot](https://github.com/features/copilot)
- [Cline](https://cline.bot/)
- [Roo Code](https://roocode.com/)
- And [many more](https://skills.sh/)

## Repository Structure

```
skills/
  <skill-name>/
    SKILL.md          # Skill definition with YAML frontmatter
```

Each skill is a directory under `skills/` containing a `SKILL.md` file with `name` and `description` in its YAML frontmatter.

## License

[MIT](LICENSE)

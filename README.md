# skill-adoption-review

Skill file language: [English](SKILL.md) | [中文](SKILL.zh.md) — same content, switch as you like.

A **pre-install gate** for deciding whether to adopt a newly found skill / plugin / MCP connector / agent capability into your workflow.

The decision is made *before* you install, on purpose: once a skill is wired in, almost no one removes it — adoption is the last rational checkpoint. The review is **adversarial by construction** (it builds the strongest case *against* adoption, because you usually arrive already wanting the thing), and its depth **scales to blast radius** (don't run a heavyweight audit on a trivial, reversible skill). It returns one of **Adopt / Try cheaply / Narrow / Split / Reject** with the single decisive factor named — never a vanity score.

It guards two failure modes:
- **Excitement bias** — a "neutral" eval while you're excited is a rubber stamp.
- **Gate bloat** — auditing a one-command-uninstall skill is the waste it claims to prevent.

## What's in here

| File | Purpose |
|---|---|
| `SKILL.md` | The skill itself, written platform-neutral. |
| `SKILL.zh.md` | Chinese version (same content). |

## Install

This is plain-Markdown reasoning guidance — it works on **any** agent that can load add-on instructions. Pick your tool:

### Claude Code
Drop it at user level:
```
~/.claude/skills/skill-adoption-review/SKILL.md
```
(or project level under `.claude/skills/`). The YAML frontmatter (`name` / `description`) drives when the skill activates — keep it.

### Codex (OpenAI)
Codex reads its instructions from `AGENTS.md` (repo root, or `~/.codex/AGENTS.md`). Strip the YAML frontmatter and paste the body into your `AGENTS.md` (or a file it references). Codex has no per-skill description routing, so this becomes always-on context — keep only the sections you want carried permanently if context budget matters. *(Verify the exact path against your Codex version.)*

### Qoder / other IDE agents
Add the body through the tool's **rules / memory** feature (always-apply, or manually invoked). Delete the frontmatter if the tool doesn't parse YAML. *(Check your version's rules location — it varies by release.)*

### Anything else
It's just Markdown. Load it however your agent ingests instructions; on tools that ignore YAML, the frontmatter is inert text.

## A note on the frontmatter

The `name` / `description` block at the top is the Anthropic *Agent Skills* format. On platforms that don't parse it, it's harmless plain text — delete it if you prefer. The reasoning in the body is harness-agnostic; wherever it says "trigger", "context cost", or "the agent", map it to your tool's equivalent.

## License

[MIT](LICENSE).

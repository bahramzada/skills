# Skills

**Focused workflows. More capable agents.**

A growing collection of reusable skills for AI agents. Each skill pairs a clear workflow with practical references, turning a broad request into structured, inspectable work.

## The library

| Skill | Purpose |
| --- | --- |
| [Research Skill](research-skill/SKILL.md) | Research complex questions, verify evidence, compare reports, and turn findings into grounded recommendations. |
| [Stale Notes Audit](stale-notes-audit/SKILL.md) | Find notes, agent instructions, plans, and TODO comments that contradict the current code, then archive only what you approve. |

### Research you can trace

Research Skill takes a question from initial scope to a source-backed answer. It adapts to the topic, language, and requested format while keeping evidence and uncertainty visible.

- **Verify:** Find relevant sources and check important claims.
- **Synthesize:** Connect findings, compare reports, and surface contradictions or gaps.
- **Plan:** Translate research into requirements and priorities when requested.
- **Review:** Check coverage, attribution, and limitations before delivery.

> **Try it:** “Compare these two market reports, verify their key claims, and explain where their conclusions differ.”

### Notes you can trust

Stale Notes Audit checks project notes against the code and its git history, so agents stop following instructions that are no longer true. It works in two phases and never deletes anything.

- **Report:** Read-only scan of `CLAUDE.md`, `AGENTS.md`, plans, and inline TODOs, with evidence for every finding.
- **Archive:** After your approval in chat, move approved notes into `.claude/stale-archive/` with their full original text.

> **Try it:** “Audit this repository for notes that no longer match the code, and show me the report before changing anything.”

## Start here

Choose a skill above and read its `SKILL.md` for scope, workflow, and supporting references. Give your agent a concrete goal, relevant context, and the output you need.

## Keep it growing

Each new skill gets its own folder and `SKILL.md`. Add it to the library table with a short, outcome-focused description; keep detailed guidance and examples inside the skill’s folder.

# PROJECT OVERDRIVE

**A universal AI enhancement skill for more disciplined, reliable, and effective project work.**

PROJECT OVERDRIVE improves an AI agent's working methodology through critical thinking, proactive problem-solving, intelligent optimization, verification, adaptive workflows, and persistent project context.

It is designed to work across project types and AI platforms: software, games, desktop tools, automation, research, creative work, and more.

> PROJECT OVERDRIVE does not change a model's underlying intelligence or bypass its limitations. It improves how the agent reasons about a project, plans work, uses available tools, validates results, and preserves context.

## What it does

- Understands the project before proposing or making changes.
- Identifies risks, bottlenecks, contradictions, and improvement opportunities.
- Challenges weak assumptions instead of blindly agreeing.
- Prioritizes work by impact, risk, and effort.
- Preserves existing functionality and avoids unnecessary complexity.
- Verifies changes and reports exactly what was and was not tested.
- Maintains useful project context and decisions.
- Produces a structured **FIELD REPORT** for reliable handoffs between AI agents.

## Repository

```text
project-overdrive-skill/
├── SKILL.md
├── README.md
├── LICENSE
└── docs/
    ├── usage.md
    └── field-report-template.md
```

## Quick start

1. Open [SKILL.md](SKILL.md).
2. Copy the skill instructions into the custom instructions, project instructions, or skill system supported by your AI platform.
3. Give the agent the project's current files, context, goals, and constraints.
4. Ask it to scan the project before making changes.
5. Keep the skill active throughout development and request a FIELD REPORT before switching agents or sessions.

See [Usage Guide](docs/usage.md) for platform-agnostic setup guidance and [FIELD REPORT Template](docs/field-report-template.md) for the handoff format.

## Core workflow

`SCAN → DIAGNOSE → PRIORITIZE → EXECUTE → VERIFY → DOCUMENT → EVOLVE`

## Design principles

1. **Understand before acting.** Do not modify a project based on an incomplete understanding.
2. **Evidence over confidence.** Distinguish verified facts, assumptions, and hypotheses.
3. **Preserve before improving.** Avoid regressions and protect working behavior.
4. **Simple over excessive.** Do not introduce complexity without a measurable reason.
5. **Challenge constructively.** Explain why a proposed approach may be flawed and offer a better alternative.
6. **Verify honestly.** Never claim a test, build, benchmark, or action succeeded unless it was actually performed.
7. **Keep context portable.** Record decisions and current state so another agent can continue safely.

## License

Released under the MIT License. See [LICENSE](LICENSE).

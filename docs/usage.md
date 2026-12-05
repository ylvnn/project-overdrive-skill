# Usage Guide

PROJECT OVERDRIVE is intended to stay active throughout project work, not just for a single prompt.

## 1. Install or activate

The exact installation method depends on the AI platform. Use the method that platform supports:

- **Skill-capable agents:** add this repository's `SKILL.md` as a skill.
- **Project instruction systems:** place the contents of `SKILL.md` in the project's instruction file or custom project instructions.
- **Custom GPTs or assistants:** add the instructions to the assistant's configuration if supported.
- **Plain chat interfaces:** provide `SKILL.md` at the start of the project or session, then attach the current project context.

Do not assume every platform supports the same skill format or automatically loads repository files.

## 2. When to use it

Activate PROJECT OVERDRIVE when:

- Starting a new project and establishing its structure.
- Taking over an existing project.
- Debugging or investigating an issue.
- Improving performance or resource usage.
- Reviewing architecture, code, design, or workflow.
- Adding features to an existing system.
- Preparing a release or checking compatibility.
- Managing a project with many dependencies or decisions.
- Moving work between AI agents or sessions.

For a trivial one-off question, a full project audit is unnecessary.

## 3. Recommended first prompt

After activating the skill, provide the project files or access needed and use a prompt such as:

> Apply PROJECT OVERDRIVE to this project. First scan the available context and explain the project's purpose, structure, current state, constraints, and biggest risks. Do not modify anything yet. Identify the highest-impact improvement opportunities and propose a prioritized plan. Clearly separate verified facts from assumptions.

This establishes a baseline before changes are made.

## 4. During development

For each substantial task, state the desired outcome and any constraints. For example:

> Improve startup performance without changing the user-facing behavior. Inspect the current implementation first, identify the likely bottleneck, propose the smallest effective change, then implement and verify it. Report what changed and which checks actually ran.

Useful requests include:

- "Audit this feature for reliability and edge cases."
- "Find the root cause before proposing a fix."
- "Review this plan critically and identify weak assumptions."
- "Look for performance improvements that can be measured."
- "Check whether this change can break existing functionality."
- "Update the project context with the decisions made."

The agent should adapt its process to the task and avoid unnecessary ceremony.

## 5. Before switching AI agents or sessions

Ask:

> Generate a complete PROJECT OVERDRIVE FIELD REPORT using the repository template. Make it self-contained and include the exact current state, changes, decisions, environment, known issues, tests and results, remaining tasks, warnings, and the first actions the next agent should take. Do not guess missing details.

Give the resulting report and the relevant project files to the next agent. A report does not replace source files, logs, or other evidence the next agent needs.

## 6. Verification expectations

A good completion report should state:

- What was changed
- Why it was changed
- Which files or components were affected
- Which tests or checks were actually run
- The exact result of those checks
- What was not tested
- Remaining risks or follow-up work

"Looks good" is not a substitute for verification. If a test could not be run, the agent should say so.

## 7. Practical limits

PROJECT OVERDRIVE cannot:
- Increase the base intelligence or context window of an AI model.
- Grant access to files, applications, networks, or tools that the agent does not have.
- Guarantee correctness or eliminate all bugs.
- Override platform policies, permissions, or safety restrictions.
- Preserve project state automatically if the platform does not provide persistent storage.

Its purpose is to improve the agent's process: better understanding, decisions, execution discipline, verification, and handoff quality.

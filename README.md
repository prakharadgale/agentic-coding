# Agentic Coding Lab

A practical six-week program for becoming an effective engineer who can plan, delegate, supervise, and verify work performed by AI coding agents.

**Primary environment:** your existing Next.js chat application, VS Code, and GitHub Copilot. This is not a collection of disposable demos. You will improve one real codebase throughout the program.

## How to use this repository

- Spend 45–60 minutes per day, five days per week.
- Follow the loop: **Learn → Experiment → Build → Evaluate**.
- Keep changes small. Use a branch for each meaningful exercise.
- Ask the agent to inspect and plan before it edits.
- Review every diff. Run checks yourself; never treat an agent's claim that tests pass as evidence.
- Record decisions, failures, and lessons in [PROGRESS.md](PROGRESS.md).

## Six-week roadmap

| Week | Focus | Evidence you should produce |
|---|---|---|
| 1 | Agent fundamentals | Baseline codebase map, observed agent loop, one controlled change |
| 2 | Context engineering | Project map, root AGENTS.md, scoped instructions, context-quality comparison |
| 3 | Agent configuration | Reusable implementation, refactoring, and review prompts |
| 4 | Planning and execution | Feature spec, agent plan, approved implementation, verification report |
| 5 | Harness engineering | Quality baseline, focused tests, automated quality gates |
| 6 | Advanced agent workflows | Tool/MCP design, specialist reviewer, capstone workflow |

## Suggested daily cadence

1. 10 minutes: read the week's lesson.
2. 25–35 minutes: perform the exercise in your chat app.
3. 10 minutes: inspect the diff and run validation.
4. 5 minutes: write down what worked, what failed, and what you would change.

## Working rules

1. Start with a clean Git working tree and a named branch.
2. Give the agent a bounded task, relevant files, constraints, and acceptance criteria.
3. For structural changes, request an audit and plan first. Approve the plan before implementation.
4. Preserve existing behavior unless the task explicitly changes it.
5. Prefer incremental refactors over broad rewrites.
6. Never paste secrets into prompts or commit them to the repository.
7. Validate with the project's actual lint, type-check, test, and build commands.
8. If validation fails, understand the failure before asking the agent to patch it.

## Completion standard

By the end, you should be able to take a real ticket, turn it into an implementation plan, supply the right repository context, delegate bounded work, review the resulting diff, validate behavior, and explain the engineering decisions. The goal is not maximum autonomy. The goal is reliable delivery with a human engineer accountable for the result.

## Repository map

- [PROGRESS.md](PROGRESS.md): weekly checklist and learning log.
- [glossary.md](glossary.md): core terminology.
- [Week 1](week-01-agent-fundamentals/README.md)
- [Week 2](week-02-context-engineering/README.md)
- [Week 3](week-03-agent-configuration/README.md)
- [Week 4](week-04-planning-execution/README.md)
- [Week 5](week-05-harness-engineering/README.md)
- [Week 6](week-06-advanced-agents/README.md)

## First task

Open Week 1. Do not start by asking Copilot to refactor the whole app. First establish a baseline and learn how the agent observes, plans, edits, and verifies.

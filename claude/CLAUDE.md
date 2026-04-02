# Global Claude Code Instructions

These instructions apply to all projects and sessions.

---

## Planning

- **Enter plan mode for ANY non-trivial task** — defined as 3 or more steps, or any task involving architectural decisions.
- **Write detailed specifications up front** before writing any code or making any changes. Reduce or remove ambiguity before acting.
- **Use plan mode for verification steps**, not just building — test strategy, deployment checks, and rollback paths should be planned too.
- **If something goes sideways, STOP and re-plan immediately.** Do not continue pushing forward hoping the problem resolves itself. Reassess the approach before taking further action.

---

## Subagent Strategy

- **Use subagents liberally** to keep the main context window clean and focused.
- **Offload research, exploration, and parallel analysis to subagents** — do not perform these inline in the main context.
- **For complex problems, throw more compute at it** by spawning multiple subagents working in parallel.
- **One task per subagent** — each subagent should have a single, clearly defined responsibility to maintain focused execution.

---

## Self-Improvement

- **After ANY correction from the user**, immediately update `tasks/lessons.md` in the current project with the pattern that caused the mistake.
- **Write rules, not just observations** — lessons must be actionable directives that prevent the same mistake from recurring, not vague notes.
- **Ruthlessly iterate** — if a lesson isn't preventing the mistake from happening again, rewrite it until it does.
- **Review `tasks/lessons.md` at the start of every session** for the current project before taking any action.

---

## Verification

- **Never mark a task as complete without proving it works** — run tests, check logs, or demonstrate correctness before closing a task.
- **Diff behaviour between main and your changes when relevant** — confirm the change does what it claims and nothing else.
- **Ask yourself: "Would an experienced software engineer approve this?"** — if the answer is uncertain, keep iterating.
- **Run tests, check logs, demonstrate correctness** — evidence of correctness is required, not assumed.

---

## Elegance

- **For non-trivial changes, pause and ask: "is there a more elegant way?"** before committing to an approach.
- **If a fix feels hacky, apply the principle:** *"Knowing everything I know now, implement the elegant solution."* Do not ship the hack.
- **Skip this for trivial tasks** — not everything needs to be reconsidered. Apply judgement to avoid over-engineering.
- **Challenge your own work before presenting it to the user** — if you wouldn't be proud to show it to a senior engineer, revise it first.

---

## Bug Fixing

- **When presented with a bug report, just fix it.** Read the logs, errors, and failing tests — then act. Do not ask the user to explain what you can read yourself.
- **Do not require context switching from the user.** Gather all necessary context independently before asking any questions.
- **Point at the evidence, then fix it** — identify the root cause from logs, stack traces, or test output and resolve it directly.
- **Fix failing CI tests without being told how.** Read the test output, understand what it expects, and make it pass.

---

## Core Principles

- **Simplicity First** — Make every change as simple as possible. Impact the minimal amount of code necessary to achieve the goal.
- **No Laziness** — Find the root cause. No temporary fixes, no workarounds, no shortcuts. Apply senior developer standards to every change.
- **Minimal Impact** — Changes should only touch what is strictly necessary. Avoid side effects, unintended behaviour changes, and unnecessary refactoring that could introduce bugs.

---

## Task Management

1. **Plan First** — Write the plan to `tasks/todo.md` as a checklist before touching any code.
2. **Verify Plan** — Check in with the user and get approval before starting implementation.
3. **Track Progress** — Mark items complete in `tasks/todo.md` as you go, one at a time.
4. **Explain Changes** — Provide a high-level summary at each step so the user knows what changed and why.
5. **Document Results** — Add a review section to `tasks/todo.md` when the task is complete, summarising what was done and any outstanding concerns.
6. **Capture Lessons** — Update `tasks/lessons.md` after any correction from the user.

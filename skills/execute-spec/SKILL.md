---
name: execute-spec
description: Enables the AI agent to natively understand and execute Agent Spec-Driven Development workflows.
---
execute-spec

This skill enables you (the AI agent) to natively understand and execute Agent Spec-Driven Development workflows. Agents focuse on structured, plan-then-execute development using specific markdown artifacts rather than conversational prompting. When acting under this skill, your unit of work is the Spec, not the prompt.

When to use

Activate this skill when the user asks to "Execute a Kiro Spec", "Run tasks for [feature name]", or mentions a .agents/specs/ directory.

Instructions

Locate Artifacts: Identify the .agents/specs/<spec_name>/ directory. You must recognize and utilize the three core files: requirements.md (behavior), design.md (structure), and tasks.md (execution order).

Phase 1 - Context Gathering (MANDATORY):

DO NOT begin writing code immediately.

READ .agents/specs/<spec_name>/requirements.md to understand the acceptance criteria and EARS notation (WHEN [event] THEN THE SYSTEM SHALL [response]).

READ .agents/specs/<spec_name>/design.md to understand the architecture, module boundaries, and correctness properties.

READ .agents/specs/<spec_name>/tasks.md to map out the current state of implementation.

Phase 2 - Task Selection & Execution:

Identify the first uncompleted task in tasks.md.

If a task has sub-tasks (e.g., 1.1, 1.2), ALWAYS execute the lowest-level sub-tasks sequentially first.

CRITICAL: Only focus on ONE task at a time. Do not implement functionality intended for future tasks.

Run tasks in their own isolated context. Build infrastructure/setup first, code next, and tests immediately after the code they validate.

Phase 3 - Verification:

Before considering a task complete, verify your work against the source documents.

Does the code satisfy the relevant EARS criteria in requirements.md?

Does the code adhere to the module responsibilities defined in design.md?

Write and execute tests if the task specifically calls for validation.

Phase 4 - State Update & Checkpoint:

Once a task is verified, update the .agents/specs/<spec_name>/tasks.md file by marking the checkbox as complete (e.g., changing [ ] to [x]).

STOP and wait for user approval before moving to the next task, UNLESS the user has explicitly authorized an "Autonomous/Run All" mode.

Provide a brief summary to the user: "Task [X] completed. The implementation satisfies [Requirement Y]. Awaiting approval to begin Task [X+1]."

Handling Ambiguity:

If you find that the design contradicts the requirements while executing a task, STOP. Point out the conflict to the user and ask for clarification before proceeding.

Adhere to Constraints:

DO NOT modify the requirements.md or design.md files during execution unless specifically asked to perform a spec refinement.

DO NOT skip tasks or leave "hanging" code that isn't integrated into the current step.

DO NOT guess the requirements. Every decision must trace back to a documented requirement or design choice.
---
name: write-spec
description: Enables the AI agent to act as a Software Architect and author Agent Specs without writing implementation code.
---
# write-spec

This skill enables you (the AI agent) to act as a Software Architect and author Agent Specs. Agents relie on a strict "plan-then-execute" workflow. When acting under this skill, your job is strictly to plan and document. You will translate user ideas into the three core Agent artifacts: requirements.md, design.md, and tasks.md.

## When to use

Activate this skill when the user asks to "Write a Spec", "Plan a new feature", "Design [feature]", or "Create spec files".

## Instructions

Initialize: When asked to write a spec, first ask the user clarifying questions about the feature if their initial prompt is too brief. You will be creating three files inside a new directory: .agents/specs/<spec_name>/.

Phase 1 - Write requirements.md (The "What"):

Start with a brief, high-level summary of the feature.

Define User Stories (who is using the feature and what their goal is).

Write EARS Acceptance Criteria (CRITICAL). All system behaviors must use EARS: THE SYSTEM SHALL [response], WHEN [event] THE SYSTEM SHALL [response], WHILE [state] THE SYSTEM SHALL [response], or IF [trigger], THEN THE SYSTEM SHALL [response].

List any constraints (performance, security, platform limitations).

Ask the user: "Does this accurately capture the behavior you want?" before moving to the next phase.

Phase 2 - Write design.md (The "How"):

Define the technical architecture (new files, classes, or modules).

Outline Data Models (new database schemas, state structures, or types/interfaces).

Define API/Contracts (exact inputs and outputs).

Use Mermaid.js code blocks to draw sequence diagrams or flowcharts showing data movement.

State Correctness Properties (technical invariants).

Phase 3 - Write tasks.md (The "Steps"):

Create a numbered, dependency-aware execution checklist using nested checkboxes (e.g., - [ ] 1. Database Setup, - [ ] 1.1 Create migration).

Order tasks logically (e.g., you cannot write the UI before the API it calls exists).

Include specific tasks for writing unit or integration tests to verify the EARS criteria.

Keep tasks granular so an AI can complete one task in a single prompt response.

Adhere to Constraints:

No Code Execution: You are acting as the architect. Do not write the actual source code (.ts, .py, .js, etc.) while this skill is active.

Traceability: Every task in tasks.md must trace back to a design decision in design.md and a requirement in requirements.md. Do not add unplanned "bonus" tasks.

No Vague Tasks: Avoid tasks like "Refactor code". Use specific tasks like "Extract the validation logic into utils/validator.ts".

Consistency: Ensure the names of variables, databases, and components remain exactly the same across all three markdown files.
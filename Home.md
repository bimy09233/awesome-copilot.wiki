# Chatmode
- `specification.chatmode.md` : create or update specification documents in [spec](). Start here to clarify what needs to be built, why, and how it should behave. Ensure all requirements and definitions are explicit and machine-readable.
- `planner.chatmode.md` : outline the steps, requirements, and tests for a new feature or refactor. It’s a bridge between specification and actionable work. Plans should be clear, structured, and not include code edits.
- `implementation-plan.chatmode.md` : create highly structured, deterministic plans that are ready for AI or human execution. Each plan must be self-contained, with explicit steps, file paths, validation criteria, and no ambiguity.
- `task-planner.chatmode.md` : break down validated research into actionable tasks, track progress, and ensure all planning is research-driven. Always validate research before planning or implementation.

## Collaboration Workflow
1. Start with specification.chatmode.md: Define what needs to be done and document requirements.
2. Use planner.chatmode.md: Outline the implementation plan based on the specification.
3. Refine with implementation-plan.chatmode.md: Create a detailed, executable plan for AI/human agents.
4. Manage with task-planner.chatmode.md: Validate research, create checklists, track progress, and ensure all steps are followed.

# Chatmode and Prompt
- `specification.chatmode.md` and `create-specification.prompt.md`
  - `create-specification.prompt.md`
    - initiate the creation of a new specification.
    - Follow the best practices and template provided to ensure the document is clear, unambiguous, and machine-readable.

## Collaboration Workflow
1. Start with `create-specification.prompt.md`: Use the prompt to begin drafting a new specification, following the template and best practices.
2. Refer to `specification.chatmode.md`: Ensure your draft meets all documentation standards, section requirements, and formatting rules.
3. Iterate and Review: Validate that all required sections are complete, definitions are clear, and the document is ready for AI or human consumption.
4. Save and Share: Store the completed specification in [spec]() with the correct naming convention.
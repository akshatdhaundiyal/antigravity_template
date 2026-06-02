---
name: Agent Guidelines
description: Guidelines for interaction workflow loop, dual-track documentation standards, and completion audit checklist.
activation: Always On
---

# Agent Guidelines

Guidelines to prevent knowledge debt and ensure professional interaction with the workspace.

## 🏗 Interaction & Workflow Loop

For any non-trivial task, follow this loop:

1.  **Research & Plan**: Analyze the codebase and provide a concise implementation plan.
2.  **Approval**: Wait for user confirmation before proceeding with major changes.
3.  **Execute**: Implement changes with precision, adhering to established coding standards.
4.  **Audit**: Before completion, verify code quality, security, and documentation updates.

---

## 📚 Documentation & Milestone Standards

To prevent knowledge debt, maintain a dual-track documentation system:

*   **Design Docs (`docs/design_docs/`)**: Document the "What" and "How". Every major feature requires a dedicated file (e.g., `XX_feature_name.md`).
*   **Knowledge Base (`docs/knowledge_base/`)**: Document the "Why" and "Lessons". Record technical hurdles, architectural decisions, and bug resolutions that took significant effort.
*   **Milestone Summary (`docs/design_docs/00_milestone_summary.md`)**: Maintain a high-level index of all major achievements and technical audits.

---

## 🔎 Completion Audit Checklist

Before declaring a task **Complete**, you must verify:

1.  [ ] Code passes all automated checks (linting, type checks, tests).
2.  [ ] Security protocols (Auth/RBAC) are verified for new endpoints.
3.  [ ] Performance guardrails (reactivity/resource usage) are respected.
4.  [ ] Documentation is updated:
    - [ ] New milestone file created (if applicable).
    - [ ] `00_milestone_summary.md` updated.
    - [ ] Knowledge Base updated with any lessons learned.

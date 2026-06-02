---
name: Coding Standards
description: Core engineering principles, type integrity, state management, and separation of concerns guidelines.
activation: Always On
---

# Coding Standards

These standards ensure maintainability, security, and performance across all projects.

## 🛠 Tech Stack Manifest

*   **Runtime/Package Management**: [PLACEHOLDER]
*   **Backend Framework**: [PLACEHOLDER]
*   **Frontend Framework**: [PLACEHOLDER]
*   **Styling Engine**: [PLACEHOLDER]
*   **Database Engine**: [PLACEHOLDER]

---

## 🏗 General Engineering Principles

### 1. Type Integrity
- **Strict Typing**: Use strict type hints and interfaces. Avoid `any` or `dynamic` types unless explicitly justified and documented.
- **Validation**: Every external interface (API, DB, Config) must have a validation layer.

### 2. State Management
- **Modular Design**: Split state by domain or feature. Avoid monolithic global states.
- **Controlled Mutations**: All state changes must be performed via dedicated actions or methods to ensure traceability.

### 3. Separation of Concerns
- **Logic Location**: Business logic belongs in services/actions, UI logic in components, and data logic in models/CRUD utilities.
- **No Leaky Abstractions**: Components should not know about the internals of the database or complex service logic.

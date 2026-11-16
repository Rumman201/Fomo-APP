---
name: final-architecture-and-risk-review
description: Architecture consistency, dependency direction, circular reference elimination, and risk register governance.
---

# Final Architecture & Risk Review Skill

## Purpose
Performs continuous architectural governance, ensuring modular boundaries are preserved, dependency directions point inwards towards domain models, and technical risks are tracked with actionable mitigations.

## Core Directives
1. Verify unidirectional dependency graph: Presentation -> Domain <- Data.
2. Ensure Android-agnostic domain layer that contains pure Java/Kotlin business logic.
3. Validate all cryptographic, storage, and networking layers against zero-trust architectural principles.
4. Keep the Master Risk Register (`07-risk-register.md`) and Architecture Decision Records (`08-architecture-decisions.md`) strictly aligned with code realities.

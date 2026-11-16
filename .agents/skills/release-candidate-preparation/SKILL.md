---
name: release-candidate-preparation
description: Release candidate compilation, ProGuard/R8 verification, APK artifact hashing, and production readiness certification.
---

# Release Candidate Preparation Skill

## Purpose
Directs the packaging, optimization, cryptographic verification, and readiness assessment of the final production release candidate.

## Core Directives
1. Build reproducible, minified release artifacts using ProGuard/R8 with zero reflection/serialization regressions.
2. Calculate and verify cryptographic SHA-256 digests for all generated APK binaries.
3. Validate that Android Lint produces zero errors and zero fatal warnings.
4. Package complete traceability documentation and release notes for final certification.

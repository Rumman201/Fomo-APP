---
name: immutable-artifact-verification
description: Source revision pinning, release artifact packaging, SHA-256 digest computation, dependency lockfile consistency, and test-to-artifact mapping.
---

# Immutable Artifact Verification Skill

## Purpose
Guarantees the traceability and cryptographic immutability of the production release candidate, ensuring test evidence maps strictly to the exact binary distributed to users.

## Core Directives
1. Bind every verification result to an immutable tuple: (Git Commit SHA, Artifact Path, SHA-256 Digest).
2. Forbid certifying an artifact whose source has changed subsequent to test execution.
3. Validate reproducible build environments, ProGuard/R8 dictionary mappings, and resource shrinker outputs.
4. Record release metadata into a structured, machine-verifiable release manifest.

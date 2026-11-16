---
name: final-audit-evidence-packaging
description: Test result indexing, evidence integrity validation, version mapping, sensitive-data redaction, and release report synthesis.
---

# Final Audit Evidence Packaging Skill

## Purpose
Synthesizes and organizes all empirical test execution outputs, static analysis reports, and binary digests into an immutable evidence package supporting the final certification decision.

## Core Directives
1. Index all test execution outputs (unit, integration, chaos, red-team) with timestamped records.
2. Verify cryptographic digests of build outputs and test artifacts.
3. Redact any sensitive credentials or environment keys from published logs and documentation.
4. Maintain a bidirectional traceability index connecting requirements, test cases, and release gates.

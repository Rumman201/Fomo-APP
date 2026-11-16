---
name: release-blocker-remediation
description: Systematic diagnosis, root-cause isolation, and zero-side-effect fixing of critical defects and release blockers.
---

# Release Blocker Remediation Skill

## Purpose
Establishes a rigorous, controlled protocol for diagnosing, fixing, and verifying any defects that jeopardize system stability, security, or data integrity before production certification.

## Core Directives
1. Execute the 12-step autonomous defect remediation protocol for any verified defect.
2. Require reproduction in a focused test harness prior to applying code modifications.
3. Design minimal-diff corrective patches that strictly preserve existing API contracts.
4. Verify non-regression across all surrounding systems and dependencies.

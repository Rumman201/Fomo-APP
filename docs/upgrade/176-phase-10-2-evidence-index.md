# 176 — Phase 10.2: Verification Evidence Index

## Executive Summary
This document indexes all verification evidence, command outputs, test result files, static analysis reports, and binary artifacts collected during Phase 10.2.

---

## 1. Primary Evidence Repository

- **Automated Unit & Integration Test Results**:
  - Location: `app/build/test-results/testDebugUnitTest/`
  - Total Tests: 140
  - Pass Count: 140
  - Failures: 0 | Errors: 0 | Skipped: 0
  - Evidence Level: **LEVEL A (Executed and Independently Verified)**
- **Android Lint Static Quality Report**:
  - Command: `./gradlew lintDebug`
  - Output: 0 Errors, 0 Fatal Warnings
  - Evidence Level: **LEVEL A (Executed and Independently Verified)**
- **Production Release Candidate Artifact**:
  - File: `app/build/outputs/apk/release/app-release-unsigned.apk`
  - Size: 2,778,890 bytes (~2.65 MB)
  - Cryptographic Digest: `A36A4959F4281303CFE1C9CD42D922D53A1AD4424051DA961281243F067335E9`
  - Evidence Level: **LEVEL A (Generated and Cryptographically Bound)**
- **Documentation & Runbooks**:
  - Location: `docs/upgrade/` (Docs 01–181) & `docs/operations/runbooks/`
  - Evidence Level: **LEVEL B / LEVEL C**

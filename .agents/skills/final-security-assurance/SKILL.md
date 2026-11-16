---
name: final-security-assurance
description: Phase 6 security control validation, cryptographic storage verification, transport pinning, injection defense, and residual vulnerability auditing.
---

# Final Security Assurance Skill

## Purpose
Executes an adversarial security evaluation of the application, verifying that all cryptographic, network transport, component export, and data isolation controls are enforced.

## Core Directives
1. Verify AndroidKeyStore AES-256-GCM authenticated encryption for all stored sensitive credentials and preferences.
2. Verify network security config (`cleartextTrafficPermitted="false"`) and OkHttp certificate pinning.
3. Validate Android manifest attack surface: confirm all application components declare `android:exported="false"`.
4. Audit input sanitizers against SQLi, XSS, and prompt manipulation attacks.

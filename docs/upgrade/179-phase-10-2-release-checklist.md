# 179 — Phase 10.2: Approval-Ready Release Checklist & Deployment Plan

## Executive Summary
This document provides the operational deployment checklist, execution steps, and verification procedures for the production release owner.

---

## 1. Pre-Deployment Verification Checklist

- [x] **Source Revision Pinned**: Commit `e5478c5e639c5fd5f59fe54377b824de9564727c`.
- [x] **All Tests Passing**: 140 / 140 automated tests passing with 100% pass rate.
- [x] **Android Lint Clean**: 0 errors, 0 fatal warnings.
- [x] **Release Binary Compiled**: `app-release-unsigned.apk` (2,778,890 bytes).
- [x] **SHA-256 Digest Verified**: `A36A4959F4281303CFE1C9CD42D922D53A1AD4424051DA961281243F067335E9`.
- [x] **ProGuard/R8 Mapping Saved**: Mapping file archived for crash de-obfuscation.
- [x] **Rollback Runbook Verified**: Staged rollout halting protocol ready.

---

## 2. Release Execution Procedure

1. **Production Signing**:
   ```bash
   apksigner sign --ks fomo-release-keystore.jks \
     --ks-key-alias fomo-release \
     --out app/build/outputs/apk/release/app-release-signed.apk \
     app/build/outputs/apk/release/app-release-unsigned.apk
   ```
2. **Signature Verification**:
   ```bash
   apksigner verify --verbose app/build/outputs/apk/release/app-release-signed.apk
   ```
3. **Google Play Staged Rollout**:
   - Stage 1: Deploy to Internal Test Track (Immediate verification).
   - Stage 2: 5% Staged Rollout (Monitor crash rate for 24 hours).
   - Stage 3: 20% Staged Rollout (Monitor SLI/SLO metrics).
   - Stage 4: 100% Full Production Rollout.

---

## 3. Post-Deployment Verification Plan
- Monitor Google Play Vitals crash rate (Must remain < 0.1%).
- Verify that `HealthCheckService` reports zero KeyStore or database access failures.
- Verify that Open-Meteo API response times remain < 500ms on client devices.

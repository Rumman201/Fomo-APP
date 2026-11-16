# 170 — Phase 10.2: Rollback Protocols, Disaster Recovery & Data Restoration

## Executive Summary
This document audits the disaster recovery protocols, database restoration scripts, and rollback procedures established for the application.

---

## 1. Disaster Recovery & Backup Tooling

- **Database Backup & Restoration**: Audited `scripts/backup_restore_db.ps1` and `scripts/backup_restore_db.sh`.
  - Supports automated extraction of `fomo_weather.db`, `fomo_weather.db-shm`, and `fomo_weather.db-wal` from attached ADB test devices.
  - Verifies database integrity via SQLite `PRAGMA integrity_check` prior to restoration.
- **Data Protection Against ADB Exfiltration**: `res/xml/backup_rules.xml` excludes production user databases and hardware-encrypted preferences from unauthorized cloud and ADB backups.

---

## 2. Release Rollback Protocols
- **Client Rollback Invariant**: Native mobile applications cannot be forcibly rolled back once installed on client hardware.
- **Roll-Forward Strategy**: Documented in `docs/operations/runbooks/rollback-procedure.md`. In the event of a catastrophic production issue, a forward hotfix release is built, version-bumped, and deployed via Google Play Staged Rollouts.
- **Staged Rollout Halting**: Production releases commence at a 5% canary cohort; any spike in crash rate (>0.1%) triggers an immediate halt via Google Play Console.

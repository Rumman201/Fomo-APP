# 180 — Phase 10.2: Final Operational Handoff & Maintenance Guide

## Executive Summary
This document provides the operational handoff, architecture overview, maintenance schedules, and incident management procedures for long-term ownership of the Fomo application.

---

## 1. Technical Architecture & Component Map

- **Presentation Layer (`com.example.fomo.ui.*`)**:
  - `MainActivity`: Central weather dashboard using ViewBinding.
  - `WeatherViewModel`: Exposes reactive LiveData state.
  - `HourlyAdapter`: Efficient horizontal forecast list with ViewHolder recycling.
  - `CitySearchBottomSheetDialog`: Material Design 3 city search and favorites picker.
- **Domain Layer (`com.example.fomo.domain.*`)**:
  - `AtmosphericIntelligenceService`: Pure on-device Steadman apparent temperature and activity scoring.
  - `WeatherAiAdvisor`: Structured briefing generation with deterministic rules and prompt defense.
  - `WeatherAutomationEngine`: Event-driven trigger evaluations with 60-minute suppression cooldown.
  - `IotWeatherStationService`: PWS sensor telemetry ingestion with IEEE 754 NaN guards.
- **Data Layer (`com.example.fomo.data.*`)**:
  - `OfflineFirstWeatherRepository`: Multi-tier caching (L1 RAM + L2 Room SQLite + L3 Retrofit).
  - `ApiClient`: Configures Retrofit, OkHttp connection pooling, 15s timeouts, and certificate pinning.
  - `FomoDatabase`: Jetpack Room ORM version 2 managing `CityEntity` and `AutomationEntity`.
- **Security & Core (`com.example.fomo.security.*`, `core.*`)**:
  - `SecureKeystoreManager`: Hardware-backed AndroidKeyStore AES-256-GCM authenticated encryption.
  - `AppExecutors`: Centralized bounded thread pools preventing main thread starvation.
  - `HealthCheckService` & `AppMetricsCollector`: Startup diagnostics and SLI/SLO tracking.

---

## 2. Developer Workflow & Routine Commands

```bash
# Compile and run all unit and regression tests
./gradlew testDebugUnitTest

# Execute Android Lint static code analysis
./gradlew lintDebug

# Compile minified production release candidate APK
./gradlew assembleRelease

# Compute SHA-256 digest of release APK
Get-FileHash app/build/outputs/apk/release/app-release-unsigned.apk -Algorithm SHA256
```

---

## 3. Maintenance Cadence
- **Monthly**: Review and update dependencies in `gradle/libs.versions.toml`. Check security advisories.
- **Quarterly**: Audit OkHttp certificate pinning hashes against upcoming Open-Meteo SSL renewals.
- **Bi-annually**: Execute backup and restoration drills using `scripts/backup_restore_db.*`.

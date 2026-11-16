---
name: final-iot-firmware-hardening
description: Ambient telemetry validation, sensor range bounds, IEEE 754 NaN/Infinity guards, micro-batch processing, and device identity security.
---

# Final IoT & Firmware Hardening Skill

## Purpose
Secures the personal and ambient IoT weather station ingestion pipeline against corrupted telemetry, malicious payloads, sensor drift, and denial-of-service bursts.

## Core Directives
1. Strictly guard all floating-point inputs against IEEE 754 `Double.NaN`, `PositiveInfinity`, and `NegativeInfinity`.
2. Enforce physical sanity bounds for all environmental telemetry (temperature -90°C to +60°C, wind 0 to 300 km/h, direction 0° to 360°).
3. Validate device authentication tokens, timestamp freshness, and deduplicate sensor reports within sliding time windows.
4. Process sensor micro-batches efficiently without memory leaks or UI thread contention.

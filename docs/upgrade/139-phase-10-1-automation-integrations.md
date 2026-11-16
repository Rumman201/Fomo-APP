# 139 — Phase 10.1: Automation Engine & External Integrations

## Executive Summary
This document records the architectural and operational state of the intelligent automation system (`WeatherAutomationEngine`) and third-party integrations.

---

## 1. Automation State Machine & Triggers

- **Supported Metrics**: `TEMPERATURE`, `WIND_SPEED`, `RAIN_PROBABILITY`, `HUMIDITY`, `UV_INDEX`.
- **Supported Operators**: `>`, `>=`, `<`, `<=`, `==`.
- **Rate-Limiting & Cooldown Protection**:
  - Each rule maintains a `cooldownUntil` timestamp in Room (`AutomationEntity`).
  - Upon firing, the automation engine applies a 60-minute suppression cooldown to prevent notification floods.
- **Idempotency**: Rule execution evaluates against current atomic weather snapshots and records execution events in memory.

---

## 2. External Integration Boundaries

- **Open-Meteo Geocoding API**: Resolves city queries to coordinates with query debouncing (300ms) to conserve network bandwidth and prevent rate limiting.
- **Open-Meteo Forecast API**: Fetches current, hourly, and daily meteorological forecasts via secure HTTPS.
- **Zero-Failure Fallback**: If external providers return HTTP 429 (Rate Limit) or 5xx (Upstream Outage), the system switches seamlessly to cached Room data without crashing or displaying empty screens.

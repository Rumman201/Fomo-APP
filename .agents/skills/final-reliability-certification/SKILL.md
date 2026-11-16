---
name: final-reliability-certification
description: Load verification, fault injection testing, circuit breaker recovery, offline-first fallback, and performance budget validation.
---

# Final Reliability Certification Skill

## Purpose
Certifies the stability and resilience of the system under stressful, degraded, and chaotic operating conditions, ensuring zero data loss and seamless offline fallback.

## Core Directives
1. Verify 3-state circuit breaker fast-failing during upstream network outages.
2. Confirm offline degradation: immediate fallback to Room SQLite database upon network loss.
3. Validate multi-tier cache hit latency (< 2ms) and cold start budgets (< 1,500ms).
4. Verify bounded executor concurrency (`AppExecutors`) under simulated load spikes.

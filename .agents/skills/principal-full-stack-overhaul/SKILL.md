---
name: principal-full-stack-overhaul
description: Cross-layer full-stack refinement across Android ViewBinding UI, Room ORM persistence, Retrofit REST networking, and domain services.
---

# Principal Full-Stack Overhaul Skill

## Purpose
Directs end-to-end technical refinement, eliminating impedance mismatches between database entities, API data transfer objects, domain models, and UI state representations.

## Core Directives
1. Enforce strict encapsulation between UI, Domain, and Data tiers.
2. Eliminate UI thread disk/network I/O; ensure all background tasks utilize bounded dispatchers (`AppExecutors`).
3. Maintain zero data loss and safe fallback mechanisms across offline and degraded network states.
4. Guarantee atomic database operations, indices optimization, and type-safe payload serialization.

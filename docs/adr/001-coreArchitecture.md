# ADR-001: Core Architecture & Domain Rules

**Status:** Accepted  
**Date:** 2026-12-17  

## Context
We are building a fault-tolerant, multi-vehicle C2 and telemetry engine in pure Java with deterministic black-box replay and a JavaFX UI.

## Decisions

1. **Hexagonal Core (3 In / 3 Out Ports):** Core domain is isolated from JavaFX, PostgreSQL, and Python sockets via responsibility-based ports (Telemetry, Command, Clock / UI, Event Store, Vehicle TX).
2. **Normal vs. Emergency Return:** Separated `Completed` and `Failsafe` states to prevent false alarms and metric pollution.
3. **Reconnect Safety:** `Disconnected` vehicles always recover into `Failsafe`, never directly into `InMission`.
4. **Timeout Scope:** `Idle` and `Failed` vehicles are excluded from heartbeat timeout checks to avoid noise.
5. **Single `Failed` State:** Failure reasons are stored locally inside `Failed` (avoiding class explosion); recovery is triggered periodically via the external `Clock` port.
6. **Auto-Reset + Toast Alerts:** `Failsafe → Idle` resets automatically on base arrival to avoid operator bottlenecks, paired with a dismissible toast alert to prevent silent failures.
7. **Sequence Tracking in `Vehicle`:** `lastSequenceNumber` lives inside `Vehicle` to drop stale packets and keep replay state self-contained.
8. **No-Op Replay Isolation:** Replay runs on a fresh orchestrator instance with `NoOp` adapters on Event Store and Vehicle TX ports—zero `if (isReplay)` branches in core.
9. **Chunked Replay Reads:** Historical events are fetched in batches (e.g., 20K chunks) to trade a small memory footprint for drastically fewer DB queries.

## Trade-offs
* More boilerplate (ports + adapters) upfront, paid back in full testability without sockets, DB, or UI.
* Auto-resetting from `Failsafe` trades a hard manual safety gate for operational speed at fleet scale.
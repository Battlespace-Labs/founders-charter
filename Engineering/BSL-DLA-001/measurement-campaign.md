# Measurement campaign and acceptance plan

Planned window: Sunday 2026-12-13 evening, after return and at Patrick's convenience. No automated schedule or configuration change. Owner: Patrick for physical work; agent for evidence reconciliation. Physical location map and completed telemetry remain outside public Git.

## Safe first pass

1. Record observation time/timezone, observer, device role, exact model, OS/firmware, interfaces, adapter ratings, existing UPS and cables by domain. Avoid photos containing serials, QR codes, credentials or addresses in repository artifacts.
2. Inspect existing settings without changing them: workstation FileVault state, Remote Login/screen-sharing state, sleep and restart behavior settings; gateway model and LAN subnet privately; existing storage/backup job status. Record unknowns rather than enabling features.
3. Trace existing physical network: WAN termination → router → essential switches → endpoints. Record link speed and dependencies privately. Distinguish gateway internet service from actual overlay readiness; do not assume carrier-grade NAT from service name alone.
4. Use a correctly rated plug-in meter only where it can be inserted without interrupting active storage, security or required connectivity. If insertion requires interruption, mark measurement blocked and defer to an approved window. Do not improvise mains wiring.
5. Observe idle at least 15 minutes; typical workload at least 30 minutes if already safe and representative. Sustained stress tests and forced startup/outage tests require separate approval. Record W average/peak, Wh, duration, state and meter accuracy; approximate average W = Wh / hours is a cross-check. A slow meter cannot establish transient surge.
6. Measure essential gateway/security/switch loads and compute/peripheral loads separately, then combined domains when non-disruptive. Do not sum separately measured peaks as a measured simultaneous peak. Missing NAS hardware remains an estimate.
7. Overlay/throughput observations are deferred until an approved overlay exists. Then record direct/relay path, both directions, duration, tool/version, Wi-Fi/wired state and concurrent load. Capacity-consuming throughput tests need a suitable window; no WAN saturation tonight by default.

## Local measurement worksheet

Use the [blank CSV](measurements.csv) outside Git for completed readings. Record observation and collection timestamps separately, evidence class, method, meter model/accuracy, device/state, duration, watts/Wh, uncertainty and evidence reference. Preserve raw readings and append corrections. No blanks interpreted as zero; use `not measured` with reason.

Minimum inventory roles: WAN termination, gateway, essential switch, security supply/hub where present, workstation, display, creative interface/peripherals, existing storage, existing power backup and mobile administrator. Exact assets and locations are user-reported until verified.

## Domain requirements worksheet

| Domain | Candidate authority | Replication rule proposed | Required before approval |
|---|---|---|---|
| Cleared engineering artifacts | Git | Reviewed commits; independent repository backup | Recovery objectives and backup custody |
| Research source datasets | Approved evidence store | One-way versioned replicas | Bytes, daily change, growth, classification, retention, RPO/RTO |
| Creative masters | Creative-work authority | Closed/checkpointed sessions only | Bytes, version history, restore application test, RPO/RTO |
| Generated indexes/cache | Rebuildable projection | Optional; regenerate from retained sources | Rebuild duration and retained lineage |
| Sensitive/restricted records | Existing authorized enclave | None newly authorized | Existing handling authority; no access expansion |

RPO is tolerable data loss in time; RTO is acceptable recovery duration ([disaster recovery](https://en.wikipedia.org/wiki/Disaster_recovery)). All numeric objectives and retention durations remain undecided.

## Acceptance test matrix — not yet executed

| ID | Scenario | Expected behavior / pass gate | Prerequisite |
|---|---|---|---|
| T01 | Authorized and unauthorized SSH/GUI | Allowed identity connects; all explicitly denied identities fail | Approved overlay/policy; owner present |
| T02 | Creative → interactive → autonomous modes | Checkpointed handoff; creative session preserved; approved resource limits hold | Approved scheduling and mode controls |
| T03 | Sleep / wake / logout / planned restart | Record service availability and any unlock intervention for each state | OS/support review; explicit restart approval |
| T04 | Cold start / utility return after depletion | Protected unlock and services recover by approved method; manual dependency documented | Explicit outage approval; local supervision |
| T05 | Brief outage | No interruption to essential coverage; compute remains within transfer tolerance | Approved test and fallback coverage |
| T06 | Extended outage | Compute/storage shutdown before exhaustion; security retains approved runtime | Measured loads; approved target and shutdown chain |
| T07 | Utility returns during shutdown before depletion | Deterministic restart path; no stranded off host or corruption | Approved supervised test |
| T08 | WAN loss / remote-path loss | Local workloads safe; external observer reports isolation; no unsafe recovery | Approved WAN test; security impact assessed |
| T09 | Storage restore to isolated destination | Hashes and application/metadata checks pass; measured RPO/RTO meet approval | Independent backup; disposable restore target |
| T10 | Thermal/disk/backup/service synthetic alert | Test signal received and acknowledged; no actual overheating or disk damage | Approved observer and destination |
| T11 | Stale observer / missing heartbeat | Missing telemetry identified; service fault not falsely diagnosed | Non-disruptive synthetic test harness |

Each test record needs prerequisites, approval reference, start/end, expected and observed result, pass/fail/blocked, evidence reference, human intervention and remediation. Unknown thresholds mean blocked acceptance, not a pass.

Stop for loss of security coverage, unexpected heat/noise, unprotected writes, unavailable local recovery, or any uncontrolled behavior. Restore previous approved configuration under supervision; preserve evidence and do not retry destructive steps automatically. A failed test reopens its package and dependent gates. No test in this matrix has been executed in this session.

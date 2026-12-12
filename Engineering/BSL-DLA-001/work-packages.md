# Work packages

Initiative: [#14](https://github.com/Battlespace-Labs/founders-charter/issues/14).

Status as of 2026-12-12. Design activity can proceed before predecessor acceptance; dependencies below are gates to final acceptance. Each package is owned operationally by the coordinating agent; Patrick owns consequential approvals and physical execution. No deployment gate is passed.

| ID | Work | Dependencies | Status |
|---|---|---|---|
| [WP-01](https://github.com/Battlespace-Labs/founders-charter/issues/15) | Architecture baseline | None | In progress — baseline reconciled; review pending |
| [WP-02](https://github.com/Battlespace-Labs/founders-charter/issues/16) | Asset inventory | [WP-01](https://github.com/Battlespace-Labs/founders-charter/issues/15) | In progress — passive host discovery partial |
| [WP-03](https://github.com/Battlespace-Labs/founders-charter/issues/17) | Networking | WP-01, WP-02 | Design started — deployment gated |
| [WP-04](https://github.com/Battlespace-Labs/founders-charter/issues/18) | Mac Studio modes | WP-02, WP-03 | Design started — target inaccessible |
| [WP-05](https://github.com/Battlespace-Labs/founders-charter/issues/19) | NAS | WP-01, WP-02 | Trade study started — capacity and objectives unknown |
| [WP-06](https://github.com/Battlespace-Labs/founders-charter/issues/20) | Power measurements | [WP-02](https://github.com/Battlespace-Labs/founders-charter/issues/16) | Blocked for secondary-site readings; protocol ready |
| [WP-07](https://github.com/Battlespace-Labs/founders-charter/issues/21) | Power resilience | WP-05, WP-06, WP-09 | Design started — selection gated |
| [WP-08](https://github.com/Battlespace-Labs/founders-charter/issues/22) | Monitoring | WP-02, WP-03 | Design started — alert delivery gated |
| [WP-09](https://github.com/Battlespace-Labs/founders-charter/issues/23) | Product trade study | WP-01, WP-02 | Preliminary study complete; shortlist pending measurements |
| [WP-10](https://github.com/Battlespace-Labs/founders-charter/issues/24) | Integration | WP-03, WP-04, WP-05, WP-07, WP-08, WP-09 | Test design initiated; execution deferred |

## WP-01 — Architecture baseline

Initiated: Dossier, logical topology, six proposed ADRs and conflict register prepared.

Acceptance: Patrick reviews site roles, conflicts, decision status and diagram; source lineage retained; no silent supersession.

Next action: Review the proposed architecture and conflicts.

## WP-02 — Asset inventory

Initiated: Local host observed; user-reported inventory separated; remaining hardware unknown.

Acceptance: Every in-scope asset has model, verified location, interface, firmware/OS, power supply, dependency, storage/backup role and evidence date; sensitive identifiers stay local.

Next action: Complete local physical labels and existing inventory reconciliation without scanning unknown networks.

## WP-03 — Networking

Initiated: Overlay alternatives, least-privilege test matrix and NAT questions drafted.

Acceptance: Approved access matrix; authorized SSH/GUI succeeds; unauthorized access denied; overlap resolved; direct/relay throughput and WAN failure/recovery recorded against approved thresholds.

Next action: Collect WAN/LAN facts privately; prepare approved deployment in a later window.

## WP-04 — Mac Studio modes

Initiated: Music, interactive and autonomous modes; recovery state matrix drafted.

Acceptance: Local owner validates mode transitions, workload suspension and resource limits; supported OS and creative tooling checked; sleep, reboot, cold start and UPS restoration recovery proven without weakening controls.

Next action: Record target OS and current security/power settings on return.

## WP-05 — NAS

Initiated: Single/dual NAS comparison and domain authority matrix drafted.

Acceptance: Approved usable capacity, growth, retention, RPO/RTO and authority per domain; versioned backup and isolated restore verified; no active creative-session bidirectional sync.

Next action: Measure domain sizes and obtain recovery/retention objectives.

## WP-06 — Power measurements

Initiated: Meter and load worksheet with uncertainty rules prepared.

Acceptance: Meter model/range/accuracy and timestamp recorded; idle >=15 min and typical >=30 min sampled where safe; average/peak W and Wh recorded by device and combined domain; missing startup peaks flagged.

Next action: Execute the safe portion of the Sunday campaign.

## WP-07 — Power resilience

Initiated: Separate power domains, runtime model and restoration tests drafted.

Acceptance: Approved runtime targets; manufacturer curve at measured load, watt/VA/surge and shutdown compatibility verified; supervised transfer, shutdown and both restoration sequences pass.

Next action: Use actual load data to evaluate vendor runtime curves.

## WP-08 — Monitoring

Initiated: Signal catalogue, external observer and fault classification proposed.

Acceptance: Approved destinations; power/WAN/temperature/disk/backup/service alerts and stale telemetry detected; site isolation distinguished from service fault; delivery and acknowledgement exercised.

Next action: Choose existing approved observer and notification destination.

## WP-09 — Product trade study

Initiated: Primary technical sources and elimination criteria captured.

Acceptance: Exact model/firmware compatibility, capacity/runtime evidence, dated cost including licenses/batteries/storage and approved budget compared; no unsupported product winner.

Next action: Build exact-model shortlist after inventory and measurements; obtain dated quotes only when relevant.

## WP-10 — Integration

Initiated: Failure matrix and stop/rollback rules prepared.

Acceptance: Every approved scenario has expected/observed results, duration, pass/fail and evidence; restore meets approved objectives; security coverage preserved; Patrick accepts residual risk.

Next action: Schedule supervised tests only after approval and prerequisites.

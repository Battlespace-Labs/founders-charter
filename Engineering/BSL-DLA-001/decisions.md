# Proposed architectural decision records

All records: proposed 2026-12-12; decision owner Patrick; supersedes none; deployment not authorized. An [architectural decision record](https://en.wikipedia.org/wiki/Architectural_decision) preserves context, alternatives and consequences. Sources and limitations are in the [trade study](trade-studies.md). Work-package acceptance is defined in the [register](work-packages.md).

## DLA-ADR-01 — Secure inter-site overlay

Context: remote administration must work with uncertain carrier-grade NAT and without public inbound administration.

Proposal: evaluate Tailscale first for an outbound-established, identity-controlled overlay. Restrict authorized mobile administrator to required workstation SSH and screen-sharing services; separate replication and monitoring identities. Default-deny unauthorized paths, review cumulative grants, device approval and identity-provider MFA. Do not enable subnet routing or exit nodes by default. Inspect overlapping subnets before considering routes.

Alternatives: plain WireGuard with a reachable, approved endpoint or hub offers explicit control but adds endpoint reachability, key lifecycle and routing operations; persistent keepalive does not itself solve two unreachable endpoints. A self-hosted coordination system adds maintenance; defer unless control or service constraints justify it. No product subscription is approved.

Consequences: managed coordination/relay dependency and possible relay throughput limits; exact plan eligibility unknown. An independently powered remote gateway may be needed for pre-unlock recovery, adding maintenance and attack surface.

Acceptance: WP-03 positive/negative access tests, direct/relay observations, both-direction transfer measurements, overlap review and revocation/recovery test. Patrick approves policy and external service boundary before deployment.

## DLA-ADR-02 — Workstation accessibility and recovery

Context: creative work and remote compute share a workstation. Sleep, restart, loss of power and FileVault lock are distinct states.

Proposal: explicit creative, interactive engineering and autonomous engineering modes. Creative mode suspends engineering workloads and heavy replication; mode switching checkpoints tasks and never kills active creative sessions. Autonomous scheduling requires resource limits and owner-approved windows. Use native SSH/screen sharing only through the approved access path. Keep FileVault and host security controls enabled.

Alternatives: physical assistance provides reliable unlock but limits unattended use; independent overlay gateway could provide a protected network route before host unlock; planned authenticated restart is not proof of cold-boot recovery. Disabling FileVault or exposing public SSH is excluded by constraints.

Consequences: supported OS and creative-tool compatibility must be checked before any update. Apple's documented SSH unlock after restart on supported Apple silicon/macOS does not prove that the host's own overlay is running before unlock, nor prove utility-loss recovery. No credentials or recovery material enter artifacts.

Acceptance: WP-04 state matrix covers awake, asleep, logged out, planned restart, cold boot, power restoration and exhausted UPS. Record human intervention and external dependencies in each case. Until tested, classify unattended recovery as unavailable.

## DLA-ADR-03 — Single versus dual NAS

Context: [network-attached storage](https://en.wikipedia.org/wiki/Network-attached_storage) is a candidate, not confirmed inventory. Capacity and recovery objectives are unknown.

Proposal: use single NAS plus genuinely independent recoverable backup as the comparison baseline; select dual NAS only if local access, availability or recovery evidence justifies the extra appliance, energy and administration. Neither RAID nor replication substitutes for independent backup.

Alternatives: dual NAS with selective versioned replication improves local availability but propagates mistakes without protected history; existing direct-attached storage plus independent backup may meet modest needs. Offline/immutable backup must have independent failure and administrative boundaries.

Consequences: dual systems add cost and consistency ownership. Capacity model must include live data, growth, version retention, rebuild/headroom and backup staging; no capacity is inferred from workstation disk size.

Acceptance: WP-05 approves capacity and [RPO/RTO](https://en.wikipedia.org/wiki/Disaster_recovery), restores representative files and metadata into an isolated destination, checks hashes and application usability, and measures recovery duration.

## DLA-ADR-04 — Information-domain authority and replication

Context: physical sites, Git repositories, source evidence and derived projections have different authority facets.

Proposal: one writable authority per dataset/domain, explicit read-only replicas, one-way versioned replication and documented promotion procedure. Versioned engineering artifacts remain Git-governed; research source data stays in its approved evidence store; creative masters stay under creative authority; caches are rebuildable only when lineage is retained. Domain-to-site placement remains a proposal pending inventory and recovery objectives.

Alternatives: universal bidirectional sync is operationally convenient but creates conflict/deletion propagation and active-session risk. One universal store conflicts with current facet separation. Neither is adopted.

Consequences: active creative sessions must close/checkpoint before backup; replicas are not promoted automatically during partition. Failback requires reconciliation with preserved history. Restricted data is excluded from replication until an already authorized handling procedure applies.

Acceptance: domain matrix records owner, source of truth, replica permissions, retention approval, RPO/RTO, restore evidence and failover/failback authority. No policy-defined protected data is introduced into Git.

## DLA-ADR-05 — Independent power domains

Context: security and essential routing must not depend on compute runtime or shutdown.

Proposal: separate security/network and compute/storage backup-power domains. Include every essential upstream powered component in the security budget; isolate shutdown control so compute depletion cannot cut security power. Use measured loads and vendor runtime curves, not nameplate energy alone.

Alternatives: one shared UPS is simpler but couples runtime and shutdown; extended-runtime battery equipment may support duration but needs verified transfer behavior, low-load operation, restart, signaling and certification. Electrical-circuit independence is not assumed merely because two batteries exist.

Consequences: two devices can still share utility, WAN and upstream failure modes. Preliminary runtime ranges require approval. Long power autonomy cannot guarantee cloud security service during WAN/provider failure; local recording and independent connectivity are separate capabilities.

Acceptance: WP-06/07 measured load envelope, watt/VA/inrush checks, curve-based runtime with aging margin, verified shutdown path and supervised restoration tests. Never disconnect security for a measurement or test without approval and coverage planning.

## DLA-ADR-06 — Monitoring, alerting and recovery

Context: local monitoring cannot report its own total loss without an independent observer.

Proposal: local telemetry plus external heartbeat on an already approved destination; classify service failure, site isolation and stale telemetry separately. Monitor power/runtime, WAN, temperature, storage health, backup age and services. Use human-authorized recovery runbooks; no automated power cycling, destructive repair or replica promotion.

Alternatives: lightweight heartbeat plus existing host/NAS alerts minimizes maintenance; Prometheus/Alertmanager adds correlated metrics and routing but requires patching, credentials and independent alert delivery. Platform remains undecided.

Consequences: observer/notification failure is itself a monitored dependency. Provisional rule examples are three missed one-minute heartbeats and backup age exceeding approved RPO; these are test candidates, not approved operational thresholds. Temperature/storage limits come from exact device documentation.

Acceptance: WP-08 synthetic non-destructive signal tests, end-to-end receipt and acknowledgement, missing-data detection and subsequent approved outage tests. Routing, quiet hours and urgent-event exceptions require Patrick's choice; routine maintenance stays on weekends.

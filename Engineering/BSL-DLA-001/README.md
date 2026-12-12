# BSL-DLA-001 engineering package

Status: working; no architectural decision adopted. Principal view: [initiative dossier](../../AIexandria/Dossiers/BSL-DLA-001.md).

- [Work packages and dependencies](work-packages.md)
- [Baseline reconciliation](reconciliation.md)
- [Six proposed architectural decision records](decisions.md)
- [Technology trade studies and sources](trade-studies.md)
- [Measurement campaign and acceptance tests](measurement-campaign.md)
- [Blank measurement worksheet](measurements.csv)
- [Session evidence and handoff](session-summary.md)

## Evidence vocabulary

**Empirical** means directly observed with a recorded method and time. **Documented specification** means a vendor claim, not an installed-device measurement. **Engineering estimate** means a calculation with explicit inputs. **User-reported** means supplied tasking or baseline, not discovery. **Assumption** means an unverified premise. **Proposed decision** means an option awaiting approval. Unknown values remain unknown; absent measurements are never zero.

## Proposed logical topology

```mermaid
flowchart LR
  Admin[Authorized mobile administrator] --> Overlay[Authenticated encrypted overlay]
  Primary[Primary laboratory endpoint] --> Overlay
  Secondary[Secondary-site endpoint] --> Overlay
  Overlay --> Workstation[Remote workstation services]
  DomainA[Domain authority A] -. selective versioned replication .-> ReplicaA[Domain A replica]
  DomainB[Domain authority B] -. selective versioned replication .-> ReplicaB[Domain B replica]
  DomainA --> Backup[Independent recoverable backup]
  DomainB --> Backup
  NetworkPower[Security and network power] --> Essential[Essential routing and security]
  ComputePower[Compute and storage power] --> Workstation
  Essential -. heartbeat .-> Observer[Independent observer]
```

This is a logical proposal, not an observed cable map. Overlay reachability before workstation unlock is unresolved. Two logical domain authorities do not imply two purchased NAS appliances. Replica paths are one-way per dataset, and independent backup is a distinct failure boundary. The physical topology and identifier map remain local.

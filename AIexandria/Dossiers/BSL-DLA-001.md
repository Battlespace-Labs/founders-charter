# BSL-DLA-001 — Distributed Laboratory Architecture

Status: active engineering initiative; architecture proposed, not adopted. Established 2026-12-12.

Develop a recoverable two-site laboratory while preserving the primary laboratory role, information-domain authority, security, and weekend-first engineering cadence. No procurement, configuration changes, disruptive tests, or merge is authorized by this dossier.

This is the primary human reading surface under [Human-Centered Knowledge Workflow](../../Governance/Doctrine/0002-Human-Centered-Knowledge-Workflow.md). The [engineering package](../../Engineering/BSL-DLA-001/README.md) contains the work register, proposed decisions, trade study and measurement campaign. The [knowledge object](../Knowledge/objects/designs/bsl-dla-001.json) preserves initiative identity and status.

## Current understanding

The user supplied revision 0.1 dated 2026-12-12. Detailed site names, equipment placement, operational identifiers, and discovery telemetry remain outside Git under the [repository-boundary policy](../../Governance/Policies/AI-Discourse-Retention-and-Repository-Boundaries.md). This minimized derivative uses primary laboratory and secondary site without publishing the location map. The source is preserved unchanged locally; this is not a replacement baseline or approval of its proposals.

The primary laboratory remains primary. A remote workstation must support interactive engineering and unattended work while respecting a protected creative-work mode. Remote access should not depend on public inbound administration. Storage authority is assigned by information domain, not by whichever replica is reachable. Security/network power must survive compute shutdown independently.

## Engineering status

All ten work packages have been initiated at the documentation/design level. No package has passed its deployment acceptance gate. Physical measurements, approved targets, configuration validation and supervised failure tests remain outstanding. See the [work register](../../Engineering/BSL-DLA-001/work-packages.md) for dependencies and acceptance evidence.

Read-only repository reconnaissance found no existing DLA initiative or engineering issue to duplicate. The existing repository supplies governance, dossiers and knowledge objects, but no dedicated physical-laboratory hierarchy; `Engineering/BSL-DLA-001/` is an additive proposed hierarchy. Existing foundations, policies and unresolved inventory entries are preserved.

## Decisions needing Patrick

Approve or revise recovery point/time objectives and retention per domain; security runtime and compute shutdown targets; remote recovery architecture; single versus dual storage appliances; external monitoring destination and alert recipients. Budget and any recurring service commitment require separate approval. All six [decision records](../../Engineering/BSL-DLA-001/decisions.md) remain proposed.

## Next execution window

The Sunday evening measurement campaign is the explicit exception to the weekend-first work pattern. Collect safe observations on 2026-12-13 after return; defer measurements requiring interruption and all failure injection until separately authorized and locally supervised. Weekday evenings remain protected. See the [campaign](../../Engineering/BSL-DLA-001/measurement-campaign.md).

## Reconciliation and lineage

[Reconciliation](../../Engineering/BSL-DLA-001/reconciliation.md) records conflicts and open authority questions. The initiative refines no adopted policy and supersedes nothing. New observations append evidence with observation time, collection time, method and evidence class. Files carry continuity; issues track execution and the draft PR carries review.

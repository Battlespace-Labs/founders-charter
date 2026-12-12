# Preliminary technology trade studies

Date: 2026-12-12. These are design comparisons, not procurement selections. Sources are manufacturer/project documentation consulted on this date; features are documented claims, not field validation. No numeric price or plan entitlement is asserted without a current applicable quote.

## Overlay networking

| Candidate | Advantages | Limitations / evidence gate | Preliminary disposition |
|---|---|---|---|
| Tailscale | Managed discovery, NAT traversal and relay fallback; identity-oriented controls | Direct/peer-relay/DERP path varies; plan and business eligibility, MFA integration and grant policy need review | First evaluation candidate, not adopted |
| Plain WireGuard | Small protocol surface and explicit peer configuration | Reachable endpoint/hub and lifecycle management required; no identity-provider MFA supplied by tunnel protocol itself | Control-oriented alternative |
| Existing approved VPN | Avoids another management plane if already available | No installed system established; cannot claim suitability | Inventory-dependent |

[Tailscale connection types](https://tailscale.com/docs/reference/connection-types) documents direct and relay paths. [Device approval](https://tailscale.com/docs/features/access-control/device-management/device-approval) and [grants](https://tailscale.com/docs/features/access-control/grants/grants-explained) inform policy review; grants are additive, so overlapping permissions must be tested. [WireGuard quick start](https://www.wireguard.com/quickstart/) documents persistent keepalive for NAT mappings. Engineering inference: a keepalive maintains a usable mapping but is not an independent coordination/relay service. Measure actual path and both-direction throughput before choosing replication windows.

## Workstation and recovery

[Apple Mac Studio 2022 specifications](https://support.apple.com/en-us/111900) documents 10 Gb Ethernet and a 370 W maximum continuous power rating. These are product specifications, not measured consumption, installed link speed, or the baseline's typical-load estimate. Exact installed memory/storage/OS remains unknown.

[Apple FileVault guidance](https://support.apple.com/en-ph/guide/security/sec8447f5049/web) search-index text states Apple silicon with macOS 26 or later can unlock FileVault via SSH after restart with Remote Login enabled and network available. Full-page retrieval failed in this session; treat this as a qualified documentation lead to confirm against the installed OS. Do not interpret it as proof of cold-boot recovery or pre-unlock Tailscale availability. An independent gateway is a candidate to test, not an assumed solution.

## Storage

| Option | Recovery and locality | Cost/operation implications | Gate |
|---|---|---|---|
| Single NAS + independent backup | One live authority; off-site/offline restore needed for site loss | One appliance; backup media/service still needed | Can restore within approved RTO and accept WAN dependence |
| Dual NAS + selective replication + independent backup | Local replicas; potentially faster recovery; explicit promotion needed | Two appliances, disks, power, patching and replication monitoring | Demonstrated local access/recovery benefit exceeds incremental burden |
| Existing direct-attached storage + backup | Potential low-complexity starting point | Device availability and manual operations may limit service | Existing inventory and recovery tests must establish adequacy |

[Synology backup comparison](https://kb.synology.com/en-ca/DSM/tutorial/How_to_back_up_your_Synology_NAS) distinguishes backup and snapshot replication. [Snapshot Replication specifications](https://www.synology.com/en-us/dsm/7.2/software_spec/snapshot_replication) must be checked against the exact model/version. Immutable-snapshot availability is model-dependent; it is not evidence of an independent offline backup. The immutable-snapshot help page rendered only a shell in this session, so no detailed behavior is claimed from that page.

Capacity worksheet: usable requirement = live bytes + expected growth over planning horizon + retained changed data + working/restore staging + approved headroom. Determine RAID/layout and backup capacity separately; compression/dedup savings remain zero-credit assumptions until measured. Domain objectives are in the campaign worksheet.

## Power technology

| Candidate class | Strength | Required manufacturer evidence |
|---|---|---|
| Pure-sine line-interactive UPS | Conventional protected shutdown path | Runtime curve at measured W, output W/VA, transfer tolerance, USB/network signaling, low-load behavior and replacement battery |
| Online UPS | Continuous conversion class may fit sensitive loads | Actual product transfer/bypass behavior, heat/idle overhead, noise and runtime |
| Extended-runtime UPS / battery system | Potential longer essential-network autonomy | Explicit unattended/EPS/UPS use, transfer time, auto-restart, charge behavior, certification and signaling compatibility |

[Network UPS Tools hardware compatibility list](https://networkupstools.org/stable-hcl.html) is an exact-model/driver screening source, not a guarantee that a chosen macOS/NAS shutdown chain works. [upsmon configuration](https://networkupstools.org/docs/man/upsmon.conf.html) describes coordinated shutdown controls. Do not execute forced-shutdown commands during design.

Engineering estimates from the source baseline: security 23–55 W; compute 115–290 W including prospective storage. These ranges are not observations. With illustrative usable fraction 0.8: 35 W × 12 h / 0.8 = 525 Wh; 180 W × 0.75 h / 0.8 = 168.75 Wh. Security range across 8–24 h gives 230–1650 Wh; compute across 0.5–1 h gives 71.875–362.5 Wh. These corner cases exclude independent inverter-idle corrections and do not certify runtime. Vendor discharge curves, battery age, temperature and startup peaks control selection.

## Monitoring

[Prometheus alerting overview](https://prometheus.io/docs/alerting/latest/overview/) separates rule evaluation from Alertmanager delivery, inhibition and grouping. Compare that stack against a simpler heartbeat plus existing device notifications: the former offers correlation but adds an operated service; the latter reduces footprint but may offer less diagnosis. Neither alone guarantees out-of-site alert delivery. Destination, exact integrations and recurring costs are unknown.

## Selection method

First reject candidates that fail security, device compatibility, safe shutdown, required runtime or recovery objectives. Then compare dated acquisition cost, batteries/disks, licenses, energy, maintenance burden, restore performance, vendor support and exit path. Patrick sets budget and weighting after measurements. No exact NAS/UPS model wins this preliminary study; a fabricated price or weighted score would conceal missing requirements.

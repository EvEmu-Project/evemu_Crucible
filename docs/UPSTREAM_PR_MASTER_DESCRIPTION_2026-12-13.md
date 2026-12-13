# Upstream pull request description — current fork master

**Title:** Crucible maintenance, gameplay fixes and build modernization from fork master

**Compare:** [Open fork master against upstream master](https://github.com/EvEmu-Project/evemu_Crucible/compare/master...xrizonx:master?expand=1)

## Purpose

Please review the current `xrizonx/evemu_Crucible:master` against `EvEmu-Project/evemu_Crucible:master`.

This replaces the earlier contribution-branch submission [PR #335](https://github.com/EvEmu-Project/evemu_Crucible/pull/335), which was closed without merging. The maintenance work has been synchronized into fork `master`, newer master work has been preserved, and this submission is intended to be from **fork master to upstream master**.

## Highlights — changes, fixes and implementation

### Build, packaging and developer tooling
- Modernized CMake/dependency detection and Release builds across Windows MSYS2 UCRT64, Linux GCC and Docker.
- Improved runtime DLL staging, portable Windows ZIP packaging, Linux archives, checksums and EVEDBTool integration.
- Expanded CTest, Python source guards, MariaDB fixture checks and sanitizer coverage.
- Preserved the manual-only workflow and self-hosted Windows default; added the market checks to existing platform lanes rather than restoring automatic hosted runs.

**Implementation:** shared CMake helper modules, platform-specific workflow jobs, deterministic packaging and regression checks.

### Core stability, memory and protocol handling
- Hardened RPC/packet lifetime across dispatch and serialization.
- Fixed packed-row/marshal alignment and descriptor reconstruction.
- Corrected Python container/tuple/list and database-row ownership.
- Added RAII cleanup, stale entity/target handling, safe teardown, iterator-snapshot processing and bounded per-client RPC dispatch.
- Improved shutdown and login/session failure paths.

**Implementation:** explicit ownership boundaries, aligned scalar copies, retained entity IDs re-resolved through the live system registry, and regression/sanitizer coverage.

### Movement, warp, gates and docking
- Corrected warp-to-zero and approach distances using ship/target surface geometry.
- Prevented final-step overshoot and improved warp alignment/throttle/effect sequencing.
- Fixed gate-transfer state/notification ordering and ship-control recovery.
- Improved NPC orbit geometry and reduced unnecessary idle movement packets.

**Implementation:** shared movement formulas, clamped final approach steps and ordered origin/destination state notifications.

### Combat, drones and weapons
- Improved combat drone target acquisition, focus fire, passive/aggressive behavior, lock callbacks, return and scoop handling.
- Added mining drone approach/orbit/harvest/return integration.
- Hardened target-manager cleanup and stale-reference handling.
- Corrected selected turret, missile, mining and weapon-range calculations and fitted-module validation.

**Implementation:** ownership/control-range checks, ID-based target resolution, authoritative inventory return paths and shared calculation helpers.

### Missions and agents
- Added and extended separate Security Blockade and DED/Officer expedition paths.
- Improved mission offer/journal/briefing, kill progress, encounter cleanup and turn-in foundations.
- Hardened NPC class/group selection and excluded known untargetable mission-only NPCs.

**Implementation:** existing agent/mission lifecycle, static-data-backed encounter selection and objective progress derived from the active mission pocket.

### Industry, research, POS and sovereignty
- Added guarded ME/PE research and blueprint-copy behavior.
- Improved material, stack, facility and job validation.
- Added POS facility-line discovery and stable identifiers.
- Added IHub upgrade-family validation, sovereignty development overrides and initial upgraded-site scheduling.
- Improved tower onlining recovery, forcefield state and structure/bridge ownership checks.

**Implementation:** shared rule/formula helpers used by runtime and CTest, stable facility line creation, claim-bound DEV overrides and timestamped guarded migrations.

### Market, NPC seeding and MariaDB performance
- Preserved the 100% base-price NPC seed policy.
- Added 100M-unit mineral/ore/ice NPC buy/sell orders for eligible types, with a 10M ISK/unit buy-side ceiling.
- Ordinary NPC buys retain the 10T pseudo-escrow cap; eligible high-volume ore/mineral bids may reach 1 quadrillion notional.
- Added four optional composite market lookup indexes with idempotent Up and index-only rollback.
- Trader Joe expiry now runs once per refresh and batches up to 128 candidate deletes with owner/expiry rechecks.
- Docker waits for MariaDB InnoDB readiness.

**Implementation:** EVEDBTool, regional/station seed SQL and Trader Joe share the volume policy; MariaDB fixtures cover unsigned `orderRange`, seed idempotence, player-order preservation, quantity ceilings and index behavior.

## Documentation

- [Current upstream master review and subsystem guide](UPSTREAM_MASTER_REVIEW_2026-12-13.md)
- [Chronological patch notes](../PATCH_NOTES.md)
- [Historical developer handover](UPSTREAM_DEVELOPER_HANDOVER_2026-11-19.md)
- [Historical file inventory snapshot](UPSTREAM_PR335_FILE_INVENTORY_2026-11-19.md)
- [Docker/MariaDB market performance investigation](DOCKER_MARKET_PERFORMANCE_2026-11-19.md)
- [100M mineral/ore/ice market policy](NPC_ORE_MINERAL_100M_ORDERS_2026-11-18.md)
- [Issue triage](../ISSUE_TRIAGE.md)
- [Stability worklog](../STABILITY_WORKLOG.md)

## Verification status and limitations

- Earlier Windows/Linux/Docker/MariaDB successes recorded in the patch notes belong to earlier SHAs, not this final combined head.
- The latest inspected fork-master run [#45035521667](https://github.com/xrizonx/evemu_Crucible/actions/runs/45035521667) failed at **Set up Python for source regression verification** on the self-hosted Windows runner. Linux/Docker/MariaDB were skipped in that Windows-only manual run.
- The workflow is manual-only; this PR will not automatically produce a full hosted test matrix.
- The exact submission head requires fresh Windows UCRT64 and a manual run with Linux, sanitizer, MariaDB and Docker opt-in, plus live Crucible client QA.
- Source guards and CTest do not replace live QA. Mission reward-once, mining/combat drone behavior, full industry/POS job lifecycle, invention, sovereignty progression, forcefield visuals and production market latency retain documented gaps or test requirements.
- The 100M NPC market policy intentionally changes seeded market liquidity and should be reviewed as an economy decision.
- No production SQL migration, market seed refresh, player-data mutation or upstream deployment is performed by this PR.

## Database and rollout safety

All SQL migrations and seed changes require operator review. Back up and restore-test a staging copy, inspect existing schema/indexes, run migration dry-runs and validate player orders/assets before any production application. Do not run broad `seed -force` against a populated production database without an approved backup and reviewed scope.

## Requested outcome

Maintainer review and approval, or a request to split specific subsystems into smaller upstream PRs. Do not auto-merge solely because source CI passes.

# EVEmu Crucible — upstream master contribution review

**Prepared:** 13 December 2026  
**Fork:** [xrizonx/evemu_Crucible](https://github.com/xrizonx/evemu_Crucible)  
**Upstream:** [EvEmu-Project/evemu_Crucible](https://github.com/EvEmu-Project/evemu_Crucible)  
**Target:** upstream `master`

> Reviewer guide to the cumulative fork contribution. This distinguishes source implementation, automated checks, live gameplay QA and database operations. It does not claim every feature is gameplay-complete, production migrations have run, or upstream has approved the contribution.

## 1. Executive summary

The contribution combines Crucible-era maintenance and gameplay improvements:

- Windows UCRT64, Linux GCC, Docker and MariaDB build/release modernization.
- C++ object ownership, packet lifetime, marshaling alignment, iterator safety and shutdown hardening.
- Destiny movement, warp/gate/station arrival, docking, NPC orbit and movement packet corrections.
- Player/NPC combat, drones, weapons, mining and target lifecycle improvements.
- Security missions, agent responses, Blockade objectives and DED/Officer encounter selection.
- Industry research/copy safeguards, POS facility discovery, sovereignty/IHub upgrades and tower lifecycle fixes.
- NPC market pricing/settlement, 100M mineral/ore/ice orders, market indexes and batched Trader Joe expiry.
- Guarded SQL migrations, read-only diagnostics, regression guards and reviewer/operator documentation.

A Git merge does not execute migrations or refresh live market orders.

## 2. Scope and ancestry

At pre-sync inspection:

| Comparison | Result |
|---|---:|
| Fork master vs upstream master | 908 commits ahead, 0 behind |
| Fork master cumulative changed paths | 300 |
| Fork master textual diff | +13,821 / -1,672 |
| Maintenance branch vs fork master | 26 commits ahead, 119 behind |
| Maintenance branch delta | 23 PR files; 22 direct comparison paths |

The maintenance branch is older than fork master. It is integrated additively, not used to reset or replace master. Imported work includes Docker/MariaDB market lookup optimization, 100M mineral/ore/ice market policy, EVEDBTool and Trader Joe updates, MariaDB regression coverage and historical upstream review dossiers.

The upstream PR is a cumulative fork-master submission, not a narrow 26-commit patch. Live commit/file/line counts must be read from GitHub after synchronization; historical 908-commit figures are only a pre-sync baseline.

### Final synchronization snapshot (13 December 2026)

The maintenance integration was merged into fork master at `3762ca6f609b9aa06ad36536dd0503bcace83022` via [internal PR #54](https://github.com/xrizonx/evemu_Crucible/pull/54). GitHub's comparison at that commit reported **910 commits ahead, 0 behind, 300 changed paths, +13,981/-1,005** versus upstream master. The 26-commit maintenance branch was imported additively; the 119 newer master-only commits were retained. The current upstream submission is intended to use fork `master` as the head branch. [Copy-ready PR description](UPSTREAM_PR_MASTER_DESCRIPTION_2026-12-13.md).

The previous upstream [PR #335](https://github.com/EvEmu-Project/evemu_Crucible/pull/335) is closed and unmerged. Creating a replacement PR requires permission in the upstream-owned repository; the connected GitHub integration did not have that permission during this run. Open the GitHub comparison for `EvEmu-Project:master` against `xrizonx:master` and use the linked PR description. No upstream merge or production database operation has occurred.

## 3. Changes, fixes and implementation

### A. Build, toolchain and release engineering

**Changes:** standardized Release builds and dependency discovery across Windows MSYS2 UCRT64, Linux GCC and Docker; improved CMake portability, MariaDB connector discovery, Boost/TinyXML/UTF8CPP compatibility, runtime DLL packaging and EVEDBTool integration; added platform artifacts, checksums, CTest, source guards, MariaDB fixtures and sanitizer coverage.

**Implementation:** CMake/helper modules centralize platform dependency detection. Workflows compile server/tools, run CTest and Python guards, stage runtime dependencies and package platform archives. Docker uses a multi-stage Release build. The current master manual-only/self-hosted runner policy is retained; market guards are added to the existing Linux and Windows lanes rather than restoring automatic hosted runs.

**Review paths:** `CMakeLists.txt`, `cmake/`, `Dockerfile`, `.dockerignore`, `.github/workflows/build-release.yml`, `docker-compose.yml`, `sql/get_evedbtool.*`, `tools/evedbtool/`.

### B. Memory ownership, packet safety and stability

**Changes:** hardened RPC/packet object lifetime through dispatch and serialization; fixed packed-row descriptor reconstruction and alignment-sensitive reads/writes; corrected Python container/tuple/list/database-row ownership; added RAII packet cleanup; fixed stale target/bubble references, safe teardown and active-system enumeration; bounded RPC dispatch and improved shutdown handling.

**Implementation:** ownership transfers are explicit; retained entity IDs are resolved through the live system registry before raw pointers are used; snapshot iteration prevents mutation invalidation; scalar values are copied through aligned storage. CTest and Linux ASan/UBSan cover targeted failure classes.

**Review paths:** `src/eve-common/python/`, `src/eve-common/marshal/`, `src/eve-common/network/`, `src/eve-core/database/`, `src/eve-server/system/`, `src/eve-test/`.

### C. Movement, warp and Destiny

**Changes:** corrected warp-to-zero and approach geometry using ship/target collision surfaces; prevented final approach overshoot; improved alignment, throttle, stop/effect sequencing; fixed state refresh after gate transfer; reduced idle stop-packet spam; hardened NPC orbit geometry.

**Implementation:** shared movement formulas calculate surface clearance consistently; final movement steps clamp to remaining distance; origin-grid removals and destination state notifications are ordered; invalid geometry fails safely.

**QA boundary:** the operator previously confirmed core warp animation, stargate jump and docking on a tested Crucible build. This does not certify every hull, collision mesh, client interpolation path or final combined master head.

**Review paths:** `src/eve-common/EVE_MovementFormulas.h`, `src/eve-server/system/DestinyManager.*`, `src/eve-server/system/BubbleManager.*`, `src/eve-server/ship/`, `docs/WARP_GATE_LANDING_2500M_2026-11-18.md`.

### D. Drones, combat and weapons

**Changes:** mining drone asteroid engagement, approach/orbit/harvest/return; combat drone ownership, target acquisition, control range, focus fire, passive/aggressive behavior, lock callbacks and return/scoop; stale target pruning; turret tracking/transversal, missile application, weapon range and fitted-module safety.

**Implementation:** commands validate owner, controlling ship, enabled state and system bubble; pending targets are stored as IDs and re-resolved; mining updates position/velocity/waypoints and returns ore through authoritative inventory; shared formulas validate static attributes before applying damage.

**QA boundary:** live drone damage, ore transfer, recall, scoop, bandwidth and client visuals require explicit gameplay testing.

**Review paths:** `src/eve-server/npc/Drone*`, `src/eve-server/npc/DroneAI*`, `src/eve-server/system/TargetManager.cpp`, `src/eve-server/ship/modules/`, `src/eve-common/EVE_WeaponFormulas.h`.

### E. Missions and agents

**Changes:** separate synthetic Security Blockade and DED/Officer paths; kill-objective accounting, journal/briefing responses, turn-in and pocket cleanup; corrected NPC class-group selection and excluded known untargetable mission-only NPCs; added agent/container fallbacks.

**Implementation:** objectives are bounded by required counts and encounter state; NPC groups/hulls are selected from static data and validated before spawning; completion uses the agent/mission lifecycle; regression guards cover composition and source contracts.

**QA boundary:** a fresh live accept/kill/journal/turn-in/reward-once test is still required. Some mission scripting, triggers and gates remain incomplete.

**Review paths:** `src/eve-server/agents/`, `src/eve-server/missions/`, `src/eve-server/system/cosmicMgrs/`, `docs/missions/`.

### F. Industry, research, POS and sovereignty

**Changes:** guarded ME/PE research and copying; material quote, stack and facility checks; POS research/copy/manufacturing slot discovery; stable facility line IDs; DEV/ADMIN sovereignty index overrides; IHub upgrade validation and initial site effects; tower onlining recovery, forcefield and structure/bridge safety.

**Implementation:** shared formula/rule helpers are used by runtime and CTest; facility lines are created/discovered on demand; DEV overrides are claim-bound and separate from genuine claim-time data; migrations are timestamped and guarded.

**Known gaps:** invention remains fail-closed where authentic T2 BPC/probability behavior is absent. Atomic industry install/payment/material/output rollback, complete POS/remote jobs and full activity-driven sovereignty progression are not claimed complete.

**Review paths:** `src/eve-server/manufacturing/`, `src/eve-server/pos/`, `src/eve-server/system/sov/`, `src/eve-common/EVE_IHubUpgradeRules.h`, `sql/migrations/20261118*.sql`.

### G. Market and Docker/MariaDB

**Changes:** NPC buys use 100% static `invTypes.basePrice`; mineral group 18 and published ore/ice category 25 receive 100M-unit NPC orders when unit price is at most 10M ISK; ordinary buys retain a 10T notional cap while eligible high-volume buys can reach 1 quadrillion pseudo-escrow; four optional composite lookup indexes; Trader Joe expiry once per refresh and batched deletes of 128 with owner/expiry rechecks; Docker waits for InnoDB readiness.

**Implementation:** EVEDBTool classifies mineral and category-25 items, retains ordinary-item caps and applies the high-volume price ceiling. Regional/station SQL and Trader Joe use the matching group policy. The index migration is additive/idempotent with index-only rollback. Expiry reads candidates once and revalidates during batched DELETE. MariaDB fixtures test unsigned `orderRange`, seed idempotence, player-order preservation, high-volume quantities and index creation.

**Operational caution:** source deployment does not refresh existing orders. Back up, inspect the dry-run and use scoped seed commands only when intentionally refreshing NPC seed-managed orders. Never run an unreviewed broad force seed on production.

**Review paths:** `src/eve-server/market/`, `tools/evedbtool/command_seed.go`, `sql/seed_and_clean/`, `sql/migrations/20261119113000-market-order-lookup-indexes.sql`, `tools/verify_market_performance.py`, `tools/verify_ore_mineral_100m.py`.

## 4. Database and rollout safety

The repository includes guarded migrations for sovereignty overrides, point widths, POS industry lines, static attributes, capital warp attributes, market lookup/RPC indexes and orphan-attribute archival.

Before applying migrations: take and restore-test a full backup; inspect installed schema/SDE/indexes/custom rows; stop writers where required; review Up sections; run once with the supported migration runner; verify affected rows, indexes, player assets and migration ledger. Keep previous binaries and a tested restore point.

No production migration or market seed refresh is executed by this Git sync or by opening the upstream PR. A Git revert cannot restore database state after a migration/reseed.

## 5. Verification status

Automated coverage includes CTest, Python source guards, MariaDB fixtures, Windows/Linux builds, Docker and sanitizers.

**Current status at preparation time:**
- Historical CI runs in dated patch notes passed their respective earlier heads; they are not proof for the new combined SHA.
- Latest inspected fork-master run [#45035521667](https://github.com/xrizonx/evemu_Crucible/actions/runs/45035521667) failed at **Set up Python for source regression verification** on the self-hosted Windows runner. Remaining platform/integration jobs were skipped in that Windows-only manual run.
- Existing upstream PR #335 last reported `action_required`; this is not a passing result.
- The combined head needs fresh exact-SHA Windows UCRT64, Linux, Docker and MariaDB opt-in checks, plus live Crucible client QA.

Do not describe the combined head as CI-green until its own run passes.

## 6. Known gaps and review cautions

- The contribution is cumulative and unusually large; dated inventories are historical snapshots. The live GitHub diff is authoritative.
- Invention, complete atomic industry jobs, POS/remote jobs, full activity-driven sovereignty progression and some mission trigger/gate flows remain incomplete.
- Drone/mission payout, market latency, client image/portrait behavior, shield/forcefield rendering and some client crash reports need targeted QA.
- Index creation can use CPU/disk and should be scheduled after backup and `SHOW INDEX` review.
- Synthetic 100M NPC liquidity materially changes market supply; it is an explicit economy policy.
- Historical issue reports must be reproduced against the submitted SHA before being treated as current defects.

## 7. Suggested reviewer sequence

| Slice | Focus | Acceptance |
|---|---|---|
| A — Build | CMake, Docker, CI, EVEDBTool | Windows/Linux/Docker build and exact-SHA checks |
| B — Core | packet ownership, marshaling, DB lifetime | CTest, ASan/UBSan, login/disconnect stress |
| C — Movement | Destiny, warp, gate, docking, NPC orbit | client movement tests across hull sizes |
| D — Gameplay | missions, drones, weapons | mission completion/reward and drone lifecycle |
| E — Industry/SOV | formulas, facility lines, IHub, towers | staging migrations and role/restart tests |
| F — Market | seeds, Trader Joe, indexes | MariaDB fixtures, player-order preservation and measured plans |
| G — Client QA | station UI, scanner, journal, visuals | compatible Crucible client checklist |

## 8. Supporting documents

- [Chronological patch notes](../PATCH_NOTES.md)
- [Issue triage](../ISSUE_TRIAGE.md)
- [Stability worklog](../STABILITY_WORKLOG.md)
- [Historical 19 Nov developer handover](UPSTREAM_DEVELOPER_HANDOVER_2026-11-19.md)
- [Historical patch notes](UPSTREAM_PATCH_NOTES_2026-11-19.md)
- [Historical file inventory snapshot](UPSTREAM_PR335_FILE_INVENTORY_2026-11-19.md)
- [Docker/MariaDB performance investigation](DOCKER_MARKET_PERFORMANCE_2026-11-19.md)
- [100M ore/mineral/ice policy](NPC_ORE_MINERAL_100M_ORDERS_2026-11-18.md)
- [Gameplay test matrix](GAMEPLAY_SUBSYSTEMS_AUDIT_TEST_MATRIX_2026-11-16.md)

**Submission boundary:** this is a request for upstream review, not automatic merge approval. Maintainers may request changes or narrower subsystem PRs.

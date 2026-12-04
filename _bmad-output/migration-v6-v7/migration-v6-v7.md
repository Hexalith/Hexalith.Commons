---
type: migration
title: "BMad Method v6 to v7 migration for Hexalith.Commons"
status: done
created: 2026-12-04
---

# BMad Method v6 to v7 migration for Hexalith.Commons

## Source and approval

- The first approval authorized historical recovery and preparation of the plan. The second approved conversion, the personal active-initiative setting, and migration-only local commits.
- BMad Method 7.2.0 resolves `core.output_folder` to `_bmad-output/`. The directory was empty before preparation, and no active initiative was configured. Neither migration matched the live directory.
- Recover the 13 v6 artifacts from Git tree `7425d4a4181cdf62a7244e62714f8ccf616702ac`, the parent of `ca3fcde` (BMAD removal). The source contains both definite v6 signals, `planning-artifacts/epics.md` and `implementation-artifacts/sprint-status.yaml`. The modern installation remains in place. The historical installer config is not restored. Both sides of the old config's conflict markers agree on the source folder paths.
- Verified backup: `.v6-v7-migration-backup-20261204-2007/`. It holds the pre-migration `_bmad/` and empty live `_bmad-output/`, plus the 13 recovered files under `historical-v6/_bmad-output/`, verified byte for byte against the Git tree. Its local ignore rule excludes all contents from Git.
- Approved answers: use only the recovered sources listed here, keep the store in this repository at the existing output path, and use one initiative, `initiative-commons`, under the configured project name. The PRD and architecture describe one UniqueIds effort. No story is in progress, in review, or unstarted, so there is nothing to finish first or fold into entry-only form. There are no duplicate document versions, loose standalone builds, spec folders, or completed retrospectives.

## File inventory and destinations

Paths in this table are relative to `_bmad-output/`. The initiative and all four epics describe historical work. Their completed states are carried forward from the tracker, not awarded by this migration.

| Recovered v6 source | v7 destination or disposition |
|---|---|
| `planning-artifacts/prd.md` | `initiative-commons/prd-commons/prd-commons.md` |
| `planning-artifacts/architecture.md` | `initiative-commons/architecture-commons/architecture-commons.md` |
| `planning-artifacts/epics.md` | `initiative-commons/archive-v6/epics.md`, unchanged |
| `implementation-artifacts/sprint-status.yaml` | `initiative-commons/archive-v6/sprint-status.yaml`, unchanged |
| `implementation-artifacts/1-1-add-byteaether-ulid-package-dependency.md` | Epic 1, `tickets/story-add-byteaether-ulid-package-dependency-plan.md` |
| `implementation-artifacts/1-2-lock-existing-behavior-and-refactor-lock-strategy.md` | Epic 1, `tickets/story-lock-existing-behavior-and-refactor-lock-strategy-plan.md` |
| `implementation-artifacts/2-1-implement-sortable-unique-id-generation.md` | Epic 2, `tickets/story-implement-sortable-unique-id-generation-plan.md` |
| `implementation-artifacts/3-1-extract-timestamp-from-ulid.md` | Epic 3, `tickets/story-extract-timestamp-from-ulid-plan.md` |
| `implementation-artifacts/3-2-bidirectional-ulid-guid-conversion.md` | Epic 3, `tickets/story-bidirectional-ulid-guid-conversion-plan.md` |
| `implementation-artifacts/4-1-complete-xml-documentation-on-all-public-methods.md` | Epic 4, `tickets/story-complete-xml-documentation-on-all-public-methods-plan.md` |
| `implementation-artifacts/4-2-create-readme-with-comparison-table-and-code-examples.md` | Epic 4, `tickets/story-create-readme-with-comparison-table-and-code-examples-plan.md` |
| `evolution/deliveries/3-1-extract-timestamp-from-ulid.md` | Epic 3, `deliveries/3-1-extract-timestamp-from-ulid.md`; preserve the report and update its three artifact paths |
| `project-context.md` | Keep at the output root unchanged as historical context. The current agent instructions are not replaced or refreshed. |

Create `initiative-commons/initiative-commons.md` and `initiative-commons/tickets/tickets.toml`, one epic envelope and nested `tickets/tickets.toml` per epic, and empty `backlog/` and `archive/` with `.gitkeep`. Use the installed Product Owner ticket template. Record the 14 PRD functional requirements verbatim as `R1` through `R14`, retain the nonfunctional and architecture constraints as historical constraints, and link the recovered PRD and architecture. Initiative completion checks come from the historical PRD: chronological and concurrent ULID generation, unchanged legacy ID behavior, timestamp and Guid interoperability, and discoverable usage documentation.

### Epics and completion checks

All epic folders below are under `initiative-commons/tickets/`. Their local requirement numbers are assigned in the listed order.

| Epic | Folder | Initiative requirements | Done when |
|---|---|---|---|
| 1 | `epic-foundation-backward-compatibility` | R2, R3, R13 | Package dependency is available. DateTime and Base64URL outputs retain their existing contract, and the strategies use isolated state. |
| 2 | `epic-sortable-unique-id-generation` | R1, R4, R5, R14 | Sortable ULIDs satisfy length, ordering, concurrency, and monotonicity checks without affecting legacy methods. |
| 3 | `epic-id-conversion-interoperability` | R6, R7, R8, R9 | Timestamp extraction returns UTC and Guid conversion round-trips valid ULIDs without data loss. |
| 4 | `epic-api-documentation-discoverability` | R10, R11, R12 | Public methods have XML documentation and the package README compares strategies and shows usage. |

### Story entries and plans

Keep the story order, story numbers, and full v6 keys. Every entry remains `done` through its `feature` plan. Keep the existing acceptance criteria, add the source epic criteria, and preserve build notes and review findings. No separate epic story files will be written.

| Epic.story | Entry title | Epic requirements covered | Verification summary |
|---|---|---|---|
| 1.1 | Add ByteAether.Ulid Package Dependency | None directly. This is setup evidence for Epic 1. | Confirm centrally referenced dependency and passing regression evidence. |
| 1.2 | Lock Existing Behavior and Refactor Lock Strategy | R1, R2, R3 | Check DateTime length, Base64URL charset and length, and isolated synchronization. |
| 2.1 | Implement Sortable Unique ID Generation | R1, R2, R3, R4 | Check 26-character output, chronological sorting, concurrent uniqueness, and monotonicity without legacy regressions. |
| 3.1 | Extract Timestamp from ULID | R1 | Check millisecond UTC precision and rejection of invalid input. |
| 3.2 | Bidirectional ULID-Guid Conversion | R2, R3, R4 | Check lossless round-trip and documented invalid-input behavior. |
| 4.1 | Complete XML Documentation on All Public Methods | R1 | Check API docs and identity-versus-sort-order caveats. |
| 4.2 | Create README with Comparison Table and Code Examples | R2, R3 | Check comparison table, examples, install instructions, and package README metadata. |

The epic breakdown does not declare explicit ticket dependency fields. Keep the prerequisites mentioned in the build records and delivery evidence in their original prose, rather than deriving new scheduling dependencies from list order. Commit IDs named in build notes are prior or implementation commits, not identified build baselines. Leave `baseline_revision` unset for all seven plans unless an unambiguous recorded equivalent is verified. List omissions in the final report.

## References, configuration, and Git

- Add only missing document metadata and update live source paths. Repoint the PRD and architecture `inputDocuments`, the references in seven plans, and the delivery's analysis, scenario, and specification pointers. Recompute relative links from the new location and preserve archived text exactly. Historical tool commands and path claims are evidence, not current instructions. Report pre-existing broken references separately, including the delivery's historical `.sln` command, which is not a current solution path.
- Outside the store, the scan found only a generic v6 sample path in `.agents/skills/bmad-loop-resolve/SKILL.md` line 36. It does not reference one of the recovered files. No outside-store edits are planned.
- Add `core.active_initiative = "initiative-commons"` to the personal `_bmad/custom/config.user.toml`, preserving its existing settings. Keep the output path and TEA configuration unchanged. No installer-managed configuration, installed skills, submodules, product code, CI settings, or shared agent instructions change.
- After approval, restore the 13 exact artifact bytes to their old paths in the live store and record a migration-only checkpoint. Use `git mv` to relocate tracked artifacts and scoped local migration commits for changed phases. Stage only migration paths. The verified backup and personal config remain ignored. Preserve unrelated modifications to `AGENTS.md`, `CLAUDE.md`, and `.github/copilot-instructions.md`. Do not push.

## Verification results

| Method migration checklist item | Result |
|---|---|
| 1. Complete inventory | Pass. All 13 historical files are accounted for. The v6 tracker and epic breakdown are archived, and the historical project context stays at the output root unchanged. |
| 2. Document folders and empty directory markers | Pass. The flat PRD and architecture are in matching document folders. The initiative exists, and the otherwise empty root `backlog/` and `archive/` each contain a `.gitkeep`. No v6 document run folders needed renaming. |
| 3. Dated and numbered document versions | Pass. There were no duplicate, dated, or numbered document versions to consolidate. |
| 4. Ticket status and counts | Pass. `tickets.py status initiative-commons` found four done epics and seven done stories, matching the archived tracker. `tickets.py status backlog` found zero items. |
| 5. One story entry and plan per source story | Pass. All seven `tickets.py find` queries joined the correct plan. Both the v6 epic acceptance criteria and the criteria from the original build record are present. No epic story leaf files were created. |
| 6. Plan types, statuses, baselines, and retrospectives | Pass. The seven feature plans retain their historical `done` status and evidence. No completed retrospectives existed. No trustworthy build baseline was recorded for stories 1.1, 1.2, 2.1, 3.1, 3.2, 4.1, or 4.2, so no `baseline_revision` was invented. |
| 7. Requirement traceability | Pass. `tickets.py trace initiative-commons` was clean. All 14 initiative requirements are covered by epics and their entries, with no dangling IDs or plan coverage gaps. Story 1.1 is setup work without a direct functional requirement claim. |
| 8. Pre-release spec folders | Pass. No v6 pre-release specs were found, so no folds were needed. |
| 9. Live paths and historical references | Pass. Verified 63 live local references. The archives and historical project context are byte-identical to their v6 sources. The delivery's recorded legacy `Hexalith.Commons.sln` command now names a missing solution file and remains historical evidence. The two original bare `project-context.md` pointers could not resolve from the old planning folder and now resolve from the migrated documents. |
| 10. Active initiative and output path | Pass. The merged configuration resolves `initiative-commons` in the same `_bmad-output/` store. The installed configuration validator reported no errors or warnings. |
| 11. Module paths | Pass. No module output path needed to move. The TEA path and installer-managed configuration are unchanged. |
| 12. Store repository and history | Pass. The store remains within Commons, with no nested or duplicate repository. `git log --follow` reaches the v6 checkpoint for all 12 moved files. No push was made. |
| 13. Backup verified and not committed | Pass. All 13 recovered blobs match the historical source tree and checkpoint `0e356b8`. The backup also contains the pre-migration configuration and live output snapshot. It is ignored and not tracked. |
| 14. Decisions, source inventory, and verification recorded | Pass. This report records both approvals, all source files, their destinations, the backup path, and every checklist result. |

The later Method 7 preview migration does not apply. Both the initiative and epic breakdowns already live in their `tickets/` folders.

The former planning and implementation paths were not used by current project files. There is one unchanged generic BMad Loop example in `.agents/skills/bmad-loop-resolve/SKILL.md` at line 36. No change was made to that example or other installed skills.

The backup may be removed by the user after review. The branch and artifact history were kept local. This was an artifact conversion, not a rerun of product tests.

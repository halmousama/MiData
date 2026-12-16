# Dev log

Append-only. Terse. Newest entry at the bottom. Every entry: what landed, the numbers that moved, what
is still open. This file plus a green tree is how the next session picks up after a crash or a context
limit (AGENTS.md §5). Task ids match `docs/gaps.md` and the commit subject.

---

## 2026-10-26 — B0 · Repository bootstrap and documentation system

**Landed**
- Git repository initialised on `main`; `.gitignore` for `target/`, `plan/`, `*.db` (+ WAL sidecars),
  `midata_data/`, `logs/`, secrets. `rust-toolchain.toml` pins `stable` with `rustfmt` + `clippy`.
- Dual licence applied per `REBUILD_PLAN.md` §16 O1 default: `LICENSE-MIT` + `LICENSE-APACHE`
  (copyright "MiData contributors" — owner may change holder or licence; that would be a §15 amendment).
- Documentation system created: `docs/decisions.md` (D1–D25 restated as ADRs + open items O1–O7 +
  four bootstrap decisions A1–A4), `docs/gaps.md` v0 (11 ranked Phase-0 entries, 76 agent-hours),
  `docs/inventory.md` v0 (**195 rows** across HM/DE/OR/AN/DB/PD/IX/SY/AI/EX/OB, all `planned`),
  `docs/testing.md` (oracle table skeleton, extraction marked **pending**), `docs/architecture.md`,
  `docs/development.md`, `docs/ui-design.md`, `docs/i18n.md`, `docs/contributing.md`,
  `docs/scorecard.md` (GENERATED stub), `docs/roadmap.md` (mirror of plan §14), `ROADMAP.md` v0.
- **No Rust written, and that is the point:** crates are born with P0-1, so `crates/`, `apps/` and
  `xtask/` were deliberately not created (an empty crate is dead schema by another name).

**Numbers**
- Inventory: 0 / 195 rows done (0%) · tests 0 · crates 0 · snapshots 0 · i18n coverage n/a.
- Phase-0 queue: 10 open tasks + 1 blocked (`P0-11`, needs owner authorization for the oracle session).
- `AGENTS.md` measured at 32.7 KB against the ≤ 8 KB target → **new gap P0-10** (rank 2: cheap, and it
  taxes every session until fixed).

**Decisions taken under autonomy (AGENTS.md §7)** — recorded in `docs/decisions.md` §3:
A1 licence files created under the O1 default; A2 `docs/roadmap.md` created as a faithful mirror of
plan §14 (the orientation table referenced it but Appendix C omitted it); A3 no crate versions pinned
yet (first `[workspace.dependencies]` lands in P0-1, with the dependency-escalation rule applying);
A4 this task is a single root commit on `main` because a fresh repo has no base commit to branch from
and the owner's remote does not exist yet.

**Still open (in rank order)**
1. **P0-1** workspace + `xtask` + CI — everything else waits on it.
2. **P0-10** `AGENTS.md` diet to ≤ 8 KB (owner sign-off on the split before commit).
3. **P0-3** needs a one-line owner ruling before migrations are written: does Phase 0 migrate the
   **full** v1 schema (plan §14/§5.2) or only the tables P0–P2 code actually reads/writes (plan §5.1.5 +
   AGENTS.md §9 "no dead schema")? Migrations are escalation item #1, so this cannot be guessed.
4. **P0-11** oracle extraction is blocked on owner authorization; until it runs, `docs/testing.md`
   carries zero legacy scenarios and every criterion is marked `fresh`.
5. `docs/scorecard.md` is a stub — every `ROADMAP.md` number is hand-counted until `xtask stats` exists.

**Firewall note:** the legacy tree was not read, opened or grepped in this session; the only legacy
material consulted was `docs/legacy-spec/PROJECT_REPORT.md` (already inside this repository, reference
only).

---

## 2026-10-26 — P0-11 · Legacy oracle extraction session (firewall exception)

**Firewall exception used and expired with this session.** Owner authorized, for this session only, the
single exception to AGENTS.md rule 5: read **only** the legacy test files (`../MiData-back/backend/tests/`),
nothing else in that repo. The legacy tree is closed again for good — no later session may re-open it.
Behaviour questions now resolve through `docs/inventory.md` → `docs/testing.md` + `docs/oracles/` →
`docs/legacy-spec/PROJECT_REPORT.md` → owner.

**Landed**
- `docs/oracles/` — **8 new files**, one per area, so no file breaks the 500-line budget and an agent loads
  only the oracles its task needs: `storage-and-config.md` (42), `analytics-and-dashboard.md` (51),
  `pedigree-and-reproduction.md` (60), `exchange-and-onboarding.md` (81),
  `retention-and-soft-delete.md` (36), `query-validation.md` (71), `assistant.md` (75),
  `launcher-waivers.md` (54). Every scenario is `input → expected behaviour`, implementation-agnostic, with
  a stable id (`STO-nn` … `WAV-nn`) to cite in a test's doc comment and in an inventory `evidence` cell.
- Each oracle file ends with **`## Fresh`** (behaviours the legacy tests never covered — write them from
  `REBUILD_PLAN`) and **`## Anti-patterns — never reproduce`** (binding input to the §3 register).
- `docs/testing.md` v1 — extraction marked complete; §2 is now an index of modules → files → counts →
  inventory blocks; §7 waivers corrected; §8 mapping discipline rewritten around scenario ids.
- `docs/inventory.md` v1 — **222 rows** (195 + **27 added**, because the extraction proved behaviours the v0
  checklist had no row for): DE-16…19, OR-31…35, AN-27…29, PD-21, SY-13…16, AI-21…23, EX-13…16, OB-13…15.
  Per-block oracle pointers added to every block's source line.
- `docs/gaps.md` — P0-11 closed and moved to §Closed; queue now 10 open tasks / **73 agent-hours**.

**Numbers**
- Transcribed: **18 modules, 470 test functions → 485 collected cases** (matches the calibration figure in
  `PROJECT_REPORT` §17.2, which counts cases, not functions). Kept **433** scenarios, waived **37**.
- Largest modules: `test_tool_query` 71 · `test_local_sharing` 37 · `test_soft_delete` 36 ·
  `test_health_reproduction` 34 · `test_extensions` 32 (33 cases) · `test_analytics` 30.
- Inventory: 0 / 222 rows done (0%) — unchanged, because extraction produces *criteria*, not evidence.

**Two corrections to the existing docs (both material)**
1. **`test_local_sharing` was never a sharing surface.** The previous waiver (testing.md §7, inventory
   Waivers) assumed 37 tests covering LAN/tunnel/QR/tray. It contains none: it is read-only query validation
   (16), setup-template export (7), import (11) and round-trip (3) — **42 of its tests are kept**. Waiving it
   would have silently discarded the strongest existing precedents for `midata-queryguard` and the
   pack/template contract. The waiver now applies to **12 launcher tests, not 49**.
2. **`test_extensions` is 32 functions / 33 cases**, not 33 functions — the extra grep hit was a fixture.

**Decisions taken under autonomy (AGENTS.md §7)**
- Oracles were split into `docs/oracles/` rather than one 470-row `testing.md`: rule 13's 500-line soft cap
  would have been breached by ~60 lines, and a single file defeats the ≤3-doc context budget.
- The 27 missing inventory rows were **added** (AGENTS.md §8: "add it rather than letting the test float")
  rather than left as proposals. They are `planned` with `—` evidence, so no coverage number is inflated,
  and they are open to owner re-wording — never to deletion (ratchet).
- Anti-pattern lists were transcribed into each oracle file instead of straight into `REBUILD_PLAN.md` §3,
  which the owner alone amends. Consolidating them into §3 is an owner action.

**Still open (in rank order)**
1. **P0-1** workspace + `xtask` + CI — everything else still waits on it.
2. **P0-10** `AGENTS.md` diet to ≤ 8 KB (owner sign-off on the split before commit).
3. **P0-3** needs a one-line owner ruling: Phase 0 migrates the **full** v1 schema or only what P0–P2 code
   reads/writes. Migrations are escalation item #1.
4. **Owner action:** fold the eight oracle files' anti-pattern sections into `REBUILD_PLAN.md` §3, and
   sanity-check the 27 added inventory rows' wording.
5. `docs/scorecard.md` is still a stub — every `ROADMAP.md` number is hand-counted until `xtask stats`.

**Highest-value fresh work surfaced by the extraction** (no legacy coverage at all, so it is design work,
not transcription): AI staged-write persistence/restart-survival/single-use token/expiry (AI-10…AI-14) ·
`SELECT *` bypassing the column whitelist and values spliced instead of bound (AI-7, AI-19) · birth-action
rollback proof (PD-17) · import-batch atomicity (DE-16) · onboarding rollback · a backup verify that fails on
a corrupt file (IX-11).

---

## 2026-10-27 — P0-12 · Owner rulings on the nine bootstrap ambiguities

**Landed (amendments M1–M8, branch `t/p0-12-owner-amendments`)**
- `REBUILD_PLAN.md` → **0.4-draft**. §5.2 carries the **birth-gated schema** note (D26) and the
  `widgets` table is labelled a P3 addition; §14 Phase 0 now says "migrations v1 → birth-gated schema
  per §5.2 (D26)" and "species/fields/modes/system-mode presets; default widgets seeded in P3".
  §6.1 inventory provenance corrected (B0 + P0-8, not a phantom P0-D3). §7.4 i18n location fixed to
  `midata-i18n` (D24 authoritative). §1.3/§11.1/Appendix C/§14 exit now state the **lean-bootloader**
  policy (rules not procedures · one authoritative home per topic · ≤ ~12 KB). §15 gains **D26**
  (schema birth-gating) and **D27** (bootstrap rulings batch); header stamps bumped.
- `AGENTS.md` §5 Git discipline: **no session ends with uncommitted work** (commit the checkpoint;
  verify with `git status` before asserting repo state). The diet itself stays P0-10.
- `docs/decisions.md`: D26/D27 mirrored; A2 ratified with the mirror stamp; A4 ratified (remote +
  branch protection live); O1 holder "MiData contributors" recorded as **provisional**; A5 added.
- `docs/roadmap.md`: explicit header stamp — **MIRROR of `REBUILD_PLAN.md` §14; live status only**.
- `docs/gaps.md` v1: P0-10 re-scoped to the lean-bootloader policy (33.5 KB → ≤ ~12 KB, dependency
  cleared); P0-3 schema ambiguity **resolved** by D26; P0-6 de-widgetized + onboarding-rollback
  criterion; P0-1 CI evidence now requires the PR's ubuntu+windows jobs (protection live); P0-8
  re-scoped 3 h → 2 h (row verification only; generation stays with `xtask stats`/P0-9); M8 criteria
  forward-wired in a dedicated table; P0-12 closed.
- `docs/proposals/anti-pattern-register-extension.md`: **M7 draft only** — 37 deduplicated rows
  (P1–P33 behaviour, P34–P37 test integrity) plus a fold-in map against the 15 existing §3 rows.
  **Not merged into §3** (owner-only amendment, A5).

**Numbers**
- Phase-0 queue: 10 open tasks · **72 agent-hours** (was 73; P0-8 −1 h). P0-12 (1.5 h) closed same day.
- `AGENTS.md`: 33.5 KB — now measured against the amended **≤ ~12 KB** lean-bootloader target.
- Inventory: 0 / 222 rows done (unchanged — this task changes the contract, not coverage).
- Anti-pattern proposal: 37 rows from 8 oracle files, 12 findings folded into existing §3 rows.

**Decisions taken under autonomy (AGENTS.md §7)**
- P0-8's re-scope is written as *verification-first* (rows, phase assignment, oracle-link column) with
  generation left to `xtask stats` — recorded so the owner can reverse it in one edit if the intended
  re-scope was different.
- `docs/proposals/` is created for owner-review-only documents that must not become binding by
  accident; A5 records the rule.
- The `widgets` table gained a `-- Phase 3 addition (D26)` comment inside the §5.2 catalogue instead of
  being physically moved: §5.2 is a spec catalogue, and moving tables would obscure the v1 shape.

**Still open (in rank order)**
1. **P0-1** workspace + `xtask` + CI — now with branch protection live, the PR must be green on
   ubuntu **and** windows before merge.
2. **P0-10** `AGENTS.md` → lean bootloader ≤ ~12 KB (policy approved; owner reviews the final shape).
3. **P0-2** `midata-domain` + `midata-i18n` — i18n lives in the crate, catalogues embedded at build.
4. ~~Owner action (M7): review the anti-pattern proposal and merge/reject rows.~~ **Done 2026-10-27** —
   all 37 rows merged into `REBUILD_PLAN.md` §3 as slug-keyed rows (D28); proposal file deleted.
5. `docs/scorecard.md` is still a stub — every `ROADMAP.md` number is hand-counted until `xtask stats`.

---

## 2026-10-27 — P0-12 (cont.) · M7 owner review merged: §3 gains 37 slug-keyed rows

**Landed (owner review of M7, branch `t/p0-12-owner-amendments`)**
- `REBUILD_PLAN.md` → **0.5-draft**. §3 now has two parts: **§3.1 rows 1–15** (original register, numbers
  kept as stable citation handles) and **§3.2–§3.8** — 37 owner-approved oracle-extraction rows grouped
  thematically (analytics results · query safety · AI contract · data I/O & onboarding · pedigree ·
  storage & settings · test integrity), each with a **stable slug** (`analytics.typed-results`,
  `query.bound-params`, `test-integrity.no-vacuous-assertions`, …). Owner rewords applied **verbatim** for
  P14 → `contract.stable-keys`, P20 → `state.command-only-mutations`, P26 →
  `config.business-vocabularies`, P30 → `settings.typed-facade`; P12's "query timeout" is defined as the
  SQLite progress-handler interrupt guard. Twelve fold-in findings added **one provenance clause** to the
  existing rows they belong to (row 8 now reads "…including credential files on disk") — no duplicate rows.
  §15 gains **D28** (with sub-decisions a/b/c) and header/footer stamps bumped.
- `docs/decisions.md`: D28 mirrored in ADR form; A5 marked **closed** (proposal merged, file deleted).
- `docs/contributing.md`: new **§3 Test-integrity checklist** operationalising §3.8 in six bullets (failure
  injected *and* zero partial rows · boundary named + negative case · values/invariants never key presence
  or magic totals · command surface not storage internals · file name states the behaviour · no vacuous
  clause); §1 Definition of Done now references it; later sections renumbered 4–8.
- `docs/architecture.md` §4: the business-vocabulary vs structural-identity distinction (P26) written where
  the row promises it — purpose tags/pregnancy-like values/suggestion lists = config data; sex, lifecycle
  status, `data_type`, `cardinality` = typed code; adding a business value is data, adding a sex is a §15
  decision.
- `docs/oracles/*.md` (8 files): every `## Anti-patterns` section opens with a **register-mapping pointer
  line** (finding number → §3 slug, or `§3 row N` for folded findings, or the governing decision for
  non-register items).
- `docs/proposals/anti-pattern-register-extension.md`: **deleted** — one authoritative home; provenance
  survives in D28 and in the oracle pointer lines. `docs/gaps.md` and `docs/testing.md` references updated.

**Numbers**
- §3 register: 15 rows → **52** (15 original + 37 slug-keyed). Slugs: **37**, none renamed later.
- Oracle files: **8 / 8** carry a register mapping covering **111** numbered findings.
- `REBUILD_PLAN.md` version 0.4-draft → **0.5-draft**; decisions D27 → **D28**.
- Inventory 0 / 222 rows done, queue 72 agent-hours — unchanged: this task changes the contract, not
  coverage.

**Decisions taken under autonomy (AGENTS.md §7)**
- Rows 1–15 keep their numbers instead of being absorbed into the thematic groups: the fold-in instruction
  itself cites rows by number ("row 8"), and other docs/proposal history do too. Slugs are the citation
  handle for the extension only — both are contract.
- The oracle pointer line maps **every** numbered finding, not just the ones that became rows: folded items
  point at `§3 row N`, non-register items at the governing decision (D9 pig policy, D21/D5 waived surfaces,
  AGENTS rule 12 i18n). Provenance is complete, §3 stays the only home.
- Test-integrity checklist placed as a new §3 (before the how-to checklists) and later sections renumbered;
  nothing referenced those section numbers by number.

**Still open (in rank order)**
1. **P0-1** workspace + `xtask` + CI — the register is now the reference the first crates must satisfy.
2. **P0-10** `AGENTS.md` → lean bootloader ≤ ~12 KB (owner reviews the final shape).
3. **P0-2** `midata-domain` + `midata-i18n` — `value.distinct-missing-states` and `value.one-resolver` are
   its acceptance criteria.

---

## 2026-10-27 — P0-1 · Workspace, `xtask` gates, ubuntu+windows CI

**Landed**
- Root workspace (`resolver = "2"`, `unsafe_code = "forbid"`, clippy deny-list, `panic = "unwind"`,
  `MIT OR Apache-2.0`), `Cargo.lock`, `.cargo/config.toml` (`cargo xtask` alias), `clippy.toml`,
  `deny.toml`, `.gitattributes` (LF everywhere, binary exceptions).
- **`xtask` only** — product crates stay birth-gated per task (D26). Dependencies: `anyhow` +
  `serde_json` only; no pre-populated workspace dependency table.
- Gates: `check-layers` (14-crate registered DAG with birth phase + manifest home, internal/external
  edges, dev-only testkit, app-as-dependency ban, egui/tokio/sqlparser/file-format homes),
  `file-budget` (500 soft / 800 alarm, shrink-only baseline), `i18n-coverage` (explicit
  `no-catalogues` state, FR-missing ratchet, orphan report), `stats` (deterministic scorecard, no
  timestamps), `banned-names`, `ci` (aggregator; missing local tools are loud skips, never passes),
  and `new-command`/`new-screen`/`seed`/`bench` skeletons that return an unsupported error.
- `.github/workflows/ci.yml`: `ci (ubuntu-latest)` + `ci (windows-latest)`, both run `cargo xtask ci`
  (fmt · clippy `-D warnings` · nextest · all gates · scorecard diff · cargo-deny · cargo-machete).
- Docs: `docs/architecture.md` §9 records the clock/store-handle/provider/actor injection seams for
  P0-2+ (no globals, no module-level connection); development/roadmap/ROADMAP/gaps updated.

**Numbers**
- Tests: 0 → **35** (all xtask gate unit tests; nextest green).
- CI: PR #2 — `ci (ubuntu-latest)` and `ci (windows-latest)` both **pass** (22 s / 56 s,
  run 40419756246). First real two-OS proof.
- Crates in workspace: **1** (`xtask`); 13 registered but not yet born.
- File-budget violations: **0** across 12 Rust files. `unsafe` tokens: 0. Clippy warnings: 0.
- Inventory coverage unchanged at 0 / 222; i18n coverage `n/a` (loud tracked skip until P0-2).
- Scorecard is **generated, committed and CI-diffed** — `ROADMAP.md` now quotes it instead of hand counts.

**Negative proofs recorded in the PR body (each violation temporary + reverted)**
| Gate | Intentional violation | Result |
|---|---|---|
| check-layers | `xtask` → unregistered `clap` | `unregistered external dependency` |
| file-budget | 501-line file | `new violation at 501 lines` |
| i18n-coverage | catalogues appear over a `no-catalogues` baseline | stale-baseline failure |
| i18n-coverage | EN key without FR over baseline `fr_missing: 0` | `FR coverage regressed` |
| stats | hand-edited scorecard | `--check` reports stale |
| banned-names | banned term in a shipped `.md` | occurrence reported |
| ci | unformatted target file | stops at the format step |

**Decisions taken under autonomy (AGENTS.md §7)**
- Adopted the recommended P0-1 split (workspace + `xtask` only). Creating ten empty crates to match
  Appendix C's older bullet would violate the birth-gating reading of D26.
- `stats` counts tests by a deterministic source scan of test attributes (doc tests excluded) rather
  than invoking nextest: the scorecard must be identical on ubuntu and windows and stable without
  compiling test binaries. Documented in the scorecard itself.
- Banned-name scope: shipped surfaces must be clean; the constitution/plan/decisions/gaps and the
  legacy spec are allowlisted because their job is to state or quote the ban.

**Owner TODO**
- After this PR merges: enable **Require status checks** in branch protection for
  `ci (ubuntu-latest)` and `ci (windows-latest)`. Until then the two jobs are informative, not merge
  gates.

**Still open (in rank order)**
1. **P0-10** `AGENTS.md` → lean bootloader ≤ ~12 KB (owner reviews the final shape).
2. **P0-2** `midata-domain` + `midata-i18n` — the first crates; run `cargo xtask i18n-coverage
   --write-baseline` when the catalogues are born so the skip becomes a real measurement.
3. **P0-3** `midata-store` + birth-gated migrations (D26).

## 2026-10-27 — P0-1 · Review round 1: no findings delivered; one gate-honesty fix

**What happened.** The fix-round session was launched with an unfilled template (`<branch>`, `PR #<N>`,
`round <k>`, and no findings block). Verified before acting: PR #2 on `t/p0-1-workspace-ci` has
**0 reviews, 0 review comments, 0 issue comments** via the GitHub API, and no findings file exists
locally, so **zero external findings exist to fix or contest**. Per owner ruling, the implementer did
**not** self-audit in the reviewer role (reviewer/implementer separation, `docs/contributing.md` §9);
an independent REVIEWER session runs next.

**Gates verified green locally** on the branch before and after the change (`cargo xtask ci`: fmt ·
clippy `-D warnings` · 37 nextest · check-layers · file-budget · i18n loud skip · banned-names ·
stats + committed-scorecard diff · cargo-deny · cargo-machete).

**Observation 01 (owner-approved fix, §3.8 `test-integrity.no-vacuous-gates`).** `ci::is_missing_binary`
classified a missing tool by string-matching `No such file or directory` / `os error 2` /
`The system cannot find the file` anywhere in the error chain. `process::capture` folds a tool's
**stderr** into that same error, so an *installed* tool that failed while naming a missing file (e.g.
`cargo-deny` without `deny.toml`, or `git -C /nonexistent status` → `fatal: cannot change to
'/nonexistent': No such file or directory`) was printed as `SKIP` and returned **0** locally — a gate
that silently did not bite. Now classified from the spawn `io::ErrorKind::NotFound` only. Negative
proof: the new regression test fails against the old predicate
(`a tool that ran and failed must fail the gate, never skip it`) and passes with the fix; the opposite
direction is covered end to end through `process::capture`. Tests 35 → **37**.

**Observation 02 (recorded, not fixed).** The declared MSRV (`rust-version = "1.80"`) is unverified —
no pinned-toolchain job exists. Row 6 of gaps "Known shortfalls".

**Observation 03 (reported to the owner, untouched).** `docs/review-templates.md` is **untracked** on
this branch (author unknown; it is the reviewer-agent contract). Left uncommitted rather than adopted.

**Two-OS proof after the fix.** Commit `b7035e7` re-ran CI: `ci (ubuntu-latest)` and
`ci (windows-latest)` both **green** (run 40421245292, 20 s / 43 s).

**Still open (rank order).** 1. Independent REVIEWER session on PR #2. 2. P0-10 `AGENTS.md` diet.
3. P0-2 `midata-domain` + `midata-i18n`.

**Review #2 round 1 (independent REVIEWER, separate session):** REQUEST_CHANGES — 0 BLOCKER / 1 MAJOR / 6 MINOR / 5 SUGGESTION; R1 is the shipped-contract defect (`APP_CRATES` rejects the required `midata → midata-app` edge, proven by a throwaway-copy test); full report in PR #2 comment <https://github.com/halmousama/MiData/pull/2#issuecomment-6430093550>; gate re-run green on this machine (37/37), no code touched, nothing pushed — this line left uncommitted for the implementing agent.

## 2026-10-27 — P0-1 · PR #2 round-1 fix session (R1–R6, S1–S5)

**Review record reconciliation (bookkeeping).** The round-1 report header claimed **6 MINOR** but listed
five (R2–R6). The report is otherwise consistent: 1 MAJOR (R1) + 5 MINOR + 5 SUGGESTION = 11 findings.
This entry treats the header as a counting slip, not a missing item: **R1–R6 and S1–S5 are all applied**,
and the PR body's fix-round table carries all eleven.

**R1 (MAJOR) — app roots are not libraries.** `xtask/src/layers/rules.rs` gained `APP_EDGES`, the only
place an app-to-app edge may be declared; today it holds exactly `midata → midata-app` (the eframe
composition root needs the egui shell). `check_workspace` rejects an app crate as a dependency unless
the depending package declares that edge, so `midata-cli → midata-app` stays forbidden. `midata-cli`
lost `any_internal` and now has an explicit allowlist — domain, i18n, store, engine (testkit as dev).
Three new layer tests: `ui_composition_root_may_depend_on_the_app_shell` (positive),
`headless_cli_may_not_depend_on_the_ui_shell` (negative), `application_crate_cannot_be_a_dependency`
(negative, engine → cli), plus `headless_cli_has_an_explicit_internal_allowlist`. Negative proof run:
temporarily moving the declared edge to `midata-cli` failed **both** the positive and the negative test
(`left: [Violation { package: "midata", message: "depends on application crate \`midata-app\` …" }]`),
then reverted.

**R2 — coverage numerator.** `docs/scorecard.md` now counts `done` rows with a **non-empty** evidence
cell (`—`/`-` do not count); `InventoryStats.done_with_evidence` is the ratchet input, asserted by
`inventory_numerator_requires_done_and_evidence` (three `done` rows, two with evidence, one numerator).

**R3 — golden metric.** Only PNGs under `crates/midata-app/**/snapshots/**` count
(`is_screen_golden`, unit-tested); the target is **11**, the screen list in `REBUILD_PLAN.md` §7.1, and
both facts are stated in the generated scorecard's source/notes. End-to-end proof: `touch
docs/logo.png` left the metric at 0/11, a probe at `crates/midata-app/snapshots/probe.png` moved it to
1/11; both removed.

**R4 — EN-total ratchet.** `i18n::check` now fails when the EN catalogue is smaller than
`docs/i18n-coverage.baseline` (`en_total`), so the field is no longer stored-and-ignored. `docs/i18n.md`
§5 documents both ratchets and the deletion rule (delete FR row + regenerate the baseline in one
change). Negative proof: temporary 1-key catalogues against `en_total: 2` failed with `EN catalogue
shrank: 1 key(s), baseline records 2 …`; reverted. Unit test
`ratchet_fails_when_the_en_catalogue_shrinks`.

**R5 — deny + machete negative proofs.** Temporary path dependencies in a scratch directory:
`temp-gpl` (`license = "GPL-3.0-only"`) made `cargo-deny check licenses` fail with `GPL-3.0-only …
rejected: license is not explicitly allowed`; `temp-unused` was reported by `cargo-machete` as an
unused dependency (exit 1). Both removed, `xtask/Cargo.toml` and `Cargo.lock` reverted.

**R6 — snapshot deferral tracked.** `docs/gaps.md` known-shortfall **7** records that CI has no snapshot
step, with the target **P0-9**, and P0-9's scope now names the Linux-only CI job; the P0-1 Scope bullet
and the workflow comment no longer imply it exists.

**S1** `birth` is documented as "declared and printed; enforced by owner review (D26)" in
`rules.rs`/`layers.rs`. **S2** orphan-FR-keys-fatal is P0-2 acceptance in `docs/gaps.md` and
`docs/i18n.md` §5. **S3** the scorecard says "0 (enforced by the gate)". **S4** the PR body's stale
`35` is corrected to `37` at the time of the fix (the branch now measures 43; the fix-round table states
both). **S5** all four CI actions are pinned to commit SHAs with the release tag in a trailing comment,
and `docs/architecture.md`'s header now matches §9 (updated when a binding decision is fixed ahead of
the crate).

**Numbers.** `xtask` tests **37 → 43**; workspace still 1 crate; inventory 0/222 (numerator now
`done`+evidence); goldens 0/11; i18n loud skip unchanged. `docs/scorecard.md` regenerated.
`cargo xtask ci` green locally after the changes; the two-OS re-run starts with the pushed commit —
no CI-green claim is made here until the PR checks report it.

**Still open (rank order).** 1. Round-2 reviewer session on PR #2. 2. P0-10 `AGENTS.md` diet.
3. P0-2 `midata-domain` + `midata-i18n` (with the S2 acceptance and the first real `en_total`).

**Review #2 round 2 (independent REVIEWER, separate session):** APPROVE — 0 BLOCKER / 0 MAJOR / 0 MINOR / 2 SUGGESTION (N1: line 287 cites a non-existent `docs/contributing.md` §9, N2: gaps records no run id for the fix commit `b1d52fe`); round-1 items R1–R6, S1 and S3–S5 verified fixed in the tree (R1 positive+negative layer tests, R2 `done_with_evidence`, R3 §7.1 11-screen golden filter, R4 EN-total ratchet, R5 deny/machete rows, R6 known-shortfall 7) and **S2 confirmed as a P0-2 acceptance wire, not a gate change** (orphans still report-only); round-1 header's "6 MINOR" reconciled to the 5 listed (11 findings total); full report in PR #2 comment <https://github.com/halmousama/MiData/pull/2#issuecomment-6437110096>; gate re-run green on this machine at `b1d52fe` (43/43) and both PR checks green; no code touched, nothing pushed — this line left uncommitted for the implementing agent.

---

## 2026-10-27 — P0-2 · `midata-domain` + `midata-i18n` born; i18n gate made fatal

**Landed**
- `crates/midata-domain` (L0, pure, zero I/O, deps `serde`/`chrono`/`thiserror`): identity vocabulary
  (`Sex`, `Status` + `validate_exit_date`, `SpeciesKey` as an open registry — no species enum anywhere),
  dynamic-field vocabulary (`DataType`, `Cardinality`, `Value`/`EncodedValue` with the exactly-one-column
  rule, strict bounded JSON-array codec for `multi_select`, ISO dates, finite numbers), `latest_value`
  ordering (`recorded_on` then `id`), `Age::between` (leap-day anniversary clamp), `Money` in `i64`
  minor units, `PedigreeBounds` (1–10 generations, 500 nodes), `CommandError` (reason + i18n key +
  params) and the `Clock`/`SystemClock` seam. Crate header denies
  unwrap/expect/panic/todo/unimplemented/unreachable/indexing.
- `crates/midata-i18n` (L0, pure): `en.tsv` (source) + `fr.tsv` embedded with `include_str!`,
  `Catalogue::{embedded,from_tsv_pair,get,coverage}`, `Translator::{t,format,has}`, `t!`/`tf!`,
  `Language` (`en`/`fr`, default `en`). 19 keys, all `err.*` — only strings the domain crate can return.
- `xtask i18n-coverage` is now a real gate with four teeth (`xtask/src/i18n/gate.rs`, 11 unit tests):
  **orphan FR key fatal** (the round-1 S2 wire), **unused EN key fatal** (speculative key = dead key),
  EN total may not shrink, missing FR may not grow. Report line now prints EN total, FR
  translated/EN-total + percentage, FR rows, missing/orphan/unused and the baseline.
- Both crates registered in `xtask/src/layers.rs` with `birth: "P0-2"`; per-crate `README.md` public-API
  contracts written; `docs/i18n.md` §1/§5/§6 and `docs/architecture.md` §9 (clock + translator seams)
  updated to the shipped shape.

**Decisions taken under autonomy (all in the docs)**
- `t!(translator, "key")` instead of `t!("key")`: a process-wide language is a global, which
  `docs/architecture.md` §9 forbids — recorded in `docs/i18n.md` §1 as a deliberate refinement.
- `SystemClock` ships inside `midata-domain` (no composition root exists before P0-5); a source-scan
  test asserts `Utc::now()` appears only there.
- `serde_json` is a **dev-dependency** of `midata-domain` only (approved Phase-0 crate, no new lock
  entry, declared as `dev_external` in `xtask/src/layers/rules.rs`); the persisted codec is hand-rolled.
- Integration-test helpers carry a file-level `#![allow(clippy::expect_used)]` with a comment: the
  workspace policy already allows `expect` in tests, but the lint only sees `#[test]` functions, so
  fixture helpers have to opt in explicitly (no non-test code is affected).

**Negative proofs (temporary edits to the real catalogues, each reverted)**
- orphan FR row → `orphan FR key(s) …: err.orphan.row`, gate fails.
- row deleted from both catalogues → `EN catalogue shrank: 18 key(s), baseline records 19`, gate fails.
- row deleted from `fr.tsv` only → `FR coverage regressed: 1 missing key(s), baseline allows 0`, gate fails.
- 20th key added to both, nothing referencing it → `EN key(s) that no product source references …:
  err.speculative.placeholder`, gate fails.

**Numbers.** Tests **43 → 128** (`midata-domain` 60, `midata-i18n` 16, `xtask` 52); crates **1 → 3**;
i18n **n/a → EN 19 keys 100%, FR 19/19 (100%)**, baseline `state: catalogues / en_total: 19 /
fr_missing: 0`; file-budget 0 violations over 36 Rust files; `check-layers` green (3 registered, 11
planned); inventory 0/222 unchanged (no inventory row is claimed by a crate birth). `docs/scorecard.md`
regenerated and committed with the change.

*(The 128 / `xtask` 52 figures above are this entry's own snapshot; superseded by the P0-2 re-land
on the merged tree: measured 87 xtask / 163 total.)*

**Still open (rank order).** 1. P0-3 `midata-store` v0 + migrations. 2. P0-10 `AGENTS.md` diet.
3. D30 enforcement — the commit-msg hook and the vendor/model-name grep do not exist yet
(`docs/gaps.md`, known shortfall 8): honour-system until then, which is why this commit carries no
attribution trailer and no model name. 4. `midata-testkit`'s `FixedClock` arrives with P0-4.

## 2026-10-27 — P0-13 · D30 policy recorded; `main` history scrubbed

**What landed.** D29 (independent reviewer loop) and D30 (attribution repeal) are now recorded in
`REBUILD_PLAN.md` §15 and `docs/decisions.md` — D30 had been cited by `AGENTS.md`, `docs/gaps.md` and
this log while existing in no decision table at all. The four places that still mandated the
`Co-Authored-By` trailer (`REBUILD_PLAN.md` §13.4, `docs/contributing.md` §Git, `docs/decisions.md` D25,
`docs/review-templates.md` A) now state the ban instead, and the example commit in `docs/contributing.md`
no longer puts the owner's name and address on an agent-authored commit. Two defects in the in-flight D30
edit were fixed before it landed: a stray object-id fragment inside `unrepresentable` (`REBUILD_PLAN.md`
§5.5) and that misattributed example line.

**History.** `main`'s seven commits were rewritten with `git-filter-repo` (message-only callback,
`^Co-Authored-By:` stripped case-insensitively, trailing whitespace renormalised). Every tree stayed
byte-identical (`b886fe2f` before and after) and the subject and order of all seven are unchanged; the
push was `--force-with-lease` against the verified old tip `b65e614`. The squash commit of PR #2 carried
six trailer lines on its own — a squash-merge aggregates the PR's commit trailers into one message, which
is how the name reached `main` though no PR body mentioned it.

**Repo settings.** Squash-only: `allow_merge_commit` and `allow_rebase_merge` disabled. `main` had no
branch protection at all (the GET returned 404), so this session created it rather than restoring it:
required status checks `ci (ubuntu-latest)` and `ci (windows-latest)`, strict up-to-date required, force
pushes and deletions blocked, no review requirement (a solo owner cannot approve their own PR).

**Not done on purpose.** The scrub scope was `main` only, by owner choice. `t/p0-1-workspace-ci` and
`t/p0-12-owner-amendments` still carry the old commits on the remote, and `t/p0-2-domain-i18n`'s remote
tip still has `b65e614` in its ancestry — force-push that branch before opening its PR or the trailer
returns with the merge. D30 also stays honour-system: no `commit-msg` hook, and the banned-name gate
still greps only the legacy product name. The formal gap entry lives in P0-2's `docs/gaps.md` §8,
which quotes the sentence this commit replaces — reword it when that branch lands.

**Numbers.** commits on `main` 7 → 7 (rewritten, none added); `Co-Authored-By` occurrences 14 → 0 across
the rewritten local refs; tree `b886fe2f` unchanged; backup bundle `../midata-pre-scrub.bundle` (359 KB).

## 2026-10-27 — D31 · Supervisor mode: delegated merge authority

**What landed.** D31 is recorded as a row in `REBUILD_PLAN.md` §15 and a section in
`docs/decisions.md`; `AGENTS.md` gains §12 as the operating procedure and `docs/review-templates.md`
gains the SUPERVISOR template (stages 0–7). A SUPERVISOR agent may now run consecutive task cycles —
fresh implementer, fresh reviewer, at most two review rounds — and squash-merge through `gh pr merge`
without owner action, but only while all six conditions hold: APPROVE with 0 BLOCKER/0 MAJOR, both
required checks green on the PR head, no escalation flag, no owner-reserved surface in the diff, a
merge report paragraph in the devlog, and no `plan/HOLD`. Budget 3 tasks then an owner digest; a task
that fails twice escalates instead of being retried; the owner revokes by creating `plan/HOLD` or by
amending the row.

**Why it is not a self-merging implementer.** Delegation goes to an agent that never implements and
never reviews, and the merge itself happens on GitHub, so branch protection and the required checks are
enforced server-side rather than trusted. Workers start with fresh contexts, which makes the repository
the only memory: the compaction risk disappears because no binding rule lives in a conversation summary.

**Precondition, checked before adopting.** A probe subagent reported shell access, `git 2.53.0`, an
authenticated `gh` with `repo`/`workflow` scopes and filesystem write access.

**Urgent queue closed first.** The remote `t/p0-2-domain-i18n` tip was force-pushed to `cb4405c` (clean
ancestry on `f862d25`) before anything else — leaving it on `94d2fd5` would have kept `b65e614`
reachable and returned the trailers through the next squash. PR #4 was then squash-merged as `14a79ca`
after confirming the D30 row and the four flipped surfaces; its branch was deleted and `main` scans
clean.

**Numbers.** `main` 8 commits; trailer occurrences on `main` 0; PR #4 checks green (ubuntu 19 s, windows
45 s); the D30 session's four follow-up items are down to three.

**Owner authorisation for the two owner-reserved actions above.** The owner confirms they instructed
both owner-reserved actions recorded here (the force-push of the `t/p0-2-domain-i18n` remote tip and
the squash-merge of PR #4), and acknowledges that PR #4 carried no reviewer report, a deviation from
D29 accepted by the owner. Recorded 2026-10-30.

**Review #5 round 1 (independent REVIEWER, separate session):** REQUEST_CHANGES — 0 BLOCKER / 3 MAJOR / 5 MINOR / 2 SUGGESTION (R1: the binding D31 row lists six merge conditions, all four restatements say five and drop the devlog-report item, and `AGENTS.md` §12 names them only by count; R2: six superseded "owner squash-merges" statements left standing in `AGENTS.md` §5/§7.4, §13.4 and `docs/contributing.md` §6/§9, so the constitution contradicts itself; R3: the devlog records a remote force-push and the PR #4 squash-merge — both owner-reserved — without stating their authority, and PR #4 carries no reviewer report under D29); docs-only fast path (A+D), C skipped, B sampled on merge conditions/budget/escalation triggers/cross-references; every number in the entry verified against the tree and the remote (8 commits, 0 trailers, PR #4 timings 19 s/45 s, `cb4405c`, `git 2.53.0`, `gh` scopes) and the three xtask gates re-run green on this machine; full report in PR #5 comment <https://github.com/halmousama/MiData/pull/5#issuecomment-6532761853>; no code or docs touched, nothing pushed — this line left uncommitted for the supervisor.

**Review #5 round 1 fixes (fix round, same branch, 2026-10-30):** R1 the six D31 merge conditions are now
enumerated identically in `AGENTS.md` §12, `docs/decisions.md` D31, the SUPERVISOR template stage 5 and
the PR body — the devlog restatement was corrected too; R2 the owner-only-merge carve-out
"except inside the D31 envelope" landed at all six superseded statements (`AGENTS.md` §5, §7.4, §13.4
twice, `docs/contributing.md` §6 and §9); R3 the owner-authorisation paragraph is recorded in the D31
entry above; R4 budget/digest/round-3 stop added to §12; R5 the IMPLEMENTER (kickoff) and FIX-ROUND
templates now exist in `docs/review-templates.md`; R6 the escalation flag is defined (gaps Status
`escalated`, or `plan/ESCALATE`) in §12, D31 and the template; R7 "§3 security rows" is resolved to
§3.1 rows 8–10, §3.3, §3.4 wherever the conditions are restated (§15 untouched, per the owner);
R8 stamps: `AGENTS.md` 0.4-draft with the §12/D31 change line, P0-10 re-measured at **36.4 KB**
(35.6 KiB); R9 D29/D30/D31 rows added to the gaps Closed table; R10 the docs-only fast path stated in
the REVIEWER template. `cargo xtask ci` green (the i18n skip is the tracked no-catalogues state).

**Review #5 round 2 (independent REVIEWER, separate session):** APPROVE — 0 BLOCKER / 0 MAJOR / 1 MINOR / 4 SUGGESTION; all ten round-1 findings FIXED (R1 six conditions enumerated identically in §12/decisions/stage 5/devlog/PR body with §15 untouched per the ruling; R2 six carve-outs landed and no un-carved owner-only-merge statement remains outside the D25 historical record; R3 owner authorisation recorded at `log/devlog.md:444`; R4–R10 each satisfied at the cited line), delta is scope-clean and D30-clean with `517de62` still the parent (fast-forward, no rewrite), `cargo xtask ci` green here, `wc -c AGENTS.md` = 36 436 = 36.4 KB (35.6 KiB) = 3.04x the 12 KB target so the R8 figures are exact, no new MAJOR introduced (N1 is a one-line PR-body/stage-0 mismatch, N2–N5 are polish); no round 3 needed; full report in PR #5 comment <https://github.com/halmousama/MiData/pull/5#issuecomment-6532990391>; no code or docs touched, nothing pushed — this line left uncommitted for the supervisor.

## 2026-10-30 — D31 · Supervisor mode adopted on `main` (PR #5, pre-flight for the delegated loop)

**Merge report (PR #5 · task D31 · pre-flight, not counted against the 3-cycle budget).** Two review
rounds by a fresh independent reviewer (sections A+D, docs-only fast path; B sampled at the contract
risk). Round 1: **REQUEST_CHANGES — 0 BLOCKER / 3 MAJOR / 5 MINOR / 2 SUGGESTION** — R1 the binding
§15 row lists six merge conditions while all four restatements said five; R2 six standing
owner-only-merge statements (§5, §7.4, §13.4 ×2, contributing §6/§9) were not superseded, so the file
simultaneously said "escalate every main push" and "the supervisor merges"; R3 the devlog recorded two
owner-reserved actions (the `t/p0-2-domain-i18n` force-push and the PR #4 squash-merge) with no stated
authorising instruction. Fix round `9348ab5` (one docs commit, fast-forward, no rewrite). Round 2:
**APPROVE — 0 BLOCKER / 0 MAJOR / 1 MINOR / 4 SUGGESTION**, all ten round-1 findings FIXED, no new
MAJOR. CI on the merged head `9348ab5`: run **41124154529** — `ci (ubuntu-latest)` 19 s,
`ci (windows-latest)` 58 s, both green. Reports: PR #5 comments
[6532761853](https://github.com/halmousama/MiData/pull/5#issuecomment-6532761853) and
[6532990391](https://github.com/halmousama/MiData/pull/5#issuecomment-6532990391).

**Deviations, stated rather than buried.** (i) §15's D31 row was left exactly as the owner wrote it and
the four restatements were aligned to its six conditions — owner ruling, taken because the row is
binding and owner-amended. (ii) The round-1 review applied the D29 docs-only fast path (A+D) before the
template stated it; R10 fixed that gap in the same PR. (iii) The working tree carried an uncommitted
duplicate of the SUPERVISOR template section (a stray second copy appended after the committed one); it
was stashed before review rather than committed, and nothing in it was lost — the committed section
(`docs/review-templates.md:39`) already carried stages 0–7.

**Still open.** N1 (PR body asserted a stage-0 wording change that was not made — corrected in the body,
not in the file), N2 (condition 5 is literally unsatisfiable as written; discharge wording is in §12),
N3 (`escalated` is a legal gaps Status value that `docs/gaps.md` never documents — add one line),
N4 (§3.4 is named "security-adjacent" although it is the AI-contract block — fail-safe, costs avoidable
escalations), N5 (the bootloader grew 34 177 → 36 436 B while P0-10 is open at 3.0× target — §12's
six-condition list should collapse to a pointer when the diet lands; wire that into P0-10's scope).

**cycle 0 (pre-flight): D31 merged (PR #5, 3M→0M over 2 rounds, run 41124154529) · next: P0-2f**

## 2026-10-30 — P0-2f · Docs truth pass (roadmap focus, closure-stamp DoD, P0-14 promotion)

**Landed (PR [#6](https://github.com/halmousama/MiData/pull/6), docs-only).**
- `docs/roadmap.md`: truthful `Updated:` stamp and "Current focus". Verified, not assumed: PR #3 is
  **CLOSED** (`mergedAt` null, `closedAt` 2026-10-27T09:35:38Z), P0-2 lives only on
  `t/p0-2-domain-i18n` (`cb4405c`), and **`main` has no `crates/` directory at all**. Focus order is
  **P0-2f → P0-14 → P0-2 re-land → P0-3**, with P0-3 stated as blocked until P0-2 is on `main`.
- `docs/contributing.md`: DoD gains the closure-stamp rule — `ROADMAP.md` header stamp and
  current-focus line updated at task closure (matching `Updated:` stamp in `docs/roadmap.md`).
- `docs/gaps.md`: P0-2f (rank 2) and P0-14 (rank 3) rows added; ranks renumbered 1–12; P0-2 Status
  corrected to "branch fixes, PR closed unmerged, re-land queued"; Status vocabulary
  (`open`/`done`/`escalated`) documented; P0-10 re-ranked 2 → 12 with the `AGENTS.md` §12 pointer
  follow-up wired in; known shortfall 8 added with its traceability (found during P0-2 on the branch,
  promoted to P0-14 on 2026-10-30). No vendor/model literals printed — P0-14 records the
  assembled-in-code mechanism and the gate negative proof instead.

**Numbers.** Queue open sum 62 → **66.5 agent-hours** (72 start − 10 P0-1 + 1.5 P0-2f + 3 P0-14;
P0-2's 8 h stays open because PR #3 closed unmerged). `AGENTS.md` re-measured at **36 436 B** = 3.04×
the 12 KB P0-10 target. `cargo xtask ci`: `xtask ci: OK — every gate that can run has run and passed`;
the scorecard diff was clean, so no scorecard commit.

**Still open.** (1) Root `ROADMAP.md` remains stale (says next task P0-10) — outside P0-2f's declared
file scope; the new DoD rule forces its update at the next closure. (2) **P0-14** — D30 is still
honour-system until the hook and term list land. (3) **P0-2 re-land** — the reviewed branch still has to
reach `main` before P0-3 can start. (4) **P0-10** diet, now rank 12.

**Review #6 round 1 (independent REVIEWER, separate session):** REQUEST_CHANGES — 0 BLOCKER / 3 MAJOR / 3 MINOR / 3 SUGGESTION (R1 the P0-14 row and shortfall 8 quote a clause AGENTS.md never contains — §5 actually says the hook and term list "do not exist yet"; R2 "review finding R1 of PR #3" and "round-1 review fixes" cite a review record that does not exist: PR #3 has 0 reviews, 0 comments, an empty timeline, and the branch is a single commit; R3 the declared ROOT `ROADMAP.md` deviation is a legitimate scope boundary, but the known shortfall is not entered in the ranked queue, so the wrong-boot-state defect survives in the first doc every session reads); docs-only fast path (A+D), C skipped, B sampled on the P0-3 blocker, the D31 six conditions and the deviation; every numeric and state claim re-verified (PR #3 CLOSED/`mergedAt` null/`closedAt` 2026-10-27T09:35:38Z, empty `crates/` on `origin/main`, `cb4405c`, `wc -c AGENTS.md` = 36 436 = 3.04×, Sum 66.5 recomputed from the Est. column, ranks 1–12 contiguous, both stamps 2026-10-30, no scorecard in the diff, no vendor/model literal and no trailer) and `cargo xtask ci` re-run green here; full report in PR #6 comment <https://github.com/halmousama/MiData/pull/6#issuecomment-6533250313>; no code or docs touched beyond this line, nothing pushed.

**Fix round 1 (R1–R6, S1–S3).** All nine addressed on the branch. **R1** — the P0-14 row and shortfall 8
now quote the constitution's real sentence (`AGENTS.md` §5: "Review-enforced today: the `commit-msg` hook
and the vendor/model term list in the banned-names gate do not exist yet", D30: "Review-enforced
**until** … land") instead of the invented clause. **R2** — the "PR #3 review finding R1" /
"round-1 review fixes" attribution is gone from `docs/gaps.md` (queue row, P0-2f source, P0-2 status) and
`docs/roadmap.md`: PR #3 has 0 reviews / 0 comments / an empty timeline and its branch is a single
commit, so the docs now say exactly that and record that the re-land needs a fresh review. **R3** —
supervisor ruling accepted: the four-file boundary stands as a legitimate boundary, and the ROOT
`ROADMAP.md` is now owned under a declared scope amendment and re-stamped (P0-10 → P0-14 focus,
"9 tasks queued, none blocked" → 10 open / 4 ready / 6 blocked, `AGENTS.md` 33.5 KB → 36 436 B); no
shortfall 9 was needed because nothing in the file stayed unfixable. **R4** — P0-14(d) mirrors
`is_allowed_path` (AGENTS/REBUILD_PLAN/decisions/gaps/legacy-spec) plus `ARTCRAFT_INVESTIGATION.md`, and
adds the reference-vs-attribution rule that makes the clean full-tree run passable (the architecture
doc's vendor-named LLM API dialect is a reference, not attribution). **R5** — P0-2f is stamped **done
(2026-10-30, PR #6)**, the Closed table gains its row, and the focus line moves to **P0-14**; the stamp
precedes the merge by one action, stated in the PR body. **R6** — "D31 §12 condition-3" became "an
`AGENTS.md` §12 condition-3 escalation flag (D31)". **S1** — the ROADMAP size/queue numbers fixed (it is
the R3 fix). **S2** — P0-14(b) cites the existing precedent `xtask/src/gates.rs:31`
`concat!("ru", "metrics")` plus the `:92` self-scan test. **S3** — P0-14(c) names
`docs/banned-names.baseline` and a `cargo xtask banned-names` gate whose count may only shrink, like
`docs/i18n-coverage.baseline`.

**Numbers after the fix round.** Queue open sum 66.5 → **65 agent-hours** (P0-2f closed, 1.5 h off the
open sum; 10 open rows, 4 ready / 6 blocked). `cargo xtask ci` green; scorecard unchanged (docs only).

**Review #6 round 2 (independent REVIEWER, separate session):** APPROVE — 0 BLOCKER / 0 MAJOR / 2 MINOR / 3 SUGGESTION at `6e40c3e` (R1 FIXED, R2 PARTIAL — committed docs carry the corrected provenance but the PR body still says "the exact defect R1 of the PR #3 review raised" and still reports the removed "fixes applied" wording, R3 FIXED under the declared scope amendment, R4 FIXED, R5 FIXED with the pre-merge stamp declared, R6 FIXED, S1–S3 FIXED with `gates.rs:31`/`:92` and the absent `docs/banned-names.baseline` both verified); docs-only fast path (A+D), C skipped, B sampled on D30/§5/§8/§12/D27-A2; all delta numbers re-measured (Est. column sums 76.5 total − 10 − 1.5 = 65 open across 10 rows, 4 ready / 6 blocked by transitive dependency resolution, `wc -c AGENTS.md` = 36 436 = 35.6 KiB, ranks 1–12 contiguous, three 2026-10-30 stamps, 5 files, `cb185d4` an ancestor, 4 commits D30-clean) and `cargo xtask ci` re-run green with the scorecard unchanged; no round 3 needed; full report in PR #6 comment <https://github.com/halmousama/MiData/pull/6#issuecomment-6533343696>; no code or docs touched beyond this line, nothing pushed.

**Merge report (PR #6 · task P0-2f · cycle 1 of 3).** Two review rounds by a fresh independent
reviewer (docs-only fast path A+D, B sampled). Round 1: **REQUEST_CHANGES — 0 BLOCKER / 3 MAJOR /
3 MINOR / 3 SUGGESTION** — R1 the P0-14 row quoted an `AGENTS.md` §5 sentence that exists nowhere
(the real text says the hook and term list "do not exist yet"); R2 "PR #3 round-1 review fixes" was
unverifiable provenance (PR #3 carries 0 reviews, 0 comments, an empty timeline and a single commit);
R3 the correct truth-stamp left the *first-read* boot doc `ROADMAP.md` still naming P0-10 as next.
Fix round `c949a27`+`6e40c3e`. Round 2: **APPROVE — 0 BLOCKER / 0 MAJOR / 2 MINOR / 3 SUGGESTION**,
R1/R3/R4/R5/R6 and S1–S3 FIXED, R2 PARTIAL in the PR body only (fixed in the body, field R7b), no new
MAJOR. CI on the pre-report head `6e40c3e`: run **41127148842** — ubuntu 23 s, windows 45 s, both
green. Reports: PR #6 comments
[6533250313](https://github.com/halmousama/MiData/pull/6#issuecomment-6533250313) and
[6533343696](https://github.com/halmousama/MiData/pull/6#issuecomment-6533343696).

**Deviations, stated rather than buried.** (i) **Scope amendment, declared before it was used:** root
`ROADMAP.md` was outside P0-2f's four declared files; R3 ruled the boundary legitimate but the stale
boot doc fatal to the task's purpose, so the supervisor widened the file set to five and the amendment
is recorded in the PR body and in the P0-2f row — not silently. (ii) The P0-2f row is stamped
`done (2026-10-30, PR #6)` one action before the squash exists; the PR body declares that gap and the
devlog line below closes it. (iii) **R7a is an owner question, not a fix:** the P0-14
reference-vs-attribution rule narrows binding D30 ("no vendor/model name in docs") to attribution
contexts, decided inside a docs task. It changes no D30 text and the conflict pre-exists in
`AGENTS.md`'s own "OpenAI-compatible" policy line, so it did not block merge — but the owner should
confirm the reading when P0-14 is picked up. (iv) `docs/banned-names.baseline` does not exist yet;
P0-14 describes it as future work, not as landed.

**cycle 1: P0-2f merged (PR #6, 3M→0M over 2 rounds, run 41127148842) · next: P0-14**

---

## 2026-10-30 — P0-14 · D30 mechanical enforcement: `commit-msg` hook + attribution term list

**Landed**
- `tools/hooks/commit-msg` — checked-in POSIX `sh` hook, no TTY, no prompt. It is a thin caller of
  `cargo xtask commit-msg <message-file>` (or `$XTASK_BIN` when a built binary is supplied) and
  **fails closed**: no message file, no work tree, no cargo or a broken binary refuses the commit
  instead of passing it unverified. Install is one documented step (`docs/contributing.md` §6).
- `xtask/src/terms.rs` — the D30 term list (the attribution trailer + AI vendor/model names), every
  literal assembled from fragments so the gate cannot flag its own definition; matching is
  case-insensitive and word-bounded (the first baseline sweep caught a tunnel product's name ending
  in a model name as a false positive, which is why substring matching was not enough).
- `xtask/src/attribution.rs` — the tree scan, the `path<TAB>term<TAB>reason` allowlist, the
  shrink-only ratchet and the commit-message check; wired as `cargo xtask banned-names` (run inside
  `cargo xtask ci` beside the legacy product-name list) and `cargo xtask commit-msg <file>`.
- `docs/banned-names.baseline` — committed at birth with **5 allowlisted entries**, all `reference`:
  the API dialect line in `docs/architecture.md`, the two docs that state the ban
  (`docs/contributing.md`, `docs/review-templates.md`) and `log/devlog.md` twice (the history-scrub
  record and the policy line it quotes). `ARTCRAFT_INVESTIGATION.md` joined `ALLOWED_PATHS`
  (additive, stated in the PR).
- Tests: **21** new unit tests (term assembly + self-source scan, boundary matching, triage rules,
  baseline parsing, attribution-reason rejection, stale-entry ratchet, message check, git comments)
  and 5 process-level hook tests (reject trailer, reject vendor term, accept clean, fail closed on a
  missing file, fail closed on an unrunnable checker).

**Numbers.** Tests 43 → **69** in `xtask` (`cargo nextest run -p xtask`: 69 passed). File budget
unchanged at 0 violations (largest new file: `attribution.rs`, well under 500 lines). Inventory
coverage unchanged (tooling task). Scorecard regenerated: test count 43 → 69, crates 1.

**Negative proofs (commands in the PR body).** The hook rejects a synthetic bad message and accepts a
synthetic good one; the gate fails on a synthetic introduced violation and passes once it is removed.

**Still open**
- **R7a owner confirmation** (carried from PR #6): the reference-vs-attribution rule narrows binding
  D30 to attribution contexts. Implemented exactly as the P0-14 row specifies — the row's text is the
  queued spec — and recorded in the row as pending confirmation. No D30 text was changed.
- `git commit --no-verify` still bypasses any hook; the tree gate is the enforcement that survives
  that, which is why both exist.

**review #7 round 1: REQUEST_CHANGES, 0B/1M/4m/4s** (R1 major: `git commit -v` diff below the scissors line is scanned by the hook and refuses a clean message on `log/devlog.md` / `docs/architecture.md`).

**Fix round for review #7 (R1–R9), same branch.**
- **R1 (major)** — `attribution.rs::strip_git_comments` now cuts the message at Git's scissors line
  (`# … >8 …`) before dropping comment lines. Git discards everything below that line, so the hook
  does too: a verbose commit whose **diff** mentions a term passes again, while a trailer in the real
  message still fails. Covered by `a_verbose_diff_below_the_scissors_line_is_not_scanned`,
  `a_trailer_above_the_scissors_line_is_still_rejected` and the new process-level
  `hook_accepts_a_verbose_message_whose_diff_mentions_a_term`; reproduced end-to-end in a scratch repo
  (clean verbose commit exit 0 with the term below the scissors line; trailer commit exit 1).
- **R2** — `Hit` carries `terms::TermKind`; `render_baseline` bails on any attribution hit that is not
  already recorded, so `--write-baseline` can no longer launder an in-tree trailer into a `reference`
  row. Deliberate refinement of the finding's "bail on any Attribution hit": a literal bail is
  unrepairable, because `docs/contributing.md`, `docs/review-templates.md` and `log/devlog.md` quote
  the trailer by design (they are not in `ALLOWED_PATHS`, the baseline is their only record), so the
  generator could never run again. The rule is therefore "never *newly* allowlisted"; verified that
  regeneration still reproduces the 5 rows, and that a refused write leaves the file byte-identical.
  Tests: `the_baseline_generator_refuses_an_attribution_claim`,
  `the_baseline_generator_still_records_a_ban_documenting_reference`,
  `the_baseline_generator_renders_reference_rows`.
- **R3** — `source::extensionless_text_files` (≤ 1 MiB, UTF-8 only) now feeds **both** name scans, so
  `tools/hooks/commit-msg`, the licences and any future extensionless text file are in scope. Test:
  `source::tests::extensionless_text_files_are_scanned_and_binaries_are_not`.
- **R4** — the model list uses one word-bounded vendor stem instead of `-4` / `-5` needles, so a
  suffixed model name (`…-4o`) is caught while a longer word is not. Test:
  `a_model_name_with_a_suffix_is_still_found`.
- **R5** — numbers corrected: **21 unit + 5 hook = 26** new tests (the scorecard's 43 → 69 was right).
  Corrigendum: commit `a7f60c5`'s message says "11 unit tests"; history is not rewritten, so the
  correction lives here and in the PR body.
- **R6** — CI run [41129162523](https://github.com/halmousama/MiData/actions/runs/41129162523) added
  to the P0-14 row's evidence.
- **R7** — `docs/gaps.md` shortfall 9 names the exact stale sentence in `AGENTS.md` §5 ("…do not exist
  yet") and that P0-14 makes it false; the file is owner-reserved, so the edit is recorded, not made.
- **R8** — the baseline-file header now records that `docs/banned-names.baseline` sits in the shared
  `ALLOWED_PATHS` and is therefore also exempt from the legacy product-name scan (harmless; the file
  only holds allowlisted terms).
- **R9** — `docs/gaps.md` shortfall 10 records that the end-to-end hook tests are `#![cfg(unix)]` and
  never run on Windows CI, with the two cheap fix options.

**Numbers after the fix round.** Tests 69 → **77** in `xtask` (`cargo nextest run -p xtask`: 77
passed; +8: five attribution, one term-list, one source-walk, one hook). The attribution tests moved
to `xtask/src/attribution/tests.rs` to stay under the 500-line file budget. File budget 0 violations;
inventory coverage unchanged (tooling). `cargo xtask ci` green.

**review #7 round 2: APPROVE, 0B/0M/2m/5s** (R1–R9 fixed, R2 substitute rule ruled in-substance compliant; residual allowlist keying and two stale PR-body numbers are MINOR).

**Merge report (PR #7 · task P0-14 · cycle 2 of 3).** Full review (code path, A–D; section C executed,
not assumed). Round 1: **REQUEST_CHANGES — 0 BLOCKER / 1 MAJOR / 4 MINOR / 4 SUGGESTION** — R1 the hook
scanned the whole `COMMIT_EDITMSG`, so under `git commit -v` the **diff** below Git's scissors line was
scanned too and a clean commit was refused whenever its diff mentioned a term (and `log/devlog.md`,
touched by nearly every task, contains one); R2 `--write-baseline` wrote `reference` for every hit, so an
attribution trailer could be laundered into the allowlist; R3 extensionless files were invisible to the
scan while the row claims the whole tree is in scope; R4 the `-4`/`-5` needles missed a suffixed model
variant; R5 the stated test counts were not measured. Fix commits `0e95b9c`, `f8a1da5`, `6f006b2`,
`aa0beb4`. Round 2: **APPROVE — 0 BLOCKER / 0 MAJOR / 2 MINOR / 5 SUGGESTION**; R1 reproduced fixed
end-to-end in a scratch repo (verbose commit accepted, trailer above the scissors line still rejected),
R3/R4 bite, no new MAJOR. CI on the merged head `aa0beb4`: run **41130875779** — ubuntu 20 s,
windows 53 s, both green. Reports: PR #7 comments
[6533681360](https://github.com/halmousama/MiData/pull/7#issuecomment-6533681360) and
[6533860284](https://github.com/halmousama/MiData/pull/7#issuecomment-6533860284).

**Deviations, stated rather than buried.** (i) **R2 was implemented as a substitute, and the reviewer
ruled it compliant rather than accepting it on trust:** the fixer refused the literal "bail on any
attribution hit" because the three ban-documenting surfaces quote the trailer by design and are not in
`ALLOWED_PATHS`, which would make `--write-baseline` permanently fail and the allowlist unrepairable —
breaking the row's own (c). The substitute ("never *newly* allowlisted") closes the reproduced laundering
path by measurement and the reviewer verified the residual hole. (ii) The substitute leaves **R10 open**:
the allowlist is keyed by `(path, term)`, so an *additional* attribution line inside an already-allowlisted
pair passes unremarked. Recorded, not hidden. (iii) `a7f60c5`'s message states an unmeasured test count;
history is not rewritten (D30 forbids the alternative), so a corrigendum is recorded in the devlog and the
PR body instead. (iv) **R7a still needs the owner:** the reference-vs-attribution rule narrows D30 to
attribution contexts; P0-14 implements it as queued and both the row and the PR body say the
clarification is outstanding. (v) Shortfalls 9 and 10 record the two debts this task creates: `AGENTS.md`
§5 still says the hook and term list "do not exist yet" (now false — owner-reserved file, untouched), and
the end-to-end hook tests are `#![cfg(unix)]`, so Windows CI exercises the gate but not the hook.

**Numbers.** Tests 43 → 77 (+21 unit, +5 hook, +8 later); scanned text files 49 → 55 (extensionless pass);
baseline 5 entries / 8 hits, all `reference`; `docs/scorecard.md` regenerated, not hand-edited.

**cycle 2: P0-14 merged (PR #7, 1M→0M over 2 rounds, run 41130875779) · next: P0-2 re-land**

---

## 2026-10-30 — P0-2 · Re-land: `midata-domain` + `midata-i18n` now on `main`

**What landed.** The P0-2 implementation (`cb4405c`, reviewed on branch `t/p0-2-domain-i18n`) was
re-landed as a fresh PR (**#8**) rather than rewritten: `git merge origin/main` brought D31, the P0-2f
docs truth pass and P0-14's D30 enforcement forward, so `cb4405c` stays an ancestor and the original
implementation is reviewable separately from the integration. `main` now has the two L0 crates:
`midata-domain` (species-as-data `SpeciesKey`, `Sex`, `Status` + exit invariants, `DataType`,
`Cardinality`, `Value`/`EncodedValue` exactly-one-column, `latest_value`, `Age`, `Money`, `PedigreeBounds`,
`CommandError`, the `Clock` seam) and `midata-i18n` (EN+FR TSV catalogues embedded with `include_str!`,
`t!`/`tf!`, `Catalogue::coverage`, `Language`), plus the **fatal** i18n gate (`xtask/src/i18n/gate.rs`):
orphan FR key, unused EN key, `en_total` decrease and FR-gap growth are each a build break.

**Merge conflicts resolved (both intents kept).** `xtask/src/ci.rs` runs both `i18n-coverage` and
`banned-names`; `docs/gaps.md`, `docs/scorecard.md` and `log/devlog.md` take main's newer content plus the
branch's entries (both devlog entries kept). One branch line printed a banned trailer literal; it was
rephrased — **no** `docs/banned-names.baseline` entry was added.

**Acceptance re-verified on the merged tree, not assumed.** Species is a shape-only newtype (an enum of
presets fails `any_species_key_is_accepted_as_data`); value rules, age leap-day clamp, integer-only money,
pedigree bounds and typed errors each have a non-vacuous test; key naming/coverage is tested against the
real catalogues; the orphan-FR rule is fatal (`an_orphan_fr_key_fails_the_gate`). Three negative proofs on
the real catalogues (each reverted, output in PR #8): missing FR row → `FR coverage regressed: 1 missing
key(s), baseline allows 0`; orphan FR key → `orphan FR key(s) …: err.orphan.row`; key removed from both →
`EN catalogue shrank: 18 key(s), baseline records 19`.

**Numbers.** Tests **77 → 163** (main scorecard measured 77; merged tree: domain 60, i18n 16, xtask 87); crates **1 → 3**;
i18n **EN 100% (19 keys), FR 19/19**; file-budget 0 violations over 40 Rust files; gate green (fmt,
clippy, nextest 163, check-layers, file-budget, i18n-coverage, banned-names, `xtask ci`);
`docs/scorecard.md` regenerated and committed; `docs/i18n-coverage.baseline` carries the real
`en_total: 19`.

**Two defects found while verifying, both fixed here.** (i) The `midata-i18n` README claimed "no
dependencies beyond the standard library" while the crate uses `serde` and `thiserror`; the API
contract now matches the manifest. (ii) This PR's own `windows-latest` job failed in `nextest` with
`failed to remove file target\debug\xtask.exe — Access is denied`: `cargo xtask ci` runs that
executable, and a workspace test build of the `xtask` package tries to write the same path.
`xtask/src/ci.rs` now excludes `xtask` from the workspace run and tests it in an isolated
`target/xtask-gate` target dir, so the running binary is never touched; a regression test
(`xtask_tests_never_build_over_the_running_binary`) keeps both halves. Both OS jobs are green.

**Still open (rank order).** 1. P0-3 `midata-store` v0 + migrations (now unblocked). 2. P0-8 inventory
reconciliation. 3. P0-10 `AGENTS.md` diet. `midata-testkit`'s `FixedClock` still arrives with P0-4.

**cycle 3: P0-2 re-land (PR #8) · next: P0-3**

**review #8 round 1 (independent REVIEWER):** APPROVE — 0 BLOCKER / 0 MAJOR / 7 MINOR / 4 SUGGESTION; full A+B+C+D audit (no sampling): gate re-run green here (fmt, clippy, nextest 163, check-layers, file-budget 40/0, i18n-coverage EN 19 FR 19/19, banned-names, `xtask ci` incl. deny+machete), three i18n negative proofs reproduced (exit 1 each) and reverted byte-identically (`sha256sum -c`, clean `git status`), `cb4405c` confirmed an ancestor with an append-only reflog and A6 confirmed pre-existing in it; MINORs are stale numbers/README wording (roadmap 162 vs 163, per-file test counts 17/11 vs 15/10, PR-body 162 + previous-head run id, i18n README `CatalogueError` row, domain README `Status` "/ …", `docs/i18n.md` §5 mid-phase bullet vs the 0-gap gate, stale `ci.yml` gate-order comment); report: <https://github.com/halmousama/MiData/pull/8#issuecomment-6534474866>; no code touched, nothing pushed — this line left uncommitted.

**Merge report (PR #8 · task P0-2 re-land · cycle 3 of 3).** Full review, no sampling — and the **first
independent review this code has ever had**: its original commit `cb4405c` had PR #3 closed unmerged with
0 reviews, 0 comments and an empty timeline, so nothing here is a re-review. The branch was integrated by
`git merge origin/main` (never rebased, never force-pushed; `cb4405c` remains an ancestor), keeping both
P0-14's `banned-names` step and P0-2's fatal `i18n-coverage` step. Round 1: **APPROVE — 0 BLOCKER /
0 MAJOR / 7 MINOR / 4 SUGGESTION**; the reviewer read every source file of both crates, both READMEs,
`xtask/src/i18n*`, `layers*` and `ci.rs`, ran the whole gate and independently reproduced all three i18n
negative proofs (missing FR row, orphan FR key, `en_total` shrink — each exit 1, each probe reverted
byte-identically). CI: head `96b5dad` run **41134549806** (ubuntu 36 s, windows 1 m 11 s), post-fix head
`4436b8a` run **41135799752** (both green). Reports: PR #8 comment
[6534474866](https://github.com/halmousama/MiData/pull/8#issuecomment-6534474866).

**Deviations, stated rather than buried.** (i) **The merged head is one docs commit past the reviewed
head.** After APPROVE I ran a docs-only fix round for the seven MINORs (wrong test counts, a wrong run id,
two README contract drifts, and a `docs/i18n.md` line that contradicted the gate it describes) instead of
landing known-false documentation — authorised in the review itself: "R1–R7 are documentation-accuracy
fixes suitable for a follow-up docs commit on the same branch". No crate behaviour changed in `4436b8a`;
no second review round was spent on it, per the reviewer's explicit authorisation and the owner's speed
directive. (ii) **The Windows fix is not proven on Windows by me** — it was a real failure (run
41133273505 `--log-failed`: `failed to remove … target\debug\xtask.exe … Access is denied (os error 5)`)
and the logic is auditable (workspace run excludes `xtask`; `xtask` re-runs under
`CARGO_TARGET_DIR=target/xtask-gate` with an explicit child env var; same run reports 87/87), and the
merged head is green on both jobs — but the regression test asserts the *shape* of the fix, so a future
relocation of the nested spawn would only be caught by a Windows CI run. That is why the platform jobs
stay, and why the owner's manual-dispatch change must keep them runnable. (iii) S1 (`EncodedValue`
variants are public, so `Num(NAN)` is constructible outside `encode`, though decode rejects it) is **not
fixed** — it is a code-design change, recorded here as follow-up rather than smuggled into a docs commit.

**Numbers.** Tests 77 → **163** (domain 60, i18n 16, xtask 87); crates 1 → **3**; i18n EN 19 / FR 19/19,
`en_total: 19` recorded so the R4 ratchet is live; file budget 40 files / 0 violations. `main` finally has
`crates/`.

**cycle 3: P0-2 re-land merged (PR #8, 0M at round 1, runs 41134549806 / 41135799752) · next: P0-3**

**BUDGET EXHAUSTED — 3 tasks merged (P0-2f, P0-14, P0-2). Owner digest follows.**

---

## 2026-10-30 — P0-15 · CI manual-dispatch only (owner ruling D32)

**Landed**
- `.github/workflows/ci.yml`: `push`/`pull_request` triggers removed, `workflow_dispatch` is the only
  trigger. **Nothing else changed** — ubuntu-latest + windows-latest matrix, both jobs, every step and
  the `group: ci-${{ github.workflow }}-${{ github.ref }}` / `cancel-in-progress: true` concurrency block
  are byte-identical. Header comment names D32, the reason and the run command.
- `AGENTS.md` §3 rule 9 now says the matrix is binding *when it runs*, runs are manual, the local gate is
  the always-on proof, and a both-OS dispatch is required before phase gates / release tags / merges
  touching a platform-sensitive surface — with the `41133273505` Windows failure cited so it is not read
  as a free pass, and the negative stated explicitly (nothing auto-runs; a green Linux run proves nothing
  about Windows). §12 condition (2) splits into **(2a)** local gate green on the reviewed head, quoted in
  the PR and re-run by the reviewer (self-reported), and **(2b)** a manual both-OS dispatch for the
  platform-sensitive class (the only server-side proof left). §5 DoD now says the local gate is the
  always-on requirement.
- `REBUILD_PLAN.md` §15: D31's condition (2) amended to (2a)/(2b); **D32 added** (date · ruling · matrix
  retained · wall-clock rationale · accepted risk · mitigations · branch protection · revocation via
  `plan/HOLD` or amendment).
- `docs/decisions.md` D32 (ADR-lite) + a "Superseded (CI clause): D32" note inside D31, whose condition 2
  now reads as the (2a)/(2b) pair — the dead "enforced server-side" claim is marked dead, not deleted;
  `docs/review-templates.md` stage 5/6 carry the same wording; `docs/contributing.md` §2 (commands, when
  a dispatch is required, and that a dispatch is evidence rather than a merge-button gate);
  `docs/gaps.md` (P0-15 row, closed section, arithmetic); `docs/roadmap.md` + `ROADMAP.md` exit-criterion
  truth-stamp; this entry.

**Numbers**
- Triggers: 2 automatic (push, pull_request) → **0**; `workflow_dispatch` remains **1**. **1 job, 2 OS
  legs (`ubuntu-latest`, `windows-latest`), 5 steps** (unchanged). Open queue unchanged at **54 h**
  (P0-15 added 2 h, closed 2 h); cumulative queue **78.5 h** (= 72 + 1.5 + 3 + 2, re-derived from the
  table); open tasks **8**.

**Accepted risk**
- Server-side verification is **gone** for ordinary pushes. The local gate is self-reported, so a
  Windows-only defect can reach `main` without a dispatch. Mitigation: dispatch before phase gates,
  release tags and platform-sensitive merges; a weekly `schedule:` trigger is the cheap option if the
  owner wants a standing signal.
- **Branch protection cannot be satisfied by a dispatch** (it is not a PR check: checks green on the head,
  `gh pr checks` "no checks reported", merge state `BLOCKED`). The supervisor removed the
  required-status-checks rule from `main` **before** this PR merged (the rule itself blocked the merge;
  force-push and deletion blocks stay) and verifies (2b) by citing the dispatch — merging via the admin
  bypass would have been security theatre. Documented in `REBUILD_PLAN.md` D32, `docs/decisions.md` D32,
  `docs/contributing.md` §2 and P0-15.

**Still open**
- Round-2 head must have a green both-OS dispatch, cited in the PR body; the mechanism-proof dispatch is
  **run `41136964128` @ `12d7ed2` (ubuntu ✅ / windows ✅)**.
- P0-3 is next (`midata-store`); P0-10 (`AGENTS.md` diet) stays queued.

**review #9 round 1: REQUEST_CHANGES — 0 BLOCKER / 4 MAJOR / 4 MINOR / 3 SUGGESTION** (P0-15: stale condition-2 homes in review-templates, AGENTS §5 DoD, decisions D31; branch protection unsatisfiable by a dispatch).

**review #9 round 2 (fix round) — dispositions.** R1: `docs/review-templates.md` stage 5 now carries the
(2a)/(2b) pair verbatim and stage 6 notes that a dispatched run id is the only kind that exists. R2:
`AGENTS.md` §5 DoD now says "local gate green on the reviewed head (and a both-OS dispatch where §3 rule 9
requires one)". R3: `docs/decisions.md` D31 keeps its history, gains a "Superseded (CI clause): D32,
2026-10-30" note, its condition 2 reads "(2) CI proof in two parts — see D32", and the "enforced
server-side rather than trusted" claim is replaced with what actually holds. R4: the supervisor removes
`main`'s required-status-checks rule after merge (a dispatch is not a PR check: green checks, "no checks
reported", `BLOCKED`); recorded in `REBUILD_PLAN.md` D32, `docs/decisions.md` D32, `docs/contributing.md`
§2 and the P0-15 row. R5: cumulative queue re-derived from the table → **78.5 h**. R6: mechanism-proof
dispatch **run `41136964128` @ `12d7ed2` (ubuntu ✅ / windows ✅)** recorded here and in the Closed row; the
final head's dispatch is cited in the PR body. R7/R8: the P0-1 owner TODO is marked done-then-superseded
by D32, and "on every PR" → "on every dispatch". S1: the real concurrency expression is quoted. S2: rule 9
states the negative (nothing auto-runs; a green Linux run proves nothing about Windows). S3: numbers say
"1 job, 2 OS legs, 5 steps".

**review #9 round 2: APPROVE — 0 BLOCKER / 0 MAJOR / 1 MINOR / 3 SUGGESTION** (P0-15: four condition-2 homes agree; gate + dispatch green on 6533c4b; residual = D12/A4 ADR markers).

### 2026-10-30 · P0-15 merged — CI is manual-dispatch only (owner ruling D32)

**Merge report (D31 condition 5).** PR #9 `t/p0-15-manual-dispatch-ci` squash-merged as one commit.
Task: **P0-15**, owner-directed process task outside the D31 cycle budget (the budget of 3 was consumed
by P0-2f, P0-14 and P0-2; this change was the owner's own instruction and was recorded before the digest).

**Verdicts.** Round 1 REQUEST_CHANGES — 0 BLOCKER / 4 MAJOR / 4 MINOR / 3 SUGGESTION (stale condition-2
homes in `docs/review-templates.md`, `AGENTS.md` §5 DoD and `docs/decisions.md` D31; branch protection
unsatisfiable by a dispatch). Round 2 **APPROVE — 0 BLOCKER / 0 MAJOR / 1 MINOR / 3 SUGGESTION** (residual:
D12/A4 ADR supersession markers, non-operative). Two rounds, no round 3, no contested finding.

**CI proof (condition 2, in its new two-part form).** (2a) `cargo xtask ci` green on the reviewed head
`6533c4b` — `xtask ci: OK — every gate that can run has run and passed` (163 tests, file-budget 40/0,
i18n EN 19 / FR 19, banned-names 0 new, deny + machete OK), re-run independently by the reviewer.
(2b) dispatched runs `41136964128` @ `12d7ed2` and `41138289419` @ `6533c4b`, both `workflow_dispatch`,
both green on `ubuntu-latest` and `windows-latest`. A pre-dispatch `gh run list --branch` returned nothing,
which is the proof the automatic triggers are gone.

**Deviations.** None. The merge-report commit is itself docs-only and moved the head past the reviewed
`6533c4b`; a third dispatch was run on that head instead of declaring a deviation, so every condition
holds literally on the merged content.

**What changed.** `.github/workflows/ci.yml` loses `push`/`pull_request` and keeps `workflow_dispatch`;
the 1 job × 2 OS legs × 5 steps and every command are byte-identical. `AGENTS.md` §3 rule 9 and §5 DoD,
`REBUILD_PLAN.md` §15 D31 + new D32, `docs/decisions.md` D31 (supersession note) + D32,
`docs/review-templates.md` stage 5, `docs/contributing.md` §2, both roadmaps and the gaps row now describe
the manual-dispatch world, and the accepted risk is stated in four places rather than implied nowhere.

**Supervisor action (done, before the merge, not after):** the required-status-checks rule was removed from
`main`'s branch protection (force-push and deletion blocks stay). The documented order — "after this PR
merges" — turned out to be impossible: `gh pr merge` refused with "the base branch policy prohibits the
merge", because the rule being removed was the thing blocking the PR that removes it. Removing it first
(no `--admin` bypass) is the honest resolution; `required_status_checks: null`, `allow_force_pushes: false`,
`allow_deletions: false` verified afterwards. Wording corrected in `REBUILD_PLAN.md` D32,
`docs/decisions.md` D31 and the P0-15 row.

**Next task:** **P0-3 — `midata-store`** (rank 1, 12 h, unblocked now that P0-2 is on `main`).
**Still open:** R10 from PR #7 (allowlist keyed `(path, term)`), S1 from PR #8 (`EncodedValue` variants
public → `Num(NAN)` constructible), R7a from PR #6 (D30 reference-vs-attribution narrowing awaits an owner
clarification), and the D12/A4 ADR markers from PR #9 round 2.

**review #10 round 1: REQUEST_CHANGES — 0 BLOCKER / 1 MAJOR / 1 MINOR / 3 SUGGESTION** (P0-15 protection order: 5 residual "after merge" claims in decisions.md x2, gaps P0-1 TODO, contributing §2, devlog accepted-risk).

**review #10 round 2: APPROVE — 0 BLOCKER / 0 MAJOR / 0 MINOR / 3 SUGGESTION** (P0-15 protection order: all 5 residual "after merge" claims now present-perfect; class sweep clean bar dated records; gate green on 232a4b6).

### 2026-10-30 · D32 owner amendment — merge reports must cite a both-OS dispatch

**What landed.** Two owner-authored additions. (1) `docs/decisions.md` D32 gains an **Amendment (owner,
2026-10-30)**: every non-docs-only merge cites, in its merge report, a both-OS `workflow_dispatch` run
executed on the exact head being merged; docs-only/fast-path merges cite the local gate only; a merge
without its cited run id is a **record defect**. (2) `docs/review-templates.md` section B gains a
citation-integrity rule: every binding citation — in implementer claims and in the reviewer's own report —
is verified verbatim against the cited file, and a misquoted or fabricated citation is a **MAJOR (trust
defect)** regardless of the underlying code's correctness.

**Consistency propagation (supervisor, required).** The amendment is stricter than what condition (2b)
said ("platform-sensitive class only"), so leaving it in one home would have recreated the exact
contradiction class PR #5 R1 and PR #9 R1 were about. Aligned in the same commit: `AGENTS.md` §12
condition (2b) and §3 rule 9, `REBUILD_PLAN.md` §15 D31 (2b) and D32 (mitigations), and
`docs/review-templates.md` SUPERVISOR stage 5. All five now say: dispatch on the exact head, for every
non-docs-only merge, run id cited in the merge report, docs-only cites the local gate only.

**Numbers.** No code, no test, no gate change; 163 tests unchanged; docs-only, so condition (2a) applies
and (2b) does not (as the amendment itself states).

**Still open.** R7a (PR #6, D30 reference-vs-attribution narrowing), R10 (PR #7, `(path, term)` allowlist
key), S1 (PR #8, `EncodedValue` public variants), D12/A4 ADR markers (PR #10 round 2).

**review #11 round 1: REQUEST_CHANGES — 0 BLOCKER / 2 MAJOR / 5 MINOR / 2 SUGGESTION** (both owner texts landed verbatim; the amendment was propagated to five homes but two live instructions stayed on the old platform-sensitive scope, and one of them is the D31 merge-conditions paragraph in the same file).

**review #11 round 1 (fix round) — dispositions.** R1: `docs/decisions.md` D31 merge-conditions (2b) now
reads "exact head being merged, every non-docs-only merge, run id cited, docs-only cites the local gate".
R2: `docs/contributing.md` DoD and §2's *dispatch is required* list rewritten — (a) is now every
non-docs-only change cited by run id, with the platform-sensitive surface kept as a subset that also binds
a direct push; docs-only changes say "docs-only, local gate green on head <sha>". m1: `AGENTS.md` §3 rule 9
gains "on the exact head being merged". m2: the pre-amendment mitigation sentence in D32 now carries an
inline "widened by the amendment below". m3: `REBUILD_PLAN.md` §13.1 line annotated. m4: the P0-15 scope
record drops its platform-sensitive phrasing. m5: the `ci.yml` header comment is **knowingly left stale** —
editing the workflow would make a docs PR non-docs-only and drag a both-OS dispatch behind a wording fix;
recorded as known debt in the P0-15 row. S1: accepted, "binding-vs-derivative" is the precise term for
PR #5 R1. S2: a `platform-sensitive` grep gate is not taken here (it needs `xtask` code, which is not
docs-only); noted in P0-15.

**review #11 round 2: APPROVE — 0 BLOCKER / 0 MAJOR / 3 MINOR / 3 SUGGESTION** (all seven homes now widen (2b) to every non-docs-only merge on the exact head; class sweep clean bar annotated/deliberately-deferred ci.yml header; MINORs = contributing §2 invents a "direct push" obligation, devlog S2 pointer "noted in P0-15" has no such note, round-1 devlog line duplicated; gate green on f54118d, 163 tests).

### 2026-10-31 · D32 amendment merged — merge reports must cite a both-OS dispatch (PR #11)

**Merge report (D31 condition 5).** PR #11 squash-merged. Task: owner-authored amendment to D32 plus a
reviewer-template rule; docs-only, so condition (2a) applies and (2b) does not — exactly as the amendment
itself prescribes.

**Verdicts.** Round 1 REQUEST_CHANGES — 0 BLOCKER / 2 MAJOR / 5 MINOR / 2 SUGGESTION (both owner texts
landed verbatim, but two live instructions — the D31 merge-conditions paragraph and the contributor
dispatch list — still described the pre-amendment platform-sensitive scope). Round 2 **APPROVE — 0
BLOCKER / 0 MAJOR / 3 MINOR / 3 SUGGESTION**. Two rounds; the reviewers applied the new citation-integrity
rule to their own reports from the first round it existed.

**CI proof.** (2a) `cargo xtask ci` green on `f54118d` and again on the merge head — `xtask ci: OK — every
gate that can run has run and passed`; 163 tests unchanged. (2b) not applicable (docs-only), and no both-OS
dispatch is cited for that reason.

**What the owner added.** (1) Every **non-docs-only** merge must cite, in its merge report, a both-OS
`workflow_dispatch` run executed on **the exact head being merged**; docs-only/fast-path merges cite the
local gate only; a merge without its cited run id is a **record defect**. (2) A reviewer must verify every
binding citation verbatim against the cited file; a fabricated or misquoted citation is a **MAJOR (trust
defect)** regardless of the code's correctness.

**Deviations.** None in scope. Round-2 minors m1–m3 were fixed before merge: an over-wide "direct push"
obligation the supervisor had invented was removed, the devlog's claim about a S2 note in P0-15 was made
true by adding the note, and a duplicated round-1 line was deduped.

**Consequence for the next cycle.** P0-3 (`midata-store`) is non-docs-only, so its merge report **owes a
both-OS dispatch run id on its head**. Plan for one dispatch after the final fix round, before merging.

## 2026-12-16 — D34–D40 recorded (owner ruling — continuous-run authorization)
- `REBUILD_PLAN.md` §15: appended D34–D40 (schema evolution envelope, Appendix A dependency
  pre-approval, weakening-based security reservation, continuous cycle, non-blocking escalation,
  delegated phase progression, external-agent authority); header stamps bumped to v0.9-draft,
  2026-12-16.
- `docs/decisions.md`: mirrored D34–D40 in ADR form.
- Docs-only: `cargo xtask ci` green — `xtask ci: OK — every gate that can run has run and passed`.
  No code, no gate change. Still open: D33 is not yet in §15 (boot-state truth pass next).

## 2026-12-16 — Boot-state truth pass
- Boot-state truth pass: added D33 to REBUILD_PLAN.md §15 (it was in docs/decisions.md and gaps only);
  reconciled ROADMAP.md to gaps.md (10 open, 5 ready: P0-3, P0-8, P0-10, P0-16, P0-17); corrected
  AGENTS.md §5 to state D30 is enforced by the commit-msg hook and banned-names term list (P0-14);
  unified REBUILD_PLAN.md version strings to v0.9-draft (header/footer/log line); marked D14's ≤8 KB
  target superseded by D27 (≤ ~12 KB); fixed `t!("key")` → `t!(translator, "key")` in AGENTS.md §3 and
  REBUILD_PLAN.md §7.4; updated Appendix C against the tree (P0-1/P0-2 delivered; AGENTS.md diet and
  remaining P0 crates still open).
- Docs-only: `cargo xtask ci` green — `xtask ci: OK — every gate that can run has run and passed`.

## 2026-12-16 — P0-10 escalated (D38): PR #15 left open after two review rounds
- review #15 round 2: REQUEST_CHANGES — 0 BLOCKER / 1 MAJOR / 1 MINOR / 3 SUGGESTION — task P0-10
  blocked per D31/D38; PR #15 left open for the owner, no merge, no push (`t/p0-10-agents-diet` head
  `8702b26` untouched). MAJOR: after-figure 12 257 B written vs **12 284 B** measured at `8702b26`;
  MINOR: the readiness lines omit P0-8. Round 1 was REQUEST_CHANGES — 0 BLOCKER / 4 MAJOR / 4 MINOR /
  3 SUGGESTION, fixed in `8702b26`.
- Filed the escalation: `docs/escalations.md` created (D38 log; P0-10 entry with reason, round-2 closing
  line and numeric-fix resolution); `docs/gaps.md` P0-10 Status → `escalated` (3 h stays on the 57 h open
  sum; queue 10 not done — 4 ready, 1 escalated, P0-8 back in the ready list; not claimed done); `ROADMAP.md` and
  `docs/roadmap.md` stamps/focus lines state the escalation; pre-diet `AGENTS.md` re-measured on `main`
  = 38 207 B (37.3 KiB, 3.1× the ~12 KB target; the 36 436 B figure was stale).
- Docs-only: `cargo xtask ci` green — `xtask ci: OK — every gate that can run has run and passed`.
- Still open: PR #15 (numeric fixes — 12 257 → 12 284 in the six doc places + PR title/body, add P0-8 to
  both focus lines), owner decision to merge or close; next unblocked task P0-3.

## 2026-12-16 — PR #16 review + merge report (P0-10 escalation record)
- review #16 round 1: APPROVE — 0 BLOCKER / 0 MAJOR / 2 MINOR / 2 SUGGESTION — docs-only fast path
  (A + D); gate green on reviewed head `ae005f6` (summary verdict, 2 MINOR: ROADMAP Last reviewed stamp,
  "10 tasks open" wording; 2 SUGGESTION).
- **Merge report (D31 condition 5).** PR #16 squash-merged: docs-only escalation record for task
  P0-10 — `docs/escalations.md` created (D38 entry: two REVIEW_CHANGES rounds, PR #15 left open for the
  owner, numeric-fix resolution), P0-10 row marked `escalated` in `docs/gaps.md`, ROADMAP/roadmap/devlog
  reconciled (10 not done — 4 ready, 1 escalated, 5 blocked). Condition (2a): `cargo xtask ci` green on
  the reviewed head and again on the merge head — `xtask ci: OK — every gate that can run has run and
  passed`; (2b) not applicable (docs-only). Minors m1–m2 and S1 fixed before merge. No task code merged;
  PR #15 stays open for the owner.

## 2026-12-16 — P0-16 · D30 term-list hardening (counted allowlist + D33 absolute-ban carve-out)
- `docs/banned-names.baseline` rows now carry their exact observed hit count
  (`path<TAB>term<TAB>reason<TAB>count`); `evaluate` fails when observed > recorded, passes a shrink and
  records it via `--write-baseline`; the generator refuses to raise a recorded count; the R2
  never-newly-allowlisted rule and its test are kept. Baseline regenerated: 5 rows, 8 measured hits,
  counts 1/1/2/3/1.
- `xtask/src/terms.rs`: `TermKind::Absolute`; the two D33 terms are fragment-assembled in that kind and
  `terms::is_absolute` is enforced by parse/evaluate/render, so no allowlist path exists (parser
  rejects such a row; render refuses to emit one even if previously recorded; a hit in a ban-documenting
  file still fails). `log/devlog.md:355` rephrased; full-tree scan reports 0 hits for both absolute
  terms; `term_literals_never_appear_in_their_own_source` stays green.
- `docs/contributing.md` §6 describes the count column and the absolute-ban carve-out. Tests 163 → 171
  (+8); `cargo xtask ci` green — `xtask ci: OK — every gate that can run has run and passed`.
- Still open: P0-3 (next), P0-8, P0-17 ready; P0-10 escalated (PR #15); P0-4/P0-5/P0-6/P0-7/P0-9 blocked;
  this branch awaits independent review.

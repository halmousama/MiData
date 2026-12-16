# AGENTS.md: guide for AI agents and contributors

> **Version:** 0.5-draft · **Last updated:** 2026-12-16 · Lean bootloader (P0-10, D27 ≤ 12 KB): iron rules + orientation only; procedures live in one authoritative doc each.
> **Companions:** `REBUILD_PLAN.md` (§15 Decision Log **binding**) · `docs/legacy-spec/PROJECT_REPORT.md` (reference only).

MiData is a **local-first livestock management/analysis desktop app**, **Rust only** (no JS/TS), native **egui/eframe on wgpu** — never Tauri, Electron, webviews, HTTP servers or browser UI. Name **MiData** in user-facing text; machine names lowercase (`midata-*`, `area.action`, `midata_*`). Legacy name **"Rumetrics" is banned** (CI greps).

**Spec-driven rebuild, not a port.** Legacy code is specification only (`docs/inventory.md`, `docs/testing.md`, `REBUILD_PLAN.md`) — **never open, read or grep the legacy tree**; never copy/port it or reproduce its defects (`REBUILD_PLAN.md` §3 register binding). Questions resolve inventory → testing → `docs/legacy-spec/PROJECT_REPORT.md` → owner; write answers into docs. **No legacy-DB importer (D5).**

**Agent-first:** every user-visible behaviour is a **command** in the engine registry; UI, CLI, AI assistant and (P6+) control/MCP dispatch by id. App state is serde-serializable; commands self-document via `midata commands`.

**Owner policies (non-negotiable):** **Offline-first** — no telemetry/accounts/cloud; only permitted peer is the user-configured OpenAI-compatible LLM endpoint (P5+). **UI languages EN (source) + FR** — every user-facing string through i18n; no Arabic/RTL in v1; AI system instructions in English, never force a response language. **Species: open registry** — presets Cow/Sheep/Goat, users add any (Camel, Horse, Dog, …); never enumerate species in code; **pig policy**: pig never appears in presets, seeds, tests, fixtures, docs or examples, and no code specially blocks it. **Money** `i64` minor units, never floats; default **TND** (TND/USD/EUR). **Data**: one SQLite file (WAL, FK ON) in platform data dir (`directories`), `MIDATA_PORTABLE=1` beside executable; every mutation audited, destructive ops confirmed, backup/restore round-trips. **Licence**: dual MIT OR Apache-2.0 (pending §16 O1).

## 1. Orientation (5 minutes)

| Read | Why |
|---|---|
| `REBUILD_PLAN.md` | Master plan; **§15 binding Decision Log** |
| `docs/architecture.md` | Crates, layers/DAG, command seam, data model, storage, agent surfaces |
| `docs/development.md` | Build, test, run, snapshots, CLI driving, debug, faster loops |
| `docs/contributing.md` | Loop, gate, test integrity, add-command/screen, git, schema/data rules, invariants, review |
| `docs/gaps.md` | Ranked shortfall + task queue — **the work list** |
| `docs/inventory.md` | Feature coverage vs legacy spec — parity checklist with evidence |
| `docs/scorecard.md` | **Generated** numbers — never hand-edited |
| `docs/roadmap.md` / `ROADMAP.md` | Phases 0–7 + current focus / one-page status + stamps |
| `docs/decisions.md` · `docs/escalations.md` | ADR-lite log seeded from §15 · non-blocking escalations (D38) |
| `docs/testing.md` / `docs/legacy-spec/PROJECT_REPORT.md` | Oracle map, fixtures, snapshots / legacy behaviour spec (reference only) |
| `docs/ui-design.md` / `docs/i18n.md` | Design tokens, themes, widget kit / TSV catalogues + coverage |
| `docs/review-templates.md` | Worker templates + six merge conditions |
| `crates/<name>/README.md`, `log/devlog.md` | Crate API contract / recent landings, **"Still open"** |

## 2. Workspace (pointer)

See `docs/architecture.md` §2 (workspace layout, crate map, allowed edges, layering consequences). No crate before its phase; each crate's `README.md` is its API contract.

## 3. Golden rules

### Never crash (outranks feature work)

Herds trust MiData as their only record: bad input or disk must yield an actionable error, **never a panic**.
- **No panics in non-test code:** no `unwrap()`, `expect()`, `panic!`, `unreachable!`, `todo!`, `unimplemented!`; propagate `Result` with `?`; unfinished features return "unsupported" `CommandError`. Only a provably infallible literal may use `#[allow(clippy::expect_used)]` + `.expect("why it can't fail")`.
- **No `unsafe` ever** (`unsafe_code = "forbid"`); wanting it is an escalation.
- **Hostile numbers:** `get()` on input-derived indices, char-boundary slicing, `checked_*`/`saturating_*`, guard div-by-zero/NaN/inf casts, cap input-sized allocations.
- **Bound recursion/iteration** (pedigree: visited-set, generations 1–10, 500-node cap; formula depth/step limits). **Don't cascade** (lock poisoning `into_inner`, thread joins as `Result`, closed channels).
- **Last-resort guard:** app shell catches escaped panics around command dispatch/import/export, keeps app + DB alive; `panic = "unwind"`. **Prove it:** each crash fix ships a synthetic regression test that panicked before. Enforced by crate lint denies + `clippy.toml` (tests exempt only).

### The rules (full text: `docs/contributing.md` §11)

1. **Everything is a command** — stable registry id, one `audit_log` row, one undo step.
2. **Identity vs EAV** — identity facts are `entities` columns; age computed; sire Male/dam Female.
3. **Latest-value only via the canonical store query** — never re-invent flattening; no N+1; encoding through domain constructors.
4. **Species are data, never code** — registry + packs only; pig policy covers seeds/tests/docs.
5. **Clean rebuild from spec** — never read legacy code; no legacy importer (D5); §3 anti-patterns banned.
6. **Tests are the gate** — acceptance/graceful-failure/atomicity tests; `command_hunt` green; ratchets never lower (`contributing.md` §11).
7. **UI thin and data-driven** — no domain logic in `midata-app`; serde state; theme tokens; `midata_*` keys.
8. **Verify UI visually** — render offscreen, look at the PNG, seeded demo data only.
9. **Never break Windows** — `std::path`/`directories`, no unix-only assumptions; local gate always, both-OS dispatch on exact head for non-docs merges (D32).
10. **Time via `chrono`** — no hand-rolled calendar math; ISO-8601 persisted dates.
11. **Money `i64` minor units** — no floats; default TND.
12. **Every string via i18n** — `t!(translator, "key")`, EN+FR catalogues; coverage never regresses.
13. **Hygiene** — 500/800 line budget, no dead code/deps, `fmt` + `clippy -D warnings`, `pub` documented.
14. **Secrets & privacy** — OS keyring only (`err.secrets.*`, never plaintext); no telemetry; `audit_log` actor + `batch_token`.
15. **Dependencies gated (D35)** — Appendix A pre-approved at phase, pinned; outside/major = escalation; allowlist + advisories/yanked in `deny.toml`; architecture-banned crates stay out.
16. **Analytics single-engine, deterministic** — `midata-analytics` only; insights are i18n templates; LLM never in analytics path.
17. **AI writes staged, persisted, confirmed, audited** — `pending_changes` in SQLite (never in-memory), single-use token, 5-min expiry, restart-survival; all SQL via `midata-queryguard` caps.
18. **No build artifacts committed; generated docs stay generated** — never hand-edit `docs/scorecard.md`; releases tagged.
19. **Data & schema completeness (D34)** — additive migrations inside the envelope with ledger/gates; destructive DDL/identity/flatten/published keys owner-reserved; lowercase machine keys.
20. **External-agent authority (D40)** — consent re-read per call; paths confined to declared roots; non-user destructive writes stage through `pending_changes`; one policy engine.

## 4. Picking work

Read `ROADMAP.md` then `docs/gaps.md`; take the highest-ranked unclaimed entry. Check `docs/scorecard.md` (measured) before estimating; `docs/roadmap.md` = current focus; `log/devlog.md` "Still open" beats new loops. Inventory rows count only behaviour **with evidence** (test names, snapshot paths) — update with evidence + date. Estimates are agent-hours; recalibrate per phase.

## 5. Task lifecycle & before you finish

Five-step loop, DoD and the **gate block** (`cargo xtask ci`; never commit red): `docs/contributing.md` §1–§2.

**Git discipline** (`docs/contributing.md` §6): one branch `t/<task-id>-<slug>`, **never push to `main`**; open a PR; owner or SUPERVISOR (D31) merges. Commit `<type>(<area>): <subject> [<task-id>]` + body + `Refs:`; **no `Co-Authored-By`, no AI-vendor/model names anywhere** (D30) — session/model notes only in gitignored `plan/`; enforced by `commit-msg` hook + banned-names gate (P0-14). Never commit red; goldens/`Cargo.lock`/generated docs travel in the same commit as their cause; no uncommitted work at session end (`git status`). Tag/force-push/history rewrite/push to main → §7. Code PRs need independent review (`docs/contributing.md` §9), APPROVE = 0 BLOCKER/MAJOR. Append terse `log/devlog.md` entry per task.

## 6. Parallel agents → contributing §8

`docs/contributing.md` §8: one worktree + task branch per agent, own `CARGO_TARGET_DIR=target/agent-<name>`, one owner per crate/area, edit only your files, surgical re-reads of shared files, new modules over growing shared files, atomic `Cargo.toml` writes, never fix another agent's in-progress files.

## 7. Autonomy & escalation

Decide decidable choices and record them in the devlog. **Non-blocking (D38):** mark a blocked task
`escalated` in `docs/gaps.md` + reason in `docs/escalations.md`, then continue; `plan/HOLD` is an
absolute stop. **Owner-reserved:** destructive DDL/identity/flatten/published keys (D34); deps outside
Appendix A or major upgrades (D35); weakening §3.1 rows 8–10, §3.3/§3.4 sentinels (D36 — strengthening
is agent-decidable); deleting data beyond fixtures; publishing, pushing to `main`, tagging; money or
external services; real personal data; destructive git ops; anything unclear. **Human-reserved:**
planning/roadmap, releases, signing, branding/icon, UAT. **Full list:** `docs/contributing.md` §7.

## 8. Where things are tracked

`REBUILD_PLAN.md` (§15 binding) · `ROADMAP.md` / `docs/roadmap.md` · `docs/gaps.md` · `docs/inventory.md` · `docs/scorecard.md` (generated) · `docs/decisions.md` · `docs/testing.md` · `docs/escalations.md` · `log/devlog.md` · `plan/` (gitignored).

## 9. Data & schema (pointer → contributing §10)

`docs/contributing.md` §10: forward-only idempotent migrations with never-edited published files, D34 additive envelope + gates, no dead schema, add-column checklist, `#[serde(default)]` settings, backup = WAL checkpoint + `integrity_check` + timestamped copy (newest 10 kept), export/import round-trip, keyring-only secrets, seeded demo data only.

## 10. Command → contributing §4

`docs/contributing.md` §4: thin dispatch in `midata-engine/src/<area>_cmds.rs`; logic in lowest fitting crate (`midata-domain` → `midata-store` → `midata-analytics` → `midata-ops`). Stable id, `title_key` EN+FR, `params_doc`, `enabled`, transactional `run`, one `audit_log` row, graceful-failure tests, `command_hunt` green, oracle in `docs/testing.md`.

## 11. Screen → contributing §5

`docs/contributing.md` §5: one `screens/<screen>.rs` + `Screen` variant + nav wiring; serde state + `midata_*` keys; widget kit + theme tokens only; behaviour via commands only; empty/loading/error states i18n'd; snapshot goldens viewed.

## 12. Autonomous cycle (supervisor, D31/D37/D38/D39)

Templates + six merge conditions: `docs/review-templates.md` (authoritative): pick top unblocked gaps row, spawn fresh IMPLEMENTER then REVIEWER (parameters only), arbitrate ≤2 rounds, merge only when all six hold, housekeep (clean `main`, `[task-id]` subject, rows, merge report in devlog). **D37:** run continuously; every 10 merged tasks append a digest, continue. **D38:** escalate non-blocking, proceed. **D39:** empty queue → populate next phase from `REBUILD_PLAN.md` §14; never claim owner UAT, tag or publish. `plan/HOLD` stops at cycle boundary.

---

**Remember:** never crash · everything is a command · acceptance test first · the gate is non-negotiable · look at the PNG · update docs/devlog before committing · **when in doubt, leave it out.**

*Version 0.5-draft · 2026-12-16 · Structure adapted from storytold/photocraft's `AGENTS.md` (MIT OR Apache-2.0).*

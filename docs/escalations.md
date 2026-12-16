# Escalations

Non-blocking escalations log (D38, `REBUILD_PLAN.md` §15). When a task is blocked, mark it `escalated`
in `docs/gaps.md` and record one line here — `task-id · date · reason` — then continue to the next
unblocked task. `plan/HOLD` remains an absolute stop.

## Open

### P0-10 · 2026-12-16 · two review rounds returned REQUEST_CHANGES

- **Task:** P0-10 — `AGENTS.md` diet to a lean bootloader ≤ ~12 KB (`docs/gaps.md`, rank 12, 3 h).
- **Branch:** `t/p0-10-agents-diet` · **PR:** #15 (OPEN, left open for the owner — no merge, no push).
- **Reason:** round 1 **REQUEST_CHANGES** — 0 BLOCKER / 4 MAJOR / 4 MINOR / 3 SUGGESTION (fixed and
  pushed as `8702b26`); round 2 **REQUEST_CHANGES** — 0 BLOCKER / **1 MAJOR** / 1 MINOR / 3 SUGGESTION.
  The MAJOR is a stale after-figure: the docs and PR title claim `AGENTS.md` = 12 257 B while the
  reviewed head `8702b26` measures **12 284 B**. The MINOR: the two current-focus readiness lines omit
  `P0-8` from the ready list (four ready: `P0-3`, `P0-8`, `P0-16`, `P0-17`; `P0-10` was the fifth).
- **Resolution (owner):** apply the numeric fixes on `t/p0-10-agents-diet` — `12 257` → `12 284` in
  `docs/gaps.md`, `ROADMAP.md`, `docs/roadmap.md`, `log/devlog.md` and the PR title/body, and add `P0-8`
  to both focus lines — then decide whether PR #15 merges or closes. Per D38 two failed rounds block the
  task, not the run: the queue continues at the next unblocked task (`P0-3`).
- **Review round 2 closing line:** "No files modified, nothing pushed, nothing merged. Supervisor:
  append `review #15 round 2: REQUEST_CHANGES — 0 BLOCKER / 1 MAJOR / 1 MINOR / 3 SUGGESTION` to
  `log/devlog.md`."

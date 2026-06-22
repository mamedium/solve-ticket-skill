# solve-ticket

A Claude Code skill that drives one ticket from analysis to a clean draft PR, with a self-correcting review loop in the middle.

> **Status: experimental.** The loop version of this skill has not yet run a real ticket end-to-end. Treat it as a design you adapt, not a drop-in tool.
>
> **Opinionated by design.** It is built around one person's setup: vault paths, filtered local gates for a memory-constrained machine, Graphite stacks, and a specific monorepo layout. Fork it and adapt; do not expect it to run unchanged. See [Adapt to your setup](#adapt-to-your-setup).

## Why this exists

Most "agent builds a ticket" flows review the code **once** and stop. If the fix introduces a regression, or the review still has findings, that slips through. `solve-ticket` closes that gap: it plans first, then runs a **build to verify to re-verify loop** that keeps going until the review is genuinely clean **and** the work is actually complete, then ships a draft PR.

It pairs two halves most workflows get only one of:

- a strong **front** (deep root-cause analysis, a saved plan, an independent review of the plan before any code), and
- a real **loop** (a small standing team fixes findings, the review re-runs every round, regressions the fix itself introduced get caught).

## The loop

```mermaid
flowchart TB
    A[Analyse: root cause + reference pattern] --> B[Plan + save it]
    B --> C[Review the plan independently]
    C --> D[Apply legit feedback]
    D --> E[Stand up a small standing team]
    E --> F[Build: TDD + confidence gates]
    F --> G[Filtered local gates]
    G --> H[Omega review on the diff]
    H --> I{Exit invariant met?}
    I -- no --> J[Route findings to the same team]
    J --> F
    I -- yes --> K[Smoke test + QA plan]
    K --> L[Draft PR + preview]
```

**Exit invariant** (all must hold, not just "no must-fix"):
no Must-Fix findings, no unapplied accepted Should-Consider, no in-scope completeness gap, every primary and blocking task done or explicitly deferred, gate citations verified, and a whole-repo signal for shared-code changes.

**Stops itself**: a default round cap, plus a fingerprint-based no-progress and oscillation detector (so a fix-A-breaks-B, fix-B-breaks-A loop ends rather than burning rounds).

## What makes it different

- **Plan gets reviewed before code.** A second model attacks the approach (wrong root cause, a simpler option, missed edges) so the loop does not perfect the execution of a bad plan.
- **Confidence gates per task.** "Done" needs verifiable evidence keyed to the task type (a bug needs a repro test that fails before and passes after, a feature needs a mirrored sibling, a migration runs forward and reverse, a query is tenant-scoped, and so on).
- **Filtered gates by default.** Local typecheck/lint/test run scoped to affected packages, so it stays usable on a memory-constrained machine. The whole-repo signal comes from CI or a remote box, fail-closed for shared-code changes.
- **Standing team with memory.** The same agents persist across rounds, so each round learns instead of re-discovering.
- **Two-audience handoff.** A short on-device smoke checklist for the author, plus a detailed QA matrix posted to the tracker for QA.

## Usage

```
/solve-ticket ENG-1234        # a ticket id
/solve-ticket "fix the ..."    # free-text task
/solve-ticket                  # infers the ticket from branch / worktree / session
```

It picks a smart entry point on resume (skips re-analysis if a valid plan or PR already exists) and re-analyses the blast radius first when changing already-shipped code.

## Dependencies

`solve-ticket` is an orchestrator. It composes other skills (names depend on your setup):

| Role | What it does |
|------|--------------|
| Deep code-review skill (omega) | The verify engine each round: path-matched auditors + a cross-model review pass + claim verification. |
| Cross-model review (e.g. Codex) | The independent second opinion on the plan and the code. |
| Worktree skill | Provisions a per-ticket worktree. |
| Tracker skill | Resolves ticket context and posts the QA plan. |
| Stacked-PR skill | Submits the draft PR (and stacks). |

External tooling: `git`, `gh`, and your package manager.

## Install

```bash
git clone https://github.com/mamedium/solve-ticket-skill ~/.claude/skills/solve-ticket
```

Claude Code auto-discovers it next session. Invoke with `/solve-ticket`.

## Adapt to your setup

The skill uses placeholders you should replace in `SKILL.md` for your repo:

- `<MONOREPO>`, `<org>/<repo>`, `<you>/eng-XXXX` (branch convention)
- `<VAULT>`, `<PERSONAL_VAULT>` (where plans, daily notes, and QA artifacts live)
- `@lead`, `@qa` (who gets flagged for secrets and QA)
- `omega-review` and the other skill names above, mapped to your installs

## Credit

The verify-fix-reverify loop and the standing-team idea are inspired by the "goal-loop" pattern: design loops that drive agents, rather than prompting agents step by step.

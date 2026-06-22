---
name: solve-ticket
description: End-to-end ticket pipeline - deep-dive root-cause analysis, plan, Codex-review the plan, apply legit feedback, execute via a small standing team in a verify-fix-reverify loop until omega-clean AND all exit conditions hold, then ship. Triggers on "/solve-ticket", "solve ENG-XXXX", "run the pipeline on", "full-send this ticket".
argument-hint: <ENG-XXXX-or-task-description>
---

# Solve Ticket

A fixed delivery pipeline for one ticket: **analyse -> plan -> review the plan -> apply -> build+verify LOOP -> ship**. Stages 1-4 gate the build; Step 5-6 loop until the review is clean **and** the work is actually complete. Goal: a clean, draft PR with the root cause understood, not a plausible patch.

**Input**: `$ARGUMENTS` (a ticket ID like `ENG-1934`, or a free-text task description)

> Honor the user's global rules throughout: feature branch only (never push dev/main), draft PR, no `Co-Authored-By`/AI attribution, TDD for non-trivial code, KISS over DRY, ask before destructive actions. Mobile work (`apps/expo`) is in-domain; if the work drifts into `apps/internal-agent`, lean review-heavy and flag design questions to the area owner rather than driving them.

---

## Step 0: Setup

1. **Resolve the ticket.** If `$ARGUMENTS` is an `ENG-XXXX` id, fetch it with the `linear` skill / `get_issue` (include attachments + relations). Read any linked Slack thread or attached screenshot for the real-world symptom. If it's free text, work from that and note no ticket is attached.
   **No arguments?** Infer the ticket from session context before asking: (a) a ticket ID in the session name/title, (b) the cwd/worktree dir name (`monorepo-eng-2093/` -> `ENG-2093`), (c) the current git branch (`<you>/eng-2093` -> `ENG-2093`). State the inferred ticket in one line and continue. Only ask if none yields a ticket ID.
2. **Branch / worktree.** Use the Linear `gitBranchName` (e.g. `<you>/eng-1934`) - never hand-construct it. If not on that branch, set up a worktree via the `git-worktree` skill at `<MONOREPO>-<branch-slug>/`. Confirm before creating if disk is tight.
3. **Daily log.** Append `- [ ] ENG-XXXX - <short description>` under `## In progress` in `<VAULT>/People/<you>/Daily/YYYY-MM-DD.md` (create from template if missing).
4. **Linear status.** If Backlog/Todo, note it should move to In Progress (don't change without the user's ok unless they keep Linear in sync).

5. **Resume-or-restart decision (smart entry-point).** Check whether this ticket is already mid-pipeline:
   - **Plan exists?** `<PERSONAL_VAULT>/tickets/ENG-XXXX/ENG-XXXX*-plan.md`.
   - **PR exists?** `gh pr list --repo <org>/<repo> --head <branch> --state open --json number,isDraft,title`.

   | State | Entry point |
   |---|---|
   | No plan, no PR | **Step 1** - normal full run. |
   | Plan exists, but the **core changed** (test below) | **Step 1** - plan is stale; re-analyse. |
   | Plan valid, **no PR yet** | **Step 5** - treat the saved plan as canonical, build it. |
   | Plan valid, **PR open, steps unbuilt** | **Step 5** - finish remaining steps, resubmit the **existing** PR. |
   | Plan valid, **PR open, all steps built** | **Step 6** - verify loop on the existing diff. **First run 5a to stand up the team** (skip 5b build) - Step 6 routes findings to teammates, so a cold entry needs a team to route to. |

   **"Core changed" test** - a **core change** = invalidated root cause, flipped approach, added/removed acceptance criterion, or new scope (not a wording tweak). When unsure, ask in one line.

   **Modify-existing guard (DO NOT skip).** Resuming to Step 5/6 is safe only for *finishing unbuilt plan steps*. If this run **changes behaviour that already works/shipped**, the original plan predates the now-shipped code - re-run **Step 1 analysis scoped to the blast radius first**, then build. Rule: *"finish remaining steps" = resume-safe; "change what we shipped" = re-analyse first.*

State a one-line plan-of-attack (entry point + whether modify-existing) before proceeding.

---

## Step 1: Deep-dive analysis (root cause + workflow)

Understand **why** the behaviour happens and **what the correct flow is**, before code. Classify first: **bug** (behaviour wrong) or **feature** (behaviour missing).

1. **Fan out parallel exploration agents** (`Explore`/`general-purpose` - keep the main thread clean), narrow scope each:
   - **Behaviour path** - where the broken/missing behaviour lives (locate from the ticket; don't assume `apps/expo`).
   - **Reference path** - sibling app that already implements the capability (dashboard has what mobile lacks, etc.): component, tRPC/API call, data shape, UX entry. The source-of-truth pattern to mirror. No sibling → closest in-codebase analogue, say so.
   - **Shared layer** - tRPC routers, hooks, types, packages. Exists-but-unwired vs missing entirely.
2. **Analysis brief** (inline, concise): bug→root cause one sentence / feature→the gap one sentence; current vs expected flow (ASCII in ```text```); reference pattern with `file:line`; affected files + blast radius; open questions only if a wrong guess wastes >5 min or touches unfamiliar business logic.

If root cause / insertion point is genuinely ambiguous after exploration, flag it for Step 3c (best-of-N plans) rather than halting; fall back to stop-and-ask only if 3c cannot resolve it. Else continue.

---

## Step 2: Planning

Follow `~/.claude/rules/planning.md`:
- **8-category exploration** (similar impls, naming, error handling, logging, types, tests, config, deps).
- **Code traces** (happy, error, auth, data mutation, external).
- Plan MUST include **Patterns to Mirror** with real snippets + `file:line` (mirror Step 1's reference - don't invent).
- Each step has a **validation command** AND names the **Confidence Gate** it targets (Step 5c table).
- **Save the plan**: `<PERSONAL_VAULT>/tickets/ENG-XXXX/ENG-XXXX-plan.md` (or `~/.claude/plans/ENG-XXXX-<slug>.md` if no ticket). One copy, in the vault. Prefix the filename with the ticket id.

Keep it tight + TDD-shaped: per behaviour change, name the failing test first, then the minimum implementation.

---

## Step 3: Verify the plan (ground premises, then critique approach)

The plan is the highest-leverage artifact in the pipeline: a false premise here costs one grep to catch, the same error caught at omega (Step 6) costs a whole build round. Verify it proportional to Step 1's uncertainty signal, cheapest check first.

### 3a. Ground the plan against live code (ALWAYS ON)
Spawn a read-only agent that opens every `file:line` the plan cites and confirms each premise holds against the *current* code. This is omega's claim-verification pulled forward onto the plan's premises:

```text
Read-only. Do NOT edit. For the plan at <plan-path>, verify each premise
against the live codebase:
  1. Every file:line the plan cites: open it, confirm the claim. The mirrored
     sibling exists and does what the plan says; the tRPC route returns the
     claimed shape; the hook/flag/type/insertion-point actually exists.
  2. Mark each premise VERIFIED (with file:line evidence) or FALSE (with what
     is actually there).
Return one table: premise | verdict | evidence file:line | if FALSE, the truth.
```
A **FALSE premise is a blocker**, not a nitpick: correct the plan before any critique or build. The most expensive plan failures are false premises ("there's a sibling that does this" when there isn't), and this is the cheapest place to kill them.

### 3b. Critique the approach (Codex)
Invoke the `codex` skill in **think** mode (read-only) with the *grounded* plan + Step 1 brief. Attack: wrong/shallow root cause; a simpler approach missed (KISS); missed edges/error paths/platform gotchas (iOS, offline, auth); whether the mirrored pattern is right. Codex (GPT-5.5) is an independent second brain, take disagreement seriously.

**Fallback**: Codex unavailable -> fresh-context reviewer agent, same attack list; note the substitution in the summary.

### 3c. Best-of-N plans (AMBIGUOUS ONLY)
Trigger: Step 1 flagged the root cause or insertion point as ambiguous. Instead of stopping to ask, fan out 2-3 independent plans, each from a different angle (A conventional / B minimal-blast-radius / C different-root-cause), each carrying a **gate-forecast** (which Step 5c gates its steps target). Judge on the forecast: pick the plan clearing the most applicable gates (tiebreak: fewest files touched -> safest to reverse -> closest sibling). Build the winner, log the runner-up's best idea (Step 10 "Key Decisions"). Fall back to Step 1's stop-and-ask only if even N plans cannot resolve the ambiguity.

---

## Step 4: Apply + converge the plan

Triage 3a/3b findings: **accept** (fold into the plan) or **reject** (one-line reason). Only what genuinely improves the plan. Update the saved plan. Show a short accept/reject table before building.

**Plan convergence (replaces the old single-pass cap):**
- If applying feedback **changed the plan materially** (new premise, flipped approach, added/removed step), re-run **3a on the changed parts + one more 3b pass**. **Cap: 2 passes total.** A material change still unresolved at pass 2 -> note it and proceed (Step 6 is the backstop), unless it is a root-cause flip, then stop-and-ask.
- A **non-material** change (wording, reordering) needs no re-pass.

> The plan now gets a *bounded* loop (cap 2), not a single glance. The point is the cost gradient: cheap iteration here buys down expensive rounds in Step 6. The *code* still gets the main iterative loop (Step 6), not the plan.

---

## Step 5: Execute - small standing team (build, round 1)

Replaces the `mode-autopilot` invoke. Stand up a **small standing team** that persists across every verify round (Step 6). Autopilot's disciplines are now the team's **operating contract**, pinned into each spawn prompt and re-checked each round.

### 5a. Stand up the team (ONCE - reused across all rounds)
- **Default team size: 1 implementer + 1 verifier.** Scale up (max 5) **only** when the work has genuinely disjoint file/package ownership; auto-scale by surface area. (`--agents N` overrides.) Don't pay coordination cost you don't need.
- **Split tasks by surface area so no two teammates touch the same file**; serialize shared-file work with `addBlockedBy`. One teammate owns verify-commit-push each round; on multi-surface fixes the verify owner arbitrates cross-file changes rather than surface owners patching around each other.
- **Do not re-spawn between rounds** - same named agents persist (the state that makes the loop learn). Tear down only at ship.
- Each spawn prompt is self-contained (zero history) and pins: worktree path, key files, the mirrored reference pattern (`file:line`), the ticket AC, the **Confidence Gate + TDD contract** (5b/5c), the **risky-ops protocol** (5d), the **per-command attempt cap** (5e), and "do NOT edit a file another teammate owns."

### 5a.1 Build the execution board (was autopilot's task discipline)
Before spawning, convert the plan into tasks via `TaskCreate`, each carrying: **owner · files · definition-of-done · test strategy · target Confidence Gate · scope tag (`primary` | `discovered` | `review-finding`) · `blockedBy`**. Announce the board before execution. This board is the source of truth for "is the ticket actually complete" (used by the Step 6b exit invariant).

### 5b. Build each task - TDD first + automation when automatable (default)
- **RED** failing test → **GREEN** minimum impl → **REFACTOR** clean, tests green. Skip TDD only for pure config / CSS-only / docs / no testable interface - note the reason; skipping TDD does NOT skip the gate.
- **Automation (E2E) in the SAME task - not a later phase.** When the task touches a user-facing/automatable flow, add or extend the end-to-end test alongside the unit test; the automation is part of *done*, not a follow-up. Mobile (`apps/expo`) → a Maestro flow in `apps/expo/.maestro/flows/` (e.g. a `create-job.yaml` flow), tagged `# P0`-`P3`. Dashboard (`apps/dashboard`) → a Playwright spec in the web E2E tier (`e2e.yml`, `@P0`-`@P3`). **"Whenever possible"** = skip only when there's genuinely no automatable surface (pure config, internal lib, non-UI logic) - note the skip reason; never author a vacuous flow that passes without asserting the behaviour (a team retro flagged vacuous-pass flows as real debt - quality over presence). **Do NOT run the full Maestro/Playwright suite locally** (a memory-constrained machine / no iOS sim) - author the flow and let CI run it (Maestro daily-Android CI; Playwright via `e2e.yml`). Local stays filtered unit tests only (5e).
- **Decision fork** (multiple valid approaches): do NOT stop and ask - spawn 3 parallel research agents (A conventional / B alternative / C creative), each returning pros/cons/risks + a **gate forecast**. Pick the option whose forecast clears the most applicable gates (tiebreak: most rows → safest to reverse → closest sibling). **Present all 3 inline with the choice highlighted and LOG the decision** (it goes in the Step 10 "Key Decisions" row). Proceed without approval unless destructive.
- **Discovered issues**: `TaskCreate` tagged `discovered`, `blocking` (fix now) or `deferred` (log + continue).

### 5c. Confidence Gates - definition of done per task (embedded; was autopilot's table)
A task is `completed` only when it clears its domain gate with **verifiable evidence a reviewer can re-check** (not a confidence %). Pick every row that applies.

| Domain | Gate (clear ≥1 within the row) |
|---|---|
| **Bug fix** | Test reproducing the *reported* symptom - fails before, passes after, asserts the report's expected behaviour. Root cause `file:line`. **Untestable** (UI render, native crash, race, timing): repro steps + manual verification log + root cause `file:line`. |
| **New feature** | ≥1 existing sibling that mirrors the work. **First-of-kind**: external convention (named section/URL) + "no sibling; setting precedent". **+ automation test when the feature is a user-facing/automatable flow** (Maestro for `apps/expo`, Playwright for `apps/dashboard`) - see the automation note below. |
| **Performance** | Paired before+after numbers + delta. No infra: O() before/after + named hot path `file:line`. Single trace, no baseline ≠ clear. |
| **UX / UI** | ≥2 sibling components OR a named platform-doc section. First-of-kind: convention + "setting precedent". **+ automation test when the flow is automatable** (Maestro for `apps/expo`, Playwright for `apps/dashboard`) - see the automation note below. |
| **DX / tooling** | Real command(s) + output snippet. Destructive: defer to 5d; clear via dry-run output + docs. |
| **Refactor / arch** | Name the pattern, ≥1 sibling refactor. If chosen between alternatives, state what flips the rejected one. |
| **Documentation** | Matches source of truth (`file:line`/URL). Examples build if shown. |
| **Dependency change** | Changelog link, breaking-changes scanned, lockfile diff reviewed, install+smoke captured. **Licence permissive** (no GPL/AGPL/SSPL) + `allowBuilds` entry if it has install scripts (pnpm 11). |
| **Schema / migration** | Runs forward + reverse on a non-prod DB; cite output. Tenant-scoping on every touched query. |
| **CI / infra** | Workflow runs end-to-end on a branch + output snippet. SST/IAM: named permission boundary. |
| **Security / tenant isolation** | Every changed query scopes by `orgId` (`file:line`). Auth server-side. Test covers a cross-tenant attempt expecting denial. |
| **API / contract change** | Old+new shape diffed, deprecation path, consumers grep'd, backwards-compat note in PR. |
| **Secret / env change** | New/renamed server-side secret name → flag **your secrets manager + @lead** + Pre-release TODOs. (`EXPO_PUBLIC_*` / CI-only / GH built-ins don't count.) |

**Automation (E2E) note** - for a user-facing flow, "done" includes the automation test where one is feasible: **mobile (`apps/expo`)** → add/extend a Maestro flow in `apps/expo/.maestro/flows/` tagged `# P0`-`P3`; **dashboard (`apps/dashboard`)** → add/extend a Playwright spec in the web E2E tier (`e2e.yml`, `@P0`-`@P3`). Authored in the build task (5b), run by CI - never the full suite locally (a memory-constrained machine / no iOS sim). **Whenever possible** = skip only when there's no automatable surface (pure config, internal lib, non-UI) - note the reason; a vacuous flow that asserts nothing is worse than none.

**Exemptions**: typos, mechanical renames, version bumps with no API change, CSS-only, comments/docs without behaviour shift, throwaway scripts, <10-line no-behaviour changes.
**If no gate clears after one genuine retry**: surface the evidence, mark the task `blocked` with `gate not cleared: <which>` (not `completed`), continue. A blocked **primary** task blocks convergence (Step 6b).

### 5d. Risky-operations protocol (independent of gates)
Before anything destructive/hard-to-reverse: needs **BOTH a backup AND its gate cleared**. Backup = checkpoint commit / `git stash push -m "solve-backup-<task>"` / file copy / DB dump. Backup impossible + high risk → **STOP that implementation**, mark `blocked`, surface. Restore immediately if a risky op goes wrong.

### 5e. Round local gate (FILTERED - never unfiltered) + attempt cap
After the round's build tasks, the verify owner runs the gauntlet **filtered to affected packages** (a memory-constrained machine hard rule):
```bash
pnpm typecheck --filter <pkg>      # NEVER unfiltered
pnpm check --filter <pkg>          # biome; or pnpm exec biome check --write <files>
pnpm test -- <targeted paths>      # vitest, narrowed
```
**Attempt cap: max 3 attempts per failing command per round.** After 3, emit `SOLVE-BLOCKED` with the command + failure excerpt + what was tried - don't thrash. Whole-repo runs route to the codespace; the whole-repo regression signal is CI (Step 8), not a local unfiltered run.

---

## Step 6: Verify-fix-reverify loop (omega → route → re-gate → converge)

Loop until the review is clean **and** the work is complete. The standing team persists; findings route back to the same teammates.

### 6a. Verify - omega on the local diff
Run **`/omega-review`** against the working branch (diffs `origin/dev...HEAD`, works pre-PR): path-matched project-specific auditors + two Codex passes + claim-verification + signal scoring → `Must Fix` / `Should Consider` / `Completeness Gaps` / `Verification Trace`. Record round number + must-fix fingerprints (6c).
- **Skip omega only if the prior round was already Must-Fix-clean** (no-op safety). If the prior omega had Must-Fix and this round produced **no diff**, the fix attempt failed - re-attempt or `SOLVE-BLOCKED`; never skip omega into a convergence claim.
- **Gate-citation spot-check** (from autopilot self-review): re-open each cited `file:line`, re-run each cited test, re-check each cited number - a faked/unverifiable gate is a Must-Fix. **Also verify the chosen gate row actually fits the task** - wrong gate classification (e.g. a perf change marked `bug-fix`) is a Must-Fix.

**Fallback** - omega unavailable → `/code-review`, or the `codex` skill's **review** mode (`codex.sh review --base <base>` + focus prompt, read-only). Note the fallback in the summary.

### 6b. Converge or loop - the EXIT INVARIANT
**Exit the loop → Step 7 only when ALL hold:**
1. `Must Fix` empty, **and**
2. no accepted `Should Consider` still unapplied (triage them; in-scope completeness gaps count as Must-Fix; out-of-scope gaps → follow-up note), **and**
3. every **primary** task AND every `discovered`+`blocking` task is `completed` or explicitly `deferred`/out-of-scope (deferral needs explicit ticket/user sign-off, not a silent drop); any `blocked` primary OR any open `blocking` task → `SOLVE-BLOCKED`, not shippable, **and**
4. all gate citations verified + gate rows fit (6a), **and**
5. **whole-repo signal satisfied** for modify-existing/shared-code diffs (6b note below).

On exit emit: `SOLVE-COMPLETE - ENG-XXXX · omega: 0 must-fix after N rounds · all primary+blocking tasks done · gates verified · whole-repo: <codespace green | branch-CI green | n/a new-code-only>`

> **`SOLVE-COMPLETE` means the loop CONVERGED, not that the ticket shipped.** Step 8 (PR submit + final CI) confirms the ship. The handshake is the loop's exit signal; it is not "done".

**Whole-repo signal (fail-closed, obtained PRE-PR).** Filtered gates + diff-scoped omega are both blind to consumers outside the diff. For a **modify-existing / shared-code** diff, a real whole-repo run is REQUIRED before emitting `SOLVE-COMPLETE` - and because **draft PRs skip CI**, get this signal *without* relying on the PR: run the whole-repo gate on the **codespace**, or **manually trigger CI on the branch** (`gh workflow run` / re-run). If neither is available, emit `SOLVE-BLOCKED` (never `SOLVE-COMPLETE` on an unverified shared change). Step 8 then re-confirms on the PR where CI does run.

**Round cap: default 3.** Rounds 4+ require explicit user approval. At the cap with conditions unmet → `SOLVE-BLOCKED - ENG-XXXX · <n> must-fix / <unmet conditions> after <cap> rounds` + surface findings. Never loop forever.

**Otherwise (loop):** route findings to the **same** teammates (no re-spawn): `TaskCreate` the findings as `review-finding` tasks AND `SendMessage` each to its **surface owner** with severity + `file:line` + the exact fix. Send a **bounded per-round packet** (the loop-ledger below + the diff basis), NOT the whole accumulated discussion. Apply Must-Fix + accepted Should-Consider (cap Should-Consider work per round unless it blocks correctness). Then return to **5e** (re-gate) → **6a** (re-verify).

### 6c. No-progress / oscillation detector (fingerprint-based)
Track each finding by **fingerprint** = `rule/source + stable identity (symbol / test name / route - NOT a raw line number, which shifts after edits) + normalized issue`. Keep `file:line` as evidence, not identity (so the detector doesn't misfire on shifted lines). Non-converging (→ `SOLVE-BLOCKED`, re-open Step 1/2 for the affected invariant under one owner) when ANY:
- the same fingerprint survives **2 fix attempts**, or
- a previously-resolved fingerprint **reappears** (oscillation: fix A breaks B, fix B breaks A), or
- **two rounds with zero resolved fingerprints**.
> Note: raw must-fix *count* is secondary - fixing 3 and introducing 3 regressions is real progress on the old set, not "stuck". Don't gate on net count. (Convergence is not guaranteed monotonic; a fix round can introduce regressions - that's why we re-verify.)
**loop-ledger** (maintained across rounds): current plan + ownership map, active finding fingerprints, rejected fixes, gate evidence, latest diffstat. This is what gets sent to teammates each round (bounded), and what a fresh respawn reads from if oscillation forces one.

---

## Step 7: Test cases - dev smoke (.md) + QA detail (Linear)

Two audiences, two destinations. Don't mix.

### 7a. Dev smoke test → `.md` in the personal vault (for the dev)
Short smoke so the dev can sanity-check *the change* before publishing - NOT a full QA matrix.
- **Path**: `<PERSONAL_VAULT>/tickets/ENG-XXXX/dev-smoke-test.md` .
- Frontmatter minimal (`type: qa`, `ticket: ENG-XXXX`, `updated:`). Contents from the actual diff: 1 core happy-path + 1-3 key-point checks tied to changed files + 1-2 adjacent regression checks if shared code moved. ~5 checkboxes, tickable on-device in minutes.
- **Open in Obsidian**: `open "obsidian://open?vault=<VAULT>&file=tickets%2FENG-XXXX%2Fdev-smoke-test.md"`. If `open` fails, print the path; don't block.

### 7b. Detailed QA test cases → the Linear ticket (for QA)
**QA-skip check first**: exclusively test-only / CI-CD / docs / non-shipped tooling → skip the matrix, draft a comment stating why + tag `@qa`, note straight to Ready to Prod. Otherwise draft the full matrix now (post in Step 8 once the PR/preview URL exists) as a `save_comment` on `ENG-XXXX`:
- Header `## QA Test Plan` + one line (what shipped, where to test). Checkboxes grouped: **Happy paths**, **Edge/error** (empty, offline, long input, permission denied, rapid taps, backgrounding), **Regression** (adjacent incl. dashboard equivalent if shared code moved), **Cross-cutting** (iOS, light-mode, impersonation, multi-org).

Surface both (smoke path + QA plan/skip) in the final summary.

## Step 8: Wrap up
1. **Verify (CI regression gate).** Filtered gates clear the change, not adjacent consumers. For modify-existing/shared diffs the whole-repo guard is CI - after the draft PR is up, **wait for CI green before declaring done / moving Linear**. ⚠️ Draft PRs skip CI; if CI won't run on the draft, satisfy the Step 6b whole-repo signal another way (manual CI trigger on the branch, or codespace whole-repo run) - do NOT mark done on an unverified shared change. Red → fix + resubmit (3-strike → blocked). UI changes: confirm on-device (no iOS sim).
2. **PR**: `gt submit` via `graphite`, base `dev`, **draft** (ready only on explicit request). Stack-sizing hook blocks → `/graphite restructure`, never bypass. Cap stacks at 4; multi-PR titles `(Na/N)`. Title `type(scope): lowercase description [ENG-XXXX]`. Description: summary (why before what), tight bullets, before/after ASCII if structural, manual test plan. No AI attribution. Existing PR on this branch → update it, never cut a second. Restack descendants (`gt restack`); submit from the stack top.
3. **Post the Step 7b comment** on `ENG-XXXX` (QA plan w/ PR link, or QA-skip tagging `@qa`).
4. **Daily log**: move to `## Shipped today`, check off, detail proportional to scope.
5. **Linear**: note the status move (-> In Review). Don't flip without the user's ok unless told to keep Linear in sync.

---

## Step 9: Preview deploy (only if previewable)
Previewable surface (`dashboard`/`forms`/`docs`/`storybook`/`admin`/`functions`/`trigger` - **not** `expo`) → deploy per-PR preview via the `preview` skill; else skip silently. Target the stack tip after Step 8 restack. Existing preview → teardown stale + redeploy against the tip (only the first deploy is confirmed). Feed the URL into 7b + Step 10.

---

## Step 10: Summary
One tight table, final action: root cause · what changed · files touched · **rounds to converge (omega must-fix N→0)** · **Key Decisions made** (the logged decision-fork choices) · test result · dev-smoke path · QA plan posted (Y/N or QA-skip) · PR link · preview URL (if any) · whole-repo signal status · the `SOLVE-COMPLETE`/`SOLVE-BLOCKED` line. Call out the PR is draft, pending the author's smoke. No narration.

---

## Notes
- **Pipeline with a loop in the middle.** Stages 1-4 gate the build; Step 5-6 loop until omega-clean AND the exit invariant (6b) holds. Two review gates remain the point: Codex on the *plan* (Step 3), omega on the *code* every round (Step 6).
- **Exit only on the full 6b invariant** - "Must-Fix empty" alone is NOT enough; unapplied Should-Consider, in-scope gaps, or blocked primary tasks all block convergence. This is the v2 fix for "ships half-done while reporting success".
- **Filtered gates always** (a memory-constrained machine); whole-repo regression = CI/codespace, fail-closed for shared changes. Deliberate divergence from `/implement` (which runs unfiltered gates + ships draft skipping CI).
- **mode-autopilot is no longer invoked**; its disciplines are embedded (gates 5c, TDD 5b, risky-ops 5d, decision-forks+logging 5b, execution-board 5a.1, discovered-issues 5b, gate-citation+gate-fit review 6a). Rollout TODO: deprecate/remove `mode-autopilot`'s SKILL.md so it stops matching `/autopilot`.
- **Cost discipline**: default cap 3 (4+ user-approved), skip omega on no-diff rounds, bounded per-round ledger packet (not full history), cap Should-Consider/round. Respawn a fresh worker from the loop-ledger after oscillation (6c).
- Context budget: at 75% finish the current round + one final omega, then exit (`SOLVE-BLOCKED` if conditions unmet) - don't abandon mid-round; at 85% surface remaining. Delegate broad exploration to subagents.

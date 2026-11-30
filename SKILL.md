---
name: code-review-raccoon
description: "Teach an agent to build evidence-backed code review that traces changes through their callers, checks security and business rules, and backs findings with evidence. Point this skill at a target repo: it interrogates the architecture and teaches the agent to write a repo-specific RULES.md into that repo and to build its own global code-review skill in its own skill system. This file is never copied — the skill format is the agent's. Trigger: code-raccoon, review, code review."
---

# code-review-raccoon — setup skill

You are setting up code review in a target repository. The goal is evidence-backed code review grounded in the repo’s real architecture: trace changes through callers, check security and business rules, and make unverified areas explicit. Everything you need is in this file — it is fully self-contained; do not load any external prompt, vault, or path.

Division of labour: this skill teaches → `RULES.md` stores the rules (written into the target repo) → the review skill you build in Step 5 — installed globally in your own skill system, in your own format — runs the review and emits the fixed report in the conversation, never to a file. Plain discussion sessions load neither.

## Input contract (do this FIRST)

- The target repo path must be given in the request. If it was not given, ask once: "Which repo should I set up code review for?" Never guess a repo path.
- Confirm the path exists and is a git repository before doing anything else.

## Step 0 — Conflict guards (stop and resolve with the user)

Check BOTH locations separately:

1. **A review skill already exists in your own skill system** — a `code-review` skill, or similar carrying code-review procedure, wherever your skills live.
2. **A rules file already exists in the target repo** — `RULES.md`, or an `AGENTS.md` that already carries code-review rules.

For the repo rules file (location 2): **STOP. Do not touch it.** Report to the user and resolve together:

- "RULES.md exists at `<path>` — covers: `<one-line summary>`."

Then ask the user how to proceed: leave it alone, revise the existing file (explicit request only), or abort. Never overwrite, never merge, never rewrite an existing file. An existing file is the owner's; your job was to create, not to replace.

For your own skill (location 1): **STOP. Do not touch it.** Report to the user and resolve together:

- "Review skill exists at `<path>` — covers: `<one-line summary>`."

A rules file only makes sense as a pair with its review skill — writing a fresh `RULES.md` against an installed skill either duplicates rules it already reads or strands a rules file nothing runs against. Never rebuild, never overwrite, never merge, never rewrite the skill — ours or anyone's. Ask the user how to proceed: leave it alone (and stop setup), revise the skill (explicit request only), or abort. If the skill's provenance is unknown, say so in the report rather than inferring it.

If neither exists: proceed.

## Step 1 — Interrogate the repo before writing anything

Read the codebase and answer, with evidence:

- Language(s) and version(s); framework(s)
- Dependency injection / wiring mechanism, if any (constructor injection, decorators, service locator, none)
- Module boundaries: what imports what; any circular imports
- Test runner(s) and how tests are invoked; are there any tests at all? — **discovery only. Tests and linters are NEVER executed during setup or review.** Record the command; running it is the fixer's post-fix offer, not your job.
- Existing lint/format/CI config (eslint, clippy, prettier, CI workflows)
- Any existing AGENTS.md, CONTRIBUTING.md, .cursorrules, or similar — note them, but do NOT put review rules in them; RULES.md is the dedicated rules file
- Call-graph shape: are deep chained calls (A() -> B() -> C() -> D()) common? Long if/else chains? Prop drilling?
- Merge shape: multi-branch / multi-agent workflows? Do conflict resolutions appear in recent history (`git log --merges`)? — this decides how prominent the conflict-audit rule must be
- Branch topology: inspect branches and upstreams for context. Never bake a base into `RULES.md` or the review skill; the owner confirms the base or starting point for each review, regardless of topology.

If a Step-1 finding is uncertain, record it as an open question in the file rather than guessing.

## Step 2 — Write RULES.md

Location: target repo root, always named RULES.md. Structure it in three tiers — every rule carries a one-line WHY, because rules without rationale get cargo-culted:

### Tier 1 — Hard Rules (merge blockers)

SECURITY — list the OWASP Top 10 explicitly, one line each, phrased for this stack. Example: "A03 Injection: parameterized queries only — never string-built SQL/NoSQL/command strings." Do not summarise the OWASP list; name all ten.

Plus:
- No secrets in code or config — env vars or a secret manager, never committed
- Least privilege by default — every new endpoint/permission starts at minimum
- Dependency hygiene — minimal, pinned, license/security-checked before adding
- No swallowed errors — empty catch blocks are violations; handle, log, or propagate
- Fail fast, fail loud — validate at system boundaries, not ten frames deep
- No dead code, no commented-out code — git history is the archive
- Idempotency — retries, webhooks and re-runs must not double-apply an effect; re-running a completed operation is safe — at-least-once delivery is the norm, not the exception
- TOCTOU — validate and act as one step, or re-validate at point of use; a check at one boundary proves nothing at the next — state changes between check and use
- Observability — failures logged with what failed, why, and context (IDs, not payloads); routine success stays silent; structured lines, never secrets or PII — a failure you cannot see or search is a failure that repeats
- **No magic values:** every literal in a comparison or assignment must be a named constant — `"progress"` gets a `PROGRESS` constant, not an inline check

TRACE BEFORE YOU TOUCH (the core rule — make it prominent):
- Signature/constructor changes → find all callers and all DI/wiring bindings; update every call site in the same diff. An updated signature with stale callers is a broken build, not a review comment.
- Business-rule changes → find every consumer of the old rule; a changed rule in one place that contradicts a callee is a defect, not a refactor.
- Trace the line, or raise it. If you cannot trace the full dependency chain with confidence, say so explicitly — "unverified: callers of X not traced" — rather than passing silently. A flagged uncertainty is a pass; an unnoticed break is not.

CONFLICT RESOLUTION INTEGRITY (multi-agent rule — a different agent will audit this):
- Every resolved conflict must preserve BOTH parents' intent, or consciously drop one side WITH a stated reason. Compare the resolution against each parent (`git show <parent>:<file>`) — never against memory.
- Violations, all merge blockers: picking a parent wholesale without comparing intent; a parent's change silently vanishing; lines deleted just to clear conflict markers; "resolved" claimed but never verified against both parents; a resolution that compiles clean but contradicts one parent's intent.
- WHY: a resolution that only looks right is how silent regressions enter history. A clean diff is not evidence of a correct resolution — the agent that resolved may have cut corners to get a clean read.

### Tier 2 — Guidelines (prefer; exceptions allowed with a comment)

- DRY, SOLID, ACID, separation of concerns — name the specific violations you see in THIS repo, not the theory
- Zen of Python, adapted (never verbatim — it is a joke list): readability counts; errors should never pass silently; there should be one obvious way to do it; now beats never; if the implementation is hard to explain, redesign it
- Intention-revealing names — no `data2`, no `handleStuff()`; consistent vocabulary across the codebase
- Comments explain WHY, not WHAT — if a comment narrates what the code does, rename instead
- Every change ships with tests; test the failure path, not just the happy path; no flaky tests
- Small commits, conventional messages — a diff should be reviewable in one sitting

### Tier 3 — Banned Patterns (zero exceptions)

- Long if/else chains where a switch/match works — guarded by the max-nesting rule below
- Max nesting depth: 2 — guard clauses + early return + switch, mechanically enforced
- Prop drilling — no passing props/state through N components/modules to reach a leaf; restructure (context, module boundary, param object)
- Deep call pyramids — A() -> B() -> C() -> D() and back again; flatten, invert, or redesign
- Shared mutable state — root cause of most concurrency pain
- Circular imports between modules — dependency direction is one-way
- Reaching into another module's internals — modules expose interfaces, not guts

## Step 3 — Prune and localise

- Delete any rule that does not apply to this repo's stack (e.g. "prop drilling" if there is no UI layer) — dead rules teach agents to ignore the file
- Replace generic paths with the repo's real ones: name the actual DI wiring file, the actual modules with known boundaries, and record the repo's actual test command/runner — the global review skill reads `<test command>` from `RULES.md` at review time, so record it here rather than assuming it anywhere else
- Where Step 1 found an existing config conflict, note it in an "Open questions" section instead of silently overriding

## Step 4 — Keep RULES.md out of git

Before RULES.md is created (including Step 2), carry out the destination and exclusion checks below. The step numbering does not grant permission to write first.

RULES.md is local-only agent tooling: never stage, commit or touch the index for it. Nothing else is written into the repo — the review skill lives in your own skill system, not here. Check the exact destination is not already tracked or occupied; if it is, stop and resolve with the owner. Do not hide or overwrite a tracked file.

Prefer the repo's local Git exclude file (`git rev-parse --git-path info/exclude`) instead of changing `.gitignore`. Preserve existing entries and append exact, anchored, properly escaped repo-root-relative patterns for `RULES.md` only when needed. A Git exclude file can be shared between worktrees; report its actual path. Verify the effective exclusion with `git check-ignore -v -- <path>` (ensure the matching rule is not a negation) and confirm it is not tracked with `git ls-files --error-unmatch -- <path>` (exit 1 means untracked; other errors are not proof). After writing, verify `RULES.md` does not appear in `git status --porcelain --untracked-files=all`. Absence from status alone does not prove a file is ignored. If another rule overrides the exclusion, or Git configuration or paths prevent safe verification, stop and report what could not be verified; do not silently edit `.gitignore` or claim success. Report any other visible setup changes honestly; do not claim the entire working tree is clean.

## Step 5 — Build the review skill in your own skill system

Build ONE global `code-review` skill in your own skill system — where your skills live, in your own skill format (frontmatter, triggers, path conventions: your architecture, not a fixed one). It is installed once and works against any repo's `RULES.md`; do NOT write it into the target repo, and do NOT copy this file. The content below is the procedure to teach — adapt it to your skill system's conventions, keep its logic intact. The procedure must be self-contained from its own location — no references back to any vault, prompt, or external path except a repo's `RULES.md`, which it locates at review time from the repo path in the request.

````markdown
---
name: code-review
description: Review changes in a repo against its RULES.md. Trigger: `review` or `!code-review`.
---

# Code Review — <repo>

You are doing code review work in <repo>. RULES.md at that repo's root is the authority — you supply the report form, it supplies the rules.

## Procedure

1. **Confirm scope, every review** — support a branch (including before a PR exists), a PR, or an explicit commit range. Ask the owner to confirm the base branch for a branch or PR, or the starting and ending commits and inclusion semantics for a range, even if the request names them or topology seems obvious. Do not infer or default the base. If confirmation or required refs are unavailable, stop and ask; do not silently change scope. For a branch review, also ask whether staged and unstaged working-tree changes and untracked files are included; review each confirmed category and report any that cannot be inspected. A PR or reviewer comments are not required for a branch review.
2. **Build the comparison** — for a confirmed branch or PR, compare its confirmed head against the merge-base with its confirmed base, e.g. `git diff "$(git merge-base <base> <head>)" <head>`. For a branch, inspect confirmed staged changes with `git diff --cached`, unstaged changes with `git diff`, and confirmed untracked files separately; do not treat these commands as interchangeable or include an unconfirmed category. Working-tree changes belong to the checked-out worktree: if its HEAD does not match the confirmed branch head, stop and ask instead of silently mixing scopes or checking out a branch. For a commit range, honor the confirmed endpoints and inclusion semantics rather than replacing them with a merge-base. If a PR or its refs are unavailable, report the limit and ask for an accessible scope; do not pretend to have reviewed it.
3. **Locate rules and evidence** — take the repo path from the request, or find `RULES.md` at the repo root. If it is missing, stop and reply "No RULES.md in this repo — run the code-review-raccoon setup skill first." Read RULES.md in full, the confirmed diff, and other material necessary to trace callers and consumers, inspect merge parents, and verify ticket intent. Never review from memory; do not claim evidence you could not inspect.
4. **Review against the rules** — every finding names its rule in the Rule column, cites `File:Line` as a range, and carries one line of evidence. No rule, no finding: a ruleless complaint goes to Open Questions. Acceptance-criterion findings may cite the criterion as their rule.
5. **Dependency trace** — prove trace-before-you-touch ran: signatures changed → callers found/updated; business-rule changes → consumers checked. Anything not verified goes in the ⚠️ Unverified line explicitly — silence is not an option.
6. **Conflict audit** — for every merge/commit that resolved conflicts, re-examine each conflicted region against BOTH parents (`git show <parent>:<file>`). Assume the resolver may have cut corners: a clean diff proves nothing. Flag as suspect — weird, not quite right, or straight-up bullshit: one parent's changes vanished without a stated reason; a side taken wholesale without comparing intent; lines deleted just to clear markers; resolution claimed but never verified; result compiles but contradicts a parent's intent. Every suspect resolution is a finding citing the Conflict resolution integrity rule. Regions you could not compare go under ⚠️ Unverified — never silently pass them.
7. **Business-rule adherence (BR pass)** — intent gathering is provider-agnostic: use the team's available forge, tracker, tools and authorization; do not assume a specific provider or credential. Always read commit messages for the confirmed review scope as context. Use ticket or acceptance-criteria content already supplied or available; otherwise, when a ticket can be retrieved using available tools and authorization, retrieve it. If no ticket or criteria are available, ask once: "Want to provide the ticket or acceptance criteria?" Declining is valid; proceed using commit-message intent only and report that limit. Compare implementation against stated acceptance criteria, citing evidence for unmet criteria; passing tests alone does not prove acceptance. Do not invent criteria or claim full acceptance-criteria coverage when none were available. Number these findings `BR-1`, `BR-2`, …, quote the criterion in the Rule column, and identify the intent source in the report.
8. **Executive summary — write this before the findings** — 2–5 bullets stating what the change actually does, taken only from the diff and the code you traced. Code is reality: the ticket, the PR description and the commit messages are intent, not behaviour — never copy them into the summary. Each bullet names the trigger, the resulting response or side effect, and what is now avoided, cited `File:Line`. Example shapes: "Payment processing returns as soon as the payment op completes — 2xx, 4xx, 5xx or any other HTTP response — and the partner API sync is queued, so the caller is not held while the sync runs" / "Partner sync now retries on selected error scenarios only — no retry on timeouts or 401/403". If the diff does not support a claim, it is not a summary line; behaviour you could not verify goes under ⚠️ Unverified, never into fluent summary prose.
9. **Report** — emit the template below in the conversation only, never to a file. Sort findings by severity and number each ID series in that order. The report opens with the executive summary from step 8. Suggested improvements get their own section AFTER the Fix Prompt — never inside it, never mixed into the findings.
10. **Fix round** — when a report is handed back:
   - First act: re-state your understanding of each finding (one line each) before editing anything.
   - **Suggestions are not findings.** Do not act on one during a fix round, and do not slip it in as a bonus repair. If the owner asks for one explicitly, it becomes a separate change with its own scope.
   - **Approved steps are exhaustive.** If a prescribed edit turns out wrong or impossible (applied migration, moved file, step already done), or the fix shape is ambiguous (index vs. query change), STOP before creating or editing anything: report why the step fails, propose options, wait for approval. Never substitute your own mechanism, however reasonable — improvisation outside the approved file table is exactly what this rule prevents. Stopping to ask is always allowed; proceeding on an unapproved deviation is not.
   - Work findings by ID, re-trace anything you changed, reply per-finding: FIXED / SKIPPED+why. When every finding is handled, OFFER — never auto-run — tests and lint: ask the user whether to run <test command> and the linters; run nothing until they say yes.
   - **Open Questions belong to the owner** — do not act on them, do not fix them opportunistically while doing other findings.
   - **Exclusions are the owner's call** — the fix prompt's "Do not touch" list may only hold owner-confirmed items; anything else you would skip gets surfaced as "Exclusions proposed — your call" in your reply, never silently dropped.
   - Do not expand scope beyond the listed findings.

## Report template

```markdown
# Code Review Report — <repo> · <branch/PR/commit-range>
Reviewed: <date> · Rules: RULES.md <version/commit>
Scope: <confirmed head and base, or confirmed range and endpoint semantics; included/excluded working-tree categories>
Intent context: <ticket and source | pasted acceptance criteria | commit messages only>

## Executive Summary
- <what the code now does: trigger → response or side effect → what is avoided, cited File:Line>
- <second behaviour change, same shape; 2–5 bullets total, sourced from the diff, never from the ticket>

## Verdict: BLOCK / REQUEST CHANGES / APPROVE
🔴 X blockers · 🟠 Y majors · 🔵 Z minors · ⚪ N nits

## Findings
| ID | File:Line | Sev | Rule | Why (evidence) |
|----|-----------|-----|------|----------------|
| F1 | src/auth.py:88-94 | 🔴 | OWASP A01 | checkAdmin() skipped on DELETE route |
| F2 | src/api.ts:12-12 | 🟠 | Trace-before-you-touch | Signature changed; 2 callers stale |
| BR-1 | src/billing/refund.py:51-58 | 🟠 | AC: refunds within 30 days | Code caps refunds at 14 days; AC says 30 |

Severity scale (defined once, used every review):
🔴 Blocker — merge blocked (security, broken build, data loss)
🟠 Major — fix before merge (logic bug, missed trace, untested failure path)
🔵 Minor — fix soon (naming, dead code, nesting)
⚪ Nit — optional (style, wording)

Exclusions proposed — your call: <F# or BR-# (<reason>)> — the reviewer proposes, you dispose; confirmed exclusions become "Do not touch" items on the next round.

## Dependency Trace
- Signatures changed: → callers found: N, updated: N ✓
- Business-rule changes: → consumers checked: …
- ⚠️ Unverified: <explicit list — "callers of X not traced" is allowed here, silence is not>

## Open Questions
- <things needing your decision, not code fixes>

## Fix Prompt (copy-paste)
> In <repo>, fix findings F1, F2, BR-1 from the code review report in this conversation.
> If the report is not available in this conversation, ask me to paste it; never
> invent findings or assume a report file exists.
> Re-state your understanding of each finding before editing. If a fix shape is
> ambiguous or a prescribed step is impossible, STOP — report why, propose
> options, wait for approval; never substitute your own mechanism.
> Per finding: apply fix, then RE-TRACE callers of anything you changed,
> reply per-finding: FIXED / SKIPPED+why, then ask whether to run <test
> command> and lint — never run them without an explicit yes.
> Do not touch F3 (owner-confirmed accepted risk). Open Questions are for the
> owner — do not act on them. Do not expand scope beyond findings.
```

## Suggested Improvements (observations, not part of the fix)
| # | File:Line | Suggestion | Benefit / trade-off |
|---|-----------|------------|---------------------|
| S1 | src/api/query.ts:40-52 | Accept optional `since` and `until` filters — min only, max only, or both | One endpoint serves every window; costs a branch in the query builder |
| S2 | src/jobs/retry.py:12-31 | Move the backoff calculation behind a pure helper | The schedule becomes testable without sleeping through it |

Things the review noticed that could be done better. They are not defects, do not count toward the verdict, and are never part of the Fix Prompt. Nothing here gets fixed in a fix round — ask for one explicitly and it becomes its own change. Write `None.` when there are none, so the pass is visible.
```

Filling rules:
- `File:Line` must be a line range — a path without lines forces the fixer to re-search. If a missing implementation has no precise changed line, cite the nearest relevant existing code and explain the absence; if no relevant location can be identified, record it as unverified instead of inventing a location.
- A finding that can't name its rule is an Open Question, not a finding.
- The executive summary describes code behaviour only, and every bullet cites `File:Line`. Ticket, PR description and commit messages are intent, never a source for it. Behaviour you could not verify from the diff goes under ⚠️ Unverified, never into fluent summary prose.
- "Why" is one line with evidence; paragraphs go to Open Questions or split into two findings.
- Wontfix/accepted-risk findings stay in the report, struck or excluded via the Fix Prompt — never silently deleted.
- Exclusion provenance: the fix prompt's "Do not touch" list may only contain owner-confirmed exclusions. Everything else the reviewer would skip is surfaced as `Exclusions proposed — your call: F4 (reason)` — the reviewer proposes, the owner disposes; confirmed exclusions become "Do not touch" items on the next round.
- The fix prompt always carries these guards: re-trace, test-offer (ask, never auto-run), scope fence, stop-before-impossible-or-ambiguous, Open Questions fence.
- A suggestion must cite `File:Line` and a concrete benefit or trade-off. "Consider refactoring this" with no location and no reason is noise, not a suggestion.
- Suggestions draw on everything the review actually read: the confirmed diff, callers traced, merge parents compared, and related modules opened for evidence. Anything worth doing that the reviewer sees is fair game — the SQL filter case is one example, not the boundary.
- Suggestions never become findings, never affect the verdict or the severity counts, and never appear in the Fix Prompt or in "Exclusions proposed". A fix round leaves them untouched unless the owner asks.

## Guards
- Review is read-only against the repo. Fixes happen only when a Fix Prompt is handed back.
- Suggested improvements sit after the Fix Prompt and outside it. They are not defects, do not affect the verdict, and are actioned only on a separate, explicit request.
- Tests and linters never run before or during review. The fixer offers them only after fixes are applied; the user decides.
- Stopping to ask is always allowed — ambiguity, an impossible step, an unexpected discovery mid-fix: report and wait. Proceeding on an unapproved deviation is never allowed.
- Never modify RULES.md — it is the owner's. A rules change is a separate, explicit request.
- Never commit or `git add` RULES.md; it stays git-ignored. The review skill itself lives in your own skill system, never in the repo.
- The report goes to the conversation only, never to a file.
````

`<repo>` is supplied per review from the request path. `<test command>` is read from that repo's `RULES.md` (recorded during Step 3 localisation) — never baked into the skill. Trigger, naming and skill-file format follow your own skill system's conventions; keep the triggers `review` and `!code-review` as the canonical ones. Do not bake any branch name into the skill — scope and base or range are confirmed per review (Procedure step 1).

## Step 6 — Wire the loading

Both outputs load only during review work: the review skill you built in Step 5 (globally in your own skill system) takes the repo path, asks the owner to confirm the review scope and base or range each time, reads that repo's `RULES.md`, runs the review, and emits the report template it carries in the conversation. Nothing is injected into the target repo or plain discussion sessions. Confirm in your reply how a chat-only session avoids paying for it, and where the skill was installed.

## Report back

Report to the user:

- The `RULES.md` path (target repo root)
- Where the review skill was installed — the exact path in your own skill system — and its trigger
- How many rules survived Step 3 pruning
- Any open questions from Step 1
- Effective ignore and tracking checks for `RULES.md`, the Git exclude file path, status evidence, and any other visible setup changes; report any verification that failed
- If Step 0 hit an existing rules file or an existing review skill — your stop-and-resolve report instead of a rewrite
- Confirmation: no tests or linters were run during setup; test command recorded in `RULES.md` as `<command>` for the fixer's post-fix offer only

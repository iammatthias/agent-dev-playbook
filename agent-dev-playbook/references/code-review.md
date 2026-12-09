# Code review at agent volume

Source: "How the Claude Code team does code review" (Oct 2026). Claude writes ~90% of Claude Code's code; Jun→Sep merged PRs more than doubled while revert share fell >40%.
Follow-up: "Our PRs doubled every 45 days" (Dec 2026). Jun→Oct across CLI + web/desktop/mobile: merged changes ~7.5× (13k→101k/month), reverts per 1k merges 4.9→1.6; by early Nov 96% of PRs landed with ≤1 human, ~⅓ with none (where policy allows).

Stance: "did a human read it?" is a proxy for "what could go wrong, and which check (automated or human) catches it?" Review runs continuously (like spellcheck), not as an end gate. Goal: most PRs merge with ≤1 human (can be the author) and no rise in reverts/incidents. Measure human approvals per PR (median/p95), human comments, wait time; revert + incident rate are the guardrail.

## Layers (each leaks; later ones catch the rest)

1. **Verify before the PR.** Give Claude something runnable (tests, build, screenshot vs. design) and ask for output, not "done"; then a fresh-context subagent reviews the diff. Skills for bug-hunt, simplify, end-to-end check. Verification ≈ 2–3× better results. Test types, `verify` skill, commit gates: `verification.md`.
2. **AI review on every PR.** Reads diff against whole repo + stated intent; on bug fixes looks for root cause. `/code-review` locally (reads `CLAUDE.md`, not `REVIEW.md`; `/ship`/`/steward` + approval policies: `shipping-prs.md`), Code Review for Claude Code (Team/Enterprise; Quick/Standard/Deep per repo, Deep where a miss is costly). Substantive-comment share 16%→54% at launch.
   - Multiple agents hunt in parallel, a separate group votes on each finding, posted only if enough agree; style/diagnostic/cleanup-only findings dropped. Inline, tagged Important / Nit / Pre-existing.
   - Every finding gets fixed or resolved with a reason.
3. **Security review that blocks.** No merge with an open bug or security finding; fixed by a later commit clears itself. `/security-review` or the security-review Action.
4. **Required CI.** Lint, types, all-platform tests, build. PR template: how tested, **how to undo**, risk; the requester signs off.
5. **Human approval by risk.** Low (docs, copy, flagged additive) none once automated checks green; medium (product, caching, auto-updater, system prompts) one person; high two. The *change* sets the tier (classifier), not the author; second classifier can add a human. Owner-listed sensitive paths and CI workflow files always need a person. Lighter paths only for trusted authors. A bot approval never fills a human slot. Whoever prompted an agent PR counts as a required reviewer. Approval binds to one commit; unvouched pushes/hand-resolved merges re-require it.
6. **Merge queue + flags + staged release.** Queue re-runs checks on main+change; flag to employees first; `latest` before `stable`.
7. **Fast detection/rollback.** Flags off without deploy; on-call; incident reviews ask which layer should've caught it. No circuit breakers yet.

## Deciding which changes need a human

An AI reviewer alone doesn't fix the backlog (study of 655 firms: agents raised PR count *and* time-to-approval, though 79% had AI review). If a person must approve everything, people stay the limit; failure modes are stamp channels or weeks of backlog.

- **One deterministic policy, not a pile of bots.** Separate workflows/bots per concern hid what was happening. Claude Approvals runs a fixed set of checks per change and decides who approves; fine-grained ("what kind of change to this file is allowed"), not just "this file is sensitive". Config: `shipping-prs.md`.
- **Re-approve on change of intent/shape, not every push.** Approve + comment the changes you want; follow-ups that stay within your comments and add no risk/scope land without another look.
- **Label safety by outcomes, not review comments** (subjective, inconsistent, not exhaustive). 12 months of: user-impacting incidents traced to the causing change, trending/multi-reaction public issues, all reverts, fix-forwards, blocked canary→stable promotions. That's the eval set; Code Review was tuned to catch ~80% of these by end of Sep.
- **Risk classifier: simple beat clever.** A multi-vector decision tree (risky files + size + general risk) had fine recall but poor precision (too strict). What worked: describe the system (what product, where risks are, where fixes are costly) and ask the model whether the change needs more human input. Tune on historic PRs with a held-out set; replay last year's PRs to preview behaviour before enabling.
- **Tiers:** lower risk + all signals green → 1 human (usually whoever prompted Claude) reviews and merges; elsewhere 2. Zero-human where risk is low, guarded by a monitor on target metrics. Always-human: billing, user data, security, login, credentials, compliance paths.
- **When a change can't be made low-risk, fix the design.** E.g. CLI startup: a crash before auto-update is far costlier than a later bug, and loading most components at startup made all that code risky. Shrink the startup path to the minimum, handle exceptions normally after → risk isolated to small components.
- **Per-team policies.** One cross-cutting classifier is too strict or too loose across CLI / desktop / API / backend. Default top-level policy + nested per-folder/product overrides; changes to policies/classifiers go through one central process. Custom classifiers seen: risk (blast radius), architecture invariants, decisions needing a human, break-glass (active incident → relax pre-land rules). Security team uses a policy to land bulk vuln fixes fast so they don't pile up.
- **Trust takes time.** After zero-human landing was allowed, people still requested reviews and blocked their own PRs; the outer loop is what built trust.

## The outer loop (daily)

Inner loop per change: signals + policy (Code Review, security scan, risk classifiers) → land with 2/1/0 humans. Outer loop every day: look at outcomes (incidents, bugs, reverts, reliability, blocked canaries) → run evals against baselines (a miss = a problem to investigate) → update classifiers so the next similar change gets the right review. Guard every piece; trust no single one.

Approval→merge: PR Steward fixes conflicts/failed tests, never approves/merges; if main breaks it waits for the fix, then updates branches (no per-branch scrambling). claude.ai web medians ~3 months on: wait for approval 5h→2h, land→prod 11h→4h, first push→prod 21h→8h (with continuous deployment + faster review).

## Improving the reviewer

- **Fix repeat flags at the source:** skill, lint rule, `CLAUDE.md` (short, stack/conventions/non-goals; reviewer flags violations and stale lines), `REVIEW.md` (code-owner written: what failure looks like here, cap nits, paths to skip, require file+line evidence, summary opens with a count and says "nothing to fix" plainly). Test that the reviewer actually follows it.
- **Incidents → eval.** Past incident/revert PRs, expert-confirmed bug locations, reviewer scored daily; keep a reviewer change only if score rises. Rescore when prompts, tools or model change.
- **Measure noise** by response: fixed / wrong / intentional / don't care; also run on known-clean PRs. Priority: real bugs first, fewer rounds second. Noise costs more with agent authors (each nit = commit + round).
- **Force convergence.** One PR hit 50+ overnight rounds; ~59% of repeat flags were code present since pass one. Fixes: cap at 3 rounds (then ask author to rethink approach), diff-only re-review after first few, flag the bug *class* so all instances get fixed, no repeat findings. Result: pass-in-one-round 65→78%, ≥5 rounds 8.9→1.5%, mean reviews 2.08→1.32. Later: p95 rounds/merged PR 16 (Aug peak)→~7, median open→merge ~9–14h→~5.7h. Reviewer skips drafts by default, flags the pattern not each instance, focuses on Important over nits/pre-existing, later rounds look only at new changes without reopening closed findings. Two-way street: tighten coding standards so Claude gets it right first time.
- Nightly review agents over existing code.

## Humans keep

Should we build this; risky code (billing, updater, CI); architecture others will copy; reading the evidence (test output, command, screenshot, findings; if unsure what checks miss, ask for real review); owning the outcome. Context-sharing: ask Claude for an explainer of the slice you're about to change (or a small teaching artifact) instead of reading trivial diffs. "You land it, you own it": small changes, reversible, blast radius sets the bar; raise direction changes early in thread, not as a blocking comment on a finished PR.

## Adopt

Short `CLAUDE.md` + format/lint hooks → local `/code-review`, `/security-review` → `REVIEW.md` → AI reviewer on one repo, tune weeks, widen → require resolved threads → written risk tiers (start strict) → CODEOWNERS/branch protection for auth, billing, CI, installers → dismiss approvals on new commits → merge queue, flags, rollback.

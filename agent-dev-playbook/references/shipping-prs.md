# Shipping PRs: `/ship`, `/steward`, Claude Approvals

Source: "A practical guide to shipping with Claude Code" (Nov 2026). Hand post-PR follow-up (red CI, review comments, base-branch conflicts) to an agent so the author stays on the next task. Review layers and risk tiers: `code-review.md`. Verify skills and commit gates: `verification.md`.

Claude Ship = three agents: **Code Review** (GA), **PR Steward** (beta), **Claude Approvals** (beta). Local commands run as you, in your session, on your quota. No admin needed to start.

| Want | Run | Where |
|---|---|---|
| Find bugs before anyone looks | `/code-review` | your session |
| Open PR, review, keep working on what comes back | `/ship` | your session |
| Look after a PR you already opened | `/steward [n]` | your session |
| Do this across a team's PRs automatically | Claude Ship (PR Steward runs as `claude[bot]`) | Anthropic cloud, admin-enabled |

## `/code-review` (do this first)

- Reviews branch commits + uncommitted changes for correctness bugs. `/code-review high 1234`, `--fix` (apply to working tree), `--comment 1234` (post on PR), `ultra` (cloud; needs claude.ai login, can bill separately).
- Effort low→max: low = only the most confident findings; higher = more, including less sure ones. Remembers the last level, so reset it when risk changes.
- `--fix` edits during a background review may escape `/rewind`: commit first.
- Local `/code-review` reads `CLAUDE.md`, **not** `REVIEW.md`.
- Run it a few times first and note what it misses and gets wrong.

## `/ship`

1. No PR yet: commits pending changes **as if `git add -A`** (respects `.gitignore`), branches if needed, writes the message; Esc aborts. **Run `git status` first.**
2. Pushes and opens the PR as you.
3. Runs `/code-review` (skipped if Code Review already reviewed the commit) and fixes findings it judges valid.
4. Watches the PR for up to **7 days**: failing checks, conflicts, review comments. Exits when merged/closed.

- Won't commit secret-looking files or rule files (`CLAUDE.md`, `REVIEW.md`, `.claude/`, `.github/`): commit those yourself. In a **public repo** it commits nothing; commit by hand first.
- Args: `/ship high`, `/ship 41`, `/ship +my-lint-bot` (also read that bot; its comments are treated as claims to check against the code), `/ship stop`, `/ship terms` (read the terms before your first watch).
- Reads comments from you, people with write access and the Claude GitHub App by default.

## The watch (shared by `/ship` and `/steward`)

- Runs locally: closing the laptop stops it. Needs `gh auth login`, only watches PRs you opened, one watch per session (starting a new one ends the old one).
- Outside auto mode it stops at every permission prompt. Won't run in bypass-permissions mode. On Windows: no watch (PR + review only).
- Give it its **own checkout**: the branch stays checked out, so use a separate worktree for your next task.
- Won't start with a `PreToolUse` or `PermissionRequest` hook on Bash in the repo's `.claude/settings.json`. Claude explains why and still reviews.
- Burns model turns while you're away. Stay near the machine the first time to check usage.
- Small fixes it makes itself. Redesign/scope requests and unresolved security issues go to you. **At most 3 pushes per issue**, then it reports what it tried (same 3-round rule as `verification.md`).
- `/steward` = watch only, no review. Good fits: red checks, conflict loops. Bad fit: a design debate, which the author settles. Won't run on a PR already labeled Steward. Don't confuse it with the cloud PR Steward.

### Trust boundary

- The watch merges the base branch and runs your tests, so **anyone who can land on the base branch can run commands on your machine**. Only use it on repos where you trust every one of them.
- Constraints: told never to merge; unattended turns can't run merge or force-push `gh`/`git` commands; its commits skip `.github/`, `CODEOWNERS`, `CLAUDE.md`, `.claude/`, git hooks.
- Gaps: tests run under your credentials; typing a message mid-turn lifts the constraints for that turn; with auto-merge on, its fix can be what triggers the merge; its commits/pushes **bypass repo git hooks**, so put required checks in CI and branch rules.

## Turn repetition into repo files

Rule of thumb: a pattern must repeat on **≥2 PRs** before it becomes a rule. A person approves the PR that adds it. Delete stale rules.

| What repeats | File | Read by |
|---|---|---|
| Code convention | `CLAUDE.md` | Claude Code, local `/code-review`, Code Review, PR Steward |
| How PRs get reviewed | `REVIEW.md` (root) | Code Review, PR Steward. Not local `/code-review` |
| How to boot and exercise the app | `.claude/skills/verify/SKILL.md` (root or near the code) | Claude Code when verifying |
| How PRs here are looked after | `.claude/skills/steward/SKILL.md` | `/ship`, `/steward` (working dir), PR Steward (default branch) |

- `REVIEW.md` shape: what "Important" means here (wrong results, leaked data, blocks rollback; style ≤ Nit), "Always check" list (e.g. queries tenant-scoped, new routes have an integration test), "Keep it quiet" (≤5 Nits, skip generated/lockfiles, claims need file+line). Code Review doesn't read the PR's own `REVIEW.md`. Path excludes and nit limits only apply when the default branch is protected.
- `verify` skill: numbered boot → health-wait → sign-in → exercise → screenshot steps; end with "report the steps you ran and what you saw; don't report success without them". Run it several times and fix flakes, because people ignore verification they don't trust.
- `steward` skill: frontmatter `user-invocable: false` + `disable-model-invocation: true` keeps it out of the `/` menu and auto-selection. Content is house rules ("regenerate lockfile with `npm install`, don't hand-edit", "`e2e-nightly` is flaky, re-run once first", "run test+lint before pushing", "leave API design comments to the author"). It can't loosen the watch's restrictions, but anyone who can merge can edit it, so review changes to it like CI changes.

## Team rollout (needs admins)

1. Agree the budget first.
2. Protect the default branch: PR + approval on latest push; Claude GitHub App **not** on the bypass list.
3. Owner enables Code Review on one repo with a few volunteers for a limited time.
4. PR Steward in **Manual** mode: triggers on `@claude steward` from a write-access user or author opt-in; `@claude stop` stops it. It never approves/merges. It parses comments, so it can be fooled: trusted collaborators only, and check changes it made on untrusted users' comments.
5. Observe-mode approval policy (merging it enables Approvals, so clear it with an Owner).

## `.claude/approvals.yml` (read from default branch)

```yaml
version: 1
mode: observe
rules:
  - purpose: "A change takes two people."
    paths: ["**"]
    verdict: { claude: comments, seats: 2 }
    advisory: [claude/code_review]
  - purpose: "A change to the review rules takes two people."
    paths: ["**/.claude/**", "**/REVIEW.md", "**/CLAUDE.md", "**/CODEOWNERS", ".github/**"]
    nested: inherit
    verdict: { claude: comments, seats: 2 }
```

- `seats` = human approvals needed; the author can fill one. `claude: comments` = Claude doesn't approve. Several matching rules: strictest wins. Observe mode only reports what it would decide.
- **Keep the `advisory` line**: once a policy exists, Code Review only auto-runs on PRs matching a rule that names it. Drop it and auto reviews stop. Naming Code Review can start **billed** reviews even where Code Review is off.
- After the watch merges the base, the head is a merge commit with nobody in the author seat, so the author comments `@claude approve`.
- Override to let a passing review lower the bar (update `purpose` to match):
  `override: [{ if: "claude/code_review = pass", verdict: { claude: approves, seats: 1 } }]`.
  Risks: PR text can sway the review and so lower what that PR needs; bills on every push, even in observe mode. Tell the budget owner first.
- Custom classifiers: `.claude/classifiers/<name>/def.yml` on default branch, billed per run even in observe. Start with paths + Code Review result.

### Observe → enforce

Run observe for 1–2 weeks, then compare against merged PRs:

| Policy said | Reviewers | Do |
|---|---|---|
| Would approve | Approved, nothing to add | Keep |
| Would approve | Asked for changes | **Fix first**: add a needs-a-person path rule, or fix `REVIEW.md` |
| Needs two | Approved at a glance every time | Consider narrowing |
| Needs two | Had real questions | Keep |

- Claude's approvals are **real GitHub approvals**. A ruleset needing one approval can be satisfied by Claude alone, so read the policy and branch rules together. Auto-merge + author-fillable policies can merge PRs nobody touched: decide per path and write it down.
- Lock down in order: (1) always-human paths as rules with no `if`/override, `nested: inherit`, `seats: [{ count: 1, from: [humans, "!pr/authors"] }]` (auth, billing, `.github/`); (2) remove `mode: observe`, merge; (3) ~5 min later comment `@claude approvals rerun` on open PRs (can re-bill classifiers); (4) admin makes the Claude Approvals check **required** with the Claude app as source, since until then it's advisory.
- Keep existing tests, scanners and reviewers. The person who invoked the agent owns the change as if they'd typed it.

## Start this week

Today, `/code-review` your branch and note misses. On the next PR, `/ship` on a trusted repo and stay nearby; `/steward` an existing PR from a separate checkout. By Friday, commit (by hand) your most-repeated rule to `CLAUDE.md` / `REVIEW.md` / a skill and share it with the observe-mode policy.

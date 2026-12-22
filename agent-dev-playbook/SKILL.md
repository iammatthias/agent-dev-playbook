---
name: agent-dev-playbook
description: Anthropic's own best practices for building with Claude and Claude Code (claude.dev blog corpus, through Dec 2026). Use when writing or trimming CLAUDE.md, skills, system prompts or tool definitions; designing an agent harness or tools, or auditing one for stale structure (verification rituals, boosters, forced delegation, hidden budgets; `prompt-audit` / `harness-audit`); choosing model/effort or cutting cost; setting up prompt caching; planning long runs, subagents or dynamic workflows; building evals or hillclimbing; running a measure-and-optimize loop; load-testing or hardening a service for scale with a chaos loop; writing Claude Code mods; running Claude Code cloud sessions or routines; building scheduled agent automations; setting up AI code review, `REVIEW.md`, risk classifiers or risk-tiered approvals for agent-written PRs (outcome-based evals, daily outer loop); handing post-PR follow-up to `/ship` or `/steward` (PR watch, PR Steward, steward skill, `.claude/approvals.yml` / Claude Approvals observe→enforce); giving agents verification loops (E2E/property/differential tests, a `verify` skill, commit gates); setting up long unattended Claude Code sessions safely (auto mode and `autoMode` environment/allow/soft_deny/hard_deny, stale allow rules, `permissions.deny` rules, `/sandbox` config, Stop hooks that gate on `scripts/check.sh`, CODEOWNERS and branch protection, Projects coordinator/threads); running or sandboxing large multi-agent teams (shared-DB coordination, monitors); prompting Opus 5.6 (open-ended scored tasks, drawings/screenshots/computer use, capping its extra testing, second-round and fresh-subagent review); or migrating to / choosing between Haiku 5.5, Sonnet 5.5, Opus 5.5/5.6 and Fable 5.2.
---

# Agent dev playbook

A distilled corpus of the claude.dev engineering blog. Each reference file is one topic; read only the one(s) the task needs. `sources.md` lists the original posts with URLs and dates — cite or re-fetch them (append `.md` to any post URL for clean markdown) when a detail matters or may have changed.

## Pick a file

| Task / symptom | Read |
|---|---|
| Writing or slimming CLAUDE.md, system prompts, project instructions; old "rules" feel heavy | `references/context-engineering.md` |
| Creating, structuring, or debugging a skill (undertriggering, railroaded, bloated) | `references/skills.md` |
| Designing tools or a harness; deciding add vs. remove a tool; elicitation; search; harness anti-patterns to strip (rituals, per-step reviewers, boosters, mandatory delegation, undersized budgets) and audit commands | `references/tools-and-harness.md` |
| Cost spikes, cache misses, compaction, switching models/tools mid-session | `references/caching-and-cost.md` |
| Which model (Haiku/Sonnet/Opus/Fable), effort level, prices, mixing models, subagent models, Opus 5.6 strengths and API settings, Sonnet 5.5 / Haiku 5.5 migration breaking changes | `references/models-and-effort.md` |
| Long autonomous runs, when Claude should stop vs. continue, capping how much Opus 5.6 tests, follow-up / subagent-critique quality passes, reviewing results | `references/long-runs.md` |
| Parallel work, subagents, dynamic workflows, verification, triage, sorting | `references/workflows.md` |
| Dozens–1,000 agents on one goal: shared-DB coordination, task trees, sandboxing and real-time/offline monitoring | `references/multi-agent-teams.md` |
| Making something measurably faster/better; benchmarks, ratchets, guardrails; hardening a service for launch scale with a chaos / load-test loop on staging | `references/measure-and-climb.md` |
| Building an eval, validating a grader, hillclimbing without overfitting | `references/evals.md` |
| Specs, plans, reports, reviews, throwaway editors as HTML instead of Markdown | `references/html-outputs.md` |
| Writing a Claude Code mod (hooks/UI inside a session) | `references/mods.md` |
| Claude Code cloud sessions: `--cloud`, teleport, routines, auto-fix, environment setup, GitHub connection errors | `references/cloud-sessions.md` |
| Reviewing agent-written PRs, AI reviewer setup, `REVIEW.md`, risk-tiered approvals and risk classifiers, outcome-based review evals, daily outer loop, review-round caps | `references/code-review.md` |
| After opening a PR: `/ship`, `/steward`, the local watch and its trust boundary, steward skill, `.claude/approvals.yml` policies, Claude Ship team rollout | `references/shipping-prs.md` |
| Running sessions unattended for hours: auto mode + `autoMode` trust config, pruning allow rules, deny rules, `/sandbox` settings, Stop-hook check gate (exit 2), CODEOWNERS/branch rules, Projects coordinator/threads and what carries over | `references/unattended-setup.md` |
| Letting agents verify their own work: E2E / property / differential tests, a `verify` skill, commit gates (observe → enforce), grading reviewers, turning misses into rules | `references/verification.md` |
| Scheduled/background agent that reads sources and posts a digest (Managed Agents): bookmarks, memory, guardrails, spend caps | `references/agent-automations.md` |

## Core stance (applies everywhere)

- **Trust judgment over rules.** Claude 5-era models need far less instruction. Anthropic cut ~80% of Claude Code's system prompt with no eval loss. Prefer one line of intent ("match the surrounding code's comment density") over absolute rules that are wrong for some cases.
- **Progressive disclosure.** Keep always-loaded context small; put situational knowledge in files, skills, deferred tools, or subagents that load when needed.
- **Give it a way to check its work.** A runnable test/build/script reduces turns, catches one-layer fixes, and is cheaper than raising effort or changing models.
- **Measure before optimizing.** Anything with a number Claude can move becomes tractable. Validate the number tracks what users feel, then ratchet it in CI.
- **State the goal and constraints, not every step.** Name what "done" looks like and when to stop and ask.
- **Separate contexts fight the long-run failure modes** (stopping early, grading its own work favorably, losing constraints after compaction).

## Gotchas that bite most often

- Leftover "think carefully / step by step", "double-check your work", IMPORTANT/MUST boosters: delete them; the models already think and verify, and each costs ~10–25% more with no accuracy gain. Control depth with effort — asking in the prompt doesn't reliably work.
- A token budget or timeout Claude can see but that's too small makes it quit early; one it can't see stops work mid-task. Show real limits, sized to the task.
- Don't ask the model to print its internal reasoning in replies — that's a refusal category (`reasoning_extraction`). Use `thinking.display: "summarized"` / `"updates"` or ask for a short rationale instead.
- Anything that changes an earlier part of the request (tools, system prompt, model, MCP servers, fast-mode toggle, effort on Bedrock/Vertex/gateways) busts the prompt cache.
- Effort levels are recalibrated per model; never carry a level over from an older model — re-sweep.
- Opus 5.6 tests and re-checks more than 5.5 by default, so small tasks run long. Say how much checking you want (CLAUDE.md lines in `long-runs.md`) rather than lowering effort blindly.
- On Sonnet 5.5: responses can start with a `thinking` block — read content by type, never `content[0].text`.
- A Stop hook that exits 1 is treated as a broken hook, so Claude just finishes. Exit 2 (with output on stderr) sends it back to fix things.
- Specific old allow rules (`Bash(git push *)`) skip the auto-mode classifier and also match `--force`. Deny rules match command text only, and Project threads don't load repo deny rules or hooks, so CI and branch rules are the real backstop.
- A skill's `description` is a trigger spec read by the model, not a human summary.
- Benchmarks drawn only from cases today's model fails measure that model's weaknesses, not your task.

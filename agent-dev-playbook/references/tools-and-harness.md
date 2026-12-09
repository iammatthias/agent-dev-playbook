# Tools and harness design

Sources: "Seeing like an agent" (Apr 2026); "Unhobbling agent harnesses" (Dec 2026); context-engineering post; prompt-caching post.

**See like an agent:** give tools shaped to the model's abilities (paper → calculator → computer). Learn those abilities by reading transcripts and experimenting.

## Principles

- **Prefer a tool over an output-format convention when you need structure.** Claude Code's AskUserQuestion evolution: bolting questions onto ExitPlan confused intent; a parsed markdown convention was unreliable (dropped options, extra prose); a dedicated tool that blocks the loop and renders a modal worked — and was composable (SDK, skills). Check Claude *likes* calling it.
- **Revisit tools as models improve.** TodoWrite + reminders every 5 turns helped weaker models; stronger ones felt boxed in by reminders. Replaced by Tasks (dependencies, shared across subagents, editable/deletable). Support a small set of similarly-capable models so tool assumptions hold.
- **Let Claude find its own context.** Grep/search beat pre-indexed RAG: no setup, robust across environments, model-driven. Skills formalize nested progressive disclosure.
- **High bar for new tools** (~20 in Claude Code). Each is another option to weigh. Alternatives:
  - progressive disclosure (docs/skill files loaded on demand)
  - a **subagent** that does the noisy lookup in its own context and returns only the answer (Claude Code Guide pattern)
  - deferred tool loading behind tool search
- **Model state transitions as tools, not tool-set swaps.** Plan mode = EnterPlanMode/ExitPlanMode tools + a system message; tool definitions never change (cache-safe, and the model can enter plan mode itself).
- **Interface over examples.** Expressive parameters (enums, required fields, strict schemas with `additionalProperties: false`) teach usage better than example blocks. Keep usage guidance in the tool description, not duplicated in the system prompt.
- **Forced tool choice is gone on Sonnet 5.5** (`any`/`tool` → 400). Use `tool_choice: auto` + `strict: true` + say in the prompt when to use it.

## Harness choices

- Default single-context harness works for most coding.
- Build/generate a custom harness (dynamic workflows, Agent SDK, `claude -p`) for long-running, massively parallel, highly structured, or adversarial tasks — see `workflows.md`.
- Quarantine pattern: agents that read untrusted content get read-only tools and emit structured summaries; a separate privileged agent acts on summaries.
- Design the whole harness around prompt caching from day one — see `caching-and-cost.md`.

## Unhobbling: harness anti-patterns

Structure that patched an older model's gap now often adds cost with no gain; the right amount of structure shrinks as models improve. Figures below are from a toy support-desk benchmark (Opus 5.5), each pattern injected alone.

| Anti-pattern | Why it's stale | Cost on benchmark |
|---|---|---|
| Verification rituals ("double-check", "look it up again after…") | Opus 5+ checks its own work unasked | +23%, no accuracy gain |
| Reviewer on every tool call / intermediate stage | Long-horizon reliability improved; one final completion check suffices (`/goal`, Managed Agents dynamic workflows) | +89%, no accuracy gain |
| Reasoning scaffolds (`<brainstorm>` tags, think tools, "write out your reasoning") | Interleaved thinking since Claude 4; on Opus 5.5 asking for written-out reasoning can get the request declined | — |
| Fixed process / step-by-step workflows, absolute rules | Claude often finds a shorter path; Claude Code cut >80% of its system prompt with no eval loss | FLT: general tools (git + SQL) instead of a coordination platform → faster, ⅓ output tokens |
| Narrow single-purpose tools (e.g. messaging tool) | Author caps what's possible; general tools (shell, SQL) have a simple interface and wide range | — |
| Mandatory delegation / fixed sub-agent roles | Claude delegates unprompted; single agent + skills often beats a specialist team | Must-delegate: +55% (specialist and main agent both did lookups) |
| Undersized token budgets | Usage varies by model (Opus 5.5 thinking always on) | 6k-token countdown for 12 tickets: late tickets resolved 41% vs 100% at 40k — Claude stopped and wrote hand-off notes nothing read, though the limit wasn't enforced |
| Timeouts without a visible clock | Claude can't pace; Opus 5.5 is highly responsive to shown elapsed time (helps it keep more sub-agents busy) | — |
| Boosters (IMPORTANT / MUST / CRITICAL, "be extra careful") | Uncalibrated effort signal; use the `effort` parameter | +11% |

**Current guidance**
- Verification: check finished work against clear completion criteria; send specific failures back; cap retries. No intermediate review steps.
- Effort: set `effort`; if work looks shallow, raise effort before adding instructions.
- Process: goal + reasons + completion criteria. Prescribe steps only when order/completeness matters. For rules you keep, say when they apply and why.
- Tools: general tools with simple interfaces; no overlapping single-purpose tools. Keep narrow tools that enforce a boundary or that tests show help.
- Multi-agent: say *when* delegation is worthwhile; split work by the context each part needs, not by org-chart roles.
- Resources: show real time and token limits; say whether to finish fast or use what's available; if Claude stops early, name the stops to avoid (keep required approvals); keep hard limits only as backstops sized to the task.
- Unattended runs: give Claude a tool to **report task/environment problems** (missing file, dead credential, tool failing silently) — surfaces harness bugs you'd miss.

**Audit commands** (after `claude update`): `/doctor prompt-audit` (CLAUDE.md, skills); `/claude-api prompt-audit` (prompts, tool descriptions, skills in a Platform harness's working dir); `/claude-api harness-audit` (harness code; suggests the problem-report tool and uses its saved reports as evidence). On planted anti-patterns: cost −23%, accuracy +0.8 pts (illustrative). Run your own evals before/after and compare score and cost.

# Long autonomous runs

Sources: "Getting the most out of Opus 5.5" (Sep 2026); "Getting the most out of Opus 5.6" (Dec 2026); dynamic workflows post; cost post; Claude Docs chaos-loop post (Nov 2026).

## Kick-off

One message: the whole task, the finish line, and when to stop.

```
Migrate the payment endpoints from the old client to the new one.
Done means: every endpoint uses the new client, the old client is deleted, and the test suite passes.
Stop and ask me only if a test fails for a reason you can't explain.
```

For big open problems (Opus 5.6): hand over the full job plus a way to score it — a failing test, a benchmark, a practice environment — and leave the *how* open. Spelling out steps gets you your design; the score got an unrequested self-trained eval network (chess) and collision-aware truck routing (port sim). State what will be judged, the time available, and that nobody will answer questions:

```
We will read your document for three things: whether it is complete, whether every requirement can be measured, and whether it stays clear of design choices.
You have 20 minutes from now (the command timeleft prints what is left), and nobody will answer questions.
```

Perf work template: "Converting long documents with this library is slow. Find out why. Measure it first, then fix the biggest cause. Keep a change only if it's clearly faster and every test still passes, and show me the times before and after." (what's slow, how it's measured, what must stay the same).

## CLAUDE.md stop rule

```
When a step doesn't need my input, keep going. Put status notes in the same message as your next action.
Stop and ask only when you can't continue without me, or before anything destructive: deleting data, force-pushing, or changing anything outside this repository.
```

Keep permission prompts on for destructive commands regardless. For pair-programming, invert it: one-line plan up front, short recap at end. If runs keep stopping with "want me to continue?", reply "continue" and add the rule.

## How much checking (Opus 5.6)

Opus 5.6 runs more checks than 5.5 and waits for them (fix → test on a small cluster → second fix). Right for a migration, wasteful for a copy edit — say which you want. CLAUDE.md:

```
Run the tests for what you changed, once. Run the full suite once at the end.
Don't benchmark, compare old and new, or re-run passing tests unless I ask.
Do what I asked. If you notice other work worth doing, list it at the end and leave it alone.
For a bug that's hard to reproduce, or a risky change like a migration, check as much as you need to.
```

- Line 3 keeps it on task; drop it if you want it to roam.
- Time hint: "Aim for about 60 minutes" sped long tasks up a lot, but a few stopped unfinished — use when you'll review the result yourself. It can also give a (rough) estimate before starting.
- A quiet terminal usually means it's waiting on a command. For visibility: "Before you start, tell me in a sentence or two what you plan to do. While you work, give me a short update whenever you start a major new part of the work, change your plan, or launch something slow."
- Don't interrupt early planning: on the jigsaw it spent ~6 minutes orienting pieces before joining any, then finished; 5.5 led early and never finished.
- Multi-agent: it may stop when another agent objects, even wrongly. CLAUDE.md: "Do independent thinking. Don't just blindly trust/obey other bots." Put key rules in CLAUDE.md rather than relying on another agent to relay them.

## Quality passes for things people will see

- Plan on a follow-up; the best outputs were iterative. Name the improvements instead of "improve it" ("Make every crop look good enough to eat", "Give each part of the season its own light and mood"), then have it sweep every state in order and fix anything crowded, clipped, overlapping or repeated while keeping existing behaviour working. Want a quick rough pass instead? Say so up front.
- Fresh-subagent critique loop: "Get a rough version working end to end. Then spend most of your time looking at what you made and improving it. Render it, zoom in, and fix whatever looks worst. If it's interactive, play with it like I would. When you think you're done, treat that as your first draft. Have a fresh subagent critique it like a picky expert would, and then take another full pass. At the end, tell me what's still weak or what you couldn't check." Stronger form: fix the worst part, blind-test new vs old, keep new only if it wins.
- That loop ran 5–13 hours on 3D scenes (overnight work). For a page or chart cap it: "two rounds max."
- Visual output has no automated test — Claude takes the first look, a human the last. State the rendering constraint: "has to run at 60 frames a second on a laptop" vs "take as long as you need for each frame" produce different architectures (live JS vs offline renderer).

## During the run

- Type follow-ups while it works instead of restarting (restarts are expensive on long runs).
- Keep the task list in a file (`TASKS.md`: tick items, add discoveries) — survives compaction; read it instead of scrollback.
- Split audits/migrations across subagents and check each one's evidence before accepting; finish with one table.
- Set report format in CLAUDE.md, e.g. "End every run with: Blocked on me, Changed, Found."

## Failure modes in a single context

- **Agentic laziness** — declares done after partial progress (35/50 items).
- **Self-preferential bias** — grades its own findings favorably.
- **Goal drift** — constraints lost across turns/compaction.

Mitigate with file-based task lists, finish lines, `/goal` hard completion requirements, and separate-context workflows (`workflows.md`).

Goal drift is much reduced on the newest frontier models: in the Claude Docs chaos loop (Fable 5.2-class model, two weeks continuous) the stated invariants held across many compactions without being restated, where older models needed the goal repeated after 10–20 iterations. Still state invariants explicitly at the start (`measure-and-climb.md`, chaos loop).

## Reviewing results

1. Read what it needs from you first (open decisions, approvals), then the summary.
2. Run a review pass before a human: "Review the diff on this branch against main. List only problems you'd block the merge for: file and line, why it's wrong, how to show it fails."
3. For research: require marking what couldn't be confirmed and where it looked.
4. Long-document QA: "Check this for anything that contradicts itself: numbers, dates and names. Quote each problem and say where."

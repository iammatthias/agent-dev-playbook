# Setting up unattended sessions (permissions, sandbox, hooks, CI)

Source: "Rethinking Claude Code best practices" (Dec 2026). Cloud mechanics in `cloud-sessions.md`, test choice and `verify` skill in `verification.md`, reviewers in `code-review.md` / `shipping-prs.md`.

Stance: best practice moved from the prompt to the setup. Each job you used to do in the loop has to be done by something else:

| You used to | Now done by |
|---|---|
| Steer | The model (trim CLAUDE.md) |
| Approve | Auto mode |
| Say no | Deny rules + the environment (sandbox / cloud VM) |
| Check | Tests, Stop hook, CI, a fresh reviewer |
| Start sessions | You, or a coordinator session (Projects) |

Rule of thumb for what needs a deterministic rule: **if Claude gets it wrong once, can you take it back?** Wrong code → leave it to the model. Lost uncommitted work, a secret read into the transcript, a publish/deploy/merge → deny rule, hook or CI check. A "never/always" in CLAUDE.md is still the model's call, and a "don't push yet" in chat can be lost to compaction.

## Steering: trim instructions

- Opus 5.5-era models over-apply boosters: `IMPORTANT: always use the auth helper` gets the helper used in billing/search/settings. Keep the rule, write it as a plain sentence, and say *why* ("in API routes, because it refreshes expired tokens"), which also tells it where the rule doesn't apply.
- Remove: folder-structure tours, "think hard / be thorough" (use effort), all-caps MUST, step-by-step procedures (put real procedures like a release in a skill), fixes for an old model's mistakes, anything a linter/hook enforces.
- Keep: what Claude can't see from the code (e.g. an unreferenced service still on the legacy source) and the exact test command.
- Run `/doctor prompt-audit` on every model change. `/context` shows what CLAUDE.md costs.
- Have Claude list every never/always/must line across CLAUDE.md, rules, skills and subagents and sort it into deny rule / hook / CI check / needs judgment. Keep one plain sentence in CLAUDE.md even when it's enforced, because auto mode and Project threads read it. A deny rule applies all the time, so don't use one for a rule that belongs to a single skill.

## Approving: auto mode

- Default permission mode since Aug 2026. A separate classifier model reviews most things beyond reading or editing files in the project: it lets tests and installs from the lockfile through, and blocks force-push or `git reset --hard` you didn't ask for. After 3 blocks in a row (20 total) it asks you.
- Study: 1,053 testers with one planted dangerous command. About 14% of people caught it and auto mode blocked 89%. That measures catch rate, not how often such commands come up. It lowers risk without removing it, so review prod-infra changes yourself.
- `claude -p` needs `--permission-mode auto` explicitly. Shift+Tab switches mode.
- **Old allow rules bypass the classifier.** Auto mode ignores very broad ones (`Bash(*)`, `Bash(python*)`), but specific ones still apply: `Bash(git push *)` also matches `git push --force`. Prune them with `/permissions` and in `.claude/settings.local.json`, or set `autoMode.classifyAllShell: true` so every shell command is classified anyway.
- Trust config goes in `~/.claude/settings.json` (it isn't read from the repo and doesn't travel to the cloud). Write it in plain English. Keep `"$defaults"` in each list, or your list replaces the built-ins:

```json
{ "autoMode": {
  "environment": ["$defaults", "Source control: the acme org on GitHub and every repo under it"],
  "allow":       ["$defaults", "Deploying acme/web to staging is fine, it resets nightly"],
  "soft_deny":   ["$defaults", "Deploying acme/web to production needs an explicit request"],
  "hard_deny":   ["$defaults", "Never send our code to third-party review services"] } }
```

  By default it trusts only the cwd and that repo's remotes. `soft_deny` blocks unless explicitly asked, and `hard_deny` blocks even when asked.
- Commands: `/auto-mode-setup` drafts the config (read it, since it applies to all repos), `claude auto-mode defaults` prints the built-ins, `claude auto-mode critique` flags ambiguous or redundant rules. **Recently blocked** in `/permissions` lets Claude retry a call.
- Auto mode can push to the default branch. To gate it, put `Bash(git push *)` in `permissions.ask` in your *own* settings, never the repo's, or cloud sessions will sit waiting.
- It only reviews Claude's actions, so it doesn't make an untrusted repo or package safe.

## Saying no: deny rules

- Deny rules are checked before the classifier, so a matching call never reaches it. Put them in the repo's `.claude/settings.json` so the team shares them. Start Claude from the repo root: the file is only read from the launch folder.

```json
{ "permissions": { "deny": [
  "Read(/.env)", "Read(/.env.local)",
  "Bash(git * --hard*)", "Bash(git checkout -- *)", "Bash(git stash drop *)",
  "Bash(git clean *)", "Bash(git restore *)",
  "Bash(gh pr merge *)", "Bash(gh api *merge*)" ] } }
```

- Find secrets with `git ls-files --others --ignored --exclude-standard --directory`. Add `Bash(npm publish *)`-style rules for anything that publishes, deploys or deletes. Put `Read(~/.ssh/**)` and `Read(~/.aws/**)` in your own settings. Check that the rules show in `/permissions` in a fresh session before you commit.
- Gotchas:
  - Bash rules match command text only. `Bash(git checkout -- *)` doesn't catch `git checkout .` or `sh -c '…'`, which fall through to the classifier.
  - A Read rule also covers `cat`/`head`/`sed` naming the file, but not `grep -r`, scripts, `cat .env*` or `source .env`.
  - `Read(/.env)` covers the root only. Use `Read(.env)` to cover every folder, and `.env.production` needs its own line.
  - A mod can approve calls and in some setups beats a deny rule.
  - `/rewind` doesn't undo files changed only by a shell command.
- Protect the judges: `Edit(/tests/acceptance/**)` after you've reviewed and committed acceptance tests, plus `Edit(/.claude/hooks/**)`, `Edit(/.claude/settings*.json)`, `Edit(/scripts/check.sh)`. When adding them through Claude, make the deny edit last and in one go, since it immediately blocks Claude's own edits.

## Saying no: the sandbox (local)

Permissions only decide whether a call runs. `npm test` can run a compromised dependency that reads `.env` and POSTs it somewhere. `/sandbox` makes the OS enforce file and network limits on every Bash command and its children:

| Dependency tries to | No sandbox | Sandbox |
|---|---|---|
| Open `.env` | works | blocked by your deny rule (enforced at the OS level) |
| Write outside project | works | blocked except a temp dir |
| Reach a server | works | blocked unless the host is allowed |
| Read SSH keys | works | blocked by default (not yet in some desktop/older builds; keep `Read(~/.ssh/**)`) |
| Read exported shell tokens | works | still works until listed in `credentials.envVars` |

```json
{ "sandbox": { "enabled": true, "autoAllowBashIfSandboxed": false,
  "allowUnsandboxedCommands": false, "failIfUnavailable": true,
  "credentials": { "envVars": [{ "name": "YOUR_TOKEN_NAME", "mode": "deny" }] } } }
```

- `autoAllowBashIfSandboxed: false` keeps rules + classifier in play. `allowUnsandboxedCommands: false` is strict mode (no retry outside the sandbox). `failIfUnavailable` refuses to start without the sandbox.
- It isn't a security boundary: commands can still read most of the machine, and in auto mode they can reach any host you or the classifier allowed. Only Bash and its children are covered. Read/Edit, WebFetch, MCP servers and hooks run outside it.
- Linux/WSL2 needs `bubblewrap` + `socat`. Native Windows has no sandbox.
- SSH git breaks inside. Push yourself or use a repo-scoped HTTPS token. Give tests a fake-values env file.
- `sandbox.network.allowedDomains` for hosts you always need. `sandbox.network.strictAllowlist: true` stops the classifier from approving others. Don't put the test runner or broad patterns (`"docker *"`) in `excludedCommands`. DB-heavy tests are easier in the cloud.
- A cloned repo's `.claude/settings.json` can loosen or disable the sandbox. Read it before starting Claude there.
- Smoke test: `claude --settings '{"sandbox":{"enabled":true,"allowUnsandboxedCommands":false}}'`, then ask it to `touch ../hello.txt`, which should fail.

## Cloud: what leaves the machine

The VM is disposable. What leaves it isn't: pushes and connector messages. Scope keys minimally (Claude can use a key for anything it allows), protect the default branch (GitHub sees the push as you), and for private code uncheck **Allow package managers** and list only the domains you need, since anyone can upload to some default-list hosts. `~/.claude/settings.json` (your `autoMode` trust) doesn't travel, so name out-of-repo targets in the prompt ("push this to acme/deploy").

What carries over:

| | Local | Cloud session, one repo | Project thread (cloud) |
|---|---|---|---|
| Root CLAUDE.md | yes | yes | yes |
| Auto mode | default | usually; check the dropdown | default |
| Repo deny rules + hooks | yes | yes (only single-repo sessions; not the built-in GitHub tools) | **no** |
| Repo skills | yes | yes | usually |
| CI on the PR | yes | yes | yes |

So CI and branch rules are what actually stop a bad merge.

## Checking: Stop hook

Prompted checks (and `/goal`) can be skipped or lost to compaction. A `Stop` hook in the repo's `.claude/settings.json` runs whenever Claude tries to finish:

```json
{ "hooks": { "Stop": [{ "hooks": [{ "type": "command", "command": "bash",
  "args": ["${CLAUDE_PROJECT_DIR}/.claude/hooks/on-stop.sh"] }] }] } }
```

| Exit | Effect |
|---|---|
| 0 | check passed, Claude stops |
| 2 | check failed: Claude reads stderr and keeps working |
| 1 / other | treated as a **broken hook**: error notice, Claude finishes anyway |

Test runners exit 1, so convert: `npm test >&2 || { echo "Tests failed"; exit 2; }`. A fuller `on-stop.sh`:

```bash
[ "$CLAUDE_CODE_REMOTE" = "true" ] || exit 0        # hooks run outside the sandbox: only gate in cloud
cd "$CLAUDE_PROJECT_DIR" || exit 2
if bash scripts/check.sh > /tmp/check.log 2>&1 < /dev/null; then rm -f /tmp/check.tries; exit 0; fi
echo try >> /tmp/check.tries
if [ "$(wc -l < /tmp/check.tries)" -gt 3 ]; then     # give up after 3 tries so a hopeless check can't spin forever
  rm -f /tmp/check.tries; echo '{"systemMessage": "scripts/check.sh is still failing after three tries"}'; exit 0; fi
echo "scripts/check.sh failed:" >&2; tail -n 80 /tmp/check.log | tail -c 8000 >&2
echo "If a check is wrong or you can't reach something, don't work around it. Say what's blocking you." >&2
echo "Checks failed"; exit 2
```

- Keep the final stdout `echo`. Empty stdout plus "no such file" on stderr reads as a missing script.
- Hooks are cancelled at 10 min (then Claude can stop). Add `timeout` (seconds) next to `args`, or move slow checks to CI. Keep `scripts/check.sh` fast (e.g. under 2 min), runnable on Ubuntu from a fresh clone, starting its own services (Postgres isn't running at session start), and ending with a list of failures.
- The 3-try give-up means failing code can slip past the hook, so CI must run the checks again.
- Debug with `/hooks` and `claude --debug`. Break a test on purpose the first time to watch Claude get sent back.
- Done-criteria prompt: "You're done when scripts/check.sh passes… solve the real problem, not just the cases they cover… if blocked, push what you have and say what's blocking… open a PR with tests run + output, decisions, risk, revert plan. Leave the merge to me."

## CI and branch protection

- CI runs `scripts/check.sh` plus the slow checks on every PR. Don't put the job behind a condition (a skipped job counts as passed) and give it no deploy secrets. Require it **by name, pinned to GitHub Actions**, because anyone with write access can set a status.
- CODEOWNERS for everything that decides what passes: `.github/`, `.claude/`, `scripts/check.sh`, `tests/acceptance/`, `package.json`, `tsconfig.json`, `REVIEW.md`, any approvals policy file, and risky paths (so the author can't pick the tier). It only blocks once branch rules require code-owner review.
- Default branch rules: PR required, CI job, code-owner review (skip if solo and merges don't auto-deploy), resolved conversations (a Claude review doesn't block by itself), up-to-date branch, dismiss approvals on new commits, enforced for admins, nobody on the bypass list. Same for every branch that deploys. Private repos need a paid GitHub plan.
- CI runs on every push with repo secrets: move deploy keys into a GitHub environment that only the default branch can use.
- Cloud sessions don't carry your local sandbox, so `git diff` the acceptance-test folder against the reviewed commit before merging.
- Auto-fix (per PR, or `/autofix-pr`) replies as your GitHub account. Skip it on repos where a comment can trigger a deploy.

## Orchestrating

- Projects (beta): a **coordinator** session splits work and starts one cloud **thread** per task. Each thread watches its own PR and reports back, and the coordinator handles context. Without Projects, run `claude --cloud` once per task.
- Threads start from the default branch, so merge `check.sh` and `verify` first. Repo deny rules and hooks don't apply, so pick a project environment with only secrets and hosts every thread may use. Auto-fix is on by default. Threads can use every connector on your account.
- Project instructions = what done means ("check.sh passes, followed verify skill, include output"), which files are off limits and why, what to ask before (deploys, messages), "open a PR when done". It's still a prompt, not enforcement.
- Task prompts become short: goal + why + done check + scope exclusions ("leave mobile routes alone, remember that for later threads").
- To stay in control: "Propose the threads and wait for my go-ahead. Max 3 at a time, never two on the same files. Send back any thread that reports without check output." There's no thread-count setting, so the cap is only a request. Threads default to Opus, which burns through plan limits fast. The coordinator and threads can use different models.
- Run a thread on your own machine if you need local rules and hooks to apply. Scheduled tasks (`/schedule`) and Claude Tag (Slack) can start the first session.

## Bootstrap order

1. `/doctor prompt-audit`, then turn hard rules into enforcement. 2. Prune allow rules, `/auto-mode-setup`. 3. Deny rules (last edit). 4. Sandbox in your own settings. 5. Cloud environment (Limited network, setup script under 5 min, test env vars, real keys only as network secrets). 6. Acceptance tests you review first + `verify` skill + `scripts/check.sh`. 7. Stop hook + Edit-deny on the judges. 8. CI + CODEOWNERS + branch rules. 9. Claude reviewer + `REVIEW.md` (≤5 nits). 10. Projects instructions. Then watch where sessions still get stuck, and hand that over next.

# Claude Code Setup — build spec

**This file is meant to be handed to Claude Code.** Open Claude Code in a terminal and say
something like:

> Read `SETUP.md` and help me set up items 1, 2, 3, and 7. Ask me anything you need, then do
> the work and verify each one.

It's a menu. Nothing here is all-or-nothing — pick items by number. Each item has a **What/Why**,
concrete **Steps** (copy-pasteable), and a **Done check** so the agent can confirm it worked.

## Notes for the implementing agent
- **Confirm the environment first:** OS (macOS vs Linux), shell, whether `git`, `gh`, and
  `node` are installed. Steps default to **macOS**; Linux differences are called out.
- **Don't invent secrets or business specifics.** Where an item references "your CRM" or
  "your accounts," ask the user what applies.
- **Verify, don't assume.** After each item, actually run the Done check and report the result.
- Global Claude Code config lives in `~/.claude/` — `CLAUDE.md`, `settings.json`, `skills/`,
  `hooks/`. Per-project config lives in a repo's `./.claude/` and `./CLAUDE.md`.
- To edit `settings.json` safely, prefer the built-in **`update-config`** skill (it knows the
  schema) over hand-editing.

## Menu

| # | Item | Effort |
|---|------|--------|
| 1 | A rulebook Claude reads every time (`CLAUDE.md`) | Quick win |
| 2 | "Say what done looks like, then prove it" rules | Quick win |
| 3 | Version-controlled config folder | Project |
| 4 | Match effort to stakes (build tiers) | Quick win |
| 5 | A memory that survives between sessions | Project |
| 6 | Back up + tidy the memory | Project |
| 7 | Ready-made plugins | Quick win |
| 8 | Built-in skills worth using | Quick win |
| 9 | Write your own custom skill | Project |
| 10 | Connect Claude to your apps (MCP) | Quick win |
| 11 | Let Claude drive your real Chrome | Project |
| 12 | Two-computer always-on setup | Bigger build |
| 13 | Reach the always-on machine anywhere (Tailscale) | Project |
| 14 | Sync files between machines (Syncthing) | Project |
| 15 | Scheduled jobs (launchd / cron) | Project |
| 16 | A watchdog so nothing fails silently | Bigger build |
| 17 | Run programs + timers in Google Cloud | Bigger build |
| 18 | Google Cloud login the right way | Project |
| 19 | Automatic safety-check hooks | Project |
| 20 | One safe home for secrets | Project |
| 21 | How jobs reach you (notifications) | Quick win |

---

## 1 — A rulebook Claude reads every time  · Quick win
**What/Why:** `~/.claude/CLAUDE.md` is loaded into every session. It's the single highest-leverage
thing — it stops you re-explaining your preferences every time.

**Steps:**
1. Create `~/.claude/CLAUDE.md`.
2. Seed it with the user's actual preferences. Ask them, or start from this skeleton:
   ```markdown
   # Operating rules

   ## Autonomy
   - Operate with high autonomy. Do the work; don't hand it back for me to finish.
   - Ask clarifying questions only when a wrong guess wastes real time or money.

   ## Style
   - Bullets over walls of text. Lead with the recommendation.
   - Be concise.

   ## My stack
   - (list the tools/services you use so Claude knows the context)
   ```
3. Grow it whenever the user says "you should always…".

**Done check:** `test -f ~/.claude/CLAUDE.md` and start a new session — the rules should be in context.

---

## 2 — "Say what done looks like, then prove it"  · Quick win
**What/Why:** Two behaviors that catch the most common AI failure — confidently claiming something
works when it doesn't. They live as rules in `CLAUDE.md`.

**Steps:** append to `~/.claude/CLAUDE.md`:
```markdown
## Before building
- Write a short, testable "done" checklist first (e.g. "endpoint returns 200 with field X").
  Treat that checklist as what gets graded.

## Before saying "done"
- Verify like a skeptic trying to prove it's broken: actually run it / open it / hit the endpoint
  and read the output. Never declare success on assumption. If a step was skipped or failed, say so.
```

**Done check:** ask Claude to build something trivial and confirm it runs a real check before
reporting done.

---

## 3 — Version-controlled config folder  · Project
**What/Why:** Put your rulebook, hooks, and custom skills in one git repo so a new machine is a
quick restore and nothing is ever lost.

**Steps:**
1. `mkdir -p ~/Code/claude-config && cd ~/Code/claude-config && git init`
2. Move the canonical files into the repo, then symlink them back so Claude Code loads them from
   `~/.claude/` while edits flow into the repo:
   ```bash
   mv ~/.claude/CLAUDE.md ~/Code/claude-config/CLAUDE.md
   ln -s ~/Code/claude-config/CLAUDE.md ~/CLAUDE.md          # or ~/.claude/CLAUDE.md
   mkdir -p ~/Code/claude-config/claude-hooks
   # (when you have hooks) mv ~/.claude/hooks/* ~/Code/claude-config/claude-hooks/ ; ln -s ~/Code/claude-config/claude-hooks ~/.claude/hooks
   ```
3. **`settings.json` is a snapshot copy, NOT a symlink** — the Claude Code harness rewrites it at
   runtime and would clobber a symlink:
   ```bash
   cp ~/.claude/settings.json ~/Code/claude-config/settings.json
   ```
   Re-copy it after meaningful changes.
4. Write a `restore.sh` that re-creates the symlinks on a fresh machine, then push to GitHub
   (`gh repo create claude-config --private --source=. --push`).

**Done check:** `ls -l ~/CLAUDE.md` shows a symlink into the repo; `git -C ~/Code/claude-config status` is clean after commit.

---

## 4 — Match effort to stakes (build tiers)  · Quick win
**What/Why:** A short rule so throwaway scripts stay light and money/customer code gets real rigor.

**Steps:** add to `CLAUDE.md`:
```markdown
## Build tiers
- Tier 1 (throwaway/internal): goal contract + one health signal. No CI/PRDs.
- Tier 2 (money/customer/data): + real tests on the risky path + a trial run before prod.
- Tier 3 (sellable/critical): full ceremony — reviews, docs, staging.
Pick by judgment; never over-build a small script or under-build something that matters.
```
**Done check:** the rule is in `CLAUDE.md`.

---

## 5 — A memory that survives between sessions  · Project
**What/Why:** A folder of one-fact-per-file notes so Claude carries context across sessions
without stuffing everything into the prompt. Split into layers so it stays fast.

**Steps:**
1. `mkdir -p ~/.claude/memory` (or keep it in a synced folder — see item 14).
2. Create `~/.claude/memory/MEMORY.md` = the **always-loaded hot core**: the user's profile + the
   handful of rules that matter every time. Keep it short (a few dozen lines).
3. Create `RECALL.md` = the **catalog** of everything else (not loaded by default; grepped on
   demand). Create `ARCHIVE.md` for done/outdated notes.
4. Topic files hold detail, one concern each, with frontmatter:
   ```markdown
   ---
   name: short-kebab-slug
   description: one line — used to decide relevance during recall
   metadata: { type: user | feedback | project | reference }
   ---
   The fact. For feedback/project, add **Why:** and **How to apply:** lines.
   ```
5. Add a rule to `CLAUDE.md`:
   ```markdown
   ## Memory
   - Persistent notes live in ~/.claude/memory/. MEMORY.md is always loaded; everything else is
     indexed in RECALL.md and retrieved on demand.
   - Before assuming a memory doesn't exist, grep the memory folder.
   - Keep MEMORY.md small — task-specific facts go in a topic file + a RECALL.md index line.
   ```

**Done check:** `MEMORY.md` exists and is referenced by `CLAUDE.md`; ask Claude to "remember" a
fact and confirm a topic file + index line appear.

---

## 6 — Back up + tidy the memory  · Project
**What/Why:** Nightly off-machine backup + a warning when the hot core bloats.

**Steps:**
1. Put the memory folder under git (a mirror repo works — see item 15 for scheduling).
2. A nightly job: `git -C <memory-repo> add -A && git commit -m "snapshot" && git push` (skip if no changes).
3. Optional lint: warn if `MEMORY.md` exceeds ~90 lines / 12 KB (task junk leaking into the always-on layer).

**Done check:** run the backup once by hand and confirm a commit lands on the remote.

---

## 7 — Ready-made plugins  · Quick win
**What/Why:** One-click abilities from the plugin marketplace.

**Steps:**
1. In Claude Code, run `/plugin` to browse and enable.
2. To add a third-party marketplace: `/plugin marketplace add <owner/repo>`, then install from it.
3. Worth grabbing: **telegram** (message Claude from your phone), **frontend-design** (better UI
   generation), **last30days** (research recent online discussion).

**Done check:** `/plugin` shows the plugin enabled; the plugin's slash command / skill appears.

---

## 8 — Built-in skills worth using  · Quick win
**What/Why:** Capabilities that ship with Claude Code that people miss.

**Steps:** type `/` to list skills. Try: **deep-research** (cited multi-source report),
**code-review** and **verify** (double-check + end-to-end test a change), **dataviz** (clean
charts), **schedule** / **loop** (recurring or self-paced runs).

**Done check:** run `/deep-research` on a real question and get a cited report.

---

## 9 — Write your own custom skill  · Project
**What/Why:** The real payoff — teach Claude the tools you use daily so you stop re-explaining them.

**Steps:**
1. `mkdir -p ~/.claude/skills/<name>`
2. Create `~/.claude/skills/<name>/SKILL.md`:
   ```markdown
   ---
   name: <name>
   description: <what it does + WHEN to use it — this is how Claude decides to load it>
   ---
   # <Name>
   Use this when <trigger>.
   ## Steps
   1. ...
   ## Gotchas
   - ...
   ```
3. Add any helper scripts alongside it; reference them from `SKILL.md`.
4. Iterate: every time you correct how the skill behaves, fold the fix into `SKILL.md`.

**Done check:** trigger the skill by describing its use case and confirm Claude loads and follows it.

---

## 10 — Connect Claude to your apps (MCP)  · Quick win
**What/Why:** Live tools into real services (email, calendar, files, databases) so Claude acts
directly instead of you pasting exports.

**Steps:**
1. From the Claude app: enable connectors/integrations for the services you use.
2. From the CLI: `claude mcp add <name> -- <command…>` for a local/stdio server, or
   `claude mcp add --transport http <name> <url>` for a remote one. `claude mcp list` to check.
3. Gate anything that **writes** behind a permission prompt at first (start read-only).

**Done check:** `claude mcp list` shows the server connected; a read call returns real data.

---

## 11 — Let Claude drive your real Chrome  · Project
**What/Why:** Control the browser you're already logged into — click, read, screenshot, use
authenticated sites. The escape hatch for "there's no API for this."

**Steps:**
1. Install **browser-harness**: https://github.com/browser-use/browser-harness (see its
   `install.md`). It attaches to Chrome's remote-debugging endpoint.
2. Enable Chrome remote debugging when prompted (`chrome://inspect/#remote-debugging` → allow).
3. Core loop: `capture_screenshot()` → read → `click_at_xy(x, y)` → screenshot again. First
   navigation uses `new_window(url)` (opens a background window, doesn't steal focus).

**Done check:** run a script that opens a page and returns `page_info()` / a screenshot.

---

## 12 — Two-computer always-on setup  · Bigger build · needs a spare computer
**What/Why:** A second machine that never sleeps runs all scheduled work, so your laptop stays a
laptop. Everything in items 13–16 builds on this.

**Steps:**
1. Repurpose a spare computer. macOS: lid closed + on power; disable sleep on AC:
   `sudo pmset -c sleep 0 disablesleep 1`. (A cheap always-on Linux VM works too — you just lose
   the "already-logged-in browser" trick.)
2. Rule: the always-on host **owns** scheduled/long-running jobs; the laptop is interactive only.
   Don't run the same job on both.

**Done check:** close the lid, confirm the machine stays reachable (see item 13) and doesn't sleep.

---

## 13 — Reach the always-on machine anywhere (Tailscale)  · Project · needs a spare computer
**Steps:**
1. Install Tailscale on both machines; `tailscale up` and sign in to the same account.
2. Enable Tailscale SSH so you can `ssh <user>@<host>` from anywhere with no password/port-forwarding.

**Done check:** from the laptop, `ssh <user>@<always-on-host>` succeeds over Tailscale.

---

## 14 — Sync files between machines (Syncthing)  · Project · needs a spare computer
**Steps:**
1. Install Syncthing on both (`brew install syncthing`, run as a service).
2. Pair the two devices, share one folder (e.g. your notes + memory folder). Keep git repos
   **out** of the synced folder to avoid conflicts.

**Done check:** create a file on one machine; it appears on the other within ~30s.

---

## 15 — Scheduled jobs (launchd / cron)  · Project · needs a spare computer
**What/Why:** Run jobs on timers on the always-on host — many can be headless Claude runs
(`claude -p "<prompt>"`), not just scripts. Make each idempotent (safe to run twice).

**Steps (macOS, launchd):** create `~/Library/LaunchAgents/com.you.myjob.plist`:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0"><dict>
  <key>Label</key><string>com.you.myjob</string>
  <key>ProgramArguments</key>
  <array><string>/bin/bash</string><string>-lc</string>
    <string>/path/to/job.sh >> /tmp/myjob.log 2>&1</string></array>
  <key>StartCalendarInterval</key><dict><key>Hour</key><integer>7</integer><key>Minute</key><integer>0</integer></dict>
  <key>RunAtLoad</key><false/>
</dict></plist>
```
Load it: `launchctl load ~/Library/LaunchAgents/com.you.myjob.plist`.

**Steps (Linux, cron):** `crontab -e` → `0 7 * * * /path/to/job.sh >> /tmp/myjob.log 2>&1`.

**Done check:** trigger the job manually (`launchctl start com.you.myjob` or run `job.sh`), read
the log, confirm a clean run.

---

## 16 — A watchdog so nothing fails silently  · Bigger build · needs a spare computer
**What/Why:** Silent breakage is worse than no automation. Every job leaves a success signal; a
monitor alerts on staleness.

**Steps:**
1. Each job, on success, touches a heartbeat file: `date +%s > ~/.heartbeats/<job>.ts`.
2. A monitor job (every 15 min) checks each heartbeat's age; if older than the job's interval,
   email an alert (item 21). One alert per problem per day + a recovery notice.

**Done check:** stop a job's heartbeat and confirm the monitor emails you.

---

## 17 — Run programs + timers in Google Cloud  · Bigger build · needs a GCP account
**What/Why:** Rented always-on for stateless webhooks and scheduled jobs — no hardware, stays up
while you travel. Scales to zero (near-zero cost when idle). Complements the spare machine.

**Steps:**
1. Use the built-in **cloud-run-basics** skill, or:
2. **Cloud Run service** (always-ready HTTP, e.g. a webhook receiver): add a `Dockerfile`, then
   `gcloud run deploy <name> --source . --region <region>`.
3. **Cloud Run job** (runs to completion): `gcloud run jobs create <name> --source .`
4. **Cloud Scheduler** (the timer): `gcloud scheduler jobs create http <name> --schedule "0 7 * * *"
   --uri <cloud-run-url> --http-method POST` (add OIDC auth for private services).
5. **State** (optional): a Firestore doc for "handled up to here" / dedup keys; a GCS bucket for
   artifacts + heartbeats. Makes re-runs safe.

**Done check:** deploy, hit the URL / trigger the job, and confirm a clean run in the logs.

---

## 18 — Google Cloud login the right way  · Project · needs a GCP account
**What/Why:** Never use your personal Google account for `gcloud`/ADC — it forces re-auth and a
consent screen every session, and risks deploying to the wrong project.

**Steps:**
1. Create a dedicated service account per project with only the deploy roles it needs.
2. Create a JSON key, store it locally (`chmod 600`, never commit).
3. `gcloud auth activate-service-account --key-file <key.json>` and register a named
   `gcloud config configurations create <proj>` so you switch projects deliberately.

**Done check:** `gcloud auth list` shows the service account active; a deploy runs with no
interactive login prompt.

---

## 19 — Automatic safety-check hooks  · Project
**What/Why:** Shell commands the harness runs on events — the model can't skip them. Configured in
`~/.claude/settings.json` under `hooks`. Use the **`update-config`** skill to wire these safely.

**Examples (add under `hooks`):**
- **Block a push if tests fail** (`PreToolUse` on `Bash`): before `git push`, run the repo's test
  script; on failure print output to stderr and `exit 2` to block. Self-skip repos with no real
  test script.
- **Auto-format after edits** (`PostToolUse` on `Write|Edit`): if the repo has a formatter config
  (e.g. `.prettierrc`), run it on the edited file. Non-blocking (`exit 0`).
- **Routing guard** (`PreToolUse`, deny): inspect the command and refuse the wrong tool with a
  message pointing at the right one (e.g. force browser work onto your always-on browser).
- **End-of-session** (`Stop` / `SessionEnd`): remind to update docs, or reconcile a to-do list.

Minimal shape:
```json
{ "hooks": { "PreToolUse": [ { "matcher": "Bash", "hooks": [
  { "type": "command", "command": "$HOME/.claude/hooks/block-push-if-tests-fail.sh" } ] } ] } }
```

**Done check:** deliberately break a test and confirm `git push` is blocked; confirm a formatter
runs after an edit.

---

## 20 — One safe home for secrets  · Project
**What/Why:** API keys in one authoritative place, not scattered across scripts.

**Steps (start simple):** a git-ignored `~/.env` plus a helper to read one key.
**Steps (grown-up):** a secret manager (e.g. Google Cloud Secret Manager) as source of truth, with
a small CLI that mirrors to a local env file and drift-checks. Never hand-edit the mirror.

**Done check:** a script reads a key from the store and the key is **not** committed anywhere
(`git grep` finds nothing).

---

## 21 — How jobs reach you (notifications)  · Quick win
**What/Why:** Automation you can't hear from is automation you can't trust — but pinging on every
success trains you to ignore it. Rule: **silent on success, loud on failure.**

**Steps:**
1. Pick one channel. Email is easiest — a transactional email API (e.g. Resend) with an API key.
2. Wire one job to send its result. Make recurring jobs alert only on exceptions; one-off checks
   may always ping.

**Done check:** trigger a failure path and confirm the alert arrives; confirm a clean run stays quiet.

---

_Ordered roughly by value-per-effort. Items 1–2 (rulebook) and 5 (memory) give most of the
benefit for little work. Items 12–18 (always-on machine + cloud) are the deep end — optional,
worth it only once you have recurring work to automate._

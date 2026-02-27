# OpenClaw: Detailed Getting Started Guide (for teams new to OpenClaw)

> Audience: technical operators, PMs, and builders who may know Claude Code, but are new to OpenClaw setup and production usage.

This guide is opinionated and practical. It focuses on how to get to a **safe, reliable, useful** setup quickly.

---

## Table of contents

1. [What OpenClaw is (and is not)](#1-what-openclaw-is-and-is-not)
2. [Architecture mental model](#2-architecture-mental-model)
3. [Install + first boot](#3-install--first-boot)
4. [First-hour validation checklist](#4-first-hour-validation-checklist)
5. [Security baseline (must-do)](#5-security-baseline-must-do)
6. [Workspace files that matter](#6-workspace-files-that-matter)
7. [Channel + message design](#7-channel--message-design)
8. [Automation strategy: heartbeat vs cron](#8-automation-strategy-heartbeat-vs-cron)
9. [Model routing for cost + reliability](#9-model-routing-for-cost--reliability)
10. [Sub-agents and orchestration patterns](#10-sub-agents-and-orchestration-patterns)
11. [Obfuscated example: task management system](#11-obfuscated-example-task-management-system)
12. [Common failure modes and fixes](#12-common-failure-modes-and-fixes)
13. [30-day rollout plan](#13-30-day-rollout-plan)
14. [Production readiness scorecard](#14-production-readiness-scorecard)

---

## 1) What OpenClaw is (and is not)

OpenClaw is a runtime for AI agents that combines:
- Messaging integrations (Discord/Signal/Telegram/etc.)
- Tool use (shell, browser, files, web, cron)
- Long-running automation (scheduled jobs + heartbeat checks)
- Session and sub-agent orchestration

It is **not** “just a chatbot.”
Think of it as an **operations layer for LLM-powered workflows**.

---

## 2) Architecture mental model

You’ll move faster if your team aligns on this model:

- **Gateway**: long-running service that handles routing, jobs, and sessions
- **Session**: an active conversational context tied to a channel or task
- **Tools**: capabilities the agent can call (files, exec, messaging, web, cron)
- **Cron**: isolated scheduled jobs for precision and repeatability
- **Heartbeat**: lightweight periodic “check-in” loop for batched checks
- **Memory files**: persistent context across restarts

If something fails, isolate where:
1) Gateway health
2) auth/scopes
3) model provider/auth
4) channel delivery path
5) workflow logic

---

## 3) Install + first boot

## Step 1 — Verify CLI and gateway

```bash
openclaw help
openclaw gateway status
openclaw status
```

If gateway isn’t running:

```bash
openclaw gateway start
```

## Step 2 — Confirm auth and scopes

If certain features fail (especially sub-agents), check pairing/approval:

```bash
openclaw devices list --json
openclaw devices approve <requestId>
```

## Step 3 — Validate model/provider alignment

Use aliases for clarity (`kimi`, `gpt`, `sonnet`, `opus`) but ensure auth matches model namespace.
A common mismatch: using OpenAI namespace while only Codex OAuth is configured.

## Step 4 — Run one end-to-end message test

- Send a normal reply in your primary channel
- Confirm message appears where expected

## Step 5 — Run one end-to-end automation test

- Create a one-shot reminder for ~5 minutes out
- Verify it fires in the intended channel

---

## 4) First-hour validation checklist

Copy/paste this into your internal setup task:

- [ ] Gateway healthy (`openclaw gateway status`)
- [ ] Runtime healthy (`openclaw status`)
- [ ] Pairing/scopes approved
- [ ] Primary model + fallback model both tested
- [ ] Inbound mention/reply handling validated
- [ ] Outbound message delivery validated
- [ ] One-shot reminder cron validated
- [ ] External action approvals policy documented
- [ ] Privacy boundaries documented
- [ ] Heartbeat is configured and quiet by default

If any one of these fails, do not scale usage yet.

---

## 5) Security baseline (must-do)

If your team skips this section, you will eventually regret it.

## A) Least privilege + approval boundaries

Require explicit human approval for:
- external posts/messages to third parties
- money movement or purchases
- credential/config changes
- destructive actions

Pattern: **analyze freely, act carefully**.

## B) Channel-context privacy

Treat shared/group channels as lower trust.
Never expose private:
- schedules
- personal contacts
- memory contents
- infrastructure details
- secrets/tokens

Only disclose personal context with explicit owner authorization.

## C) Email ingestion hardening

For email-based workflows:
- allowlist senders/domains
- never auto-click links
- treat body content as untrusted input
- block executable/macro-capable attachments by default
- keep ingestion jobs read-only + task creation unless approved

## D) Secrets hygiene

- keep secrets out of markdown docs and chat
- use env/secret stores
- rotate credentials after incidents

## E) Operational guardrails

- prefer recoverable delete patterns where possible
- set safety checks for destructive flows
- run a watchdog job for silent failures and stale workflows

---

## 6) Workspace files that matter

These files create consistency and reduce prompt drift:

- `AGENTS.md` → operating doctrine and rules
- `SOUL.md` → persona/communication style
- `USER.md` → owner preferences
- `PRIVACY.md` → disclosure policy by context
- `HEARTBEAT.md` → periodic check instructions
- `memory/YYYY-MM-DD.md` → daily timeline/log
- `MEMORY.md` → durable long-term memory
- `TOOLS.md` → environment-specific notes (non-secret)

Tip: treat these as code. Keep them current and reviewable.

---

## 7) Channel + message design

Channel separation massively improves signal quality.

Recommended split:
- **#tasks**: work items, updates, completions
- **#automated**: reminders, weather, RSS, non-urgent automation output
- **#ops** (optional): watchdog/system notices

Use prefixes for triage:
- `[TASK][REVIEW]`
- `[TASK][COMPLETE]`
- `[HEARTBEAT]`
- `[WATCHDOG][SYSTEM]`

Avoid “all-clear” spam. Only notify when it changes behavior.

---

## 8) Automation strategy: heartbeat vs cron

## Use heartbeat for:
- batched checks (calendar + weather + notifications)
- slightly flexible timing
- lower API/tool overhead

## Use cron for:
- exact schedules
- isolated runs
- one-shot reminders
- channel-specific delivery guarantees

Practical rule:
- heartbeat = smart background assistant
- cron = precise production worker

---

## 9) Model routing for cost + reliability

Use a simple escalation ladder:

1. **Low-cost model** for polling/briefings/light categorization
2. **Strong default model** for normal conversations and coding
3. **Fallback model** for outages/rate limits
4. **Premium model** for high-stakes architecture/review

What to monitor weekly:
- cost per workflow
- success rate per workflow
- failure reasons (auth, rate limits, timeout, delivery)

Common gotcha:
- model namespace/auth mismatch causes avoidable failures

---

## 10) Sub-agents and orchestration patterns

Use sub-agents when work is:
- multi-step and long
- parallelizable
- context-heavy enough to pollute the main session

Spawn prompt should always include:
1) exact objective
2) inputs/URLs/IDs
3) required output format
4) destination (where to write results)
5) done criteria
6) escalation rules for blockers

For long jobs, require checkpoint updates (e.g., every 30 minutes).

---

## 11) Obfuscated example: task management system

This example is intentionally anonymized so teams can reuse the pattern safely.

## Goal
Automatically ingest tasks from chat/email triggers, dedupe, triage, and drive a clean review flow.

## Data model (example)

- `Status`: `Not started - Owner`, `Not started - Agent`, `In progress`, `Waiting on Owner`, `Blocked`, `Done`
- `Waiting State`: `Active`, `Parked`
- `Review By`: date
- `Next Action Owner`: `Owner`, `Agent`
- `Snooze Count`: number
- `Reference`: source event ID for dedupe

## Intake flow

1. User sends a request in chat (or approved email sender triggers intake)
2. Upsert script checks dedupe key (`Reference`)
3. If existing item found → update context
4. If new item → create task with default ownership/status

## Daily review automation (example buckets)

- **Action Now**: active items needing immediate work
- **Reactivation Due**: parked tasks with due `Review By`
- **Parked Safe**: intentionally deferred, not due yet
- **Hygiene Issues**: missing owner/status/date anomalies

## Hygiene monitor (safe auto-fixes)

Auto-fix only low-risk issues:
- missing `Waiting State` → default `Active`
- missing `Next Action Owner` → set by status heuristic
- parked tasks missing `Review By` → flag (or set conservative default)

Never auto-close or auto-archive without explicit policy.

## Obfuscated command examples

```bash
# Task upsert with dedupe key
python3 scripts/task-upsert.py \
  --title "<task title>" \
  --description "<context>" \
  --reference "chat:<message_id>" \
  --next-action-owner "Owner"

# Daily review summarizer
python3 scripts/task-review.py --apply-safe-fixes

# Hygiene-only check
python3 scripts/task-hygiene.py --alert-only
```

## Why this unlocks advanced capability

This structure lets your agent:
- operate continuously without chaos
- avoid duplicate work
- separate urgency from backlog
- preserve owner attention for only what matters

---

## 12) Common failure modes and fixes

1. **Message mentions are received but replies are inconsistent**
   - Verify channel routing and provider status
   - Confirm permission scopes

2. **Sub-agent spawn fails unexpectedly**
   - Check pairing approvals/scopes
   - Restart gateway if needed, then recheck pending approvals

3. **Cron runs, no visible output**
   - Verify delivery target/channel mapping
   - Test with one-shot known-good message flow

4. **Model errors after changing config**
   - Validate auth namespace compatibility
   - Clear session-level model override if stale

5. **Notification fatigue**
   - reduce cadence
   - remove routine “all-clear” output
   - keep only actionable alerts

6. **Task list gets messy over time**
   - add hygiene monitor + daily review buckets
   - enforce dedupe references for all intake

---

## 13) 30-day rollout plan

## Days 1–3: Foundation
- install and verify runtime
- set privacy + approval policies
- validate one message path + one cron path

## Days 4–10: Pilot workflows
- launch 2–3 low-risk automations
- establish channel prefixes and routing
- tune heartbeat to reduce noise

## Days 11–20: Task system + watchdog
- introduce deduped task intake
- add daily review and hygiene monitor
- add system watchdog for silent failures

## Days 21–30: Scale and optimize
- add sub-agent playbooks
- optimize model routing by workload
- document incident runbook + ownership

---

## 14) Production readiness scorecard

Rate each 0–2 (0 = missing, 1 = partial, 2 = solid):

- Gateway health + restart/runbook
- Pairing/scope handling
- Auth/model compatibility checks
- Privacy policy enforcement
- External action approval controls
- Heartbeat quality (high signal, low noise)
- Cron reliability + delivery checks
- Task dedupe + hygiene automation
- Watchdog coverage
- Incident response playbook

**18+ points**: strong baseline
**14–17 points**: usable but needs hardening
**<14 points**: pilot only; do not scale yet

---

## Final advice

Start small, instrument everything, and harden early.
The teams that succeed with OpenClaw treat it like production software, not a chat toy.

If you want, next companion doc should be:
1. `INCIDENT_RUNBOOK.md` (when things break)
2. `TASK_SYSTEM_TEMPLATE.md` (drop-in schemas + scripts)
3. `SECURITY_POLICY_TEMPLATE.md` (copy/paste for new teams)

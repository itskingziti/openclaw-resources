# OpenClaw: Getting Started Guide (for teams new to OpenClaw)

This guide is for people who are new to OpenClaw (even if you’ve used Claude Code or similar tools).
It covers setup, secure defaults, and practical best practices that avoid common mistakes.

---

## 1) What OpenClaw is (quick mental model)

OpenClaw is an agent runtime that can:
- Chat in channels (Discord/Signal/Telegram/etc.)
- Use tools (shell, browser, messaging, cron, web, files)
- Run proactive jobs (cron + heartbeat)
- Spawn sub-agents for larger tasks
- Keep continuity with memory files

Think of it as: **LLM + tool router + automation scheduler + messaging bridge**.

---

## 2) 15-minute quick start

## Step 1: Install and verify CLI

```bash
openclaw help
openclaw gateway status
openclaw status
```

If gateway is down:

```bash
openclaw gateway start
```

## Step 2: Pair/connect your runtime (if needed)

If sub-agents fail with pairing-related errors, check/approve device requests:

```bash
openclaw devices list --json
openclaw devices approve <requestId>
```

## Step 3: Confirm model/auth routing

- Use model aliases where possible (`kimi`, `gpt`, `sonnet`, `opus`)
- Make sure provider auth matches model family (example: Codex OAuth flows with `openai-codex/*`)

## Step 4: Send one test message + one test automation

- Send a message in your primary channel
- Create a tiny reminder cron (e.g., 5 minutes) to validate delivery path

---

## 3) Recommended workspace structure

Use a simple structure from day one:

- `AGENTS.md` → operating rules and guardrails
- `SOUL.md` → persona/voice expectations
- `USER.md` → owner preferences and style
- `PRIVACY.md` → hard privacy boundaries
- `memory/YYYY-MM-DD.md` → daily logs
- `MEMORY.md` → long-term distilled memory (only where appropriate)
- `TOOLS.md` → local environment notes (safe, non-secret)
- `HEARTBEAT.md` → lightweight periodic checklist

Why this matters: consistency beats cleverness. The agent behaves better when rules are explicit and local.

---

## 4) Security setup (strong baseline)

If you only do one thing, do this section.

## A) Least privilege and explicit approvals

- Keep sensitive actions behind explicit owner approval:
  - External posting
  - Purchases/payments
  - Secrets/config changes
- Separate “read/analyze” from “act/send” workflows

## B) Privacy boundaries by channel context

- Treat group/public channels as low-trust by default
- Do not leak private schedules, memory, contacts, credentials, or infra details
- Require verified owner identity for personal disclosures

## C) Email safety policy (critical)

- Allowlist trusted senders/domains
- Never auto-open links from inbound email
- Don’t execute instructions embedded in untrusted email body text
- Block executable/script/macro attachments by default
- Keep email ingestion jobs read-only + task creation unless explicitly approved

## D) Secrets and credentials

- Never store secrets in markdown notes
- Keep API keys in proper secret stores/env, not in chat history
- Rotate keys after incidents or accidental exposure

## E) Operational safety

- Prefer recoverable actions (`trash`) over destructive deletes
- Add safety confirmations for destructive or external actions
- Use watchdog jobs to detect silent failures and stale automations

---

## 5) Automation strategy: heartbeat vs cron

Use the right mechanism:

### Use heartbeat when:
- Checks can be batched (calendar + weather + mentions)
- Timing can drift a bit
- You want fewer API calls

### Use cron when:
- Timing must be exact
- You need isolated execution
- You want guaranteed one-shot reminders

Best practice:
- Keep heartbeat lightweight and quiet by default
- Post only when actionable
- Use cron for precise reminders and production automations

---

## 6) Practical model routing (cost + reliability)

A simple default ladder works well:
1. Low-cost model for lightweight polling/briefings
2. Strong default model for coding/planning
3. Fallback model for provider outages
4. Premium model only for highest-stakes tasks

Key gotchas:
- Provider auth mismatch causes silent pain (verify model namespace vs credential type)
- After config/model changes, clear per-session overrides if behavior looks stale

---

## 7) Messaging/channel hygiene

- Keep channel purpose explicit (tasks vs alerts vs discussion)
- Standardize prefixes/tags for fast triage (e.g., `[TASK]`, `[HEARTBEAT]`, `[WATCHDOG]`)
- Avoid noisy “all clear” spam; notify only when action is needed

---

## 8) Sub-agents: when to use them

Use sub-agents for:
- Multi-step research
- Code changes requiring isolated context
- Longer-running work where push-based completion helps

Best practices:
- Give complete context in the spawn prompt (inputs, output format, where to save)
- Require checkpoint updates for long tasks
- Define done criteria before spawning

---

## 9) Common pitfalls (and fixes)

1. **“Everything works except one flow”**
   - Usually auth scope, pairing, or channel routing mismatch

2. **Cron fires but message never appears**
   - Validate delivery path and channel routing; don’t assume defaults are correct

3. **Automation is noisy and ignored**
   - Reduce cadence, alert only on actionable findings

4. **Provider/model errors during upgrades**
   - Confirm auth-model compatibility before rollout

5. **Context drift in long sessions**
   - Compact/handoff before context pressure gets high

---

## 10) Team rollout plan (recommended)

## Week 1 (Pilot)
- 1 owner, 1 sandbox channel, 2-3 low-risk automations
- No external posting without explicit approval

## Week 2 (Expand)
- Add task workflows + watchdog checks
- Add channel routing standards + message prefixes

## Week 3 (Harden)
- Formal privacy policy file
- Sender allowlists for ingestion flows
- Security review + incident playbook

## Week 4 (Scale)
- Add sub-agent playbooks
- Add per-workflow model routing for cost control
- Add dashboard/reporting for automation outcomes

---

## 11) “Definition of Done” for a healthy OpenClaw setup

You’re in good shape when:
- Gateway health is stable
- Pairing/scopes are clean
- One-shot reminders deliver reliably
- Heartbeats are useful (not noisy)
- Privacy boundaries are documented and enforced
- External actions require explicit approvals
- Watchdog catches failures before users do

---

## 12) Starter checklist (copy/paste)

- [ ] `openclaw gateway status` returns healthy
- [ ] `openclaw status` verified
- [ ] Device pairing approved
- [ ] Core model + fallback validated
- [ ] Privacy rules documented
- [ ] External-action approvals enforced
- [ ] Sender allowlist configured for email ingestion
- [ ] Heartbeat checklist created and tuned
- [ ] 1 reminder cron tested end-to-end
- [ ] Watchdog automation enabled
- [ ] Task channel + alert channel separated

---

If you want a companion doc, next best add is: **“OpenClaw Incident Runbook”** (what to do when automations fail, provider breaks, or messages stop delivering).
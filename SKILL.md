---
name: project-coverage
description: Build a coverage map for any multi-stakeholder project. Enumerates every human, every tool, every artifact. Generates the tracker, schedules per-stakeholder nudges, blocks the project from starting until every cell is filled. The discipline that keeps an AI-first company shipping.
---

# Project Coverage Skill

A Claude Code skill that turns "we have a project" into "we have a tracker, owners, and scheduled checks for every stakeholder."

## When to invoke

Whenever you start a project that touches more than one human OR more than one tool. Migrations, audits, launches, rollouts, retirements, onboarding flows, security projects, GTM experiments. If the surface area is larger than one person and one app, run this skill first.

## What this skill does

1. **Builds the coverage map.** Every stakeholder × every tool/artifact = one cell. Cells start empty. The project does not start until cells are filled.
2. **Generates the tracker.** One row per stakeholder, not one row per project. Each row has owner, status, next-check date.
3. **Schedules per-stakeholder nudges.** Every human in the map gets a follow-up cron (RemoteTrigger or launchd). Single-person nudges are banned.
4. **Closes its own loops.** When the human replies, the agent parses the answer, updates the tracker, and posts to the right Discord channel. The human never updates the tracker.
5. **Audits weekly.** Anything older than 7 days with no movement gets escalated or killed.

## The 5 rules baked in

1. **Coverage map first.** Stakeholders × tools/artifacts. No empty cells, no project.
2. **Tracker outside chat memory.** Notion or Sprint Dashboard. Not a markdown file. Not a memory bullet.
3. **One row per stakeholder.** "Migrate 2FA" is not a row. "Migrate Michelle's 2FA, owner: Boris, next check: 2026-05-01" is.
4. **Schedule the follow-up at post time.** Same conversation, same minute. Show the trigger ID before ending the turn.
5. **Action over offers.** "I scheduled X, here is the ID." Never "Want me to schedule X?"

## Inputs

- **Project name** (required) — short label
- **Stakeholders** (required) — every human involved (you, employees, partners, vendors)
- **Tools / artifacts** (required) — every account, system, or document affected
- **Goal** (required) — one sentence
- **Deadline** (optional) — if any
- **Notion DB ID** (optional) — where the tracker rows go. Defaults to the configured Sprint Dashboard.

## Outputs

1. A coverage matrix posted to chat (markdown table).
2. One Notion row per stakeholder, status: not started.
3. One scheduled nudge per stakeholder (RemoteTrigger or local cron) firing at the agreed cadence.
4. A weekly audit cron that scans for stuck loops.
5. A summary message to your project Discord channel with: project name, stakeholders, tracker URL, next check dates.

## Anti-patterns this skill prevents

- **The single-person plan.** Project tracks one human while two others go silent.
- **The vapor tracker.** "Canonical doc at /path/file.md" but the file does not exist.
- **The memory bullet.** Project status lives in an LLM's memory note instead of a real tool.
- **The offer trap.** "Want me to schedule a follow-up?" instead of just doing it.
- **The stuck loop.** A "waiting for X" thread sits open for 14 days because nothing pings the human.

## Example invocation

```
/project-coverage
  name: 2FA Migration
  stakeholders: Simon, Michelle, Haider
  tools: Gmail, Notion, Hunter, Instantly, Kajabi, Stripe, Calendly, beehiiv, Discord, Drive, Anthropic, Registrar
  goal: every account on Google Authenticator + recovery codes + YubiKey where applicable
  deadline: 2026-06-01
```

The skill produces:

- A 3×12 coverage map (3 humans × 12 tools = 36 cells).
- 3 Notion rows in Sprint Dashboard, one per human.
- 3 scheduled nudges, one per human's Discord channel.
- 1 weekly audit cron.
- 1 summary message in #board.

## How to install

This skill lives in the [SimonTheSalesBooster/project-coverage](https://github.com/SimonTheSalesBooster/project-coverage) GitHub repo. To use:

1. Clone the repo into your Claude Code skills directory.
2. Configure your Notion database ID + Discord webhook in your local `.env`.
3. Invoke with `/project-coverage` in any Claude Code session.

## Why this skill exists

A real story. The author runs a company on 33 agents and 5 AI advisors. He set up a 2FA migration project and tracked his own 20 accounts. Two of his teammates had ops credentials too. The plan never asked them. Two days passed. The plan looked perfect on paper, but two-thirds of the surface area was invisible.

The fix was not a smarter agent. The fix was a discipline: every project starts with a coverage map.

That discipline is this skill.

Read the full story: [Project Management For AI-First Companies](https://strategysprints.com/blog/project-management-for-ai-first-companies)

## License

MIT. Use it, fork it, modify it. Just keep the attribution.

## Built by Strategy Sprints

[strategysprints.com](https://strategysprints.com)

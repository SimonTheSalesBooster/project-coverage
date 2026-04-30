# Project Coverage — Project Management For AI-First Companies

**The discipline that keeps a company running on agents from dropping balls.** A Claude Code skill that turns every project into a coverage map, a tracker, and a set of per-stakeholder scheduled nudges. Free. MIT-licensed.

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Claude Code](https://img.shields.io/badge/works_with-Claude_Code-orange)](https://claude.com/claude-code)
[![Strategy Sprints](https://img.shields.io/badge/built_by-Strategy_Sprints-red)](https://strategysprints.com)

---

## The problem

You bolt AI onto your operations. You delegate a migration. You ask a week later "where are we?"

The AI gives you a confident answer. The plan looks tracked. Boxes are checked.

Then you ask the second question. *Did you ask my teammate how she handles her side?*

Silence.

The plan tracked the visible person. Not the others. The "tracker" was a memory bullet pointing at a file that was never written. The daily nudge cron only nudged one human. Two-thirds of the project was invisible the whole time.

This is how AI-first companies stall. Not in one big collapse. In three quiet failures: no coverage map, vapor trackers, single-person nudges.

## The skill

`project-coverage` makes those three failures impossible.

When you start any project that touches more than one human or one tool:

1. The skill builds the **coverage map**. Stakeholders down the side, tools across the top. Every cell visible.
2. It generates the **tracker** in Notion. One row per stakeholder, not one row per project.
3. It schedules **per-stakeholder nudges**. Every human in the map gets a follow-up cron firing at the agreed cadence.
4. It **closes its own loops**. When the human replies, the skill parses the answer and updates the tracker. The human never has to.
5. It **audits weekly**. Anything older than 7 days with no movement gets flagged.

You ship the project instead of rediscovering 2 weeks later that it stalled.

## Who this is for

- **B2B founders ($1M-$50M ARR)** running their company through AI agents and finding that "delegate to AI" turns into "rediscover the dropped ball later"
- **Solo consultants and fractional executives** managing multiple client projects who need an audit-ready trail
- **Agency owners** running 5+ parallel client engagements where projects quietly rot
- **AI-native operators** who want a real project management discipline that works WITH agents instead of against them

## How it works

```
You:    /project-coverage 2FA Migration
        Stakeholders: me, Michelle, Haider
        Tools: Gmail, Notion, Hunter, Stripe, Kajabi...
        Goal: every account on Google Authenticator + YubiKey

Skill:  Coverage map: 3 humans × 12 tools = 36 cells
        Created Notion rows: 3 (one per human)
        Scheduled nudges: 3 (one per Discord channel)
        Weekly audit cron: scheduled
        Tracker URL: notion.so/...
        Next check: 2026-05-01 09:03 Vienna
```

You walk away. The skill does the chasing.

## The 5 rules

1. **Coverage map first.** No empty cells, no project.
2. **Tracker outside chat memory.** Notion, ClickUp, Asana. Not a markdown file the AI promises to update.
3. **One row per stakeholder, not one row per project.**
4. **Schedule the follow-up the moment you post the question.** Same conversation. Show the trigger ID.
5. **Action over offers.** "I did, here is the receipt." Never "want me to?"

## Quick start

```bash
# Clone into your Claude Code skills directory
cd ~/.claude/commands  # or wherever your skills live
git clone https://github.com/SimonTheSalesBooster/project-coverage.git

# Configure
cp project-coverage/.env.example project-coverage/.env
# Add your Notion DB ID + Discord webhook

# Use
# In Claude Code:
/project-coverage
```

See [SKILL.md](SKILL.md) for the full spec.

## The story behind this skill

We run our company on 33 agents and 5 AI advisors. They run a daily cascade, debate every morning, and post the one thing to do that day.

This week we caught one of them dropping a ball. The 2FA migration was tracking 20 of my accounts and nudging me daily. It was not tracking my teammates' accounts and not nudging them. Two days passed. Two-thirds of the surface area went silent.

We built this skill the same afternoon to make sure it never happens again. To us or to our clients.

[Read the full story on the Sales Show blog →](https://strategysprints.com/blog/project-management-for-ai-first-companies)

---

## Want help installing this in your company?

Two paths.

### Path 1 — We install it for you

We come into your company for 90 days and install the full operating system. AI advisors, agent fleet, project trackers, scheduled cadences. Every loop closed. Every project audit-ready.

This is our **90-Day Sales Acceleration**. $9,000/month for 3 months. By the end you are running a 5-to-10-person company on the same discipline a 50-person company would need.

→ [Book a discovery call](https://calendly.com/strategysprint/discovery-call)

### Path 2 — Join the weekly mastermind

5 founders. 1 year together. Every Tuesday we ship one piece of operational leverage and tear apart what is not working.

→ [strategysprints.com/jvc](https://strategysprints.com/jvc)

### Path 3 — Just use the skill

Free. MIT. Fork it. Run it. Tell us what breaks.

---

## License

MIT. Use it commercially, modify it, fork it. Attribution appreciated, not required.

## Built by

[Strategy Sprints](https://strategysprints.com) — we install AI-first sales operations in B2B companies.

If this skill helps you, the highest compliment is sending it to one other founder who would benefit. The second highest is opening a PR.

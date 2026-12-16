# Customer Onboarding Tracker

> An onboarding command center on Lark Base: every new customer from kickoff to go-live,
> with milestone plans, task owners, blockers, time-to-value, and a clean handover to the
> Customer Success Hub.

**Status:** draft · **Languages:** EN, VI
**Best for:** an implementation, onboarding, or CS team taking new B2B customers live on a
fixed playbook (SaaS, Lark/Feishu rollouts, any multi-week setup).

## Copy this Base

| Language | Link |
|---|---|
| 🇬🇧 English | <paste Lark share link with "Allow copying" on> |
| 🇻🇳 Tiếng Việt | <paste Lark share link with "Allow copying" on> |

Open the link, then **More (···) → Create a copy**. The Base lands in your workspace.

## What's inside

- **Tables:** onboarding projects (one row per customer), playbook milestones (the
  reusable plan), project milestones (the plan applied to one customer), tasks, blockers
  and risks, stakeholders, and training sessions.
- **Key views:** onboarding board by phase, slipping milestones, my open tasks, open
  blockers by severity, go-lives this month.
- **Dashboards:** projects by phase and status, average days to go-live, on-time milestone
  rate, open blockers by owner.
- **Automations:** kickoff checklist when a project is created, overdue milestone alert,
  critical blocker alert, and a go-live handover message to CS. Each one needs a target
  group set after you copy.

## How it works

1. Create a project row. Pick the playbook (e.g. *Standard 6-week*).
2. The kickoff automation copies that playbook's milestones into **Project milestones**
   and sets each due date from the project's kickoff date plus the milestone offset.
3. Owners work the tasks under each milestone. Anything stuck goes in **Blockers**.
4. The project's **Health** formula turns red when a milestone is overdue or a critical
   blocker is open.
5. Setting **Phase** to *Go-live* stamps the go-live date, computes days to go-live, and
   posts a handover card to the CS group with the account, stakeholders, and open items.

## After you copy

1. Clear the sample rows in every table except **Playbook milestones**. Edit the playbook
   to match your own phases and day offsets.
2. Open each automation and set the target group or recipients.
3. Check the **Target go-live** formula: it assumes calendar days. Switch to workdays if
   your playbook is counted that way.
4. If you also use the Customer Success Hub, paste the Hub's account link into the
   handover automation message, or link the two Bases with a shared account ID.

## Field dictionary

See [fields.md](fields.md).

## Screenshots

![cover](cover.png)

## Changelog

- 2026-12-16 — first draft in this repo (Base not built yet).

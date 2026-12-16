# Field dictionary — Customer Onboarding Tracker

One section per table. Trivial fields (created time, created by) are skipped.

## Onboarding projects

| Field | Type | Note |
|---|---|---|
| Customer | Text | Primary field. Customer or account name. |
| Account ID | Text | Shared key with the Customer Success Hub, if you use both. |
| Playbook | Single select | Which plan to apply, e.g. *Standard 6-week*, *Enterprise 12-week*. Must match **Playbook** in Playbook milestones. |
| Onboarding lead | Person | Owns the project end to end. |
| CSM | Person | Takes over at go-live. Receives the handover card. |
| Phase | Single select | *Kickoff → Setup → Data & integration → Training → UAT → Go-live → Hypercare → Closed*. |
| Kickoff date | Date | Day 0. All milestone due dates count from here. |
| Target go-live | Formula | Kickoff date + the largest day offset in the chosen playbook. |
| Actual go-live | Date | Stamped by automation when Phase becomes *Go-live*. |
| Days to go-live | Formula | Actual go-live − Kickoff date. Empty until go-live. |
| Slip (days) | Formula | Actual (or today, if not live) − Target go-live. Positive means late. |
| Milestones | Link → Project milestones | Two-way link. |
| Milestones done % | Formula | Done milestones ÷ all milestones. |
| Overdue milestones | Rollup | Count of linked milestones with Overdue = true. |
| Open critical blockers | Rollup | Count of linked blockers with Severity = *Critical* and Status ≠ *Resolved*. |
| Health | Formula | 🔴 if Open critical blockers > 0 or Overdue milestones ≥ 2; 🟡 if Overdue milestones = 1 or Slip > 0; else 🟢. |
| Contract value | Currency | Optional. Lets you weight the board by revenue. |
| Go-live criteria | Long text | What "live" means for this customer, agreed at kickoff. |

## Playbook milestones

The reusable plan. Kept when you clear sample data.

| Field | Type | Note |
|---|---|---|
| Milestone | Text | Primary field, e.g. *Kickoff call held*, *Admin console set up*, *Data imported*, *Users trained*, *UAT signed off*. |
| Playbook | Single select | Same options as in Onboarding projects. |
| Phase | Single select | Same options as **Phase** in Onboarding projects. |
| Day offset | Number | Days after kickoff the milestone is due. |
| Default owner side | Single select | *Us*, *Customer*, *Both*. |
| Order | Number | Sort order within the playbook. |

## Project milestones

| Field | Type | Note |
|---|---|---|
| Milestone | Text | Primary field. Copied from the playbook at kickoff. |
| Project | Link → Onboarding projects | |
| Phase | Single select | Copied from the playbook. |
| Owner | Person | Set after kickoff. |
| Due date | Date | Kickoff date + Day offset, filled by the kickoff automation. Editable if the plan changes. |
| Status | Single select | *Not started*, *In progress*, *Done*, *Skipped*. |
| Done date | Date | Set when Status becomes *Done*. |
| Overdue | Formula | Status not *Done*/*Skipped* and Due date < today. |
| On time | Formula | Done date ≤ Due date. Feeds the on-time rate dashboard. |
| Tasks | Link → Tasks | Two-way link. |

## Tasks

| Field | Type | Note |
|---|---|---|
| Task | Text | Primary field. |
| Milestone | Link → Project milestones | |
| Project | Lookup | From Milestone → Project. |
| Assignee | Person | |
| Owner side | Single select | *Us*, *Customer*. Separates what you wait on from what you owe. |
| Due date | Date | |
| Status | Single select | *To do*, *Doing*, *Waiting on customer*, *Done*. |

## Blockers

| Field | Type | Note |
|---|---|---|
| Blocker | Text | Primary field. One line: what is stuck. |
| Project | Link → Onboarding projects | |
| Severity | Single select | *Low*, *Medium*, *High*, *Critical*. *Critical* fires the alert automation. |
| Type | Single select | *Data*, *Integration*, *Access / permissions*, *Customer resourcing*, *Product gap*, *Other*. |
| Owner | Person | |
| Status | Single select | *Open*, *Mitigating*, *Resolved*. |
| Opened | Created time | |
| Days open | Formula | Today (or Resolved date) − Opened. |
| Resolved date | Date | |
| Resolution | Long text | |

## Stakeholders

| Field | Type | Note |
|---|---|---|
| Name | Text | Primary field. |
| Project | Link → Onboarding projects | |
| Role | Single select | *Sponsor*, *Project owner*, *Admin / IT*, *Key user*, *End user lead*. |
| Email | Email | |
| Phone | Phone | |
| Trained | Checkbox | Set from Training sessions. |

## Training sessions

| Field | Type | Note |
|---|---|---|
| Session | Text | Primary field, e.g. *Admin training*, *End-user training — Sales*. |
| Project | Link → Onboarding projects | |
| Date | Date | |
| Trainer | Person | |
| Attendees | Link → Stakeholders | |
| Attendance | Number | Headcount who joined. |
| Recording | URL | |

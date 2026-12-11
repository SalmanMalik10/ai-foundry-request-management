# AI Foundry Request Management System

Prototype built for the LSBU AI Foundry as coursework for
CSI_6_ICT ICT Project Management in Practice (CW2), 2026–27.

**Team F05** — Muhammad Salman Malik, Nadia Zazai, Shahmeer Shahid, Leen Mansour

## What it does

Staff raise a request through a form; the request is given a permanent
reference and saved; the Foundry team scores it against five weighted
criteria and records a decision with a written reason; the requester
sees the status, outcome and reason on their own screen. Three
automated flows send the acknowledgement, the decision and the
delivery notification.

Two governance rules are enforced by the system rather than by people
remembering them: no decision can be saved without a written reason,
and no request flagged as involving personal or financial data can be
accepted until a data protection impact assessment is complete.

## Stack

- SharePoint Online — data
- Power Apps (canvas) — three user screens plus a governance dashboard
- Power Automate — three notification flows
- Jira — backlog and four sprints

## Version control

Power Platform solutions are not text files, so versions are tracked
as dated solution exports rather than diffs. Four exports are included,
from 25 November to 11 December, covering the triage screen, My Requests
and filters, and role-based access with the visual revision.

## Contents

| File | What it is |
|---|---|
| `*.zip` | Dated Power Apps solution exports |
| `AI Foundry Requests Test Data.csv` | Fictional test records |
| `Figure - *.png` | Use case diagram, activity diagram, wireframes |

## Demonstration

Video: *(link to be added)*

## Data

Test and anonymised data only. No real LSBU data is held in this
repository or in the prototype.

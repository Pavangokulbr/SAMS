# SAMS

![Closed source](https://img.shields.io/badge/source-closed-lightgrey?style=flat)
![Status](https://img.shields.io/badge/status-in%20production-2ea44f?style=flat)
![Platform](https://img.shields.io/badge/platform-web%20%2B%20phone-blue?style=flat)
![Sports](https://img.shields.io/badge/sports-football%20%C2%B7%20cricket%20%C2%B7%20basketball%20%C2%B7%20volleyball-orange?style=flat)
![Licence](https://img.shields.io/badge/licence-all%20rights%20reserved-red?style=flat)

**Sports Academy Management System.** A platform that takes a sports academy from paper registers, WhatsApp fee chases and coaching notes kept from memory to one system for players, assessments, attendance, fees, staff and parents.

> **Closed source.** The code is private, and there is no public link, demo or download for this project. This repository exists only to describe what it is and what it does.

![SAMS in motion: from paper registers to one system](docs/sams-preview.gif)

## Player cards, kits and certificates

Every player gets a shareable card, an academy-branded kit and certificates for progress. All names and figures in the images are sample data.

![Player card, kit and certificate](docs/sams-player-card-kit-certificate.jpg)

![Skill assessment and season card](docs/sams-assessment-card.jpg)

## At a glance

| | |
| --- | --- |
| **Type** | Multi-role academy management platform |
| **Users** | Owners, coaches, finance, front desk, staff managers, parents (12 roles) |
| **Surface** | Web application, phone-first experience, parent portal |
| **Feature areas** | 16, from players and assessments to fees, shop, venues and leave |
| **Messaging** | WhatsApp and email |
| **Sports** | Football, cricket, basketball, volleyball |
| **Source** | Closed |

## The problem

Most academies run on three things that do not talk to each other: paper attendance registers, fee reminders chased by hand over WhatsApp, and coaches' memory of how each player is progressing. Parents see little of it, owners cannot see the academy as a whole, and nothing adds up at the end of the month.

SAMS replaces all three with one system built around the player.

## What it does

Assessments are where it starts. The platform also runs the rest of the academy.

| Area | What it covers |
| --- | --- |
| **Players and squads** | One record per player from the first day, assigned to a batch. Bulk import from a file, checked on upload, with problem rows flagged for correction. |
| **Assessments** | Recurring skill assessments on a schedule, plus a quick check of up to five skills for the days in between. |
| **Development** | Coaching insight generated from the scores and confirmed by the coach before it is used. Development plans and recognition for progress. |
| **Reports and player cards** | Every assessment produces a report and a shareable player card, with a link and a ready message for the parent. |
| **Sessions and attendance** | A calendar for every batch. Coaches mark players present, absent or late. Cancellation notices with a reason and a choice of who is told, and photo sharing with the parents of tagged players. |
| **Fees** | One ledger and a balance per family that does not drift. A payment settles the oldest due first, updates the balance and produces a PDF receipt. |
| **Shop and receipts** | Kits and products sold through a cart and posted to the same family account as fees. Items can be tracked and returned. |
| **Reminders and messages** | Fee reminders and notices by WhatsApp and email, sent at the hour the academy chooses. Quiet days are skipped and siblings receive a single message. |
| **Venues and staff** | Staff scan a venue's QR poster to check in. The timesheet fills itself and closes after the last session. |
| **Staff leave** | Requests go to the next person up the reporting line, with no self-approval. Approved leave appears on the timesheet. |
| **Parent portal** | Parents sign in with a one-time code, no password, and see their own child's reports, fees, photos and the shop. |
| **Enquiries and help** | A single inbox for questions from parents and staff. |
| **Roles and access** | Twelve roles sized to real jobs. Each person sees only what their job needs, and only their own venue. |
| **Branding** | The app takes the academy's name, colours and logo. |
| **Trust and privacy** | Tools to keep player data safe, to export it and to delete it on request. |
| **Phone experience** | Designed for use on a phone, at the side of the pitch. |

Supported sports: football, cricket, basketball and volleyball.

## A day at the academy

1. **Owner** opens a dashboard showing active players, assessments due, attendance and fees before the first session.
2. **Coach** scans in at the venue, marks attendance, runs a quick skills check and confirms the generated insight.
3. **Finance** records a payment and the family balance and receipt update.
4. **Front desk** sells a kit onto the same account as the fees.
5. **Head coach** cancels the next day's session and chooses which parents are told.
6. **Staff manager** approves leave.
7. **Parent** opens the portal on a phone and sees progress, fees and photos for their own child.
8. **Finance** has the next round of fee reminders queued for the hour the academy picked.

## Design principles

- **One ledger.** Fees, shop sales and receipts post to a single family account so balances cannot disagree.
- **The coach decides.** The system proposes insight from scores. A person confirms it.
- **Least access.** Roles and venues limit what each person can see. One academy cannot see another's data.
- **No passwords for parents.** One-time codes keep the portal simple and reduce support load.
- **Honest about outcomes.** The platform supplies data and workflow. Growth depends on the academy acting on it.

## Author

Designed and built by [Pavan Gokul](https://github.com/Pavangokulbr). More of my work is on my [profile](https://github.com/Pavangokulbr).

## Status

In production use. Source code, screenshots of real data, pricing and customer details are not published.

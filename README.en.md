<h1 align="center">Moshtariban</h1>

<p align="center"><b>Your company's customers don't get lost — from the first message to the next purchase, their file and follow-ups live in one Persian panel in your team's hands.</b></p>

<p align="center"><a href="README.md">فارسی</a> · <b>English</b></p>

<p align="center">
  <img alt="Status: enterprise, per-company contract" src="https://img.shields.io/badge/status-enterprise%20%C2%B7%20private%20deployment-purple">
  <img alt="CRM" src="https://img.shields.io/badge/CRM-customer%20management-0B7285">
  <img alt="Flutter" src="https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white">
  <img alt="By Toraj Mohseni" src="https://img.shields.io/badge/by-Toraj%20Mohseni-blue">
</p>

<p align="center"><img alt="Moshtariban logo" src="assets/logo.png" width="110"></p>

![Moshtariban today screen](assets/dashboard.jpg)

Moshtariban is an enterprise customer management system (CRM) for companies: every customer has a file, follow-ups are reminded on time, and the manager sees who owns each file and where it stands. Unlike ready-made subscription CRMs, Moshtariban is deployed separately and privately for each company and arranged around your own sales process; your customer data stays in your own hands.

Built by [Toraj Mohseni](https://torajmohseni.ir) — I design and develop it, and it is delivered per company under a separate contract.

## Table of contents

- [The problem](#the-problem)
- [How it works](#how-it-works)
- [Features](#features)
- [Gallery](#gallery)
- [Architecture and technology](#architecture-and-technology)
- [Status and roadmap](#status-and-roadmap)
- [FAQ](#faq)
- [Why the code is not public](#why-the-code-is-not-public)
- [Order it for your company](#order-it-for-your-company)

## The problem

- Customers get lost in personal chats and teammates' notebooks; when a person leaves, the customer leaves too.
- Follow-ups depend on memory, and a customer ready to buy gets a late reply.
- The manager doesn't know who owns each file, where it stands, or how much sales are on the way.
- Foreign subscription CRMs keep your customer data on someone else's server and were not built for how an Iranian team works.

## How it works

1. **The customer arrives** — from whichever channel, their file is created and assigned to the right specialist.

2. **Follow-ups happen on time** — every file has a status and a follow-up date; the system reminds, and the history of every call and message stays in that file.

3. **The manager sees numbers** — each specialist's files, the sales stages and the results are clear at a glance.

## Features

| Feature | What it gives you |
|---|---|
| A complete file for every customer | Call, message and purchase history in one place; the customer doesn't vanish when a teammate leaves |
| Configurable sales statuses and stages | Your company's sales process is arranged in the system exactly as it is |
| Follow-up reminders | No ready-to-buy customer is lost to forgetfulness |
| Files assigned across specialists | It is clear who owns each customer and how far their work has gone |
| Sales reports and stats | The manager sees where sales stand without asking anyone |
| Multiple users with separate access | Each teammate sees only their own files |
| Persian RTL interface, on phone and web | The sales team does today's follow-ups from anywhere |
| Private deployment for your company | Customer data lives on your own server, not someone else's subscription service |

## Gallery

> Screenshots use demo data.

![Today: today's and overdue reminders, new customers](assets/dashboard.jpg)

*Today: today's and overdue reminders, new customers*

![A customer file: stage, tags, reminders and notes](assets/main.jpg)

*A customer file: stage, tags, reminders and notes*

![Stages: customers in each sales stage](assets/stats.jpg)

*Stages: customers in each sales stage*

![Today screen on mobile](assets/mobile.jpg)

*Today screen on mobile*

## Architecture and technology

Moshtariban is one of the three apps in the "Ban" family, developed alongside ProjeBan and Instaban in one private repository. The app is built with Flutter and each company's dedicated server is set up separately, so that company's customer data stays with the company itself.

```mermaid
flowchart LR
    A[Customer] --> B[File in Moshtariban]
    B --> C[Sales specialist]
    B --> D[Manager and reports]
```

## Status and roadmap

- **Status:** built and under continued development for enterprise use.
- **Next:** an offline web version for iPhone and closer integration with Instaban, so an Instagram customer lands directly in a file.

## FAQ

**Is Moshtariban free?**
No. Moshtariban is an enterprise product, deployed privately for each company under a separate contract. In the "Ban" family only ProjeBan is free: [projeban-releases](https://github.com/ersan0874/projeban-releases)

**Where does our customer data stay?**
On your own company's dedicated server. There is no public subscription and no shared server.

**Does it fit our sales process?**
Yes; sales stages, statuses and access levels are configured around how your company works, not a ready-made foreign template.

**How do we start?**
Message me through my personal site so we can talk about your company and sales team, and agree on the contract and delivery schedule.

## Why the code is not public

Moshtariban is deployed privately for each company and works with that company's customer data; the code and data are not published. This page is a product showcase only.

## Order it for your company

If your company's customers still move through personal chats and spreadsheets, I will set Moshtariban up for your company too — under a separate contract, with private deployment.

Built by [Toraj Mohseni](https://torajmohseni.ir) — to order, message me through my personal site: [torajmohseni.ir](https://torajmohseni.ir)

<div align="center">

# Research Hub Portal for TIET

**One platform for doctoral workflows, faculty research and academic administration at the Thapar Institute of Engineering and Technology, Patiala.**

[**Open the portal**](https://researchhub.thapar.edu) · [**Get the Android app**](https://play.google.com/store/apps/details?id=edu.thapar.researchhub) · [**Meet the team**](https://researchhub.thapar.edu/team)

![Laravel 11](https://img.shields.io/badge/Laravel-11-FF2D20?logo=laravel&logoColor=white)
![PHP 8.2](https://img.shields.io/badge/PHP-8.2-777BB4?logo=php&logoColor=white)
![React 18](https://img.shields.io/badge/React-18-20232A?logo=react&logoColor=61DAFB)
![Flutter](https://img.shields.io/badge/Flutter-mobile-02569B?logo=flutter&logoColor=white)
![MySQL 8](https://img.shields.io/badge/MySQL-8-4479A1?logo=mysql&logoColor=white)

<img src="docs/screenshots/home-overview.png" alt="Home overview for the administrator, across all departments" width="850">

</div>

> **Source code is private.** This repository holds the overview, screenshots and architecture notes. The code belongs to the institute project, and the portal handles real academic records.

## Why

Doctoral administration, research records, projects, attendance and fellowships lived in separate sheets, mailboxes and registers. A submission was hard to trace, rejection reasons were not stored, the same publication was typed in several times, and supervisors were allotted from memory.

The portal replaces that with one authenticated, role-aware, auditable system, reachable from a browser and a phone. Every submission shows its current stage, its history and the reason for any rejection.

## At a glance

| 14 | 12 | 922 | 667 | 789 |
|:---:|:---:|:---:|:---:|:---:|
| roles | PhD forms approved online | scholars on record | faculty on record | automated test methods |

<sub>Record counts as of 1 December 2026.</sub>

## Features

| Module | What it does |
|---|---|
| **Doctoral workflows** | Supervisor allocation and change, IRB constitution, revision and extension, change of status, list of examiners, semester off, synopsis, title revision, thesis submission and extension. Finishing one form opens the next ones. |
| **Progress monitoring** | Evaluation semesters, bulk scheduling of presentations with calendar invitations, supervisor and committee review, and a progress chart for every scholar. |
| **Faculty research** | Research profiles, publications synced from Elsevier Scopus and completed from OpenAlex and Crossref, DOI lookup, institute publication dashboard. |
| **Projects** | Objectives, SDGs, manpower, budget heads and milestones. |
| **Undergraduate research fellowship** | Rounds, faculty projects, applications, selection, mentors and progress reports. |
| **Attendance and leave** | Daily attendance, leave quotas and balances, department-scoped views. |
| **Supervisor recommender** | Advisory ranking of faculty by topic match (TF-IDF) and remaining supervision capacity. It runs inside the portal, and people make the final allotment. |
| **Dashboards and administration** | Role-scoped home overview, CSV imports with dry run, account merging, feature switches and maintenance mode. |

## Screenshots

| Scholar home | Available forms |
|:---:|:---:|
| <img src="docs/screenshots/scholar-home.png" alt="Scholar home page of a demonstration account"> | <img src="docs/screenshots/forms.png" alt="Forms available to a scholar"> |
| **Institute publications** | **Undergraduate research fellowship** |
| <img src="docs/screenshots/publications.png" alt="Institute publications dashboard"> | <img src="docs/screenshots/urf.png" alt="Fellowship projects and rounds"> |

### Mobile app

<div align="center">
<img src="docs/screenshots/mobile-forms.png" alt="Forms in the mobile app" width="260">
<img src="docs/screenshots/mobile-attendance.png" alt="Attendance in the mobile app" width="260">
<img src="docs/screenshots/mobile-courses.png" alt="Courses in the mobile app" width="260">
</div>

## How it works

```mermaid
flowchart TB
    W[React web client] -->|REST over HTTPS, bearer token| A
    M[Flutter mobile app] -->|REST over HTTPS, bearer token| A
    subgraph A[Laravel API]
        V[Server-described pages and forms]
        E[Workflow engine]
        R[Role and capability checks]
        N[Notifications and audit trail]
    end
    A --> D[(MySQL and private file store)]
    A --> X[Google OAuth and Calendar, Turnstile, SMTP, Scopus, OpenAlex, Crossref]
```

- **Server-driven interface.** Each page and form is described once on the server, for the person reading it. Web and mobile render the same description.
- **One workflow engine.** Each form type carries an ordered list of approving roles. A rejection is a recorded step that returns the form with its reason.
- **Access decided on the server.** Fourteen roles with department scoping; documents sit in private storage and open only after a check. A person with several roles switches between them.
- **Notifications after commit.** A failed email never blocks an approval.

Roles: administrator, Dean of Research and Sponsored Projects, Associate Dean (RDC), Vice Chancellor, Pro-Vice Chancellor, Doctoral Research Advisor, Head of Department, PhD Coordinator, faculty supervisor, doctoral committee member, external expert, clerk, PhD scholar and undergraduate fellow.

More detail: [Architecture](docs/architecture.md).

## Tech stack

| Layer | Technology |
|---|---|
| Web | React 18, React Router 6, Vite, Tailwind CSS, React Hook Form |
| Mobile | Flutter, on the same REST API |
| Server | Laravel 11, PHP 8.2, Laravel Sanctum |
| Database | MySQL 8 with versioned migrations |
| Integrations | Google OAuth and Calendar, Cloudflare Turnstile, Gmail SMTP, Elsevier Scopus, OpenAlex, Crossref |
| Testing | PHPUnit, Vitest, Testing Library |
| Delivery | GitHub Actions triggers a Jenkins build and deploy on the institute server, behind Nginx |

## By the numbers

| Measure | Value |
|---|---|
| Server code | 47,197 lines |
| Web client code | 26,012 lines |
| Database | 197 migrations, 85 tables |
| Tests | 789 methods in 160 files; no failures in the full run of 3 December 2026 |
| List and dashboard response | 0.2 to 0.4 s on the server |
| Recommender latency | 0.08 s median over 534 faculty |

## Team

Capstone project CPG 2026-173, Computer Science and Engineering Department, TIET.

**Mentor:** Dr. Tarunpreet Bhatia, Associate Professor, CSED.

**Capstone team:** Sakshham Bhagat, Manjot Kaur, Saumil Makkar, Arnav Raj Singh and Ishwin.

**Also built by:** Aadi Jain, Abhinav Jain, Akarsh Srivastava and Nandini Jain.

## Contact

Open an issue on this repository, or find the team on the portal's [Team page](https://researchhub.thapar.edu/team).

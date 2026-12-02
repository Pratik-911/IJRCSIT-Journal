<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,30:1a1b27,60:7B1FA2,100:9C27B0&height=200&section=header&text=IJRCSIT%20Journal&fontSize=40&fontColor=ffffff&animation=fadeIn&fontAlignY=35&desc=International%20Journal%20of%20Research%20in%20Computer%20Science%20%26%20IT&descSize=15&descAlignY=55" />

<br/>

![Status](https://img.shields.io/badge/Status-Live-7B1FA2?style=for-the-badge)
![NDA](https://img.shields.io/badge/Source-NDA%20Protected-red?style=for-the-badge&logo=lock&logoColor=white)
![Type](https://img.shields.io/badge/Type-Academic%20Publishing-9C27B0?style=for-the-badge)

<br/>

*Full journal management system — paper submission, peer review, editorial workflow, and issue publishing.*
*Source code is private under NDA — this repo documents the architecture, features, and my contributions.*

</div>

---

## Overview

**IJRCSIT** (International Journal of Research in Computer Science & Information Technology) is a complete academic journal management platform handling the end-to-end publishing workflow — from manuscript submission through double-blind peer review to final publication.

The system serves editors, reviewers, and authors with distinct role-based interfaces, managing the complex workflow of academic peer review while maintaining reviewer anonymity and editorial control.

---

## Architecture

```
┌────────────────────────────────────────────────────────────────┐
│                        IJRCSIT JOURNAL                          │
│                                                                  │
│   ┌───────────┐  ┌───────────────┐  ┌───────────────────┐      │
│   │  Author    │  │  Reviewer     │  │  Editor / Admin   │      │
│   │  Portal    │  │  Portal       │  │  Dashboard        │      │
│   └─────┬─────┘  └──────┬────────┘  └────────┬──────────┘      │
│         │               │                     │                  │
│         └───────────────┼─────────────────────┘                  │
│                         │                                        │
│   ┌─────────────────────▼──────────────────────────────────┐    │
│   │                  PHP Backend                             │    │
│   │                                                          │    │
│   │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │    │
│   │  │  Submission   │  │  Review      │  │  Publishing  │  │    │
│   │  │  Engine       │  │  Workflow    │  │  Engine      │  │    │
│   │  └──────────────┘  └──────────────┘  └──────────────┘  │    │
│   │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │    │
│   │  │  Reviewer    │  │  Email       │  │  Journal     │  │    │
│   │  │  Management  │  │  Automation  │  │  Insights    │  │    │
│   │  └──────────────┘  └──────────────┘  └──────────────┘  │    │
│   └─────────────────────┬──────────────────────────────────┘    │
│                         │                                        │
│   ┌─────────────────────▼──────────────────────────────────┐    │
│   │                   MySQL Database                         │    │
│   │  Papers · Reviews · Users · Issues · Settings            │    │
│   └─────────────────────────────────────────────────────────┘    │
│                                                                  │
│   ┌───────────────────┐  ┌───────────────────────────────┐      │
│   │  cPanel Hosting   │  │  Bootstrap Frontend           │      │
│   │  (Shared/VPS)     │  │  (Responsive UI)              │      │
│   └───────────────────┘  └───────────────────────────────┘      │
└────────────────────────────────────────────────────────────────┘
```

---

## Tech Stack

<div align="center">

| Layer | Technology |
|-------|-----------|
| **Backend** | ![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white) |
| **Database** | ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) |
| **Frontend** | ![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=flat-square&logo=bootstrap&logoColor=white) ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white) |
| **Hosting** | ![cPanel](https://img.shields.io/badge/cPanel-FF6C2C?style=flat-square&logo=cpanel&logoColor=white) |
| **Email** | ![SMTP](https://img.shields.io/badge/SMTP-EA4335?style=flat-square&logo=gmail&logoColor=white) (automated notifications) |

</div>

---

## Key Features

### Paper Submission
- Multi-step submission form with metadata collection (title, abstract, keywords, authors)
- File upload with format validation (PDF, DOCX)
- Automatic submission acknowledgment emails
- Submission tracking with unique paper IDs

### Double-Blind Peer Review
- **Reviewer assignment** — Editors assign reviewers based on expertise
- **Anonymity preservation** — Author identity hidden from reviewers and vice versa
- **Review forms** — Structured evaluation with criteria-based scoring
- **Multiple review rounds** — Support for revision and re-review cycles
- **Reviewer database** — Manage reviewer pool with expertise tags

### Editorial Workflow
```
Submission → Initial Screening → Reviewer Assignment → Peer Review
     → Decision (Accept / Revise / Reject) → Revision → Final Decision
     → Copyediting → Publication
```

### Journal Management
- **Issue management** — Create volumes, issues, and assign papers
- **Journal Insights** — Analytics on submissions, acceptance rates, review turnaround
- **Admin settings** — Configure review criteria, email templates, submission guidelines
- **Aims & Scope** — Editable journal information pages
- **APC management** — Article processing charge configuration

### Email Automation
- Submission confirmations to authors
- Review invitations to reviewers
- Decision notifications with reviewer comments
- Reminder emails for pending reviews
- Publication notifications

---

## My Role

**Full-Stack Developer**

- Built the complete journal management system from scratch
- Designed the database schema for the multi-stage peer review workflow
- Implemented the double-blind review system with role-based access control
- Created the reviewer management module with expertise matching
- Built the Journal Insights analytics dashboard
- Developed email automation pipeline for all workflow stages
- Deployed and maintained on cPanel hosting
- Managed ongoing feature additions and bug fixes

---

<div align="center">

<sub>Source code is proprietary and protected under NDA. This repository serves as a technical portfolio piece.</sub>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,30:1a1b27,60:7B1FA2,100:9C27B0&height=100&section=footer" />

</div>

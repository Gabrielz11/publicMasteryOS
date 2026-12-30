# MasteryOS

**A private, multi-user study platform: plans, focus sessions, a question bank with spaced repetition, and mock exams.**
Built with Java 21, Spring Boot, PostgreSQL and a dependency-free JavaScript frontend.

🇧🇷 [Leia em português](README.pt-BR.md)

![MasteryOS overview: daily totals, focus timer, goals and study plan](screenshots/overview.png)

> [!NOTE]
> This is the **public showcase** of a private project. It has the architecture, the main engineering decisions and screenshots. The source code, the address of the running system and its configuration stay private. Every screenshot shows the real interface with **fictional data**.

## At a glance

| | |
|---|---|
| **Backend** | Java 21, Spring Boot 3.5, Spring Security, JDBC, Flyway |
| **Database** | PostgreSQL with row level security and JSONB |
| **Frontend** | Vanilla JavaScript (ES modules), no runtime dependencies, installable PWA, English and Portuguese |
| **Sign-in** | Cloudflare Access; the backend validates the signed token itself on every request |
| **Tests** | 432 automated tests: 225 frontend, 98 backend unit, 109 integration against real PostgreSQL containers |
| **Delivery** | Docker, GitHub Actions |
| **Status** | Running privately in the cloud since December 2026 |

## What I would show in an interview

- **Isolation in two layers.** Each query filters by the signed-in user, and PostgreSQL row level security enforces the same rule if a query ever forgets. [Details](docs/decisions.md#1-enforce-user-isolation-in-the-database-too)
- **No silent overwrites.** Two devices editing the same workspace get an explicit conflict, not a lost update. [Details](docs/decisions.md#2-optimistic-locking-for-the-workspace)
- **History that stays true.** Editing a question creates a new version; past attempts keep the one that was answered. [Details](docs/decisions.md#3-version-questions-instead-of-editing-them)
- **Safe retries.** Repeating a request does not record an answer or a review twice. [Details](docs/decisions.md#4-idempotent-writes-and-serialized-sessions)
- **Refusing to start when unsafe.** Missing authentication settings or an unverified database connection stop the application in production. [Details](docs/decisions.md#5-fail-at-startup-not-in-production)

## Architecture

```mermaid
flowchart LR
    U([Browser / PWA]) --> A[Access gateway<br/>sign-in]
    A --> F[Static frontend<br/>ES modules]
    A --> P[Edge proxy<br/>API requests only]
    P --> B[Spring Boot API<br/>validates the token again]
    B -->|verified TLS| D[(PostgreSQL<br/>row level security)]
```

More in [docs/architecture.md](docs/architecture.md): components, request flow, data model, tests and trade-offs.

## Screens

| Study plan | Daily schedule |
|---|---|
| ![Study plan with modules, progress and exam target](screenshots/plan.png) | ![Schedule with time blocks and workload per subject](screenshots/schedule.png) |
| **Answering a question, with FSRS review** | **Question bank** |
| ![Answered question with explanation and review rating](screenshots/question-session.png) | ![Question bank with search and filters](screenshots/questions-bank.png) |
| **Mock exams** | **Performance** |
| ![Mock exam setup and past results](screenshots/questions-exams.png) | ![Accuracy by subject](screenshots/questions-stats.png) |
| **History** | **Dark theme** |
| ![Study time by subject and saved sessions](screenshots/history.png) | ![Overview in the dark theme](screenshots/overview-dark.png) |

<details>
<summary>Mobile</summary>

<img src="screenshots/mobile.png" alt="Overview on a phone" width="320">

</details>

## Author

**Gabriel Vaz Aires**, backend software engineer · [LinkedIn](https://www.linkedin.com/in/gabrielvazaires/) · [GitHub](https://github.com/Gabrielz11)

Recruiters and interviewers: I am happy to walk through the code and the running system in a call.

© 2026 Gabriel Vaz Aires. All rights reserved. The text and images here are for viewing; no license to reuse them is granted.

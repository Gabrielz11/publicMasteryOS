# Architecture

This document explains how MasteryOS is built and why. It leaves out addresses, configuration, endpoint lists and the full schema on purpose.

## Components

| Component | Responsibility |
|---|---|
| **Access gateway** | Signs people in and issues a signed token. Only approved accounts get through. |
| **Frontend** | Single-page application in plain ES modules, with no build step and an offline shell. |
| **Edge proxy** | Forwards API requests only, with an allowlist of headers, a body size limit and timeouts. It makes no identity decisions. |
| **API** | Spring Boot service. Validates the token, applies the business rules and owns the transactions. Stateless. |
| **PostgreSQL** | Source of truth. Also enforces who can see each row. |

The same application runs locally with Docker Compose, where the server refuses to combine its login-free mode with production settings.

## Path of a request

```mermaid
sequenceDiagram
    actor U as User
    participant E as Gateway + edge proxy
    participant A as Spring Boot API
    participant D as PostgreSQL
    U->>E: Save workspace (revision 7)
    E->>A: Forward with signed token
    A->>A: Check signature, issuer, audience, expiry
    A->>A: Validate the content
    A->>D: Begin, act as this user only
    A->>D: Update where revision = 7
    alt Revision still 7
        D-->>A: 1 row
        A-->>U: Saved (revision 8)
    else Changed on another device
        D-->>A: 0 rows
        A-->>U: Conflict, nothing overwritten
    end
```

The user always comes from the validated token, never from the request body or URL.

## Data model

```mermaid
erDiagram
    USER ||--|| WORKSPACE : owns
    USER ||--o{ PRACTICE_SESSION : starts
    USER ||--o{ REVIEW_CARD : schedules
    QUESTION ||--|{ QUESTION_VERSION : has
    PRACTICE_SESSION ||--|{ SESSION_ITEM : contains
    QUESTION_VERSION ||--o{ SESSION_ITEM : "is answered in"
    SESSION_ITEM ||--o{ ATTEMPT : records
    QUESTION ||--o{ REVIEW_CARD : "is reviewed by"
```

*Conceptual view, simplified.*

There are two kinds of data, with different rules:

- **Shared catalog:** published questions are visible to everyone. Only the author can edit or delete one.
- **Personal data:** workspace, sessions, attempts, reviews, favorites and notes belong to one user and are protected by row level security.

The workspace (plans, goals, schedule, study log) is a validated JSONB document. Question data is relational, because it needs history, filtering and statistics.

## Practice and spaced repetition

- 14 question formats, including single and multiple choice, matching, ordering, code reading and flashcards.
- Mock exams with deadlines controlled by the server. Reading an overdue session does not change it; finishing is an explicit action.
- Reviews use **FSRS-5**, implemented as a pure function: the same card, rating and time always give the same next date, which makes it simple to test.

## Tests

| Suite | Tests | Covers |
|---|---:|---|
| Frontend | 225 | State, conflicts, expired sign-in, proxy, service worker, translations |
| Backend unit | 98 | HTTP contracts, token validation, content validation, scheduling, grading |
| Backend integration | 109 | Migrations, isolation between two users, concurrency, deadlines, verified TLS |

Counts from the CI run of December 24, 2026. Integration tests start disposable PostgreSQL containers. CI also fails if any test is skipped, and its third-party actions are pinned to exact commits.

## Known trade-offs

| Choice | Gain | Cost |
|---|---|---|
| Free hosting tiers | No fixed cost for a small private system | The API sleeps when idle; the interface shows that it is waking up |
| Workspace as one JSONB document | Simple saves and backups, atomic updates | A conflict covers the whole workspace, not one field |
| No frontend framework | No build step, few dependencies to update | More rendering code to maintain by hand |
| No public demo | Nothing exposed to strangers | Visitors rely on these screenshots or a live walkthrough |

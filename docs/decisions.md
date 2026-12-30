# Engineering decisions

Each entry has the problem, the choice and what it costs.

## 1. Enforce user isolation in the database too

**Problem.** With filters only in application code, one forgotten `WHERE` exposes another person's data.

**Decision.** Queries filter by user **and** PostgreSQL row level security applies the same rule. Each transaction switches to a restricted role that sees only the current user's rows. The switch ends with the transaction, so a pooled connection never carries it to the next request.

**Cost.** Personal data must be accessed inside a transaction, through one component. That component rejects calls without a transaction and nested calls. Integration tests with two users check the isolation.

## 2. Optimistic locking for the workspace

**Problem.** The same account is open on a laptop and a phone. The last save would erase the other one.

**Decision.** Every workspace has a revision number. A save applies only if the revision is the one that was loaded; otherwise the user is told about the conflict. A save is also refused if a different person has signed in since the page was loaded.

**Cost.** The user sometimes has to reload and repeat a change. That is better than losing data without noticing.

## 3. Version questions instead of editing them

**Problem.** If a question is corrected, what happens to answers given to the old text?

**Decision.** Any change to the content or grading creates a new version. Open sessions and past attempts keep theirs. Deletion is logical, so history and statistics stay correct.

**Cost.** More rows, and queries that must select the right version.

## 4. Idempotent writes and serialized sessions

**Problem.** Slow networks and double clicks repeat requests. A repeated answer would distort statistics and the review schedule.

**Decision.** Answers and reviews carry an idempotency key, so a repetition returns the original result. Concurrent actions on the same session run one at a time, using database locks.

**Cost.** Lock order needs care to avoid deadlocks, and has its own concurrency tests.

## 5. Fail at startup, not in production

**Problem.** A wrong setting can quietly disable a protection.

**Decision.** In production the application does not start without its authentication settings, or if the database connection is not encrypted **and** verified against a trusted certificate. The login-free development mode refuses to run in the hosted environment.

**Cost.** Deployment is stricter: a mistake stops the release instead of becoming a silent risk.

## 6. Validate identity in the backend, even behind a gateway

**Problem.** A gateway protects only the traffic that passes through it.

**Decision.** The API checks the token's signature, issuer, audience and expiry on every request. The proxy in front of it has no authority over identity.

**Cost.** The backend depends on the gateway's public keys. If they are unavailable, requests are denied.

## 7. An offline shell that never mixes versions

**Problem.** A service worker can serve old JavaScript with a new page and break the application.

**Decision.** The offline copy is installed completely or not at all, after checking that all files belong to the same version.

**Cost.** The version fingerprint must be updated when a file changes; a test fails if it is not.

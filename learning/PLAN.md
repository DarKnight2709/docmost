# Backend and AI engineering plan, using Docmost

**Pace:** 16 weeks, 10–12 hours a week.
**Assumes:** basic TypeScript, SQL and Git.
**Goal:** reason about a production backend like an experienced engineer, then build the AI backend that this checkout lacks.

## Contents

- [Why this project](#why-this-project)
- [Rules](#rules)
- [How we work: intern and mentor](#how-we-work-intern-and-mentor)
- [Weekly rhythm](#weekly-rhythm)
- [Sprint roadmap](#sprint-roadmap)
- [Sprint 0 tickets](#sprint-0-tickets)
- [Setup](#setup)
- [Phase 1: Read like an engineer (weeks 1–2)](#phase-1-read-like-an-engineer-weeks-12)
- [Phase 2: Databases and permissions (weeks 3–5)](#phase-2-databases-and-permissions-weeks-35)
- [Phase 3: Reliability (weeks 6–8)](#phase-3-reliability-weeks-68)
- [Phase 4: Security and testing (week 9)](#phase-4-security-and-testing-week-9)
- [Phase 5: Build the AI backend (weeks 10–15)](#phase-5-build-the-ai-backend-weeks-1015)
- [Phase 6: Turn it into experience (week 16)](#phase-6-turn-it-into-experience-week-16)
- [Scorecard](#scorecard)
- [Ticket log](#ticket-log)
- [Templates](#templates)

## Why this project

Docmost has the problems that tutorials skip: real-time editing, nested permissions, background jobs, full-text search and several server processes.

It also has a useful gap. The AI backend lives in the private `ee` submodule, so this checkout has the surroundings without the implementation:

| Already here | Missing, so you build it |
|---|---|
| Code that publishes to `AI_QUEUE` | The worker that consumes it |
| `ai_chats` and `ai_chat_messages` tables | Chat service and endpoints |
| [embeddings.types.ts](../apps/server/src/database/types/embeddings.types.ts) | The `page_embeddings` table |
| `ai`, `@ai-sdk/*`, `pgvector` and the MCP server SDK in `package.json` | Any server code that imports them |

When this plan was written, 13 AI jobs were sitting unprocessed in the local Redis.

## Rules

1. **Predict before you run.** Write the prediction, test it, then explain any difference.
2. **Struggle for 45 minutes before asking AI.** Through week 9, AI may critique your work but not write it. From week 10 it may write boilerplate, but you must be able to explain every line.
3. **Design before building.** One page, using the [template](#design-note).
4. **Measure every claim.** "Faster" needs before and after numbers, plus the data size.
5. **Break things only on a disposable database.**
6. **Try before you look.** When studying a commit, read the problem and design your fix before viewing the diff.

## How we work: intern and mentor

This is a simulated internship on a real codebase. You are the backend/AI intern. Claude is your PM (what and why), tech lead (design and code review) and on-call partner (incidents).

**Each ticket moves through these states:**

`Ready → Clarify → Design → Build → Review → Done`

| State | You | Mentor |
|---|---|---|
| Clarify | Ask questions and restate the problem in your own words | Answers as a PM would, and may say "I don't know, find out" |
| Design | Write a design note and an estimate | Challenges it; no code until approved. Small tickets skip this |
| Build | Work on branch `<ticket>-short-name`, with small commits and tests | Gives hints only when asked |
| Review | Open a PR in your fork, then say "review ONB-3" | Reads the real diff and either requests changes or approves |
| Done | Answer two follow-up questions, record the actual time | Closes the ticket and scores it |

**Say these to start something**

| Message | What happens |
|---|---|
| "next task" | You get the next ticket |
| "standup: yesterday, today, blocked" | Short feedback, and a blocker is escalated or sent back to you |
| "hint" | One step up the hint ladder |
| "review ONB-3" | Code review of that branch |
| "demo" | Sprint demo and hard questions |
| "start incident" | A simulated outage, on a disposable database only |
| "1:1" | Honest feedback and scorecard |

**Hint ladder.** Each hint moves up one step: (1) a question, (2) where to look, (3) the concept, (4) the approach, (5) the solution. Record the highest step you used. At step 5 you solve a variation alone before the ticket closes.

**Tickets are deliberately imperfect.** They describe a symptom or a user's need, not the fix. Some omit a requirement, some conflict with another, and some should be pushed back on. Priorities may change mid-sprint. The phase sections below are your study guide, so read each one only when its sprint starts.

**What the mentor won't do:** write your solution, approve work without reading the diff, lower the bar to be kind, or act on your fork or database without asking.

**Review blocks on:** incorrect behaviour, missing permission checks, no test that fails without the change, claims without numbers, or a change you can't explain.

### What this can't give you

- **It isn't employment.** On a CV, put it under Projects as "independent fork of Docmost". Don't list a company, a job title or Claude as a manager or reference.
- **AI feedback can be wrong.** Ask for evidence, test it, and disagree when you have grounds.
- **There are no real users or teammates.** Make up some of that with the upstream PR, by asking people to try your build, and by having a human engineer review your work at least twice.
- **Keep applying for internships.** Don't wait for week 16. Your first interview-ready story should exist after Sprint 3.

## Weekly rhythm

| Session | Time | What to do |
|---|---|---|
| Read | 2 h | Trace the code and write questions |
| Predict and experiment | 3 h | Test predictions, record surprises |
| Build | 4 h | Design, code, test |
| Write | 1 h | Journal entry and diagram |
| Defend | 1 h | Explain it aloud and answer hostile questions |

## Sprint roadmap

Sprint 0 takes a few days. After that, each sprint is two weeks and ends with a demo and a 1:1.

| Sprint | Weeks | Product goal | Ticket prefix | Expected of you by the end |
|---|---|---|---|---|
| 0 | Before 1 | Ready to contribute safely | ONB | Works safely |
| 1 | 1–2 | Understand the system | ARC | Explains the code |
| 2 | 3–4 | Make it fast and prove who can see what | DB | Measures, then changes |
| 3 | 5–6 | Fix search and tame the queues | REL | Owns a bug from report to fix |
| 4 | 7–8 | No lost work, even in a crash | REL | Designs for failure |
| 5 | 9–10 | Trustworthy tests, and an AI baseline | SEC, AI | Says what "good" means before building |
| 6 | 11–12 | Pages become searchable by meaning | AI | Builds a data pipeline |
| 7 | 13–14 | Users can ask questions, safely | AI | Weighs safety against usefulness |
| 8 | 15–16 | Ready for production, then shown to others | OPS | Defends the whole system |

**Performance reviews** come after sprints 2, 5 and 8. Each covers evidence, strengths, one main weakness, and whether a team would trust you with a bigger task.

## Sprint 0 tickets

Later sprints are issued one ticket at a time.

### ONB-1: Contribute without risk

**From:** Tech lead · **Estimate:** yours to give

> Last month someone pushed a password to a shared branch. I don't want that again. Set up your workspace so that you can work on this repo without that being possible by accident.

**Acceptance criteria**
- [ ] Your fork exists, and you can't push to the official repo by mistake
- [ ] Your local password and the install's lockfile change can't end up in a commit by accident
- [ ] You can show how you tested both

### ONB-2: Prove that we can recover

**From:** Tech lead · **Depends on:** nothing

> We have backups. Nobody has restored one. Are we safe?

**Acceptance criteria**
- [ ] A backup restored into a *new* database, with the original untouched
- [ ] Evidence that the data matches, beyond "it didn't error"
- [ ] A list of what that backup does **not** protect

### ONB-3: Help the next intern

**From:** PM · **Depends on:** ONB-1

> Setting up took you a while and you hit several traps. Make it take the next person 30 minutes.

**Acceptance criteria**
- [ ] A setup guide in `learning/`, covering the traps you actually hit
- [ ] Contains no secrets
- [ ] Followed from a fresh clone, with the time recorded
- [ ] Submitted as your first PR in your fork

### ONB-4: What's already broken?

**From:** Tech lead · **Depends on:** nothing

> I hear the tests don't all pass. I need to know whether I can trust them before anyone changes code.

**Acceptance criteria**
- [ ] Baseline recorded, with the command and environment
- [ ] Three failures explained to the root cause, not just the error message
- [ ] A recommendation: what should we do about them, and what would you leave alone?

Classifying the rest is a week 9 ticket.

## Setup

Sprint 0 covers these. Use this list as reference.

- [ ] **Fork the repo.** `origin` is the official repository, so add your fork as a separate remote and work on branches.
- [ ] **Keep secrets out of commits.** `docker-compose.yml` holds a local database password. Also leave out the `pnpm-lock.yaml` change that the install made.
- [ ] **Decide where this folder lives.** `learning/` isn't ignored by Git. Commit it to your fork if you like, but leave it out of upstream PRs.
- [ ] **Practise a backup and restore** before breaking anything:

  ```powershell
  docker compose exec db pg_dump -U docmost -d docmost -Fc -f /tmp/docmost.dump
  docker compose cp db:/tmp/docmost.dump ./data/docmost.dump
  ```

  Create the `data` folder first if it doesn't exist. It's ignored by Git. Work out the restore yourself, into a *new* database, and prove that it worked.
- [ ] **Never run** `docker compose down -v` on a database you care about. It deletes the volumes.
- [ ] **Record your test baseline.** From `apps/server`:

  ```powershell
  pnpm exec jest --silent
  ```

  On Windows with Node 24, when this plan was written: 1,731 passed, 20 failed, 1 skipped; 19 of 144 suites failed. It took about 8 minutes. These failures existed before you changed anything.
- [ ] **Know the license.** The core is AGPL-3.0: if you let others use a modified version over a network, you must offer them its source. `apps/server/src/ee`, `apps/client/src/ee` and `packages/ee` are under a separate enterprise license. Don't copy from them.

---

## Phase 1: Read like an engineer (weeks 1–2)

### Week 1: One keystroke

Follow a character from the browser to Postgres.

**Read**
- [collaboration.gateway.ts](../apps/server/src/collaboration/collaboration.gateway.ts)
- [authentication.extension.ts](../apps/server/src/collaboration/extensions/authentication.extension.ts)
- [persistence.extension.ts](../apps/server/src/collaboration/extensions/persistence.extension.ts)
- [history.processor.ts](../apps/server/src/collaboration/processors/history.processor.ts)

**First task (90 minutes). Answer without running anything:**
1. Two users type in the same paragraph at once. Which lines handle it?
2. The database is down for 30 seconds. What happens to their text?
3. The server loses power two seconds after a keystroke. What's lost, and why?

Then test 1 and 2. Use `docker compose stop db` and `docker compose start db`.

**Think deeper**
- Why store a page as `ydoc`, `content` and `textContent`? Which is the source of truth?
- Why take a row lock if Yjs already merges conflicts?
- What does `jobId: page.id` with a delay achieve?
- The contributors are kept in an in-memory `Map`. When is that wrong?

**Deliver**
- [ ] Predictions and observations
- [ ] Sequence diagram from keystroke to disk

### Week 2: One request, and the data model

Trace a login: controller, service, repo, JWT, cookie, then the next authenticated request.

**Read**
- [auth.service.ts](../apps/server/src/core/auth/services/auth.service.ts)
- [token.service.ts](../apps/server/src/core/auth/services/token.service.ts)
- [jwt.strategy.ts](../apps/server/src/core/auth/strategies/jwt.strategy.ts)
- [migrations](../apps/server/src/database/migrations)

**Think deeper**
- Why UUID v7 instead of v4 or a sequence? What does each do to a B-tree index?
- Where is one workspace separated from another? What if a developer forgets the filter?
- How is a session revoked, if JWTs are stateless?
- Which foreign keys cascade, and which would be dangerous if they did?

**Deliver**
- [ ] Diagram of the 12 most important tables, drawn from memory and then corrected
- [ ] Design note: would you use Postgres row-level security here?

**Gate:** explain both traces on a whiteboard for 10 minutes without notes.

---

## Phase 2: Databases and permissions (weeks 3–5)

### Week 3: Postgres under load

Write a repeatable seed script: 200 users, 20 spaces, 100,000 pages at mixed depths, and a skewed permission distribution. Use a separate database.

**Experiments**
- Run `EXPLAIN (ANALYZE, BUFFERS)` on search, the page tree and a permission query.
- Drop an index, predict the new plan, check, then restore it.
- Make two transactions deadlock, then fix it by changing the lock order.
- Compare keyset and offset pagination at page 1 and page 2,000.

**Commits to study (design your own fix first)**
- `0db3b309` rebuild tsvectors only when the text changes
- `870b71d2` search limit and performance

**Deliver**
- [ ] Seed script
- [ ] Before and after table: p50, p95, buffers, rows

### Week 4: Authorization

**Read**
- [space-ability.factory.ts](../apps/server/src/core/casl/abilities/space-ability.factory.ts)
- [page-permission.repo.ts](../apps/server/src/database/repos/page/page-permission.repo.ts)

**Think deeper**
- Why are both CASL and recursive SQL needed?
- If a page has two restricted ancestors, who can read it?
- Study `f758091b`, which caches permission lookups. How long can access survive revocation?
- Would a materialized access table be better? What would keep it correct?

**Deliver**
- [ ] Test matrix: role × group × restricted ancestor × action
- [ ] Integration tests for it, against real Postgres

### Week 5: Find and fix a flaw

In [search.service.ts](../apps/server/src/core/search/search.service.ts), compare where `limit` is applied (line 104) with where page permissions are filtered (lines 177–188).

- What does a user who can read 1% of the pages get? What about the second page?
- Does the same pattern appear elsewhere in the file?
- Reproduce it, then benchmark three designs.

**Deliver**
- [ ] Failing test
- [ ] Chosen fix, with numbers
- [ ] Design note covering the two you rejected

**Gate:** defend your fix against "why not just fetch more rows and filter?"

---

## Phase 3: Reliability (weeks 6–8)

### Week 6: Queues

**Read:** [queue.module.ts](../apps/server/src/integrations/queue/queue.module.ts) and three processors.

**Think deeper**
- `AI_QUEUE` uses `attempts: 1` and `removeOnFail: true`. When is that sensible, and when is it data loss?
- What happens over time to a queue nobody consumes, when Redis uses `noeviction`?
- Which processors are safe to run twice? Prove it.

**Deliver**
- [ ] Table: queue, producer, consumer, retry policy, idempotent?, effect of loss
- [ ] Test that delivers one job twice

### Week 7: The job that was never sent

The hardest exercise before the capstone. In `persistence.extension.ts`, the transaction commits at line 215 and the AI job is added at line 293.

- The process dies in between. Is the job ever sent?
- Trace the **next** save, especially line 165, before answering.
- Reproduce it deterministically.

Then build a **transactional outbox**: table, relay, retries, idempotent consumer and cleanup.

**Must survive**
- [ ] Crash after commit, before enqueue
- [ ] Crash after enqueue, before marking as sent
- [ ] Two relays running at once
- [ ] Redis unavailable for five minutes

**Think deeper:** why is exactly-once *delivery* the wrong goal?

### Week 8: More than one server

Run two backend instances. Study [redis-sync](../apps/server/src/collaboration/extensions/redis-sync/redis-sync.extension.ts) and commit `74e91554`.

- Why server affinity instead of plain pub/sub?
- Kill the instance that owns a document while someone types. What's lost?
- Cut one instance off from Redis. Can two owners exist?

**Deliver**
- [ ] Failure table: fault, expected, observed
- [ ] Postmortem using the [template](#postmortem)

**Gate:** someone names a random failure, and you say what breaks, how you'd notice and how it recovers.

---

## Phase 4: Security and testing (week 9)

**SSRF.** Write your own guard before opening [outbound-url.guard.ts](../apps/server/src/integrations/outbound/outbound-url.guard.ts). Compare DNS rebinding, redirects, IPv6 and cloud metadata addresses.

**Broken tests.** [auth.service.spec.ts](../apps/server/src/core/auth/services/auth.service.spec.ts) only checks that the service exists, and **it currently fails**, as does `auth.controller.spec.ts`.
- Classify all 19 failing suites by root cause: bad setup, environment, or real bug.
- Replace the auth spec with tests that would catch real auth bugs.
- Break the code by hand and confirm that your tests fail.

**CI.** The only workflow in the repo is the release one. In your fork, add one that runs tests and migrations against real Postgres and Redis. Known failures must be listed explicitly, so new ones still fail the build. The server's `lint` script uses `--fix` and rewrites files, so use a non-fixing command in CI.

**Deliver**
- [ ] Threat model for login, sharing and file upload
- [ ] Failing-suite classification
- [ ] Auth tests that survive your sabotage
- [ ] Working CI

If you find a real vulnerability, report it to the maintainers privately.

---

## Phase 5: Build the AI backend (weeks 10–15)

Build in your own module, such as `apps/server/src/core/my-ai`, with your own UI.

**Before week 11:** the `postgres:18` image has no pgvector. Use `pgvector/pgvector:pg18` with a **separate** volume. Set a provider spending cap or use a local model through `@ai-sdk/openai-compatible`. Never send private data.

### Targets

- **Zero permission leaks**, proven by tests: results, citations, caches, logs and chat history, including after access is revoked.
- **Better retrieval:** hybrid search beats the keyword baseline by a target you fix in week 10, on held-out questions.
- **No lost updates:** stopping the worker for 10 minutes loses nothing.
- **Honest answers:** unanswerable questions are refused at a rate you set in advance.

### Week 10: Evaluation first

- [ ] 60 questions with known source pages, including at least 12 unanswerable and 12 whose answer the asking user can't access
- [ ] Split: 40 for development, 20 held out until week 15
- [ ] Script for Recall@k, MRR and p95 latency
- [ ] Baseline score for existing keyword search

**Think deeper:** how could this evaluation set mislead you?

### Week 11: Ingestion

- [ ] Consumer for `AI_QUEUE`, fed by your outbox
- [ ] Chunking that respects headings, using `content` rather than only `textContent`
- [ ] Embeddings table with model name and dimensions
- [ ] Re-embed only changed chunks, using content hashes
- [ ] Handle duplicate, late and out-of-order jobs, and deletes that arrive mid-embedding
- [ ] Safe backfill for existing pages

**Think deeper:** how do you change embedding model with no downtime?

### Week 12: Permission-aware hybrid retrieval

- [ ] Vector search with HNSW
- [ ] Fusion with keyword search using RRF
- [ ] Three permission strategies compared: before, during and after the vector search
- [ ] Recall and latency for users who can read 1%, 10% and 100% of pages

**Think deeper:** why can an approximate index with a selective filter return too few rows? You met a relative of this bug in week 5.

### Week 13: RAG chat

- [ ] Streaming endpoint using the existing chat tables
- [ ] Citations checked against pages the user can read **now**
- [ ] Cancellation that stops the provider call
- [ ] "I don't know" when evidence is weak
- [ ] Defined behaviour for a disconnect, provider timeout and partial answer

**Think deeper:** a user loses access to a page they discussed yesterday. What should the old chat show?

### Week 14: Agent and MCP

- [ ] Search and read tools that run with the **user's** permissions
- [ ] One write tool that needs explicit approval
- [ ] Step, time and token limits
- [ ] MCP server exposing the same tools
- [ ] Ten prompt-injection pages as tests

**Think deeper:** why can't a better system prompt fully solve prompt injection?

### Week 15: Production

- [ ] Trace for each request: retrieval, prompt, model, tokens, cost
- [ ] Rate limits and per-workspace budgets
- [ ] Provider fallback and circuit breaker
- [ ] SLO, dashboard and one alert
- [ ] Load test until it breaks, and name the bottleneck
- [ ] Run the held-out questions once, and report the result whatever it is

**Gate:** a design review where you defend every target with evidence.

---

## Phase 6: Turn it into experience (week 16)

- [ ] **Upstream PR:** one small, tested fix. Check existing issues and the contribution process first.
- [ ] **Article:** "Permission-aware RAG" or "The job that was never sent".
- [ ] **Demo:** five minutes, including a failure and its recovery.
- [ ] **Two mock interviews:** one system design, one code deep dive.
- [ ] **CV bullets with measured results.** Describe it as work on a fork, not work at Docmost:

  > Built permission-aware hybrid RAG over 100k pages in a fork of Docmost, raising Recall@5 from X to Y at Z ms p95.

  > Found and fixed a lost-job failure using a transactional outbox, verified by crash tests.

---

## Scorecard

Score 0–3 each week. **Don't move on below 8 of 12.** If you fall behind, cut week 8 or 14, but never 5, 7, 10 or 12.

- **Explain:** teach it without notes
- **Predict:** say how it fails before testing
- **Defend:** argue it against a real alternative
- **Rebuild:** recreate the core without looking

| Week | Topic | Explain | Predict | Defend | Rebuild | Total |
|---|---|---|---|---|---|---|
| 1 | Keystroke | | | | | |
| 2 | Request and data model | | | | | |
| 3 | Postgres | | | | | |
| 4 | Authorization | | | | | |
| 5 | Search flaw | | | | | |
| 6 | Queues | | | | | |
| 7 | Outbox | | | | | |
| 8 | Multiple servers | | | | | |
| 9 | Security and testing | | | | | |
| 10 | Evaluation | | | | | |
| 11 | Ingestion | | | | | |
| 12 | Hybrid retrieval | | | | | |
| 13 | RAG chat | | | | | |
| 14 | Agent and MCP | | | | | |
| 15 | Production | | | | | |
| 16 | Experience | | | | | |

## Ticket log

| Ticket | Estimate | Actual | Highest hint step | Review rounds | Lesson |
|---|---|---|---|---|---|
| ONB-1 | | | | | |
| ONB-2 | | | | | |
| ONB-3 | | | | | |
| ONB-4 | | | | | |

## Templates

### PR description

```markdown
Ticket:
Problem:
Approach, and what I rejected:
How I tested it (including the test that failed before):
Risk and rollback:
Where I want the reviewer to look hardest:
```

### Journal entry

```markdown
# Week N: topic

Question:
Prediction:
Experiment:
Observed:
Why I was wrong (or why I was right for the wrong reason):
Still unclear:
```

### Design note

```markdown
# Title

Problem and evidence:
Constraints:
Option A:
Option B:
Decision and why:
What I give up:
How it fails:
How I would notice:
How I roll back:
What would change my mind:
```

### Postmortem

```markdown
# Incident title

Impact:
Timeline:
Root cause:
Why it wasn't caught earlier:
What went well:
Actions, each with a way to verify it:
```

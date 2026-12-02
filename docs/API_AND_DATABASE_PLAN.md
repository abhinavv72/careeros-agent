# API and Database Plan

Status: draft. It is based on the code in this repo (`jobpilot.py`, `candidate_kb.py`,
`email_diary_service.py`, `agent_server.py`). It was NOT based on the shared artifact,
which could not be read from this session. Reconcile with it once its content is available.

## 1. Current state (what exists)

One SQLite file in `data/` (WAL mode, `busy_timeout=60s`). Three code paths create tables on their own:

| Area | Tables | Created in |
|---|---|---|
| Jobs pipeline | `jobs`, `job_sources`, `application_queue`, `application_attempts`, `unknown_questions` | `jobpilot.connect()`, only when the DB file is new or empty |
| Candidate knowledge | `facts`, `employment`, `education`, `skill_usage`, `evidence_cards`, `question_templates`, `answer_blockers` | `candidate_kb.SCHEMA` |
| Diary and email | `job_diary`, `synced_emails` | `email_diary_service.init_diary_db()` |
| Agent runs | `agent_runs` | `agent_server` startup |

FastAPI (`agent_server.py`, about 1,400 lines) serves about 45 `/api/*` routes with no versioning,
no auth (bound to 127.0.0.1) and no response models.

### Problems to fix
1. **No migrations.** `jobpilot.connect()` creates the schema only when the DB is new, so adding a column to an existing DB does nothing. Four modules each own part of the schema.
2. **Status is free text.** `jobs.status`, `application_queue.status` and `application_attempts.status` are strings (`Discovered`, `Qualified`, `Queued`, `ManualReview`, `Applied`, `SkippedBlocked`, ...). `agent_server` startup repairs inconsistencies between them with raw `UPDATE`s. That is a sign the state model is not enforced.
3. **No foreign keys or constraints.** `job_id` columns are not declared as references, `PRAGMA foreign_keys` is not enabled, and there are no CHECK constraints on status.
4. **Timestamps are TEXT** in mixed formats (`isoformat()` with and without seconds).
5. **JSON in TEXT columns** (`aliases`, `skills`, `tags`) is fine for now but can't be queried.
6. **`jobs` mixes concerns:** raw listing, eligibility result, score and resume choice live in one row. A re-score overwrites the old one, so there is no history.
7. **No companies table.** `company` is a string repeated per job, and `job_diary.company` is a separate string that is never linked to `jobs`.
8. **Routes have no schema.** Handlers return ad-hoc dicts and there is no OpenAPI contract.

## 2. Target database design

Keep SQLite. The app is local-first and single-user, so no server database is needed. The same schema ports to Postgres if a hosted version is ever wanted.

```
companies(id, name UNIQUE, aliases_json, board_type, board_id, careers_url, created_at)

jobs(id, company_id FK, external_id, title, location, description, description_hash,
     source, source_url, apply_url, ats, posted_at, discovered_at,
     fingerprint UNIQUE, status CHECK(...), current_score_id FK NULL)
job_sources(job_id FK, source, url, discovered_at, UNIQUE(job_id,url))

job_scores(id, job_id FK, scored_at, score, priority, breakdown_json,
           eligible, eligibility_reason, resume_variant, matcher_version)

application_queue(job_id PK/FK, mode, status CHECK(...), attempts, next_attempt_at, error, created_at)
application_attempts(id, job_id FK, started_at, completed_at, status CHECK(...),
                     adapter, step, error, screenshot_path)
job_status_events(id, job_id FK, from_status, to_status, reason, actor, at)   -- audit log

questions(id, normalized UNIQUE, text, intent, created_at)
answers(id, question_id FK, scope, value, source, verification, version, updated_at)
answer_blockers(id, job_id FK, question_id FK, reason, needs, created_at, resolved_at)

-- candidate_kb tables stay as they are (facts, employment, education, skill_usage, evidence_cards)

job_diary(id, job_id FK NULL, company_id FK NULL, entry_type, ..., status, due_date, source, ...)
synced_emails(id, job_id FK NULL, company_id FK NULL, category, ..., received_at, synced_at)
agent_runs(id, action, status, started_at, completed_at, exit_code, log_path)

schema_migrations(version, applied_at)
```

Rules:
- `PRAGMA foreign_keys=ON` on every connection.
- Status columns use CHECK constraints from one enum list, kept in a single Python module.
- Every status change goes through one function that writes `job_status_events`. This replaces the repair `UPDATE`s in `agent_server` startup.
- Timestamps are UTC ISO-8601 with `Z`, produced by one helper.
- Indexes: `jobs(status, discovered_at)`, `job_scores(job_id, scored_at DESC)`, `application_queue(status, next_attempt_at)`, `application_attempts(job_id)`, `job_diary(status, due_date)`.

## 3. API design

Move routes into a `/api/v1` router split by resource. Add Pydantic request and response models so FastAPI publishes the OpenAPI document.

| Resource | Routes |
|---|---|
| Jobs | `GET /jobs` (filters, pagination), `GET /jobs/{id}`, `GET /jobs/{id}/attempts`, `GET /jobs/{id}/scores` |
| Job actions | `POST /jobs/{id}/approve`, `/reject`, `/manual-applied`, `/resume` |
| Queue | `GET /queue`, `POST /queue/{job_id}/retry` |
| Employers | `GET/POST /employers` |
| Questions and answers | `GET /questions`, `POST /questions/{id}/answer` |
| Profile and memory | `GET/PUT /profile`, `GET/POST /memory` |
| Runs | `POST /runs`, `GET /runs`, `GET /runs/{id}/log`, `POST /runs/stop` |
| Diary | `GET/POST/DELETE /diary/entries`, `POST /diary/sync-emails`, `GET /diary/emails` |
| Stats | `GET /stats/daily`, `GET /stats/tokens` |
| System | `GET /health` |

Conventions: plain-noun routes, a consistent error body `{error, detail}`, cursor pagination on list routes, and a long-running action returns a run id (as `/runs` does today). Keep the old `/api/*` paths working for one release, because `dashboard.html` calls them.

## 4. Phases

1. **Migrations first (no behaviour change).** Add `db/migrations/NNN_*.sql` plus a small runner that applies pending files and records them in `schema_migrations`. Put the existing schema in as `001_baseline`. Replace the scattered `CREATE TABLE IF NOT EXISTS` calls with it.
2. **Constraints and state.** Turn on foreign keys, add status CHECKs, add `job_status_events`, and route all status changes through one function. Delete the startup repair queries once the tests pass without them.
3. **Normalise.** Add `companies` and `job_scores`, backfill from `jobs`, and link diary and email rows.
4. **API v1.** Add the versioned routers and Pydantic models and have the dashboard use them. Keep the old paths as aliases.
5. **Split `agent_server.py`** into `routers/*.py` and `services/*.py` as part of phase 4, one resource at a time.

Each phase should keep `pytest tests/` green. Add tests for the migration runner (fresh DB, and a DB at an older version) and for the status transition function.

## 5. Open questions
- What does "oqsha" refer to: this repo, a rename of it, or a separate service? Does the artifact define a different scope?
- Single-user local only, or will this ever be multi-user and hosted? A hosted version would need auth, a `users` table, and Postgres.
- Is the SQLite `data/` file the only consumer, or are other tools reading it directly (CSV export, scripts)?

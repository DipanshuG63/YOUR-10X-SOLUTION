# StudyFlow — Smart Study & Exam Management API
## Capstone 5: Your 10x Solution | Milestone 1 design

**Problem.** Students often track subjects, syllabus topics, exam dates and preparation progress in different places. Manual progress calculations take time and make it easy to miss pending work. A single backend can organize these records and generate an up-to-date report.

**Users.** College students preparing for semester examinations.

**10x claim (target, not yet measured).** Reduce the time required to assemble a study-progress report by at least 10x compared with manual compilation. A timed comparison will be recorded if achieved; no speedup is claimed yet.

### Core features (five)
1. Account registration and login, with per-user access control.
2. CRUD for subjects, exam dates, and syllabus topics, including completion status.
3. Progress summaries per subject and across all subjects.
4. PDF progress reports generated from stored data.
5. Persistent background report jobs, with job status and failure handling.

### Five original program concepts (no swaps)
| Concept | Planned implementation |
|---|---|
| HTTP API endpoints | FastAPI endpoints, typed validation and status codes |
| Database | SQLite, foreign keys, indexes and migrations |
| Authentication | Local password hashing, expiring tokens, ownership checks |
| Background jobs | Persistent report jobs; worker processes jobs with retry handling |
| PDF reporting | PDF files generated from stored preparation records |

### Proposed data model
`users(id, email, password_hash)`; `subjects(id, user_id, name, exam_date)`; `topics(id, subject_id, title, completed)`; `report_jobs(id, user_id, status, attempts, created_at, artifact_path)`.

### API surface
`POST /auth/register`, `POST /auth/login`, `GET/POST /subjects`, `GET/PATCH/DELETE /subjects/{id}`, `GET/POST /subjects/{id}/topics`, `PATCH/DELETE /topics/{id}`, `GET /progress`, `POST /reports`, `GET /reports/{id}`, `GET /reports/{id}/download`.

### Layer sketch
HTTP routes and schemas → service logic and access checks → SQLite repositories. Report endpoint → durable job table → worker → PDF artifact.

**Non-goal:** no AI chatbot, calendar synchronization, mobile app, or production-scale deployment. Swagger UI is sufficient for the core demo.

**Stack:** Python 3.11+, FastAPI, SQLite, local authentication, ReportLab, pytest. Docker is a potential extra, not part of the five counted concepts. No paid services, external accounts or API keys required for the intended core.

**Milestone boundary:** v1.0 extends the M2 starter with authenticated CRUD, progress, reporting and durable background jobs. See README and EVIDENCE for actual verification and remaining Windows/publication steps.

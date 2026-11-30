# StudyFlow — Smart Study & Exam Management API

A local backend capstone for college students to track subjects, exam dates, syllabus completion and downloadable preparation reports. This is the internship edition (v1.0), not a hosted production service. Swagger UI is the demonstration interface. No paid services, credit card or external API credentials are required.

## Start on Windows (Python 3.11 installed)

1. Double-click `setup.bat` (creates a virtual environment, installs dependencies and seeds sample data).
2. Double-click `run.bat`. Open http://127.0.0.1:8000/docs . Keep the terminal open; Ctrl+C stops the server.

Equivalent PowerShell commands:

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements-dev.txt
.\.venv\Scripts\python.exe -m app.seed
.\.venv\Scripts\python.exe -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

Linux/macOS: use `python3.11 -m venv .venv` and replace `.\.venv\Scripts\python.exe` with `.venv/bin/python` in the commands above.

## Five-minute demo in Swagger UI

1. Expand **POST /auth/login**, click Try it out, enter `{"email":"demo@example.test","password":"StudyFlowDemo123!"}`, then Execute. Copy the `access_token` value (without quotes). This is a public sample account, never use it for private data. Alternatively register a new account with POST /auth/register.
2. Click **Authorize** at the top, paste the token alone, click Authorize, then Close. Swagger adds the Bearer prefix automatically.
3. Execute GET /subjects: two seeded subjects appear. Note a subject ID. GET /subjects/{sid}/topics lists its topics. Initial GET /progress shows 3 of 6 topics completed (50%) for fresh seed data.
4. PATCH /topics/{tid} with `{"completed":true}` for a pending topic; execute GET /progress again. Fresh seed progress becomes 66.67%. POST /subjects and POST /subjects/{sid}/topics can create additional entries.
5. Execute POST /reports (no body). It returns HTTP 202 and a job ID. Execute GET /reports/{jid} with that ID until `completed`, then GET /reports/{jid}/download. Click Download file. The PDF summarizes preparation at processing time.
6. Stop and restart the server, log in again, and check subjects and reports remain. Without authorization, GET /subjects returns 401. A newly registered account cannot see the demo user's records.

## Five required concepts (all original; no swaps)

| Concept | Where it lives |
|---|---|
| HTTP API endpoints | `app/main.py`, `app/schemas.py`: REST routes, validation, HTTP status codes |
| Database | `app/db.py`, `app/service.py`: SQLite, foreign keys, scoped queries, legacy migration |
| Authentication | `app/auth.py`, `app/main.py`: salted PBKDF2 hashes, expiring signed JWT, ownership checks |
| Background jobs | `app/jobs.py`: persistent queue, worker thread, retry and restart recovery |
| PDF reporting | `app/pdf.py`, report routes in `app/main.py`: ReportLab PDF and protected download |

## Architecture

Browser / Swagger → FastAPI routes → validation, authentication and service logic → SQLite. Report requests return 202 after enqueuing; a separate worker thread claims jobs, reads current progress, generates a PDF and updates status. The worker retries up to three attempts and requeues interrupted jobs on restart. Run a single Uvicorn process (no `--workers` or shared multi-instance setup). PDFs and data survive normal restarts on the same machine.

## API summary

- Public: `GET /health`, `POST /auth/register`, `POST /auth/login`.
- Protected: `GET/POST /subjects`, `GET/PATCH/DELETE /subjects/{sid}`, `GET/POST /subjects/{sid}/topics`, `PATCH/DELETE /topics/{tid}`, `GET /progress`.
- Protected reports: `POST/GET /reports`, `GET /reports/{jid}`, `GET /reports/{jid}/download`.
- Progress is topic-count weighted; zero topics means 0%. Deleting a subject cascades to its topics. Duplicate subject names are scoped per user; topic titles per subject.

## Configuration and safety

Default DB is `data/studyflow.sqlite3`; PDFs are stored alongside it in `studyflow-reports/`. Set `STUDYFLOW_DB` in the shell to change the path. Optionally set `STUDYFLOW_JWT_SECRET` to a randomly generated string of at least 32 bytes; never commit it. With no configured secret, a fresh in-memory key is created per server startup and previous tokens become invalid (log in again). Tokens last one hour. `.env.example` is illustrative, not automatically loaded. The M2 anonymous subjects table is preserved as `legacy_subjects_m2` on upgrade but not assigned to any account. New seeded data is owned by the demo account. Back up any existing data before upgrading.

This is a local demo bound to 127.0.0.1; it has no production rate limits, HTTPS termination, account recovery, or public hosting. Do not expose it directly to the internet. Generated reports, databases, environment files and virtual environments are excluded by `.gitignore`. Sample credentials are public and not real secrets. ReportLab's built-in font supports common Latin text; arbitrary scripts such as Devanagari may require embedded fonts in a future edition.

## Test

Run `test.bat` or `python -m pytest -q` from the activated virtual environment. Tests use temporary databases; they cover persistence, validation, duplicate handling, authentication, authorization, progress, job retry and restart recovery, PDF download and migration. See `EVIDENCE.md` for actual test output, including the Windows 11 run (9 passed, 1 dependency deprecation warning in 9.48s).

## Scope and 10x target

Five core features only: accounts, subject/topic CRUD, progress, PDF reports and durable report jobs. The aim is to make manual report assembly 10 times faster; this is a target, not a measured result. See `DESIGN.md` and the overview document. Future ideas: React frontend, PostgreSQL, and cloud deployment. No AI chatbot, mobile app or production scaling in v1.0.

## Capstone submission

- Overview: [My 10x Solution - Dipanshu Yadav.md](My%2010x%20Solution%20-%20Dipanshu%20Yadav.md).
- Submit the public repository URL and the named overview document through the FlyRank portal. Do not upload the source ZIP to the portal.

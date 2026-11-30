# Verification evidence

Commands actually executed in the Linux development environment (not on the student's Windows laptop):

- Original M1/M2 starter: `python -m pytest -q` → **3 passed**.
- Authentication and CRUD upgrade: `python -m pytest -q` → **4 passed**.
- Background jobs and PDF reporting upgrade: `python -m pytest -q` → **8 passed**.
- Final seed test added: `python -m pytest -q` → **9 passed**.
- Real Uvicorn server HTTP smoke test with a fresh seeded database: `/docs` 200; unauthorized `/subjects` 401; login 200; progress 50% → 66.67%; report creation 202 → completed; PDF download 200 and valid PDF header.

Tests cover persistence, invalid input, duplicates, password storage, invalid/expired tokens, cross-user subject/topic/report access, CRUD and progress, PDF generation/download, job retries and restart recovery, legacy migration and idempotent demo seeding.

## Student Windows 11 verification — 30 November 2026

Recorded from student-provided screenshots of actual local execution (Python 3.11 virtual environment):

| Check | Observed result |
|---|---|
| setup.bat and run.bat | Dependencies installed, demo seeded, Swagger UI loaded |
| POST /auth/login | 200, expiring Bearer token issued |
| GET /subjects and GET /subjects/{sid}/topics | 200, seeded subjects and topics returned |
| PATCH /topics/3 | 200, completed changed to true |
| GET /progress | 200, overall 50% to 66.67%; Cloud Computing 66.67% to 100% |
| POST /reports | 202, job 1 pending |
| GET /reports/1 | 200, completed on first attempt, no error |
| GET /reports/1/download | 200, application/pdf; opened report matches updated progress |
| test.bat | 9 passed, 1 warning in 9.48s |

The warning comes from Starlette's test client using the deprecated AnyIO `anyio.abc.BlockingPortal` alias; no test failed. Dependencies were left unchanged after the successful Windows run.

Raw screenshots containing access tokens, local paths or account details are not committed. The 10x target remains unmeasured. Portal submission is a separate final step.

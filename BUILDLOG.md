# Build log

- Milestone 1/2: ChatGPT assisted in drafting the project design and generating the initial local API, repository layer and tests. The earlier Node/Supabase project was inspected for patterns; no code from it was copied. Python/FastAPI was selected to avoid external credentials during local development. The student is responsible for understanding and reviewing the implementation. Their later Windows checks are recorded below.

- M2: existing starter tests rerun successfully (3 passed).
- M3: implemented scoped authentication, CRUD and progress; verified 4 tests. Implemented durable report jobs and PDFs; verified 8 tests. Local commits were created for the starter, core API and reporting changes in the development workspace.
- M4: added idempotent seed data, Windows launchers, README and overview draft. Final suite: 9 passed. Ran a live HTTP demo against Uvicorn and generated a sample report. Windows verification was subsequently completed (see below).
- M4 final verification (30 November 2026): the student installed and ran the API on Windows, logged in, retrieved subjects/topics, updated a topic, checked progress, generated and downloaded a PDF, and ran `test.bat` (9 passed, 1 dependency warning in 9.48 seconds). See EVIDENCE.md.
- M5: finalized the named overview and audited the clean submission source. The internship edition is intentionally local; portfolio frontend and deployment are future work. Portal submission remains a separate step.

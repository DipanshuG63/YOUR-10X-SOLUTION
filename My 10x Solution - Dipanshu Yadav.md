# My 10x Solution — StudyFlow

**Author:** Dipanshu Yadav  
**Program:** FlyRank Internship — Backend Track, Capstone 5

## 1. What problem am I solving?

College students often manage subjects, exam dates, syllabus topics and preparation progress in separate notes or spreadsheets. Calculating progress manually takes time, and pending topics can be missed. StudyFlow brings these records together in a single study management API and generates a downloadable preparation report.

The intended users are college students preparing for examinations. The 10x target is to reduce the time needed to assemble a study preparation report by ten times relative to manual compilation. This is a design target, not a measured speedup.

## 2. How is the solution implemented?

StudyFlow uses Python, FastAPI and SQLite. Students register and log in, then create subjects with examination dates, add syllabus topics and mark them complete. The backend calculates subject-wise and overall preparation percentages from the stored topic counts. Students can request a PDF report without waiting for its generation in the original HTTP request. A background worker processes the persisted job, records its status and allows the authenticated owner to download the finished report.

| Program concept | Implementation |
|---|---|
| API endpoints | REST API with validation and appropriate HTTP status codes |
| Database | SQLite with persistent user, subject, topic and report job records |
| Authentication | Salted password hashes, expiring signed JWTs and ownership checks |
| Background jobs | Persistent report queue, retry handling and recovery after interruption |
| PDF reporting | ReportLab generates a downloadable preparation summary |

All five concepts are from the original concept table; no swaps are used. The core scope consists of account access, study record management, progress calculation, reporting and background jobs. A public production deployment, AI chatbot and mobile app are non-goals for this version. The project requires no paid service or external API key.

### Steps to run

Install Python 3.11. On Windows, extract the project and run `setup.bat`, then `run.bat`. Open `http://127.0.0.1:8000/docs`. Sign in with the public demo account (`demo@example.test`, password `StudyFlowDemo123!`), paste the returned token into Swagger's Authorize dialog, and explore subjects and progress. Request a PDF through `POST /reports`, check its status, then download the completed report. Full instructions and automated test commands are in the README.

### Verification

On 30 November 2026, the student ran the Windows setup and API demo. The automated test suite returned 9 passed, 1 dependency deprecation warning in 9.48 seconds. The report matched the updated progress (4 of 6 topics, 66.67%). Source repository: https://github.com/DipanshuG63/YOUR-10X-SOLUTION.

# Placement Portal

A full-stack web application that digitizes campus placement operations — placement drives, student applications, and company recruitment — for three distinct user roles: administrators, students, and companies.

## Problem Statement

Campus recruitment processes run on scattered spreadsheets, emails, and manual coordination between placement cells, recruiters, and students. This creates version-control issues for eligibility criteria, no central record of who applied where, and no automated way to notify students or generate reporting for the placement office.

## Proposed Solution

Placement Portal centralizes the recruitment workflow in a single application. Companies register and get approved by an administrator, create placement drives with eligibility criteria, and review applicants. Students browse eligible drives, apply, and track their application status. Administrators oversee the whole pipeline: approving/rejecting companies and drives, managing student records, and monitoring platform-wide statistics. Background jobs handle CSV exports, reminder emails, and periodic reporting so these don't block the request/response cycle.

## Key Features

### Administrator
- Secure, session-based login
- Dashboard with placement statistics (Redis-cached)
- Approve, reject, or blacklist companies
- Approve, reject, or close placement drives
- View and manage student records, including deactivation
- Search across students/companies/drives
- View all applications platform-wide

### Student
- Registration and login
- Profile management, including resume upload
- Browse placement drives filtered by eligibility (branch, CGPA, graduation year)
- Apply to drives and track application status
- Export application history as a CSV (generated asynchronously via Celery)

### Company
- Registration (subject to admin approval) and login
- Create, close, and manage placement drives with eligibility criteria
- View applicants for a given drive
- Update application status for candidates

## Technology Stack

**Backend**
- Flask, with Flask-Session for server-side session storage
- Flask-CORS for cross-origin requests
- SQLite accessed via raw SQL (`sqlite3`), with `Werkzeug` for password hashing
- Redis — used both as the Celery broker/result backend and for caching dashboard statistics
- Celery (with Celery Beat) for asynchronous and scheduled background tasks

**Frontend**
- Vue 3 and Vue Router, loaded via CDN script tags (no build step/bundler)
- Bootstrap 5 for layout and styling, plus a custom stylesheet
- Plain JavaScript modules served directly by Flask's static folder

Dependencies pinned in `requirements.txt`: `Flask==3.0.3`, `Flask-Session==0.8.0`, `Flask-Cors==4.0.1`, `redis==5.0.8`, `celery==5.4.0`, `Werkzeug==3.0.3`.

## System Architecture

The backend is a single Flask app (`backend/app.py`) that registers five blueprints by role/concern (`auth`, `user`, `admin`, `company`, `student`), serves the SPA shell (`frontend/templates/index.html`), and exposes an `/uploads/<filename>` route for resume files. Flask falls back from Redis-backed sessions to filesystem sessions automatically if Redis isn't reachable on startup. The frontend is a Vue 3 single-page app with client-side routing (`frontend/js/router.js`) and a central reactive session store (`frontend/js/store/sessionStore.js`) that talks to the backend through `frontend/js/services/api.js`.

Celery workers (configured in `backend/celery_config.py`) run three tasks — daily reminder emails, CSV export, and monthly report generation — using Redis as both broker and result backend, with Celery Beat scheduling the daily and monthly jobs.

## Database

SQLite, with tables created and migrated on startup in `backend/database_config.py`:
- `user` — credentials, role, active status
- `student` — profile data (name, branch, CGPA, graduation year, resume path, email), linked to `user`
- `company` — company profile, approval status, blacklist flag, linked to `user`
- `placement_drive` — job postings with eligibility criteria (branch, CGPA, graduation year) and deadline/status, linked to `company`
- `application` — a student's application to a drive, with status and interview details, with a uniqueness constraint on `(student_id, drive_id)`

An administrator account (`Administrator`) is auto-created on first run.

## Authentication

Authentication is session-based (Flask server-side sessions, not JWT). Passwords are hashed with Werkzeug's `generate_password_hash`/`check_password_hash`. Each blueprint checks `session["user_role"]` to restrict routes to the appropriate role (e.g. `check_admin`, `check_student`, `check_company` helpers in the respective route files).

## Project Structure

```
placement-portal/
├── backend/
│   ├── routes/              # Flask blueprints: auth, user, admin, company, student
│   ├── tasks/                # Celery tasks: daily reminders, CSV export, monthly report
│   ├── app.py                 # Flask app entry point, session/CORS setup, blueprint registration
│   ├── celery_config.py       # Celery app + Celery Beat schedule
│   ├── database_config.py     # SQLite schema creation/migration and admin bootstrap
│   └── redis_cache.py         # Redis cache get/set/delete helpers
├── frontend/
│   ├── css/styles.css         # Custom stylesheet
│   ├── js/
│   │   ├── layout/            # AppLayout.js
│   │   ├── services/          # api.js — fetch wrapper for backend calls
│   │   ├── store/             # sessionStore.js — reactive session/role state
│   │   ├── pages/              # One module per Vue view/page, by role
│   │   ├── router.js            # Vue Router route definitions
│   │   └── app.js                # Vue app bootstrap/mount
│   └── templates/index.html      # HTML shell loading Vue/Bootstrap via CDN
└── requirements.txt
```

## Installation

```bash
git clone https://github.com/nishi-kasat/placement-portal
cd placement-portal

python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

pip install -r requirements.txt
```

Redis is required for caching, sessions, and Celery; without it the app falls back to filesystem sessions and Celery tasks will not run.

```bash
redis-server
```

Start a Celery worker (from the repo root, with `backend` on `PYTHONPATH`):

```bash
PYTHONPATH=backend celery -A backend.celery_config.celery_app worker --loglevel=info
```

On Windows PowerShell:

```powershell
$env:PYTHONPATH="backend"
celery -A backend.celery_config.celery_app worker --loglevel=info -P solo
```

## Usage

Run the Flask app from the repo root:

```bash
python backend/app.py
```

Then open `http://localhost:5000` in a browser. A default administrator account (`Administrator` / `Nishi_PPA`) is created automatically on first run — this is hardcoded in `backend/database_config.py` and should be changed before any real deployment. Students and companies can self-register from the landing page; company accounts require administrator approval before they can create drives.

## Limitations

- The default administrator username and password are hardcoded in source (`backend/database_config.py`), not configurable via environment variables.
- `app.secret_key` in `backend/app.py` is a hardcoded string rather than an environment-provided secret.
- SQLite is used without a migration framework; schema changes are applied via `ALTER TABLE` attempts wrapped in try/except at startup.
- No automated test suite is present in the repository.
- The frontend has no build step — Vue, Vue Router, and Bootstrap are loaded from public CDNs at runtime, which requires internet access and pins no local fallback.
- No deployment configuration (Dockerfile, CI/CD, hosting config) is present in the repository, so this has not been verified as deployed anywhere.

## Future Scope

- Automated resume parsing and ATS-style matching
- In-app notification feed for application status changes
- Interactive charts (e.g. Chart.js) for placement statistics on the admin dashboard
- Pagination for large admin tables (students, companies, applications)
- Environment-based configuration for secrets and the default admin account
- Automated tests and CI

## Learning Outcomes

Built while working with: Flask API design and blueprints, Vue 3 frontend development without a bundler, raw SQL schema design and relationships in SQLite, Redis caching, Celery background/scheduled tasks, session-based authentication, and REST API design.

## Author

**Nishi Kasat**

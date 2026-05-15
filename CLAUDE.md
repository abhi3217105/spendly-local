# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

**Spendly** — a Flask-based expense tracking web app. Designed as a progressive 9-step project: database setup → auth → sessions → profile → expense CRUD → filtering → analytics. Steps 1–5 are currently incomplete; the frontend scaffolding and landing page are mostly done.

## Commands

```bash
# Run dev server (http://localhost:5001)
python app.py

# Activate virtual environment (PowerShell)
.\venv\Scripts\Activate.ps1

# Install dependencies
pip install -r requirements.txt

# Run all tests
pytest

# Run a single test file
pytest tests/test_auth.py

# Run a specific test
pytest tests/test_auth.py::test_register_valid -v
```

## Architecture

**Stack:** Python/Flask 3.1.3, Jinja2 templates, SQLite (not yet wired up), Werkzeug for password hashing, pytest + pytest-flask for testing.

**Folder layout:**
- `app.py` — all routes; unimplemented ones return plain strings like `"Login — coming in Step 3"`
- `database/db.py` — stub for `get_db()`, `init_db()`, `seed_db()` (to be implemented in Step 1)
- `templates/` — `base.html` is the layout shell; all pages extend it via `{% block title %}` / `{% block content %}` / `{% block scripts %}`
- `static/css/style.css` + `landing.css` — custom CSS using design tokens (see below)
- `static/js/main.js` — currently only handles the landing page video modal

**Template convention:** Always use `{{ url_for('route_name') }}` for internal links. Auth templates include an `{% if error %}` block for backend validation errors.

**Design tokens (CSS `:root`):**
- Colors: `--ink`, `--paper`, `--accent` (green), `--accent-2` (amber), `--danger`
- Fonts: DM Serif Display (headings), DM Sans (body)
- Radii: `--radius-sm` (6px), `--radius-md` (12px), `--radius-lg` (20px)
- Layout: `--max-width` (1200px), `--auth-width` (440px)

## Key Implementation Details

**Database (Step 1):** `get_db()` should return an SQLite connection with `row_factory = sqlite3.Row` and `PRAGMA foreign_keys = ON`. Use Flask's `g` object for request-scoped connections. Call `init_db()` during app startup.

**Auth (Steps 2–3):** Hash passwords with `werkzeug.security.generate_password_hash`. Store `session['user_id']` on login. Add a `@login_required` decorator for protected routes (`/profile`, `/expenses/*`).

**Intentionally incomplete routes** (placeholders only — do not treat as bugs):
- `/logout`, `/profile`, `/expenses/add`, `/expenses/<id>/edit`, `/expenses/<id>/delete`

## Commit Style

Prefix commits with the affected area, e.g. `landing:`, `auth:`, `db:`, `expenses:`.

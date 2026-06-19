# Smart Sachivalayam Service Portal

Smart Sachivalayam is a FastAPI and SQLite web portal for local citizen service delivery. It gives citizens a single place to submit complaints, apply for government services, upload supporting documents, and track status updates, while officers and administrators manage review workflows from role-based dashboards.

## Features

- Citizen registration, login, profile management, and password updates
- Complaint submission with generated IDs such as `CMP-000001`
- Service application submission with generated IDs such as `APP-000001`
- Document uploads for complaints and applications
- Status tracking with officer remarks and history
- Officer dashboards for reviewing, assigning, updating, and merging complaints
- Duplicate complaint linking with shared citizen notifications
- Administrator dashboard for officer accounts, categories, and audit logs
- SQLite persistence with automatic schema creation and seed data
- Render-ready deployment configuration with persistent disk support

## Tech Stack

- Python 3
- FastAPI
- Uvicorn
- Jinja2 templates
- SQLite
- Werkzeug password hashing utilities

## Project Structure

```text
.
|-- app.py
|-- requirements.txt
|-- render.yaml
|-- Procfile
|-- templates/
|-- static/
|   |-- style.css
|   `-- uploads/
`-- README.md
```

The application creates the database automatically on first request. Uploaded files are stored in `static/uploads/` locally unless `UPLOAD_FOLDER` is configured.

## Local Setup

Create and activate a virtual environment:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Install dependencies:

```powershell
python -m pip install -r requirements.txt
```

Run the application:

```powershell
python app.py
```

Open the portal at:

```text
http://127.0.0.1:5000
```

You can also run it directly with Uvicorn:

```powershell
uvicorn app:app --reload --host 127.0.0.1 --port 5000
```

## Demo Accounts

The app seeds these accounts automatically when the database is created:

| Role | Email | Password |
| --- | --- | --- |
| Administrator | `admin@sachivalayam.local` | `admin123` |
| Officer | `officer@sachivalayam.local` | `officer123` |

Citizens can create their own accounts from the registration page.

## Environment Variables

| Variable | Description | Default |
| --- | --- | --- |
| `SECRET_KEY` | Session signing secret. Use a strong value in production. | `change-this-secret-key-before-deployment` |
| `DATABASE_PATH` | SQLite database file path. | `./database.db` |
| `UPLOAD_FOLDER` | Directory for uploaded documents. | `./static/uploads` |
| `PORT` | Port used when running `python app.py`. | `5000` |

## Deployment

The included `render.yaml` provisions a Render web service with:

- FastAPI served by Uvicorn
- Build command: `pip install -r requirements.txt`
- Start command: `uvicorn app:app --host 0.0.0.0 --port $PORT`
- Persistent SQLite database path: `/var/data/database.db`
- Persistent upload directory: `/var/data/uploads`

SQLite and uploads require a persistent disk in production. Without one, service restarts or redeploys can reset local data.

## Development Notes

- `database.db` is ignored by git because it is runtime data.
- `static/uploads/.gitkeep` is committed so the upload directory exists after cloning.
- Form posts use server-rendered FastAPI routes and Jinja templates.
- Keep generated secrets, uploaded files, and local database copies out of commits.

# Smart Sachivalayam Service Portal

A beginner-friendly Flask and SQLite web application for citizens, Sachivalayam officers, and administrators.

## Features

- Citizen registration and session-based login
- Citizen dashboard, profile editing, and password change
- Complaint submission with document uploads and IDs like `CMP-000001`
- Government service applications with IDs like `APP-000001`
- Status tracking, officer remarks, notifications, and document viewing
- Officer complaint/application review, assignment, filtering, and status updates
- Duplicate complaint handling with master complaints and linked reporters
- Administrator statistics, officer management, category management, and audit logs
- SQLite database with foreign keys and clear table relationships

## Demo Logins

- Administrator: `admin@sachivalayam.local` / `admin123`
- Officer: `officer@sachivalayam.local` / `officer123`

## Run Locally

```bash
pip install -r requirements.txt
python app.py
```

Open `http://127.0.0.1:5000` in your browser.

## Project Structure

```text
project/
|-- app.py
|-- requirements.txt
|-- render.yaml
|-- Procfile
|-- database.db
|-- templates/
|-- static/
|   |-- style.css
|   `-- uploads/
`-- README.md
```

The database is created automatically on first run. The app also seeds the required complaint categories, service categories, one administrator, and one officer.

## Deploy on Render

Render's Flask deployment uses:

```bash
pip install -r requirements.txt
gunicorn app:app
```

### Option 1: Blueprint Deploy

1. Push this `project` folder to a GitHub repository.
2. In Render, choose **New +** then **Blueprint**.
3. Select the repository that contains `render.yaml`.
4. Render will use the included `render.yaml` file.

The blueprint config creates:

- Python web service
- `gunicorn app:app` start command
- Generated `SECRET_KEY`
- Persistent disk mounted at `/var/data`
- SQLite database at `/var/data/database.db`
- Uploaded documents at `/var/data/uploads`

### Option 2: Manual Web Service

1. Push this project to GitHub.
2. In Render, choose **New +** then **Web Service**.
3. Select your GitHub repository.
4. Set:
   - Runtime: `Python 3`
   - Build Command: `pip install -r requirements.txt`
   - Start Command: `gunicorn app:app`
5. Add environment variables:
   - `SECRET_KEY`: any long random secret value
   - `DATABASE_PATH`: `/var/data/database.db`
   - `UPLOAD_FOLDER`: `/var/data/uploads`
6. Add a persistent disk:
   - Mount path: `/var/data`
   - Size: `1 GB`

Important: SQLite and uploaded files need a persistent disk on Render. Without a disk, Render's normal filesystem can be reset during restarts or deploys.

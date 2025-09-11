# student-management-pro
A production-ready take on the classic CRUD app. This version adds **user accounts (auth)**, **role (admin/user)**,
a proper **SQLAlchemy data model**, a small **REST API** protected by an API key, basic **tests**, and **deployment
instructions for a VPS** using **Gunicorn + Nginx**.

> Developed by **Ahmad R. Younes** — Full Stack Developer (Python/Flask/Databases/VPS)

## Features
- Login / Register (first registered user becomes **admin**)
- CRUD students (name, email, course) with form validation
- REST API (`/api/students`) with `X-API-KEY`
- SQLAlchemy models (SQLite by default, ready for Postgres)
- CSRF protection & clean Bootstrap UI
- App factory pattern (`create_app`), ready for testing
- Smoke tests with `pytest`
- Gunicorn config for production

## Quick Start (Local)

```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
# Linux/Mac
# source .venv/bin/activate

pip install -r requirements.txt
python run.py
```
Visit: http://127.0.0.1:5000

Create an account on `/register` (the first account gets admin role).

## Environment

Copy `.env.example` to `.env` and adjust as needed:

```
SECRET_KEY=change-me
DATABASE_URL=sqlite:///app.db
API_KEY=dev-key
```

To use **PostgreSQL**, set:
```
DATABASE_URL=postgresql+psycopg2://USER:PASSWORD@localhost/DBNAME
```

## REST API
All requests require header: `X-API-KEY: <your key>`

- `GET /api/students`
- `POST /api/students` — JSON body `{ "name": "...", "email": "...", "course": "..." }`
- `PUT /api/students/<id>`
- `DELETE /api/students/<id>`

## Tests

```bash
pytest -q
```

## VPS Deployment (Ubuntu)
**One-time setup:**
```bash
sudo apt update && sudo apt install -y python3-venv python3-pip nginx
adduser flaskapp --disabled-password --gecos ""
sudo -iu flaskapp
mkdir -p ~/app && cd ~/app
# copy project here
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env  # edit values
```

**Gunicorn (systemd):**
Create `/etc/systemd/system/student.service`:

```
[Unit]
Description=Student Flask App
After=network.target

[Service]
User=flaskapp
WorkingDirectory=/home/flaskapp/app
Environment="FLASK_ENV=production"
ExecStart=/home/flaskapp/app/.venv/bin/gunicorn -c gunicorn_config.py wsgi:app
Restart=always

[Install]
WantedBy=multi-user.target
```

Then:
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now student
```

**Nginx site (reverse proxy):** `/etc/nginx/sites-available/student`

```
server {
    listen 80;
    server_name YOUR_DOMAIN_OR_IP;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Enable and reload:
```bash
sudo ln -s /etc/nginx/sites-available/student /etc/nginx/sites-enabled/
sudo nginx -t && sudo systemctl reload nginx
```

## Requirements files
- **requirements-windows.txt** → Local dev on Windows (SQLite + Waitress)
- **requirements-prod.txt** → VPS (Ubuntu) with PostgreSQL + Gunicorn
Use the one that matches your environment.


## Quick API examples

```bash
# List students
curl -H "X-API-KEY: $API_KEY" http://localhost:5000/api/students

# Create a student
curl -X POST -H "Content-Type: application/json" \     -H "X-API-KEY: $API_KEY" \     -d '{"name":"John Doe","email":"john@example.com","course":"Math"}' \     http://localhost:5000/api/students

# Update a student
curl -X PUT -H "Content-Type: application/json" \     -H "X-API-KEY: $API_KEY" \     -d '{"course":"Physics"}' \     http://localhost:5000/api/students/1

# Delete a student
curl -X DELETE -H "X-API-KEY: $API_KEY" http://localhost:5000/api/students/1
```

## Testing

```bash
pytest -q
```

## Production notes

- Configure env vars: `SECRET_KEY`, `DATABASE_URL`, `API_KEY`.
- Prefer migrations over auto-create: `flask db upgrade`.
- Behind a reverse proxy (e.g., Nginx), run with Gunicorn and TLS.
- Disable `AUTO_CREATE_DB` in production.



# Ahmad R.Younes - Full Stack Developer

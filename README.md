# FormFlow

A simple message board app containerized with Docker, hosted on an Oracle Cloud Ubuntu VM, and auto-deployed with GitHub Actions.

**Live App:** http://141.147.89.126  
**Docker Hub:** https://docker.com  

---

## How It Works

The app runs three containers behind an internal Docker network:

* **Frontend (`nginx`):** Serves the UI on port `80` (the only port open to the internet) and proxies `/api` requests to the backend.
* **Backend (`flask` + `gunicorn`):** Handles form validation and talks to the database on port `5000` (blocked externally).
* **Database (`postgres:16-alpine`):** Stores submitted messages on port `5432` (blocked externally) using a named Docker volume (`pgdata`) so data survives restarts and redeployments.

---

## Project Layout

```text
Formflow/
├── .github/workflows/deploy.yml   # GitHub Actions build, push & SSH deploy
├── backend/                       # Flask API & Dockerfile
├── frontend/                      # Nginx config, UI files & Dockerfile
├── docs/
│   ├── design-worksheet.md        # Architecture, security & rollback notes
│   ├── incident-report.md         # Notes on fixing SSH auth & version tags
│   └── Screenshots/               # Proof of work for Phases 1–4
├── docker-compose.yml             # Local dev setup
└── docker-compose.prod.yml        # Production setup using commit-SHA tags
```

---

## Running Locally

1. Clone the repo:
   ```bash
   git clone https://github.com
   cd Formflow
   ```

2. Create a `.env` file in the root folder:
   ```env
   POSTGRES_DB=formflow
   POSTGRES_USER=formflow_user
   POSTGRES_PASSWORD=changeme
   DATABASE_URL=postgresql://formflow_user:changeme@db:5432/formflow
   ```

3. Start the containers:
   ```bash
   docker compose up --build -d
   ```
   Visit `http://127.0.0.1` to test it out.

---

## CI/CD & Versioning

Instead of using `:latest`, every push to `main` builds and tags both images with the short Git commit hash (like `sha-c9fd5c7` or `sha-89f89e8`) via the `APP_VERSION` build arg. That same version shows up in the footer on the live site so it's easy to tell what's running.

GitHub Actions automatically:
1. Builds `midex333/formflow-frontend` and `midex333/formflow-backend` and pushes them to Docker Hub.
2. SSHs into the Oracle VM, updates `IMAGE_TAG` in `/opt/formflow/.env`, pulls the new images, and restarts the containers.

---

## Rolling Back a Bad Deploy

If an update breaks something, rolling back takes three commands on the VM without rebuilding anything or losing database records:

```bash
cd /opt/formflow
sed -i 's/^IMAGE_TAG=.*/IMAGE_TAG=sha-c9fd5c7/' .env
docker compose -f docker-compose.prod.yml pull && docker compose -f docker-compose.prod.yml up -d
```

---

## Docs & Screenshots

* [Architecture & Design Notes](docs/design-worksheet.md)
* [Incident Report](docs/incident-report.md)
* [Verification Screenshots](docs/Screenshots/)

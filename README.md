# AI-RCA-FV
## AI-Powered Incident Intelligence & Root Cause Analysis Platform

AI-RCA-FV is an application-log monitoring and incident-analysis platform. It collects application logs, parses them into structured events, detects unusual patterns, creates incidents, performs root-cause analysis (RCA), and presents findings, recommendations, alerts, and reports through a web dashboard.

> This repository describes the implementation present in the source tree. Integrations and optional AI components may require additional local configuration; do not assume that every environment has them enabled.

## Core capabilities

- **Log processing:** Logstash pipeline with Grok parsing and JSON Lines output.
- **Anomaly detection:** scikit-learn Isolation Forest-based anomaly detection.
- **Incident handling:** services for incident creation, tracking, and history.
- **Root-cause analysis:** RCA and analysis services produce cause explanations and recommendations from available log context.
- **Dashboard:** browser-based pages for dashboard overview, logs, incidents/RCA, alerts, and reports.
- **Notifications:** ntfy notification integration; email-related service code is also present and must be configured before use.
- **Persistence and API:** Python FastAPI backend with SQLAlchemy and MySQL connectivity.
- **Optional model support:** Hugging Face Transformers integration, depending on local model and runtime configuration.

## Technology stack

| Layer | Technologies |
|---|---|
| Backend API | Python, FastAPI, Uvicorn, Pydantic |
| Database | MySQL, SQLAlchemy, PyMySQL / MySQL Connector |
| Log ingestion | Logstash, Grok, JSON Lines |
| Anomaly detection | scikit-learn, Isolation Forest, StandardScaler |
| AI/model integration | Hugging Face Transformers, PyTorch (optional/configuration-dependent) |
| Frontend | HTML, CSS, JavaScript, Font Awesome |
| Notifications | ntfy; email service code available |

## Repository structure

```text
AI-RCA-FV/
├── backend/
│   ├── main.py                 # FastAPI application entry point
│   ├── requirements.txt        # Python dependencies
│   ├── services/               # RCA, logs, alerts, reports, notifications, etc.
│   ├── models/                 # Data/request models
│   └── .env.example            # Environment-variable template
├── frontend/                   # Dashboard HTML, CSS and JavaScript
├── log_ingestion/
│   ├── ai_rca_json.conf        # Logstash parsing/output pipeline
│   └── *.py                    # Log generation and ingestion utilities
└── .gitignore
```

## Prerequisites

- Python version compatible with the pinned packages in `backend/requirements.txt`.
- MySQL server and a database created for this application.
- Logstash, if you want to run the Logstash ingestion pipeline.
- Node.js is not required for the static HTML frontend; the included `package.json` is for the frontend's declared package dependency.

## Local setup

1. Clone the repository and move into the backend directory:

   ```bash
   git clone https://github.com/wabisa-balekundri/AI-RCA-FV.git
   cd AI-RCA-FV/backend
   ```

2. Create and activate a virtual environment:

   **Windows**
   ```powershell
   python -m venv .venv
   .venv\\Scripts\\Activate.ps1
   ```

   **macOS/Linux**
   ```bash
   python -m venv .venv
   source .venv/bin/activate
   ```

3. Install backend dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Create your local environment file by copying `backend/.env.example` to `backend/.env`. Fill in values for your own environment. At minimum, configure the MySQL connection fields and a strong, unique `AUTH_SECRET_KEY`. Configure admin, notification, email, and model settings only if you intend to use those features.

5. Create the MySQL database named in your local configuration. Run the database initialization or migration flow used by your deployment before starting the application.

6. Start the API from `backend/`:

   ```bash
   uvicorn main:app --reload
   ```

7. Serve the static frontend from the `frontend/` directory using a local HTTP server (for example, from the repository root):

   ```bash
   python -m http.server 5500 --directory frontend
   ```

   Open `http://localhost:5500` in your browser. Ensure the frontend API base URL matches the address where the backend is running.

## Log ingestion

The Logstash configuration is in `log_ingestion/ai_rca_json.conf`. Review and update its input log path, sincedb path, and JSON output path for your machine before running it. The configuration currently contains machine-specific Windows paths and must be adapted locally; do not assume those paths exist on another computer.

Run Logstash with the configuration file, using the path appropriate to your installation:

```bash
logstash -f log_ingestion/ai_rca_json.conf
```

The pipeline parses supported application log formats and writes structured events as JSON Lines. Confirm the backend's expected input location and Logstash output location match before running ingestion.

## Configuration and security

- Never commit `.env`, credentials, database dumps, private keys, access tokens, or real customer/production logs.
- `.env.example` is a template only; use local, unique values and do not put real secrets in it.
- Rotate any passwords, API keys, or authentication secrets that may have appeared in earlier project copies, terminal output, commits, or shared archives.
- The repository is public. Treat every committed file and every Git history revision as publicly readable.
- The Logstash configuration contains local filesystem paths; replace them with paths appropriate to your environment before use.
- Keep model weights, local databases, runtime logs, generated parsed logs, virtual environments, and dependency folders out of Git.
- Do not use real customer data or personally identifiable information in public demos.

## Current limitations / deployment notes

This repository is a project source codebase, not a one-click production deployment package. Database initialization, frontend API configuration, Logstash paths, notification endpoints, and optional model settings must be validated for each environment. Review authentication, authorization, secret management, logging, and operational monitoring before deploying to production.

## License

No license file is currently included. Unless a license is added, all rights are reserved by the repository owner.

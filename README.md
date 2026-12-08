# DriftGuard

**An open-source MLOps project for monitoring machine-learning models, detecting data drift, and evaluating model updates.**

DriftGuard demonstrates an end-to-end workflow for a PM2.5 air-quality prediction model. It compares incoming feature distributions with a reference dataset, surfaces drift signals, and provides a controlled workflow for retraining, evaluating, promoting, and rolling back model versions.

> **Important:** Data drift is a change in input feature distributions. It is not, by itself, proof that prediction quality has declined. Confirming performance degradation requires ground-truth labels.

## Project at a glance

- **Use case:** Hourly PM2.5 concentration prediction using meteorological observations.
- **Dataset:** [Beijing PM2.5 dataset (UCI Machine Learning Repository)](https://archive.ics.uci.edu/dataset/381/beijing+pm2+5+data).
- **Backend:** Python, FastAPI, scikit-learn, pandas, NumPy and SciPy.
- **Frontend:** React, Vite, Tailwind CSS and Recharts.
- **Infrastructure:** Docker, Docker Compose and GitHub Actions.
- **Monitoring methods:** Kolmogorov–Smirnov (KS) test and Population Stability Index (PSI).

## What it is designed to demonstrate

1. Preparing a chronological dataset and training a baseline regression model.
2. Comparing incoming feature distributions against a reference using statistical drift checks.
3. Simulating feature drift and observing the monitoring workflow.
4. Retraining a candidate model using labelled data.
5. Comparing candidate and active models on a fixed holdout validation set before promotion.
6. Inspecting model versions and exercising rollback.
7. Running the backend and frontend as Docker Compose services.

The project uses a chronological split described in the implementation documentation: 2010–2012 for the initial reference/training period, 2013 as the labelled retraining pool/stream, and 2014 as a fixed holdout validation period.

## Repository layout

The application currently lives in the `DriftGuard/` subdirectory:

```text
.
├── README.md
└── DriftGuard/
    ├── backend/
    │   ├── app/              # FastAPI application, routes, schemas and services
    │   ├── ml/               # Preprocessing, training, prediction and drift logic
    │   ├── tests/            # Backend tests
    │   ├── Dockerfile
    │   └── requirements.txt
    ├── frontend/             # React + Vite dashboard
    │   ├── src/
    │   └── Dockerfile
    ├── data/                 # Raw and processed dataset locations
    ├── artifacts/            # Model and monitoring artifacts
    ├── scripts/              # Dataset utilities
    ├── .github/workflows/    # CI, training and drift-retraining workflows
    ├── .env.example
    └── docker-compose.yml
```

For the detailed implementation guide, see [DriftGuard/README.md](DriftGuard/README.md).

## Quick start with Docker

### Prerequisites

- Git
- Docker Desktop (Windows/macOS) or Docker Engine with the Docker Compose plugin (Linux)

### 1. Clone the repository

```bash
git clone https://github.com/neuralstack-hub/DriftGuard.git
cd DriftGuard/DriftGuard
```

### 2. Create your local environment file

macOS/Linux:

```bash
cp .env.example .env
```

Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

Review `.env` and change the demo admin password before running the application. Never commit real credentials, access tokens, or secrets.

### 3. Start the application

```bash
docker compose up --build
```

When the containers are ready:

- Frontend dashboard: http://localhost:5173
- Backend API: http://localhost:8000
- Interactive API documentation: http://localhost:8000/docs

Stop the services with:

```bash
docker compose down
```

## Run without Docker

See the [detailed setup and testing instructions](DriftGuard/README.md#local-setup--running), including Python dependencies, dataset download, frontend setup, and test commands.

## Dataset and attribution

DriftGuard uses the [Beijing PM2.5 dataset](https://archive.ics.uci.edu/dataset/381/beijing+pm2+5+data) from the UCI Machine Learning Repository. The implementation documentation identifies the dataset as CC BY 4.0 and provides its DOI: `10.24432/C5JS49`.

## Project status

DriftGuard is an evolving project intended for learning, experimentation, and demonstration of MLOps concepts. It is not presented as a production-certified monitoring service. Review the implementation, configuration, security settings, and test results before using it in any real deployment.

## Contributing

Contributions, bug reports, documentation improvements, and feature suggestions are welcome.

1. Open an issue to discuss a substantial change.
2. Fork the repository and create a focused feature branch.
3. Include or update tests where appropriate.
4. Submit a pull request with a clear explanation of the change.

Please do not include secrets, private datasets, or credentials in issues or pull requests.

## License

A repository-level open-source licence has not yet been added. Until a licence is published, do not assume that the code is available for unrestricted reuse, modification, or redistribution.

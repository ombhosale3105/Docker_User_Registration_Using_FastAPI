# Docker User Registration Using FastAPI

This repository contains the Docker User Management System assignment and its GitHub Actions workflow.

## Project location

The FastAPI application is in `Docker_User_Registation_FastAPI/`.

## Run locally on Windows (PowerShell)

1. Open the `Docker_User_Registation_FastAPI` folder in VS Code.
2. Copy the example environment file:

   ```powershell
   Copy-Item .env.example .env
   ```

3. Edit `.env` and set a private database password.
4. Start the application:

   ```powershell
   docker compose up --build -d
   ```

5. Open Swagger UI at http://localhost:8000/docs.

## GitHub Actions / Docker Hub

The workflow is stored at `.github/workflows/main.yml`. It builds the Docker image from `Docker_User_Registation_FastAPI/` and pushes:

`ombhosale31/docker-user-management-system:latest`

The GitHub repository must contain these Actions repository secrets:

- `DOCKER_USERNAME`
- `DOCKER_PASSWORD` (a Docker Hub access token with read/write permission)

The workflow runs when a commit is pushed to the `main` branch.

## Important

- `.env` is intentionally not included in this ZIP. Create it from `.env.example` and keep it private.
- The archive excludes Python `__pycache__` folders and compiled `.pyc` files.
- The existing project source, tests, Alembic migration, Dockerfile, Compose file, docs, and requirements are preserved.

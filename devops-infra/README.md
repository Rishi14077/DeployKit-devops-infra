# DevOps Infra

Dockerized 3-tier app (frontend, backend, database) with a GitHub Actions CI/CD pipeline.

## Contents
- `docker-compose.yml` — spins up frontend, backend, and DB
- `.github/workflows/ci-cd.yml` — build, test, and deploy pipeline
- `frontend/Dockerfile`, `backend/Dockerfile`

## Getting Started
```bash
docker compose up --build
```

## Deployment
CI/CD pipeline builds images, runs tests, and deploys to your target (Render/Vercel/VM) on push to `main`.

## License
MIT

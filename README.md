# fastapi-analytics-api

REST API for collecting and querying time-series analytics data, built with FastAPI, SQLModel, and TimescaleDB. Dockerized and deployed on Railway.

## Docker

- `docker build -t analytics-api -f Dockerfile.web .`
- `docker run analytics-api `

becomes

- `docker compose up --watch`
- `docker compose down` or `docker compose down -v` (to remove volumes)
- `docker compose run app /bin/bash` or `docker compose run app python`

# Hoppscotch Self-Host Test Environment

This repository contains a Docker Compose setup for running a self-hosted instance of Hoppscotch.

## Prerequisites

- Docker
- Docker Compose

## Configuration

1.  **Environment Variables**: Ensure you have a `.env` file in the root directory. You can copy the example configuration or use the one provided.
2.  **Encryption Key**: The `DATA_ENCRYPTION_KEY` in `.env` must be a 32-character random string.
    - You can generate one using: `openssl rand -hex 16`

## Quick Start

1.  Start the services:
    ```bash
    docker compose up -d
    ```

2.  Access the services:
    - **Frontend**: [http://localhost:3000](http://localhost:3000)
    - **Admin Dashboard**: [http://localhost:3100](http://localhost:3100)
    - **Backend**: [http://localhost:3170](http://localhost:3170)
    - **pgAdmin**: [http://localhost:5050](http://localhost:5050) (Email: `admin@admin.com`, Password: `root`)

## Database Connection Details

To connect to the database using pgAdmin:

1.  **Host name/address**: `hoppscotch-db`
2.  **Port**: `5432`
3.  **Maintenance database**: `hoppscotch`
4.  **Username**: `postgres`
5.  **Password**: `testpass`

## Troubleshooting

### Database Migration Not Found

If the backend service fails to start with a "Database migration not found" error, you need to manually run the migrations inside the container.

Run the following command:

```bash
docker compose run --rm hoppscotch-aio /bin/sh -c "cd /dist/backend && pnpm exec prisma migrate deploy"
```

After the migrations are applied, restart the service:

```bash
docker compose restart hoppscotch-aio
```

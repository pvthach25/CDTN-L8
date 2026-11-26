# Deployment Guide – Smart CRM L8

## 1. Environment requirements

The project uses Docker Compose to run the application and its supporting services.

Required environment:

- Git
- Docker Desktop
- Docker Compose
- A computer running Windows, Linux, or macOS

The project contains the following services:

| Service | Description |
|---|---|
| `app` | Backend API |
| `db` | PostgreSQL database |
| `frontend` | Web application |

Docker Compose is used to build and start the services. The database and application health checks help verify that the services are ready.

## 2. Reproduce from a clean clone

To reproduce the submitted version, clone the published GitHub repository at tag `v1.0`.

```powershell
git clone --branch v1.0 --depth 1 https://github.com/pvthach25/CDTN-L8.git CDTN-L8-v1.0-check
cd CDTN-L8-v1.0-check
```

Verify the checked-out version:

```powershell
git describe --tags
```

Expected output:

```text
v1.0
```

This step ensures that the deployment is performed from the submitted release rather than from an unverified local development version.

## 3. Setup steps

Perform the following steps from the project root directory.

### Step 1: Create the environment file

Copy the example environment file:

```powershell
Copy-Item .env.example .env
```

For Linux or macOS, use:

```bash
cp .env.example .env
```

Review the environment variables in `.env` and configure them according to the project requirements.

Do not commit the `.env` file to the repository because it may contain local configuration or credentials.

### Step 2: Build and start the application

Run:

```powershell
docker compose up -d --build
```

Docker Compose builds the required images and starts the backend, database, and frontend services.

Wait until the services finish starting and their health checks report the appropriate status.

## 4. Environment variables

The project provides `.env.example` as a template for the required environment variables.

Before starting the application:

1. Copy `.env.example` to `.env`.
2. Review the configuration values.
3. Set the values required for the local deployment.
4. Keep the actual `.env` file out of version control.

The environment file is used by Docker Compose and the application to configure the database connection and other runtime settings.

## 5. Sample data and initialization

The database is initialized through the project's database setup and initialization process.

After starting the services:

- Confirm that the database service is healthy.
- Confirm that the application can connect to the database.
- Check that the expected sample data is available.
- Use the demo account information provided by the project documentation or initialization instructions.

If the database volume already exists, Docker Compose may reuse the existing database data instead of initializing a completely new database.

For a clean deployment, use a fresh clone and a new Docker Compose project with its own database volume.

## 6. Verify a successful deployment

After the services have started, verify the deployment using the following checks.

### Check service status

```powershell
docker compose ps
```

Confirm that the required services are running and that their health checks are successful where configured.

### Check backend health

Open the backend health endpoint:

```text
http://localhost:3000/health
```

The endpoint should return a successful health response.

### Open the frontend

Open the web application:

```text
http://localhost:5173
```

Confirm that the frontend loads successfully.

### Verify application functionality

Use the application interface to verify that:

- The login page is accessible.
- The application can connect to the backend.
- The main application pages can be opened.
- The available sample data can be displayed.
- The application does not show unexpected system errors.

### Verify owner authorization

The owner authorization test uses two separate user accounts and their respective authentication tokens.

The expected result is:

- The owner can access their own survey.
- Another user cannot access that survey.
- The API returns the expected authorization response.

The test result and screenshot are documented in the project's test evidence.

## 7. Stop the application

To stop the services without deleting the database volume, run:

```powershell
docker compose down
```

To start the application again:

```powershell
docker compose up -d
```

The existing database volume is retained when using `docker compose down`.

## 8. Known limitations

- The deployment requires Docker and Docker Compose to be installed and working.
- Environment variables must be configured before starting the application.
- Existing Docker volumes may contain data from previous runs.
- The application should be tested using the published release tag to ensure that the submitted version can be reproduced.
- Some test cases may require separate user accounts or authentication tokens.
- The deployment guide describes the reproducible local Docker environment and does not claim that the application has been deployed to a public production server.

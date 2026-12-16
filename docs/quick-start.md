---
sidebar_position: 1
slug: /quick-start
---
# Quick start

This page shows how to run Finzi on your own machine. The whole stack runs locally. AWS services are emulated, so you don't need an AWS account.

When you finish, these will be running:

| Service | URL | Started by |
|---------|-----|------------|
| API | http://localhost:8000 | Docker Compose |
| PostgreSQL | localhost:5432 | Docker Compose |
| Ministack (local AWS) | http://localhost:4566 | Docker Compose |
| Stackport (local AWS dashboard) | http://localhost:8080 | Docker Compose |
| Web app | http://localhost:5173 | `npm run dev` |
| Docs | http://localhost:3001 | `npm run start` |

## 1. Install the tools

| Tool | Used for |
|------|----------|
| [Git](https://git-scm.com/downloads) | Cloning the repositories |
| [Docker](https://docs.docker.com/get-docker/) | Running the API, database and local AWS |
| [NVM](https://github.com/nvm-sh/nvm) | Installing Node.js for the web app and the docs |
| [uv](https://docs.astral.sh/uv/getting-started/installation/) | Python package manager for the API |
| [Terraform](https://developer.hashicorp.com/terraform/install) (1.5 or later) | Creating the local S3 bucket |

Install Node.js 24.22.1 with NVM.

```bash
nvm install 24.22.1
nvm use 24.22.1
```

Check that everything is installed:

```bash
git --version
docker --version
node --version
uv --version
terraform --version
```

## 2. Clone the repositories

Clone all four repositories into one folder. Keep them side by side, because Docker Compose finds the API through the relative path `../finzi-api`.

```bash
mkdir finzi && cd finzi
git clone git@github.com:jiyo312/finzi-web.git
git clone git@github.com:jiyo312/finzi-api.git
git clone git@github.com:jiyo312/finzi-infrastructure.git
git clone git@github.com:jiyo312/finzi-docs.git
```

The folder should look like this:

```text
finzi/
├── finzi-web/
├── finzi-api/
├── finzi-infrastructure/
└── finzi-docs/
```

## 3. Configure the API

Create a `.env` file in `finzi-api`. Docker Compose reads it, and the API reads it too.

```bash title="finzi-api/.env"
# Local AWS (Ministack)
S3_BUCKET=finzi-local-bucket
AWS_REGION=ap-southeast-1
AWS_ACCESS_KEY_ID=test
AWS_SECRET_ACCESS_KEY=test
S3_ENDPOINT_URL=http://localhost:4566

# PostgreSQL
POSTGRES_USER=postgres
POSTGRES_PASSWORD=postgres
POSTGRES_DB=finzi
POSTGRES_HOST=localhost
POSTGRES_PORT=5432

# OpenAI
OPENAI_API_KEY=your-openai-api-key

# Sign-in with Google
GOOGLE_CLIENT_ID=your-google-client-id
GOOGLE_CLIENT_SECRET=your-google-client-secret
GOOGLE_REDIRECT_URI=your-redirect-uri
FRONTEND_URL=http://localhost:5173
OAUTH_STATE_SECRET=any-long-random-string

# Optional
DEFAULT_CURRENCY=PHP
ALLOW_DATA_RESET=false
```

- The AWS keys `test` and `test` are dummy values that the local emulator accepts.
- Inside Docker, Compose overrides `S3_ENDPOINT_URL` and `POSTGRES_HOST` so the API reaches the other containers by name. The values above are for tools you run outside Docker.
- Never commit `.env`. It is already in `.gitignore`.

**TODO:** confirm the Google redirect URI to use locally, and how to create the Google OAuth credentials.

## 4. Start the backend services

Run Docker Compose from `finzi-infrastructure`:

```bash
cd finzi-infrastructure
docker compose up --build
```

This starts four containers:

- **api:** the FastAPI server on port 8000. It reloads when you change files in `finzi-api/src`.
- **postgres:** the database on port 5432. On the first start it runs the scripts in `db/init` to create the tables.
- **ministack:** a local emulator of AWS services on port 4566. Its state is saved in `finzi-infrastructure/data`.
- **stackport:** a dashboard for the emulated AWS services on port 8080.

Wait until the logs show the API is running, then check it:

```bash
curl http://localhost:8000/docs
```

Open http://localhost:8000/docs in a browser to see the interactive API reference.

To start from an empty database, stop the containers and remove the volume:

```bash
docker compose down -v
```

## 5. Create the local AWS resources

With Compose running, open a second terminal. Run Terraform to create the S3 bucket in Ministack:

```bash
cd finzi-infrastructure/terraform
terraform init
terraform apply
```

Type `yes` when Terraform asks. It creates the bucket `finzi-local-bucket`, which stores the receipt images. You can see it in Stackport at http://localhost:8080.

Ministack saves its state, so you only need to run this once. Run it again if you delete `finzi-infrastructure/data`.

## 6. Run the web app

In a new terminal:

```bash
cd finzi-web
nvm use 24.22.1
npm install
npm run dev
```

Open http://localhost:5173.

The web app calls the API at `http://localhost:8000` by default. To use a different address, set `VITE_API_URL` in `finzi-web/.env.local`.

## 7. Run the docs

In a new terminal:

```bash
cd finzi-docs
nvm use 24.22.1
npm install
npm run start
```

Open http://localhost:3001.

## Stop everything

Press `Ctrl+C` in each terminal. Stop the containers from `finzi-infrastructure` with:

```bash
docker compose down
```

## Troubleshooting

| Problem | Likely cause and fix |
|---------|----------------------|
| Compose fails with `../finzi-api/.env not found` | The `.env` file is missing, or the repositories are not side by side. See steps 2 and 3. |
| Port already in use | Another program uses 8000, 5432, 4566, 8080, 5173 or 3001. Stop it, or change the port. |
| Receipt upload fails | The bucket does not exist. Run step 5. |
| Extraction fails | `OPENAI_API_KEY` is missing or invalid. |
| Tables are missing | The init scripts only run when the database volume is first created. Run `docker compose down -v` and start again. |

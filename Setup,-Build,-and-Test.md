# Running and Testing Linquiq on the Web

This guide covers how to set up, run, and test the Linquiq application locally. 

## Prerequisites

- **Node.js** (v18+ recommended)
- **Docker & Docker Compose** (for running the ArangoDB and Redis containers)
- **Clerk Account** (for authentication)
- **AWS Account** (for S3 storage)

## 1. Environment Setup

Before starting the app, you need to configure your environment variables.

1. Copy the example environment file:
   ```bash
   cp .env.example .env
   ```
2. Open `.env` and fill in the required keys:
   - **ArangoDB:** Set `ARANGO_ROOT_PASSWORD` (default in compose is `1234`).
   - **Clerk:** Provide `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` and `CLERK_SECRET_KEY`.
   - **AWS S3:** Provide `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_REGION`, and `AWS_BUCKET_NAME`.

## 2. Start the Database Infrastructure

Linquiq uses ArangoDB as its graph database and Redis. These are configured in the `docker-compose.yml` file.

1. Start the containers in the background:
   ```bash
   docker compose up -d
   ```
2. The ArangoDB web interface will be accessible at `http://localhost:8530` (using the credentials specified in your `.env` file).
   *Note: Persistent graph indexes are automatically verified and created by the application when it boots up (`src/db/index.ts`).*

## 3. Install Dependencies

Install the project dependencies using npm (or yarn/pnpm/bun):

```bash
npm install
```

## 4. Run the Development Server

Start the Next.js development server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser. You should see the Linquiq landing page, and you can authenticate using your Clerk configuration.

## Testing

Linquiq uses [Vitest](https://vitest.dev/) for unit and integration testing. Tests are located alongside the files they test (e.g., `embeddings.test.ts`, `uploadValidation.test.ts`).

To run the test suite:

```bash
npm run test
```

Vitest is configured via `vitest.config.mts` to use the Node environment and respects the `@/` path aliases.

## Troubleshooting

- **Database Connection Issues:** Ensure Docker is running and the containers haven't exited. Check the logs with `docker compose logs arangodb`.
- **Upload Failures:** Verify that your AWS IAM user has the correct permissions for the target S3 bucket (specifically `s3:PutObject`, `s3:GetObject`, and `s3:DeleteObject`).
- **Authentication Errors:** Check that your Clerk keys in `.env` match the environment you are trying to test (Development vs. Production).
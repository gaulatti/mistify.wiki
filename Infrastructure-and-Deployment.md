# Infrastructure and Deployment

This document outlines the infrastructure and deployment process for the Mistify service. The entire CI/CD pipeline is managed through GitHub Actions, and the infrastructure is defined using the AWS Cloud Development Kit (CDK) in TypeScript.

---

## CI/CD Workflows

There are two main GitHub Actions workflows located in the `.github/workflows` directory:

1. **`build-base.yml`**: Responsible for building and pushing the base Docker image.

   - **Trigger**: Runs on pushes to the `main` branch if `Dockerfile.base` or `requirements.txt` change.
   - **Jobs**:
     - `build-and-push-base`: Builds the base Docker image using `Dockerfile.base` and pushes it to GitHub Container Registry (ghcr.io). This image contains all Python dependencies and speeds up subsequent builds.
     - `build-and-push-app`: Builds the final application image using the main `Dockerfile` and the base image, then pushes it to ghcr.io.
     - `deploy`: Deploys the application to the on-premises host via SSH. It pulls the latest image, stops and removes the old container, and starts a new one.

2. **`deploy.yml`**: Handles application deployment.
   - **Trigger**: Runs on every push to the `main` branch, ignoring changes in the `infrastructure/` directory.
   - **Jobs**:
     - `check-base-changes`: Checks if `Dockerfile.base` or `requirements.txt` have changed. If so, it prevents the rest of the workflow from running (since `build-base.yml` will handle the build and deployment).
     - `build-and-push`: If the base files have not changed, this job builds the application Docker image and pushes it to ghcr.io.
     - `deploy`: Deploys the application to the on-premises host, similar to the `deploy` job in `build-base.yml`.

Both deployment paths configure Docker's local `json-file` logging driver with
five rotated 50 MB files. Production activity is therefore available through
`docker logs -f mistify`. Operation lifecycle logs include identifiers, types,
item counts, and bounded outcomes, but never payload bodies or credentials.

### Required observability secret

Both deployment workflows pass the optional GitHub Actions secret
`METRICS_BEARER_TOKEN` to the Mistify container. When absent, the application
continues serving HTTP and gRPC while `GET /metrics` returns `404`. When
configured, the central `gaulatti/prometheus` deployment must hold the same
secret, reach Mistify over the managed private service network, and send it as a
Bearer token when scraping `GET /metrics`. Do not place the token in repository
variables, Compose files, metric labels, logs, or URLs.

Prometheus scrape configuration, storage, dashboards, and alerts remain owned
by `gaulatti/prometheus`; Mistify owns only its instrumentation and protected
endpoint.

---

## Infrastructure as Code: AWS CDK Package

The infrastructure for Mistify is managed with the AWS CDK (Cloud Development Kit) in TypeScript, located in the `service/infrastructure/` directory.

### Key Files and Structure

- **`cdk.json`**: Configures how the CDK app is executed. The entry point is `bin/mistify.ts`, run via `npx ts-node`.
- **`package.json`**: Manages dependencies and scripts for building, testing, linting, and deploying the infrastructure.
- **`tsconfig.json`**: TypeScript configuration for strict type checking and modern JavaScript output.
- **`lib/index.ts`**: Defines the main infrastructure stack (`MistifyStack`).
- **`bin/mistify.ts`**: Entrypoint for the CDK app; instantiates the stack and loads environment variables.
- **`jest.config.js`**: Configuration for running unit tests with Jest.

### Main Stack: `MistifyStack`

Defined in `lib/index.ts`, the `MistifyStack` provisions AWS resources for Mistify. Currently, it includes:

- **CloudWatch Log Group**:
  - Name: `/services/mistify`
  - Retention: 1 week
  - Removal Policy: Destroyed when the stack is deleted
  - Purpose: Centralized logging for Mistify service monitoring

The stack is designed for easy extension—additional AWS resources (e.g., EC2, S3, networking) can be added as needed.

### Entrypoint: `bin/mistify.ts`

- Loads environment variables (via `dotenv`).
- Instantiates the `MistifyStack`.
- Can be configured for specific AWS accounts/regions by uncommenting and editing the `env` property.

### Scripts and Commands

From the `service/infrastructure` directory, you can:

- **Build the project**:
  ```bash
  npm run build
  ```
- **Watch for changes and auto-compile**:
  ```bash
  npm run watch
  ```
- **Run unit tests**:
  ```bash
  npm test
  ```
- **Deploy the stack to AWS**:
  ```bash
  npm run deploy
  ```
- **Synthesize the CloudFormation template**:
  ```bash
  npm run build:synth
  ```
- **Diff against deployed stack**:
  ```bash
  npm run cdk:diff
  ```

### Provisioning the Infrastructure

To provision the infrastructure:

1. Navigate to the `infrastructure` directory:
   ```bash
   cd service/infrastructure
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Deploy the stack:
   ```bash
   npm run deploy
   ```

This will create all necessary AWS resources, including the CloudWatch Log Group, in your AWS account.

---

## Extending the Infrastructure

The current setup is minimal and focused on logging. To add more AWS resources (e.g., EC2, S3, VPC), extend the `MistifyStack` class in `lib/index.ts` using AWS CDK constructs. Refer to the [AWS CDK documentation](https://docs.aws.amazon.com/cdk/latest/guide/home.html) for examples and best practices.

---

Let me know if you want to include more details or code samples for extending the stack!

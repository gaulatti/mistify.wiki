# Infrastructure and Deployment

This document outlines the infrastructure and deployment process for the Mistify service. The entire CI/CD pipeline is managed through GitHub Actions, and the infrastructure is defined using Terraform.

## CI/CD Workflows

There are two main GitHub Actions workflows located in the `.github/workflows` directory:

1.  **`build-base.yml`**: This workflow is responsible for building and pushing the base Docker image.
    -   **Trigger**: This workflow is triggered on pushes to the `main` branch *only if* there are changes in `Dockerfile.base` or `requirements.txt`.
    -   **Jobs**:
        -   `build-and-push-base`: Builds the base Docker image using `Dockerfile.base` and pushes it to the GitHub Container Registry (ghcr.io). This image contains all the Python dependencies and is used to speed up subsequent builds.
        -   `build-and-push-app`: Builds the final application image using the `Dockerfile` and the base image. This image is also pushed to ghcr.io.
        -   `deploy`: Deploys the application to the on-premises host using SSH. It pulls the latest image, stops and removes the old container, and starts a new one.

2.  **`deploy.yml`**: This workflow is responsible for deploying the application.
    -   **Trigger**: This workflow is triggered on every push to the `main` branch, but it ignores changes in the `infrastructure/` directory.
    -   **Jobs**:
        -   `check-base-changes`: This job checks if `Dockerfile.base` or `requirements.txt` have changed. If they have, it sets an output variable to `true`, which prevents the rest of the workflow from running (as the `build-base.yml` workflow will handle the build and deployment).
        -   `build-and-push`: If the base files have not changed, this job builds the application Docker image and pushes it to ghcr.io.
        -   `deploy`: This job deploys the application to the on-premises host, similar to the `deploy` job in the `build-base.yml` workflow.

## Infrastructure

The infrastructure for the Mistify service is managed with the AWS Cloud Development Kit (CDK), and the configuration files are located in the `infrastructure/` directory.

-   **`lib/mistify-stack.ts`**: This file defines the core infrastructure stack, including resources like the virtual machine, network settings, and any other necessary AWS components.
-   **`bin/mistify.ts`**: This is the entrypoint for the CDK application, where the stack is instantiated.
-   **`package.json`**: This file manages the project's dependencies and defines useful scripts for building, testing, and deploying the infrastructure.

### Provisioning the Infrastructure

To provision the infrastructure, you will need to have Node.js, npm, and the AWS CDK CLI installed and configured with your AWS credentials.

1.  Navigate to the `infrastructure` directory:
    ```bash
    cd service/infrastructure
    ```
2.  Install the dependencies:
    ```bash
    npm install
    ```
3.  Deploy the stack to your AWS account:
    ```bash
    cdk deploy
    ```

This will create all the necessary resources in your AWS account.

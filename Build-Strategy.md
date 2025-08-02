# Build Strategy: The Dockerfile Dance

The Mistify service uses a two-stage Docker build process to optimize for speed, efficiency, and caching. This involves two separate Dockerfiles: `Dockerfile.base` and `Dockerfile`. This strategy is designed to separate slow-moving, heavy dependencies from the fast-moving application code.

## 1. The Base Image (`Dockerfile.base`)

The `Dockerfile.base` is responsible for setting up the foundational environment for the application.

### Purpose
The primary goal of the base image is to install all third-party dependencies, which are large and change infrequently. This includes:
- The base Python image.
- All Python packages specified in `requirements.txt`.
- Any system-level dependencies required by the Python packages.

By isolating this step, we create a stable, pre-built layer that contains all the heavy components.

### Workflow
- **Trigger**: The `Dockerfile.base` image is built and pushed to a container registry (like GitHub Container Registry or Docker Hub) only when there are changes to `service/requirements.txt`.
- **Benefit**: The `pip install` process can be very time-consuming. Building it only when dependencies actually change saves a significant amount of time in our CI/CD pipeline. For most code changes, we can skip this step entirely and pull the pre-built image from the registry.

## 2. The Service Image (`Dockerfile`)

The main `Dockerfile` is what builds the final, runnable application container.

### Purpose
This Dockerfile is designed to be lean and fast. It uses the base image as its starting point and focuses only on what's needed to run the application code. Its responsibilities are:
- Start from the latest base image (`FROM mistify-base:latest`).
- Copy the application source code (e.g., `server.py`) into the image.
- Copy any necessary configuration or model files.
- Set the `CMD` or `ENTRYPOINT` to run the application.

### Workflow
- **Trigger**: This Dockerfile is built on every single commit or pull request to the `main` branch.
- **Benefit**: Because the base image already contains all the slow-to-install dependencies, this build is extremely fast. It only involves copying a few small source files, which typically takes a few seconds instead of many minutes. This allows for rapid feedback during development and testing.

## Summary of the Dance

1.  **Infrequent Changes**: A developer updates `requirements.txt`. A CI/CD workflow triggers, builds a new `Dockerfile.base` image, and pushes it to the registry with a new tag.
2.  **Frequent Changes**: A developer pushes a code change to `server.py`. The main CI/CD workflow kicks off.
3.  It pulls the latest base image from the registry (which is instantaneous if already cached on the runner).
4.  It quickly copies the new source code into the image and produces the final service image.
5.  The total build time is dramatically reduced, leading to a more efficient development cycle.

This separation of concerns is a best practice for building containerized applications, ensuring that our pipelines are both robust and fast.

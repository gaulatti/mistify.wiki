# Build and Model Caching Optimization

## Overview

To ensure fast startup times, reliable deployments, and complete offline capability, all required machine learning models are downloaded and verified during the Docker build process. This approach eliminates runtime network dependencies and startup delays caused by model downloads.

## Model Suite

The following models are downloaded and cached during the build:

-   **Language Detection (FastText)**: `lid.176.bin`
-   **Classification (BART)**: `valhalla/distilbart-mnli-12-3`
-   **Translation (Seamless M4T v2)**: `facebook/seamless-m4t-v2-large`
-   **Translation Fallback (Helsinki-NLP)**: `Helsinki-NLP/opus-mt-mul-en`
-   **Embeddings (Sentence Transformers)**: `all-MiniLM-L6-v2`
-   **NLP (SpaCy)**: `en_core_web_sm`

The total size of the cached models is approximately 9GB.

## Dockerfile Strategy

The `Dockerfile` and `Dockerfile.base` are structured to optimize the build process and Docker's layer caching.

1.  **Base Image (`Dockerfile.base`)**:
    *   Installs system dependencies like `curl`.
    *   Installs Python dependencies from `requirements.txt`. This layer is only rebuilt when dependencies change.

2.  **Main Build (`Dockerfile`)**:
    *   Starts from the base image.
    *   Copies the application code.
    *   **Downloads Models**:
        *   Runs `python -m spacy download en_core_web_sm` to get the SpaCy model.
        *   Uses `curl` to download the FastText model.
        *   The `server.py` script, when run in a "download mode" (or if models are missing), downloads all necessary models from Hugging Face into the cache directory specified by `HF_HOME`.
    *   **Sets Offline Environment**: Sets environment variables to ensure Hugging Face libraries operate in offline mode at runtime.
        ```dockerfile
        ENV HF_HUB_OFFLINE=1
        ENV HF_DATASETS_OFFLINE=1
        ENV TRANSFORMERS_OFFLINE=1
        ```

## Benefits of this Approach

-   **Fast Startup**: The container starts in seconds because no models need to be downloaded at runtime.
-   **Offline Deployment**: The resulting Docker image is self-contained and can be deployed in environments with no internet access.
-   **Reliability and Predictability**: The build process guarantees that all necessary models are present and correct. This prevents runtime failures due to network issues or missing models.
-   **Efficient Caching**: Docker's layer caching ensures that the time-consuming model download step is only run when dependencies or the application code changes in a way that requires it.

## Model Cache Location

Inside the Docker container, models are cached in the directory specified by the `HF_HOME` environment variable. By default, this is set to a standard location like `/root/.hf_models`.

## Development vs. Production

-   **Development (Local)**: When running `server.py` locally, models will be downloaded on first use and cached in your local `HF_HOME` directory. This provides flexibility.
-   **Production (Docker)**: The Docker build process ensures a complete, verified, and offline-ready set of models is included in the image, providing a robust and reliable production environment.
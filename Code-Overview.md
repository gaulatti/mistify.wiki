# Mistify Code Overview

## Project Overview
Mistify is a unified text analysis API that provides a suite of services for natural language processing. It is built using Python and FastAPI, offering endpoints for language detection, content classification, translation, sentence embeddings, and text clustering. The service is designed to be containerized using Docker for easy deployment and scalability.

## Core Functionalities

The main application logic is contained within `server.py`. It leverages several state-of-the-art machine learning models to perform its tasks:

-   **Language Detection**: Uses Facebook's FastText model (`lid.176.bin`) to identify the language of a given text.
-   **Content Classification**: Employs a zero-shot classification pipeline with a BART model (`valhalla/distilbart-mnli-12-3`) to categorize text based on custom labels.
-   **Translation**: Utilizes the Seamless M4T v2 model (`facebook/seamless-m4t-v2-large`) for translation, with a fallback to a Helsinki-NLP model.
-   **Embeddings**: Generates sentence embeddings using the `all-MiniLM-L6-v2` model from the `sentence-transformers` library.
-   **Clustering**: Performs entity-aware, topic-gated community detection. It uses `spaCy` for entity extraction, `scikit-learn` for clustering aliases, and `networkx` for graph-based community detection (Louvain method).

## API Endpoints

The service exposes the following RESTful API endpoints:

-   `POST /detect`: Detects the language of a text.
-   `POST /classify`: Classifies a text against a set of labels.
-   `POST /translate`: Translates text to a target language (defaults to English).
-   `POST /embed`: Computes sentence embeddings for a list of text items.
-   `POST /cluster`: Groups a list of texts into clusters based on semantic similarity and shared entities.
-   `POST /analyze`: A unified endpoint that can perform language detection, classification, and translation in a single request.

## Main Components

### 1. `server.py`
This is the main entry point of the application. It contains the logic for:
-   Initializing the FastAPI application.
-   Loading all the necessary machine learning models on startup.
-   Defining the API endpoints and their request/response models using Pydantic.
-   Handling asynchronous requests efficiently using `asyncio` and a `ThreadPoolExecutor`.
-   Configuring logging and PyTorch settings.

### 2. `Dockerfile` and `Dockerfile.base`
The `Dockerfile` is used to containerize the application. Key features include:
-   Multi-stage builds for optimized image size.
-   A base image defined in `Dockerfile.base` to cache dependencies.
-   Environment variables for configuring the service.

### 3. `requirements.txt`
This file lists all the Python dependencies required to run the application. Use the following command to install them:
```bash
pip install -r requirements.txt
```

## Setting Up and Running the Project

### Prerequisites
-   Python 3.8 or higher
-   Docker

### Steps
1.  Clone the repository:
    ```bash
    git clone https://github.com/gaulatti/mistify.git
    ```
2.  Navigate to the `service` directory:
    ```bash
    cd mistify/service
    ```
3.  Download the required models. The FastText model will be downloaded automatically on the first run, but you may need to ensure other models from Hugging Face are accessible. The models are cached in the `~/.hf_models` directory by default.
4.  Build the Docker image:
    ```bash
    docker build -t mistify .
    ```
5.  Run the application:
    ```bash
    docker run -p 8000:8000 -e POOL_WORKERS=4 mistify
    ```

## Configuration
The application can be configured using environment variables. Some of the key variables include:
-   `FASTTEXT_MODEL_PATH`: Path to the FastText model file.
-   `MIN_SCORE`: Minimum confidence score for classification.
-   `MIN_MARGIN`: Minimum margin between the top two classification scores.
-   `POOL_WORKERS`: Number of worker threads for background tasks.
-   `HF_HOME`: Directory to cache Hugging Face models.

## Additional Notes
-   Refer to `Build-Optimization.md` for tips on optimizing the build process.
-   Check `Clustering.md` for details on the clustering mechanism.
-   See `Integration-Summary.md` for integration points and dependencies.
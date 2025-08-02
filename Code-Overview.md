Mistify is a unified text analysis API that provides a suite of services for natural language processing. It is built using Python and FastAPI, offering endpoints for language detection, content classification, translation, sentence embeddings, and text clustering. The service is designed to be containerized using Docker for easy deployment and scalability.

## Project Structure

The service is organized into a modular structure to separate concerns and improve maintainability.

-   `src/`: This directory contains the core application logic.
    -   `server.py`: The main entry point of the application. It initializes the FastAPI app, loads the machine learning models, and includes the API routers from the `endpoints` directory.
    -   `models.py`: Defines all Pydantic models used for API request and response validation.
    -   `endpoints/`: Contains the API endpoint logic, with each file corresponding to a specific feature (e.g., `language.py`, `classification.py`). Each file uses FastAPI's `APIRouter`.
    -   `helpers/`: Includes helper functions and modules for tasks like model initialization (`models.py`), clustering algorithms (`clustering.py`), and asynchronous wrappers for model inference (`async_wrappers.py`).
-   `Dockerfile` and `Dockerfile.base`: These files are used to build the Docker images for the application. The base image is used to cache dependencies and speed up the build process.
-   `requirements.txt`: Lists all the Python dependencies.
-   `.github/workflows/`: Contains the CI/CD pipelines for building and deploying the application. See `Infrastructure-and-Deployment.md` for more details.
-   `infrastructure/`: Contains Terraform files for provisioning the necessary cloud infrastructure.

## Core Functionalities

The service leverages several state-of-the-art machine learning models to perform its tasks:

-   **Language Detection**: Uses Facebook's FastText model (`lid.176.bin`) to identify the language of a given text.
-   **Content Classification**: Employs a zero-shot classification pipeline with a BART model (`valhalla/distilbart-mnli-12-3`) to categorize text based on custom labels.
-   **Translation**: Utilizes the Seamless M4T v2 model (`facebook/seamless-m4t-v2-large`) for translation.
-   **Embeddings**: Generates sentence embeddings using the `all-MiniLM-L6-v2` model from the `sentence-transformers` library.
-   **Clustering**: Performs entity-aware, topic-gated community detection using `spaCy` for entity extraction and `networkx` for graph-based community detection.

## API Endpoints

The service exposes the following RESTful API endpoints:

-   `POST /detect`: Detects the language of a text.
-   `POST /classify`: Classifies a text against a set of labels.
-   `POST /translate`: Translates text to a target language (defaults to English).
-   `POST /embed`: Computes sentence embeddings for a list of text items.
-   `POST /cluster`: Groups a list of texts into clusters.
-   `POST /analyze`: A unified endpoint that can perform language detection, classification, and translation in a single request.
-   `GET /health`: A health check endpoint that provides system and model status.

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
3.  Build the Docker image:
    ```bash
    docker build -t mistify .
    ```
4.  Run the application:
    ```bash
    docker run -p 8000:8000 -e POOL_WORKERS=4 mistify
    ```
The models will be downloaded and cached on the first run.

## Configuration
The application can be configured using environment variables. Some of the key variables include:
-   `FASTTEXT_MODEL_PATH`: Path to the FastText model file.
-   `MIN_SCORE`: Minimum confidence score for classification.
-   `MIN_MARGIN`: Minimum margin between the top two classification scores.
-   `POOL_WORKERS`: Number of worker threads for background tasks.
-   `HF_HOME`: Directory to cache Hugging Face models.
Welcome to the Mistify Wiki!

This wiki contains detailed documentation for the Mistify Unified Text Analysis API.

Use the sidebar to navigate between pages.

# Mistify: Unified Text Analysis API

Mistify is a powerful, all-in-one AI service for advanced text analysis. It provides a unified FastAPI interface for a suite of natural language processing tasks, including language detection, content classification, translation, sentence embeddings, and sophisticated text clustering.

## Core Features

-   **Language Detection**: High-performance language identification using Facebook's FastText model, supporting 176 languages.
-   **Content Classification**: Flexible zero-shot classification using a DistilBART model, allowing for custom, on-the-fly labeling without retraining.
-   **Translation**: State-of-the-art translation powered by Seamless M4T v2, supporting over 100 languages with a reliable fallback model.
-   **Sentence Embeddings**: Generate high-quality, 384-dimensional sentence embeddings using the `all-MiniLM-L6-v2` model, perfect for semantic search and similarity tasks.
-   **Text Clustering**: An advanced, entity-aware, and topic-gated clustering algorithm that groups texts based on semantic meaning and shared named entities.
-   **Unified Analysis**: A single endpoint to chain multiple operations like detection, classification, and translation in one efficient call.
-   **Hardware Acceleration**: Automatically utilizes CUDA (NVIDIA) and MPS (Apple Silicon) for significant performance gains, with a seamless fallback to CPU.
-   **Containerized and Offline-Ready**: The entire service, including all its models, is containerized with Docker. The build process downloads and verifies all models, ensuring the container can run in a fully offline environment.

## API Endpoints

Mistify exposes a RESTful API with the following endpoints:

-   `POST /detect`: Detects the language of a given text.
-   `POST /classify`: Classifies text against a list of custom labels.
-   `POST /translate`: Translates text to a specified target language.
-   `POST /embed`: Computes sentence embeddings for a list of texts.
-   `POST /cluster`: Groups a list of texts into meaningful clusters.
-   `POST /analyze`: Performs a combination of detection, classification, and translation.

### Example: `/cluster`
Cluster a list of texts using the entity-aware, topic-gated algorithm.

**Request:**
```json
{
  "texts": [
    "Tesla stock surges after earnings beat expectations",
    "Apple announces new iPhone with revolutionary features",
    "Electric vehicle sales continue to grow worldwide",
    "Breaking: Major earthquake hits California coast",
    "Emergency services respond to 7.2 magnitude quake"
  ],
  "debug": true
}
```

**Response:**
```json
{
  "total_texts": 5,
  "total_groups": 3,
  "processing_time": 2.45,
  "groups": [
    {
      "group_id": 0,
      "texts": [
        "Tesla stock surges after earnings beat expectations",
        "Electric vehicle sales continue to grow worldwide"
      ],
      "indices": [0, 2],
      "size": 2,
      "primary_topic": "economy",
      "primary_entities": ["Tesla"],
      "avg_similarity": 0.72
    },
    // ... other groups
  ]
}
```

## Installation & Setup

### Prerequisites
- Python 3.8+
- Docker

### Running with Docker (Recommended)
The Docker build process handles all dependencies and model downloads.

1.  **Build the Docker Image**:
    This command will download all necessary models (~9GB) and build the container. This may take 15-20 minutes on the first run.
    ```bash
    docker build -t mistify-service .
    ```

2.  **Run the Container**:
    The container is self-contained and runs offline.
    ```bash
    docker run --rm -p 8000:8000 mistify-service
    ```
    If you have a compatible NVIDIA GPU, you can enable hardware acceleration:
    ```bash
    docker run --rm --gpus all -p 8000:8000 mistify-service
    ```

### Local Development Setup
For development outside of Docker:

1.  **Install Dependencies**:
    ```bash
    pip install -r requirements.txt
    ```

2.  **Download Models**:
    The SpaCy model is required for clustering.
    ```bash
    python -m spacy download en_core_web_sm
    ```
    The FastText model for language detection will be downloaded on first use if not present. You can also download it manually:
    ```bash
    curl -o lid.176.bin https://dl.fbaipublicfiles.com/fasttext/supervised-models/lid.176.bin
    ```
    Other models from Hugging Face will be downloaded and cached on their first use.

3.  **Run the Server**:
    ```bash
    uvicorn server:app --host 0.0.0.0 --port 8000
    ```

## Configuration
The service can be configured via environment variables:
-   `FASTTEXT_MODEL_PATH`: Path to the FastText model (default: `lid.176.bin`).
-   `MIN_SCORE`: Minimum confidence score for classification (default: `0.30`).
-   `MIN_MARGIN`: Minimum score margin for classification (default: `0.10`).
-   `POOL_WORKERS`: Number of threads for concurrent processing (default: `4`).
-   `HF_HOME`: Directory for caching Hugging Face models (default: `~/.hf_models`).

## Model Suite
The service relies on a suite of powerful, open-source models:
-   **Language Detection**: `lid.176.bin` by FastText.
-   **Classification**: `valhalla/distilbart-mnli-12-3` from Hugging Face.
-   **Translation**: `facebook/seamless-m4t-v2-large` from Hugging Face.
-   **Embeddings**: `all-MiniLM-L6-v2` from `sentence-transformers`.
-   **NLP (Entities)**: `en_core_web_sm` from `spaCy`.

All models are managed within the application and cached for efficient access. The Docker build ensures they are all included in the final image for offline deployment.
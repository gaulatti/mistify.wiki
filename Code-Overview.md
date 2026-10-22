Mistify is a unified text analysis API that provides a suite of services for natural language processing. It is built using Python and FastAPI, offering endpoints for language detection, content classification, translation, sentence embeddings, and text clustering. The service is designed to be containerized using Docker for easy deployment and scalability.

## Project Structure

The service is organized into a modular structure to separate concerns and improve maintainability.

- `src/`: This directory contains the core application logic.
  - `server.py`: The main entry point of the application. It initializes the FastAPI app, loads the machine learning models, and includes the API routers from the `endpoints` directory.
  - `models.py`: Defines all Pydantic models used for API request and response validation.
  - `endpoints/`: Contains the API endpoint logic, with each file corresponding to a specific feature (e.g., `language.py`, `classification.py`). Each file uses FastAPI's `APIRouter`.
  - `helpers/`: Includes helper functions and modules for tasks like model initialization (`models.py`), clustering algorithms (`clustering.py`), and asynchronous wrappers for model inference (`async_wrappers.py`).
- `Dockerfile` and `Dockerfile.base`: These files are used to build the Docker images for the application. The base image is used to cache dependencies and speed up the build process.
- `requirements.txt`: Lists all the Python dependencies.
- `.github/workflows/`: Contains the CI/CD pipelines for building and deploying the application. See `Infrastructure-and-Deployment.md` for more details.
- `infrastructure/`: Contains Terraform files for provisioning the necessary cloud infrastructure.

## Core Functionalities

The service leverages several state-of-the-art machine learning models to perform its tasks:

- **Language Detection**: Uses Facebook's FastText model (`lid.176.bin`) to identify the language of a given text. FastText runs on CPU; it is not a Torch model and is never placed on the GPU. When a caller already knows the language and supplies it, detection is skipped entirely.
- **Content Classification**: Employs a zero-shot classification pipeline with a BART model (`valhalla/distilbart-mnli-12-3`) to categorize text based on custom labels.
- **Translation**: Utilizes the Seamless M4T v2 model (`facebook/seamless-m4t-v2-large`) for translation. Seamless exposes 98 text language tokens, so the translator's supported set is narrower than FastText's 176 detectable labels. See [Source-language resolution](#source-language-resolution).
- **Embeddings**: Generates sentence embeddings using the `all-MiniLM-L6-v2` model from the `sentence-transformers` library.
- **Clustering**: Performs entity-aware, topic-gated community detection using `spaCy` for entity extraction and `networkx` for graph-based community detection.

### Source-language resolution

FastText detects 176 labels; Seamless M4T v2 accepts 98. `/translate` therefore
resolves a caller-supplied or detected language onto the translator's supported
set before invoking the model, in this order:

1. **Normalize** the supplied value — strip `__label__`, lowercase, apply
   `TRANSLATION_LANGUAGE_ALIASES` (`eng` → `en`).
2. **Map to an intelligible relative** via `UNSUPPORTED_TRANSLATION_FALLBACKS`
   when the language itself is unsupported but a mutually intelligible supported
   language exists (`cnr` → `sr`, `lb` → `de`, `tk` → `tr`).
3. **Decline** when the language is in `UNTRANSLATABLE_LANGUAGES` — supported by
   neither Seamless nor any close relative (`sq`, `dv`, `rw`, `mi`, `shn`).
4. **Detect** with FastText only when no usable language was supplied.
5. **Decline** when the top detected label is at or above
   `CONFIDENT_DETECTION_PROBABILITY` (0.50) but unsupported. Below that floor a
   lower-ranked supported candidate is preferred instead.

When a request is declined the original text is returned unchanged, with
`source_language` set to the language actually identified, and
`mistify_translation_skipped_total` is incremented.

Two rules matter when editing these tables:

- **Probability outranks support.** Preferring the first *supported* candidate
  regardless of probability previously let a confident detection lose to noise:
  Finnish at 0.998 was translated as Thai at 0.0005, because `fi` was missing
  from the supported set. A confident unsupported label means the text is
  untranslatable, not that the runner-up is correct.
- **Accepting a language is not enough; it must also be mappable.** A code in
  `SUPPORTED_TRANSLATION_LANGUAGES` must also appear in `seamless_lang_mapping`
  (`src/helpers/async_wrappers.py`), or it silently degrades to English. A
  regression test asserts that no supported two-letter code is unmappable.

### Decode budget and repetition

Two generation settings guard against degenerate output, where the decoder emits
`"I'm sorry, I'm sorry, I'm sorry"` instead of a translation:

- **`no_repeat_ngram_size: 3`** — beam search runs with `do_sample=False`, which
  loops whenever the decoder's end-of-sequence probability stays low. Blocking
  repeated trigrams ends the loop without penalising the legitimate repetition of
  names and places in news copy.
- **A decode budget scaled to the input**, via `approximate_token_count`, rather
  than the previous flat 96-token floor. A loop can only fill the budget it is
  given, and a five-word headline previously received an eight-fold one.

`approximate_token_count` exists because Japanese, Chinese and Thai carry no
spaces, so `str.split()` reports **one** "word" for an entire headline no matter
how long it is. Every length guard built on whitespace silently collapsed for
those scripts: they received the largest decode budget and the weakest length
checks, which is why degenerate output was most visible in Japanese. The helper
counts CJK and Thai characters directly and falls back to whitespace splitting
for the remainder, so mixed text is handled too.

Note that the remaining input-truncation path (`max_input_tokens`) is still
whitespace-based and therefore never triggers for unspaced scripts. That is
tolerable today because Merriman delivers titles capped at 500 characters, well
within the model's context, but it must be fixed before this endpoint is used for
article bodies.

## API Endpoints

The service exposes the following RESTful API endpoints:

- `POST /detect`: Detects the language of a text.
- `POST /classify`: Classifies a text against a set of labels.
- `POST /translate`: Translates text to a target language (defaults to English).
- `POST /embed`: Computes sentence embeddings for a list of text items.
- `POST /cluster`: Groups a list of texts into clusters.
- `POST /analyze`: A unified endpoint that can perform language detection, classification, and translation in a single request.
- `GET /health`: A health check endpoint that provides system and model status.

## Setting Up and Running the Project

### Prerequisites

- Python 3.8 or higher
- Docker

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
    `bash
    docker run -p 8000:8000 -e POOL_WORKERS=4 mistify
    `
    The models will be downloaded and cached on the first run.

## Configuration

The application can be configured using environment variables. Some of the key variables include:

- `FASTTEXT_MODEL_PATH`: Path to the FastText model file.
- `MIN_SCORE`: Minimum confidence score for classification.
- `MIN_MARGIN`: Minimum margin between the top two classification scores.
- `POOL_WORKERS`: Number of worker threads for background tasks.
- `HF_HOME`: Directory to cache Hugging Face models.

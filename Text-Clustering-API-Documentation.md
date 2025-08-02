The Unified Text Analysis API includes advanced text clustering capabilities using an entity-aware, topic-gated community detection algorithm. This feature automatically groups similar texts based on a sophisticated combination of content similarity, shared named entities, and topic coherence. It is designed to find meaningful, granular clusters in large sets of documents.

---

## Clustering Pipeline Overview

```mermaid
flowchart TD
    A["Input Texts"] --> B["Entity Extraction (spaCy)"]
    B --> C["Alias Discovery (sentence-transformers + AgglomerativeClustering)"]
    C --> D["Topic Classification (BART zero-shot)"]
    D --> E["Embedding Generation (all-MiniLM-L6-v2)"]
    E --> F["Graph Construction"]
    F --> G["Community Detection (Louvain)"]
    G --> H["Large Community Splitting"]
    H --> I["Output Clusters"]
```

---

## How It Works

The clustering algorithm is a pipeline that processes texts in multiple stages to build a similarity graph and then partition it into communities.

1.  **Entity Extraction**: For each text, the system uses a `spaCy` model (`en_core_web_sm`) to extract key named entities. It focuses on the following entity types: `GPE` (Geopolitical Entity), `LOC` (Location), `ORG` (Organization), `FAC` (Facility), and `PERSON`.

2.  **Alias Discovery**: To handle variations in entity names (e.g., "USA" vs. "United States"), the system performs alias discovery. It uses `sentence-transformers` to embed all unique entity names and then applies `AgglomerativeClustering` from `scikit-learn` with a cosine distance threshold (`CLUSTERING_ALIAS_THR`) to group similar entity names. The shortest name in each group is chosen as the canonical entity.

3.  **Topic Classification**: Each text is classified into a set of predefined topics (e.g., "economy", "politics", "sports"). This is done using the same zero-shot BART classifier as the `/classify` endpoint. This step acts as a gate, preventing texts from different topics from being clustered together.

4.  **Embedding Generation**: The full text of each document is encoded into a high-dimensional vector (embedding) using the `all-MiniLM-L6-v2` sentence transformer model. These embeddings capture the semantic meaning of the texts.

5.  **Graph Construction**: A similarity graph is constructed where nodes are the texts. An edge is created between two nodes if they meet specific criteria:

    - **Topic Gate**: They must belong to the same topic (and not the "misc" topic).
    - **Entity-Aware Similarity**: An edge is added if the texts share at least one canonical entity and their cosine similarity is above `similarity_entity`.
    - **Global Similarity**: An edge is added if the texts have no shared entities but their cosine similarity is above a higher threshold, `similarity_global`.
      The weight of the edge is the cosine similarity score.

6.  **Community Detection**: The `networkx` library's implementation of the Louvain algorithm (`louvain_communities`) is used on the graph to detect communities of closely related texts.

7.  **Large Community Splitting**: To ensure clusters are granular, any community larger than `big_community_size` is recursively split. This is done by re-running the Louvain algorithm on a subgraph containing only the edges with a higher similarity score, effectively tightening the clustering criteria until the sub-clusters are small enough or cohesive enough (based on `avg_similarity_min`).

---

## API Endpoint

### POST /cluster

Clusters a list of texts using the described algorithm.

#### Request-Response Flow

```mermaid
sequenceDiagram
    participant Client
    participant API
    participant Models
    Client->>API: POST /cluster (texts, params)
    API->>Models: Load NLP & Embedding Models
    API->>API: Run Clustering Pipeline
    API-->>Client: JSON Response (clusters, debug info)
```

#### Request Body

```json
{
  "texts": ["text1", "text2", "text3"],
  "similarity_entity": 0.4,
  "similarity_global": 0.6,
  "big_community_size": 30,
  "avg_similarity_min": 0.5,
  "topic_labels": ["economy", "politics", "sports", "conflict", "misc"],
  "debug": false
}
```

#### Response

The API returns a detailed response including the total number of texts, the number of groups found, and a list of cluster groups.

```json
{
  "total_texts": 10,
  "total_groups": 3,
  "processing_time": 2.45,
  "groups": [
    {
      "group_id": 0,
      "texts": ["text1", "text2"],
      "indices": [0, 1],
      "size": 2,
      "primary_topic": "economy",
      "primary_entities": ["Tesla", "Apple"],
      "avg_similarity": 0.85
    }
  ],
  "debug_info": {
    "edge_reasons": { "0-1": "ENT & 0.75" },
    "total_edges": 5,
    "topics": ["economy", "politics"],
    "entities_count": 12
  }
}
```

## Configuration Parameters

The clustering behavior can be fine-tuned through the API request body or by setting environment variables for defaults.

- `similarity_entity` (float, default: 0.40): The cosine similarity threshold required for two texts that share an entity to be connected in the graph.
- `similarity_global` (float, default: 0.60): The higher cosine similarity threshold required for two texts with no shared entities to be connected.
- `big_community_size` (int, default: 30): The maximum size of a community before the system attempts to split it into smaller, more cohesive sub-clusters.
- `avg_similarity_min` (float, default: 0.50): During the splitting of large communities, if the average similarity of a community is above this threshold, it will not be split further, even if it's large.
- `topic_labels` (list of strings, optional): A list of custom topic labels to use for the topic-gating step.
- `CLUSTERING_ALIAS_THR` (float, default: 0.20, internal): The cosine distance threshold for clustering entity aliases. Not user-configurable via API.

## Example Usage

### Python

```python
import requests
import json

texts = [
    "Tesla stock surges after earnings beat",
    "Apple announces new iPhone features",
    "Electric vehicle sales grow worldwide",
    "Major earthquake hits California",
    "Emergency services respond to quake"
]

response = requests.post("http://localhost:8000/cluster", json={
    "texts": texts,
    "debug": True
})

if response.status_code == 200:
    result = response.json()
    print(f"Found {result['total_groups']} clusters from {result['total_texts']} texts")
    print(json.dumps(result, indent=2))
else:
    print(f"Error: {response.status_code}")
    print(response.text)

```

### curl

```bash
curl -X POST "http://localhost:8000/cluster" \
  -H "Content-Type: application/json" \
  -d '{
    "texts": [
      "Tesla stock surges after earnings beat",
      "Apple announces new iPhone features",
      "Electric vehicle sales grow worldwide"
    ],
    "debug": true
  }'
```

## Model Dependencies

The clustering functionality relies on several pre-trained models:

1.  **Sentence Transformer**: `all-MiniLM-L6-v2` for generating text embeddings.
2.  **SpaCy Model**: `en_core_web_sm` for named entity recognition.
3.  **BART Classifier**: `valhalla/distilbart-mnli-12-3` for topic classification.

### Installation

Ensure all dependencies are installed from `requirements.txt` and the SpaCy model is downloaded:

```bash
pip install -r requirements.txt
python -m spacy download en_core_web_sm
```

## Performance Considerations

- **Complexity**: The core similarity computation is O(n²), making it resource-intensive for very large `n` (number of texts). The service is optimized for handling hundreds to a few thousand texts per request.
- **Memory Usage**: The models (especially the sentence transformer and classifier) require significant memory. A machine with at least 8GB of RAM is recommended, with more for GPU usage.
- **Batch Processing**: Internally, the service uses batching for NLP and embedding tasks to improve efficiency.
- **Hardware Acceleration**: The service will automatically leverage CUDA (NVIDIA GPUs) or MPS (Apple Silicon) if available, falling back to CPU otherwise. GPU usage significantly speeds up processing.

## Error Handling

The endpoint is designed to be robust and provides clear error messages:

- `503 Service Unavailable`: Returned if the clustering models (embedder or NLP) failed to load on startup.
- `400 Bad Request`: Returned if the `texts` field is empty or missing from the request.
- `408 Request Timeout`: If the clustering process exceeds the configured timeout.
- `500 Internal Server Error`: For any other unexpected failures during the clustering process.

## Best Practices

1.  **Text Quality**: For best results, provide clean, well-formed text. The system performs minimal cleaning (removing newlines and extra whitespace).
2.  **Batching**: For very large datasets, it's better to send multiple smaller requests (e.g., 1000 texts each) rather than one massive request.
3.  **Parameter Tuning**: The default similarity thresholds are a good starting point, but they may need to be adjusted for your specific domain or desired cluster granularity. Use `debug: true` to inspect the graph construction and understand why texts are or are not being grouped.
4.  **Custom Topics**: If your texts cover a specific domain not well-represented by the default topics, providing custom `topic_labels` can significantly improve the quality of the topic-gating step.

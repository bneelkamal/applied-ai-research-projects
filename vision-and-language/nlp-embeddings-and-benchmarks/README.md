# Word Embeddings & NLP Benchmark Evaluation

Training and benchmarking multilingual word embeddings on IndicCorpV2-5k using `gensim`, with OOV-safe retrieval and qualitative word-pair error analysis.

## Key Components
- **Corpus Preparation**: IndicCorpV2-5k loading, punctuation cleanup, and script-aware tokenization (`tokenize_indic`, `matches_script`).
- **OOV-Safe Embedding Retrieval**: Single-token and multi-token embedding lookup (`get_single_token_embedding`, `get_word_embedding`) with cosine similarity scoring (`compute_cosine_sim`).
- **Benchmarking & Error Analysis**: Evaluates trained models against benchmark word-similarity pairs (`evaluate_model`), exports `.npy` embedding artifacts, and inspects the 7 highest- and lowest-scoring word pairs.

## Tech Stack
- Python, Gensim, Hugging Face `datasets`, Scikit-Learn, SciPy, Pandas, NumPy, Matplotlib

## How to Run
Open [`nlp_embeddings_and_benchmarks.ipynb`](./nlp_embeddings_and_benchmarks.ipynb) in Jupyter or Google Colab and run cells sequentially.

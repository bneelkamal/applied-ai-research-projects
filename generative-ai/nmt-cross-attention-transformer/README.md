# Neural Machine Translation with Cross-Attention (English to Spanish)

Sequence-to-sequence Transformer model built from scratch in PyTorch for English-to-Spanish neural machine translation using multi-head cross-attention.

## Key Components
- **Text & Vocabulary Pipeline**: Text normalization (`clean_text`), vocabulary construction (`build_vocab`), and PyTorch `TranslationDataset`.
- **Transformer Encoder-Decoder**: Sinusoidal `PositionalEncoding`, encoder self-attention, and multi-head cross-attention linking decoder queries to encoder memory states.
- **Training & Inference**: End-to-end training/validation loop with loss tracking and greedy autoregressive decoding for translation samples.

## Tech Stack
- Python, PyTorch, Hugging Face `datasets`, Matplotlib

## How to Run
Open [`nmt_cross_attention_transformer.ipynb`](./nmt_cross_attention_transformer.ipynb) in Jupyter or Google Colab and execute cells sequentially.

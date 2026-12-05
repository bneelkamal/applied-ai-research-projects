# Parameter-Efficient Fine-Tuning (PEFT) with Adapters

Modular bottleneck Adapter implementation injected into a frozen pretrained BERT backbone for parameter-efficient supervised fine-tuning (SFT) on sentiment classification.

## Key Components
- **Tokenization & Preprocessing**: Dataset preparation via Hugging Face `datasets` and BERT tokenization (`tokenize_fn`).
- **Bottleneck Adapter (`CustomAdapter`)**: Low-rank down-projection, non-linearity, and up-projection residual module keeping base model weights frozen.
- **Model Injection (`AttentionAdapterWrapper`)**: Wraps transformer attention blocks cleanly to train only lightweight adapter parameters alongside classification heads (`predict_sentiment`).

## Tech Stack
- Python, PyTorch, Hugging Face `transformers`, Hugging Face `datasets`, Matplotlib

## How to Run
Open [`peft_adapter_finetuning.ipynb`](./peft_adapter_finetuning.ipynb) in Jupyter or Google Colab and run cells sequentially.

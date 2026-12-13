# Transformer

A lightweight character-level GPT-style language model implemented from scratch with PyTorch. The project trains a small Transformer on `input.txt` and then generates new text one character at a time.

## Features

- Character-level tokenization
- Token and learned positional embeddings
- Causal multi-head self-attention
- Transformer blocks with residual connections and layer normalization
- Feed-forward layers with dropout
- Training and validation loss tracking
- Automatic generation on macOS Apple Silicon using MPS or on CPU

## Model Configuration

The current configuration is optimized for a modest MacBook, Increasing them provides more model capacity but requires more compute

| Parameter | Value |
|---|---:|
| Batch size | 32 |
| Context length | 128 characters |
| Transformer layers | 4 |
| Attention heads | 4 |
| Embedding dimension | 256 |
| Dropout | 0.20 |
| Training iterations | 3000 |
| Learning rate | 3e-4 |

With 256 embedding dimensions and 4 heads, each attention head has a size of 64.

## Project Structure

```text
.
├── gpt.py        # Model, training loop, and text generation
├── input.txt     # Character-level training corpus
├── pyproject.toml
└── uv.lock
```

## Requirements

- Python 3.11 or newer
- PyTorch

## Setup

### Using a virtual environment

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install torch
```

### Using uv

```bash
uv sync
```

## Training

Place your training text in `input.txt`, then run:

```bash
python gpt.py


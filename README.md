# Transformer

A character-level GPT-style transformer written in PyTorch.

## Setup

```bash
python -m venv .venv
source .venv/bin/activate
pip install torch
```

Place the training text in `input.txt`, then run:

```bash
python gpt.py
```

The model trains on character sequences and samples text after training.

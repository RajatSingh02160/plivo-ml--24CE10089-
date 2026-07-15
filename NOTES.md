# NOTES

## Objective

Improve the baseline GPT model while respecting the assignment constraints:

- Maximum 2000 optimizer steps
- Maximum 2 million parameters
- No pretrained models
- Train only on the supplied corpus

## Experimental Approach

I followed a controlled experimentation strategy where only a small number of changes were made at a time.

The experiments included:

- AdamW optimizer
- Cosine learning rate scheduling
- Gradient clipping
- Weight tying
- Different initialization
- Increased embedding dimension
- Dropout regularization

## Results

Optimizer and regularization changes consistently degraded validation BPB.

The best improvement came from increasing the embedding dimension from 160 to 192 while keeping the remaining training pipeline unchanged.

## Final Model

Embedding Dimension : 192

Layers : 4

Heads : 4

Dropout : 0.0

Optimizer : Adam

Final BPB : 2.3472

## Future Improvements

Given additional time, I would explore:

- Byte-level BPE tokenizer
- Rotary Positional Embeddings
- RMSNorm
- SwiGLU feed-forward layers
- Longer training schedules

# Architecture Overview

## Model Architecture

MiniAgent uses a Llama-style decoder-only transformer:

```
Input Tokens → Embedding → [Transformer Block × N] → RMSNorm → LM Head → Output Logits

Transformer Block:
  → RMSNorm → GQ-Attention (RoPE) → Residual
  → RMSNorm → SwiGLU FFN (or MoE) → Residual
```

### Model Sizes

| Model | Params | dim | layers | heads | KV heads | Training Time |
|-------|--------|-----|--------|-------|----------|---------------|
| MiniAgent-26M | 25.8M | 512 | 8 | 8 | 2 | ~2h on 3090 |
| MiniAgent-108M | 108M | 768 | 16 | 12 | 4 | ~8h on 3090 |
| MiniAgent-MoE-145M | 145M | 512 | 8 | 8 | 2 | ~6h on 3090 |

### Key Design Decisions

Based on minimind (Apache 2.0):
- **RMSNorm** over LayerNorm (faster, no mean computation)
- **SwiGLU** over ReLU (better gradient flow)
- **RoPE** over absolute position embeddings (better length generalization)
- **GQA** (Grouped-Query Attention) for memory efficiency
- **YaRN** for long-text extrapolation beyond training length
- **Weight tying** (embedding = lm_head) to reduce parameter count

### Advertising Extensions
- Tokenizer includes PPC terminology (CPA, ROAS, GAQL, etc.)
- Training data is advertising-domain specific
- Evaluation benchmarks test PPC knowledge, not general trivia

## MCP Architecture

```
Claude Code / Cursor / Agent
        │
        ▼
  ┌─────────────┐
  │ FastMCP      │ ← stdio or HTTP transport
  │ Server       │
  └──────┬──────┘
         │
    ┌────┴────┐
    │ Auth    │ ← 3-strategy: token → OAuth → ADC
    │ Module  │
    └────┬────┘
         │
    ┌────┴────┐
    │ Google  │ ← 29 tools (read, audit, write, docs)
    │ Ads API │
    │ v23     │
    └─────────┘
```

## Training Pipeline

```
Stage 1: Pretrain    → Learns advertising language (500MB corpus)
Stage 2: SFT         → Learns to follow PPC instructions (50MB)
Stage 3: LoRA        → Fine-tune on YOUR account data (your data)
Stage 4: DPO         → Aligns with good PPC advice (20MB)
Stage 5: GRPO        → Group relative policy optimization
```

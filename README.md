# CCoT Neural Geometry

Pairwise dot-product similarity of thought representations across three continuous chain-of-thought (CCoT) approaches, using GPT-2 checkpoints from the [SIM-CoT](https://github.com/sail-sg/SIM-CoT) project:

- **NLP Logits / Input Embeds** — base GPT-2 fed ground-truth CoT text from GSM8K
- **Coconut** — `internlm/SIM_COT-GPT2-Coconut`
- **CODI** — `internlm/SIM_COT-GPT2-CODI`

![ccot_geometry](ccot_geometry.png)

## Setup

```bash
uv venv && uv pip install -e .
```

Then open `CCoT-geometry.ipynb` and run all cells (requires a CUDA GPU).

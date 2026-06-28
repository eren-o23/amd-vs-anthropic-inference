# AMD vs Anthropic Inference — AI AMD Academy

A comparison notebook built as an extension of AMD's AI on AMD Academy course. The course introduced local LLM inference using vLLM on AMD MI300 GPUs. This project takes that foundation and turns it into an analytical piece — running the same prompts through both backends and measuring the difference.

## What this is

Two chatbot implementations, one comparison:

- **Local inference** — Qwen3-4B running on an AMD MI300 GPU via vLLM, inside the AMD Developer Cloud
- **API inference** — Anthropic's claude-sonnet-4-6 via the Anthropic Python SDK, with streaming

Both share the same ipywidgets UI. The comparison cell runs an identical prompt through both backends and logs latency, token count, and cost side by side.

## Results

These numbers are from a single prompt run in the AMD Developer Cloud:

| Metric | Anthropic Claude (API) | AMD MI300 + vLLM (local) |
|---|---|---|
| Time to first token | 0.91s | n/a |
| Total response time | 3.68s | 1.25s |
| Output tokens | 117 | 70 |
| Output characters | 489 | 312 |
| Est. cost / query | $0.001836 | $0.00 marginal |
| Cost model | $3.0/1M in, $15.0/1M out | $0 marginal (hardware provisioned) |

Local inference was ~3x faster end-to-end, though the models produced different output lengths. The API's 0.91s time to first token reflects network and infrastructure overhead — local inference begins generating immediately. The $0 marginal cost on the AMD side assumes a provisioned instance; at ~$3–4/hr, local inference only becomes cheaper than the API at sustained high query volumes.

## Background

Built during AMD's AI on AMD Academy course, which covers local LLM deployment on AMD hardware using ROCm and vLLM. The course notebook built a basic chatbot; this project extends it by adding an Anthropic API backend and a structured comparison layer.

## Notebooks

- `ai_chatbot_comparison.ipynb` — the main comparison notebook (both backends + side-by-side metrics)

## Requirements

To run the Anthropic cells, set your API key before launching Jupyter:

```bash
export ANTHROPIC_API_KEY='sk-ant-...'
pip install anthropic
```

The vLLM cells require the AMD Developer Cloud environment with an MI300 instance. They will gracefully skip if the model isn't loaded.

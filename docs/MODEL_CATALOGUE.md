# ASCEND — Model catalogue

Local inference runs in the browser via [WebLLM](https://github.com/mlc-ai/web-llm) (MLC, Apache-2.0) with WebGPU acceleration. Models are Qwen2.5-Instruct (Alibaba, Apache-2.0 licence) served through the official MLC distribution on Hugging Face. No model weights are committed to this repo.

| Model | Parameters | Download size | Recommended for |
|---|---|---|---|
| Qwen2.5-0.5B-Instruct | 0.5B | Shown in the in-app Model Manager | Lowest-resource devices; fastest load, weakest answers |
| Qwen2.5-1.5B-Instruct (default, recommended) | 1.5B | ~900 MB | Balanced choice for most student devices |
| Qwen2.5-3B-Instruct | 3B | Shown in the in-app Model Manager | Capable hardware; stronger answers |
| Qwen2.5-7B-Instruct | 7B | Shown in the in-app Model Manager | Strong hardware only; largest download and memory use |

Notes:

- The 1.5B ≈ 900 MB figure is the one verified from the app's own download flow. Other models' exact download sizes are displayed by the in-app Model Manager from real metadata — they are not restated here to avoid stale figures.
- The Model Manager verifies downloads, runs a health check (a real inference, reporting reply + time), and marks a model Ready only after all checks pass.
- Hardware guidance is conservative: the 1.5B default targets the broad student audience (around 8 GB RAM, integrated graphics). Larger models need more memory and a capable GPU; the preflight check reports honestly when a device cannot run the selected model.
- After download, models are cached by the browser and work offline where the runtime supports it.
- Removing a model reclaims its disk space; a model in active use must be unloaded first.

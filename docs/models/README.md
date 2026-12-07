# Model artifacts

This directory documents the model artifacts produced for Lab 21 by Bùi Quang Huy
(2A202603469).

- Base model: [Qwen/Qwen3-0.6B](https://huggingface.co/Qwen/Qwen3-0.6B)
- Pinned revision: `c1899de289a04d12100db370d81485cdf75e47ca`
- License: Apache License 2.0
- Adapter: all-linear LoRA, rank 16, alpha 32, trained on the LogiX tool-call contract
- GGUF exports: f16, Q8_0, and Q4_K_M

The adapter ZIP and GGUF files are intentionally kept outside Git because of their
size. They are available in the [Google Drive artifact folder](https://drive.google.com/drive/folders/19QgcZqpTM5rxX3Q10sPjW3Lo0XgOeUWx).
The folder contains the adapter ZIP, all three GGUF files, this provenance note,
and the Qwen license text.

The original Qwen model files remain available from the Hugging Face source above.

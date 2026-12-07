# LAB 21 LoRA and GGUF artifacts

Bùi Quang Huy, 2A202603469, L3A. Student experiment on the synthetic LogiX-VN
tool-use benchmark.

Base model: Qwen/Qwen3-0.6B, revision
`c1899de289a04d12100db370d81485cdf75e47ca`.

Source: https://huggingface.co/Qwen/Qwen3-0.6B

License: Apache License 2.0. See [Qwen's license](https://huggingface.co/Qwen/Qwen3-0.6B/blob/main/LICENSE).

The adapter contains all-linear LoRA updates trained on the LogiX tool-call
contract. The GGUF files merge those updates into the Qwen weights. Q8_0 and
Q4_K_M additionally quantize the merged weights.

Download the adapter and GGUF files from the
[Google Drive artifact folder](https://drive.google.com/drive/folders/19QgcZqpTM5rxX3Q10sPjW3Lo0XgOeUWx).

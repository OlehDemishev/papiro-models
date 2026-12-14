# Papiro Gemma 4 E2B (`gemma4-e2b-run3-r04`)

Fine-tuned [Gemma 4 E2B (`google/gemma-4-E2B-it`)](https://huggingface.co/google/gemma-4-E2B-it) trained by Papiro on fictional German letters (LoRA `run3`, round 4), merged into the base weights and exported to GGUF for `llama.cpp`.

## Release files

Each model is split into 2,000,000,000-byte chunks (with the last part shorter) to fit GitHub Releases' 2 GB per-file limit. The Papiro app downloads, joins, and verifies the whole-file SHA-256 automatically.

| Target | Whole file | Quantization | Total size | Parts |
| --- | --- | --- | ---: | --- |
| **Mac (macOS)** | `trained-run3-r04-q8.gguf` | `Q8_0` | 4.95 GB (`4,954,582,560` B) | `.part00`, `.part01`, `.part02` |
| **iPhone (iOS)** | `trained-run3-r04-q6_k-imatrix.gguf` | `Q6_K` + importance matrix | 3.84 GB (`3,840,468,736` B) | `.part00`, `.part01` |

`trained-run3-r04-q6_k-imatrix.gguf` is quantized with an importance matrix calibrated on 150 fictional training letters.

## Joining parts and verifying SHA-256

```bash
# Mac (Q8_0)
cat trained-run3-r04-q8.gguf.part* > trained-run3-r04-q8.gguf

# iPhone (Q6_K + imatrix)
cat trained-run3-r04-q6_k-imatrix.gguf.part* > trained-run3-r04-q6_k-imatrix.gguf

# Verify parts and/or assembled files against SHA256SUMS
shasum -a 256 -c SHA256SUMS --ignore-missing
```

Or check a single assembled file directly:

```bash
shasum -a 256 trained-run3-r04-q8.gguf
shasum -a 256 trained-run3-r04-q6_k-imatrix.gguf
```

## Held-out evaluation (40 fictional letters)

| Metric | `Q8_0` (4.95 GB) | `Q6_K` + imatrix (3.84 GB) |
| --- | --- | --- |
| Valid JSON | 100.0% (40/40) | 100.0% (40/40) |
| Role accuracy | 87.9% (313/356) | 87.1% (310/356) |
| Key roles (P / R) | 84.3% / 85.2% | 82.5% / 85.2% |
| Action | 82.5% (33/40) | 87.5% (35/40) |
| Category | 70.0% (28/40) | 70.0% (28/40) |
| Doc type | 85.0% (34/40) | 87.5% (35/40) |
| Explicit deadline dates (P / R) | 76.7% / 79.3% | 76.7% / 79.3% |
| Deadline rules (P / R) | 100.0% / 58.3% | 100.0% / 66.7% |
| Summary in Russian | 100.0% (40/40) | 100.0% (40/40) |
| Median time per letter | 20.0 s (Mac mini) | 18.4 s (MacBook Air) |

## License

The base model **Gemma 4 E2B** is released by Google under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0), and these fine-tuned weights are distributed under Apache License 2.0 as well.

Gemma 4 model card and terms: https://ai.google.dev/gemma/docs/core

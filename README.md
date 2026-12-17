# 🌙 Luna & Quasar

Open-source fine-tuning of small and large **agentic coding models**, trained on **real extracted engineering work** rather than synthetic toy problems.

> [!WARNING]
> **Early stage.** The first public model, Luna 1 Lite *Test 2*, is a demo trained on a very small dataset to validate the pipeline. It is not production-ready.

Both model families are scoped to teach exactly three things on top of what the base model already does well (writing correct code):

1. **Updated framework/SDK/library knowledge**
2. **Reasoning and planning before acting**: read context, plan, then act, don't guess
3. **Efficient tool/token usage**: no wasted tool calls, no rambling

## Models

| Model | Base model | Status |
|---|---|---|
| **Luna 1 Lite** | Qwen2.5-Coder-3B-Instruct | [Test 2 adapter](https://huggingface.co/sinamsv00/Luna-1-Lite-LoRA-Test-2) and [demo Space](https://huggingface.co/spaces/sinamsv00/Luna-1-Lite-Demo) (non-commercial license, see below) |
| **Luna 1** | Qwen2.5-Coder-7B-Instruct | Planned |
| **Quasar 1 Lite** | Qwen2.5-Coder-14B | Planned |
| **Quasar 1** | Qwen3-Coder-30B-A3B (MoE) | Planned |

### Luna 1 Lite — Test 2 results

First assistant turn on 14 held-out records (tiny sample, rough numbers):

| Metric | Base | Test 2 |
|---|---|---|
| Plan use matches the reference | 7% | **93%** |
| Calls a tool when one is expected | 12% | **100%** |
| First tool matches the reference | 0% | **75%** |
| Tool-call JSON parses | 33% | **100%** |

Known weaknesses: it calls tools when a direct answer is enough, guesses file paths instead of searching first, and is unreliable on library facts. See the [model card](https://huggingface.co/sinamsv00/Luna-1-Lite-LoRA-Test-2) for caveats on these numbers.

## What lives where

- **Dataset** — [huggingface.co/datasets/sinamsv00/Luna](https://huggingface.co/datasets/sinamsv00/Luna). Raw records as `.jsonl` and `.parquet` topic files, plus the dataset card (schema, methodology, source projects). This repo does **not** mirror the data.
- **Models and demo** — on the Hugging Face Hub (links above).
- **This repo** — the conversion script, the Colab notebooks, and the fine-tuning documentation.

Everything is public, end to end: data, scripts, notebooks, and weights.

```
.
├── cahtml.py                      # raw record -> Qwen ChatML conversion script
├── notebooks/
│   ├── 01_prepare_chatml.ipynb    # raw dataset on the Hub -> ChatML files on the Hub
│   ├── 02_train_luna.ipynb        # QLoRA fine-tune + base-vs-tuned comparison
│   └── 03_publish_demo.ipynb      # model card, public model, ZeroGPU demo Space
└── tests/                         # placeholder
```

## Pipeline

All notebooks run in Google Colab. A free **T4** is enough for Luna 1 Lite. Publishing and pushing need an `HF_TOKEN` (write access) in Colab Secrets.

1. **`01_prepare_chatml.ipynb`** reads the raw dataset from the Hub and writes ChatML files to a separate dataset repo.
2. **`02_train_luna.ipynb`** trains a LoRA adapter with [Unsloth](https://github.com/unslothai/unsloth) on those ChatML files. It drops `wasteful` examples, holds out an eval set, and compares the base and tuned model on the held-out records.
3. **`03_publish_demo.ipynb`** writes the model card, makes the model repo public, and creates a demo Space.

Raw JSONL/Parquet is the source of truth. ChatML is generated on demand and never edited by hand.

## Lessons learned

- **Qwen2.5-Coder cannot learn its special `<tool_call>` token with LoRA alone.** Our first run never produced a single tool call, even though most training examples had one. Rewriting the tags to plain text (`<tools>`) fixed it. Notebook 02 does this conversion on load.
- **Keep `wasteful` examples out of SFT.** They are reserved for future preference training (DPO).
- **Parquet turns missing tool arguments into `null`.** Strip them before rendering, or the model learns to emit them.
- **Check the base model's license early.** Qwen2.5-Coder-3B is not Apache-2.0 (see below).

## Known issues

- `cahtml.py` still writes `<tool_call>` tags and keeps `null` arguments. `02_train_luna.ipynb` compensates; the script itself is not yet fixed.
- Only the first assistant turn is evaluated. Multi-step behavior is untested.

## Source projects

Real bugs, refactors, features, and multi-file changes from these projects are extracted into training records:

- **Nebula** — Rust/Python AI assistant with Web, Telegram, and Discord adapters over a shared core (auth, memory, usage limits, AI provider routing).
- **NumRS** — Rust linear algebra library.

## Status

- [x] Dataset topic batches published on the Hub
- [x] ChatML preparation notebook
- [x] Training notebook for Luna 1 Lite (free-tier Colab T4)
- [x] Luna 1 Lite Test 2 adapter and demo Space
- [ ] Fix tool-call tags and `null` handling in `cahtml.py`
- [ ] More data: no-tool answers, search-before-guessing paths, current SDK knowledge
- [ ] Multi-turn evaluation harness
- [ ] Fine-tuning documentation (config, hardware, hyperparameters)
- [ ] Luna 1 (7B) and Quasar 1 pipelines

## Contributing

Dataset contributions (new topic batches) go through the Hugging Face dataset repo; see its dataset card for the record schema and quality bar. Notebooks, training code, eval tooling, and docs are welcome here via pull request.

## License

- **Code and dataset:** [MIT](LICENSE).
- **Model weights:** they inherit the license of their base model. The Luna 1 Lite adapter is a derivative of Qwen2.5-Coder-3B-Instruct and is released under the **[Qwen Research License](https://huggingface.co/Qwen/Qwen2.5-Coder-3B-Instruct/blob/main/LICENSE) (non-commercial)**. The other Qwen2.5-Coder sizes are Apache-2.0, but each release will state its own license.

Built with Qwen. Qwen is licensed under the Qwen RESEARCH LICENSE AGREEMENT, Copyright (c) Alibaba Cloud. All Rights Reserved.

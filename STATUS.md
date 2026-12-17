# SurveyLens: status and handoff

Last updated: 2026-12-17

**How to use this file.** The assistant has no memory between chats. To continue in a new chat, paste this whole file as the first message and say which step you are on.

## Project in brief

A self-hosted, autoscaling LLM service for survey data quality. A user uploads a survey file. An agent checks quality (duplicates, speeding, straight-lining, odd answers), explains each flag in plain language and cites a curated knowledge base. The whole system is containerised, autoscaled, load-tested and profiled.

Requirements and where they live:

- **FastAPI:** public API (upload, ask, streaming answers), logging, rate limits, tests.
- **LangChain:** agent with tools (CSV profiler, SQL query, chart); step limit and retries.
- **OKF (Open Knowledge Format v0.3, released Nov 2026):** a 30 to 50 concept bundle on survey methodology, plus a retriever that uses its metadata (trust tiers, freshness, lifecycle, `superseded_by`).
- **CUDA:** GPU near-duplicate detection (cosine similarity over thousands of records) with a custom kernel, benchmarked against CPU and PyTorch.
- **Docker + Kubernetes:** separate containers for API, model server and worker; autoscale on queue depth (HPA or KEDA) on a local cluster (kind or minikube).
- **Observability:** traces and a latency breakdown (network, queue, retrieval, prefill, decode) under load tests (k6 or Locust).
- **Model behaviour:** system prompts, LoRA/QLoRA on a narrow task (structured, cited explanations), guardrails; compared against a prompt-only baseline on an instruction-following test set.

Phases: **A** MVP (FastAPI + small open model + OKF retriever + Dockerfile). **B** LangChain agent + evaluation set. **C** Kubernetes autoscaling, Prometheus/Grafana, load tests, bottleneck report with before/after numbers. **D** CUDA similarity kernel, GPU profiling, benchmark table. **E** LoRA fine-tune, behaviour-control tests, final write-up. A to C is the minimum viable result; D and E are stretch.

**Key experiment:** plain RAG versus metadata-aware retrieval over OKF bundles on the same 40 questions, with planted traps (outdated, superseded, low-trust concepts). Measure correct-answer rate, stale-answer rate, recall@k and latency. "No improvement" is a valid result.

Also measure: agent task success; tokens and cost per task; p50/p95 latency; replica count versus load; GPU utilisation and memory; kernel speedup versus CPU; fine-tune win rate versus the base model.

## Rules (decided)

- Public or synthetic data only. Never client or employer data.
- Every result is compared against a baseline. Report whatever comes out, including losses.
- Behaviour control via system prompts, LoRA and guardrails.
- Say "metadata-aware retrieval over OKF bundles", not "a new AI search algorithm".
- A skill or result goes on the resume only after it works and is measured.

## How to work with the assistant

- Be honest and direct, including saying when something is a bad idea or when it does not know. Verify facts about current tools and versions with a search.
- One phase at a time. Give steps and reasoning first; give code only when asked.
- Ask at most one question at a time.
- Commands are for Command Prompt on Windows, not PowerShell (PowerShell mangles inline JSON quoting).

## Where we are: Phase A (MVP)

| Step | State |
|---|---|
| 1. Baseline the environment | Done |
| 2. Model server | Server works for both quantisations. Repeatable benchmark pending |
| 3. Bundle, trap map, frozen question set | Not started |
| 4. Two retrievers, one interface | Not started |
| 5. FastAPI MVP | Not started |
| 6. Dockerfile and compose | Not started |

Phase A is done when one `docker compose up` answers a question with cited concept IDs in either retrieval mode, the frozen eval set and pinned versions are committed, and first latency numbers exist.

## Hardware and versions

**Machine**
- GPU: NVIDIA GeForce RTX 2050 Laptop (Ampere GA107), 4096 MiB, compute capability 8.6 (confirmed by the CUDA n-body sample), 30 W power cap.
- Driver 610.62 (WDDM), CUDA 13.3 reported by nvidia-smi. The CUDA Toolkit is not installed; it is not needed until Phase D.
- Windows with Docker Desktop (WSL2 backend). GPU access from containers works.
- 16 GB RAM, Intel Core i5 12th gen (exact model pending), about 230 GB free disk. Always plugged in.
- Power settings at first check: Energy saver on, power mode Best Power Efficiency. **Not yet changed** to Best performance. Benchmarks must wait for this.
- Steam is left open (hardware acceleration off, 0 MiB VRAM observed). Keep this condition fixed for every run and avoid game downloads during timed runs.
- CUDA n-body smoke test: about 2.62 TFLOP/s on two runs (a 20 ms burst, not a benchmark).

**Model server**
- Image: `ghcr.io/ggml-org/llama.cpp:server-cuda13`, digest `sha256:dbd59adc5128257c4fc7f13da76254cdd85eff068f916ba8519a0af293993573`.
- llama.cpp build `b13360-ef7927ca1` (read from `system_fingerprint`).
- Model repo: `lmstudio-community/Qwen3.5-2B-GGUF`, revision `bb84e11355a036e28f080c7793fa6d22b7c4e344`.
- `Qwen3.5-2B-Q4_K_M.gguf`: 1,270,808,032 bytes, SHA-256 `0bfe35afc9f05b7fac3fa04925e051ac7939a42a8a17ea11afc99701bea826cc` (verified with certutil).
- `Qwen3.5-2B-Q8_0.gguf`: 2,012,012,000 bytes, SHA-256 `30d5d309e77d48b44325fe8eee08f4201f99687752f9a4a77fa66498457b45f4` (taken from the cache blob name; the same naming rule was verified on the Q4_K_M file).
- Flags: `-ngl 99 -np 1 -c 8192 --jinja --no-mmproj`. Thinking is turned off with `llama.env` (`LLAMA_ARG_CHAT_TEMPLATE_KWARGS={"enable_thinking":false}`).

## Measurements so far (provisional: single calls, short prompt, 8K context, thinking off)

| | Q4_K_M | Q8_0 |
|---|---|---|
| Decode speed | about 60 tokens/s | about 40 tokens/s |
| VRAM at idle after one request | 1,465 MiB | 2,173 MiB |
| Bandwidth ceiling (112 GB/s divided by file size) | about 88 tokens/s | about 56 tokens/s |
| Measured as share of ceiling | about 68% | about 72% |

- VRAM is roughly file size plus 250 MiB at 8K context. Windows does not show per-process VRAM, so read total used minus the 0 MiB baseline.
- The first launch without the thinking switch made the model reason at length (all 200 tokens were reasoning, empty answer), contrary to the model card's non-thinking default for the 2B. The environment-file setting fixed it.
- Informal closed-book check (one question, one sample per quantisation): both quantisations invented a wrong definition of straight-lining. This is the argument for the knowledge base, not a finding.

## Decisions so far, and why

**Model.** Start with Qwen3.5-2B (Apache 2.0), served by the llama.cpp server container. It fits the 4 GB card with room for context; the 4B at Q4_K_M is about 3 GB and leaves little headroom. Alternatives: Qwen3-1.7B (Qwen's own table shows higher non-thinking IFEval than the 2B: 68.2 versus 61.2, vendor-reported) and Phi-4-mini (MIT). A bake-off on the project's own questions happens after Steps 3 and 4. The Q4_K_M versus Q8_0 choice is open: Q4_K_M is faster; whether Q8_0 gives better grounded answers is for the question set to show.

**OKF v0.3.** The spec was read from a cached snapshot dated 18 Nov 2026; clone the repo and pin the commit, and log it with every result. The old GoogleCloudPlatform repo is no longer updated. v0.3 has two breaking changes from v0.2, and pre-1.0 minor versions may break again. Third-party libraries found (Rust, Dart) implement v0.2, so write a small loader for the fields below unless the repo's own tooling covers v0.3, and use the spec's Appendix A worked example as the first unit tests.
- `status`: draft, stable or deprecated; missing means stable; unknown counts as not stable.
- `superseded_by`: new in v0.3; follow it when filtering to current knowledge.
- `stale_after`: absolute time; stale means "re-check", not "false"; unparseable is never fresh.
- Trust tier from current verification events only: none = unverified, non-human actors only = machine-confirmed, a `human:` actor = human-reviewed.
- Retriever design: trust tiers are advisory and consumers must not reject a concept for missing optional metadata, so hard-exclude only deprecated concepts and treat staleness and low trust as down-rank or flag signals. Make each rule switchable for ablation.

**Experiment design.**
- Circularity risk: traps that map one-to-one onto metadata fields make the OKF-aware arm win by construction. Add traps with no metadata signal (stale content marked stable and human-reviewed), traps where metadata is wrong, questions where the deprecated concept is the correct answer, and clean controls. Report per trap type.
- Freeze the 40 questions, answer key and trap map in git (tagged) before writing any OKF-aware retrieval code. Fix an evaluation as-of date so `stale_after` results are reproducible.
- At 40 questions a rate of 50 to 80% has a 95% interval of roughly plus or minus 12 to 15 points. Report paired per-question wins and losses. Expect plain recall@5 near ceiling with 30 to 50 concepts, so also track recall@1, recall@3 and the rank of the answer-bearing concept.
- Add a no-retrieval arm as the floor under plain RAG.
- The knowledge base domain is survey data quality. Concepts are own paraphrases of public sources, listed in `sources`, with a `license` in the root index. No copied passages.

**Phase C.** A 4 GB GPU holds one model server, so replica scaling has to use CPU replicas inside the cluster. GPU passthrough into kind or minikube is unverified; check at Phase C. With 16 GB RAM, kind plus Prometheus plus Grafana plus a few CPU replicas will be tight.

**Phase E.** Unsloth lists bf16 LoRA for the Qwen3.5 2B at about 5 GB of VRAM and advises against 4-bit QLoRA for this model family, so the 2B cannot be fine-tuned on this card. Options: a free cloud GPU, or a base with a more conventional architecture. The served model is a config value, so nothing is blocked now.

**Phase D tooling.** nvidia-smi has a limited feature set under WSL. Check what it can report before the GPU utilisation measurements.

## Next steps

1. Set Energy saver off and Plugged in to Best performance. Close or pause Steam downloads.
2. Repeatable benchmark (PowerShell script against the running server): decode with a short prompt and 128 output tokens (1 warm-up and 10 timed runs per quantisation); prefill with a fixed prompt of about 3K tokens and a tiny output (10 timed runs); temperature 0; prompt caching off and the reported cached-token count checked to be 0; median, min and max; VRAM read after the long-prompt run.
3. Step 3: bundle (30 to 50 concepts), trap map, 40 questions with answer key; tag in git.
4. Steps 4 to 6 as in the table above.

## Open items

- Exact CPU model and core count.
- Docker Desktop version.
- Optional: re-verify the Q8_0 hash with certutil on the blob file.
- Power settings change (see Next steps).
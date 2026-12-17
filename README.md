# SurveyLens

A self-hosted, autoscaling LLM service for survey data quality. A user uploads a survey file. An agent checks it (duplicates, speeding, straight-lining, odd answers), explains each flag in plain language and cites a curated knowledge base built as an OKF (Open Knowledge Format) bundle. The whole system is containerised, autoscaled, load-tested and profiled.

This is a learning and portfolio project. It uses public or synthetic data only.

**Status:** Phase A (MVP), in progress. See [STATUS.md](STATUS.md) for decisions, measurements and next steps.

## Run the model server

Needs Windows with Docker Desktop (WSL2 backend) and an NVIDIA GPU. Run from the repository root in Command Prompt (the command uses `%cd%`, which is Command Prompt syntax). The first run downloads the model into `models\`, which is git-ignored.

```
docker run --rm --gpus all -p 8080:8080 -v %cd%\models:/models -e LLAMA_CACHE=/models --env-file llama.env ghcr.io/ggml-org/llama.cpp:server-cuda13 -hf lmstudio-community/Qwen3.5-2B-GGUF:Q4_K_M --no-mmproj --host 0.0.0.0 --port 8080 -ngl 99 -np 1 -c 8192 --jinja
```

Test it from a second Command Prompt window:

```
curl.exe http://localhost:8080/v1/chat/completions -H "Content-Type: application/json" -d "{\"messages\":[{\"role\":\"user\",\"content\":\"In one sentence, what is straight-lining in a survey?\"}],\"max_tokens\":200}"
```

A good reply has `content` filled in, no `reasoning_content`, and finish reason `stop`.

## Reproducibility notes

- `llama.env` turns the model's thinking mode off. Without it, this model reasons at length before answering and distorts latency and token counts.
- The `server-cuda13` tag moves as llama.cpp releases. The exact image digest, llama.cpp build, model revision, file sizes and hashes used for each measurement are recorded in [STATUS.md](STATUS.md).
- Every result should be read together with the hardware it was measured on: a laptop RTX 2050 with 4 GB of VRAM at a 30 W cap.
# engram-interview

Self-interview tool for the private "Engram" digital-persona project. The repo contains two files: `interview.py` and `Engram Project Handoff.md`.

## What it is
`interview.py` (Python 3.8+, standard library only) asks one question at a time about a chosen topic and saves dated Markdown transcripts to `data/interviews/`, tagged `[stated]` for later indexing. The handoff document describes the larger plan: a private, retrieval-grounded persona of Iman, RAG first, with locally runnable open-weight models preferred, and a status log stating "planning complete, data collection not started" (2026-10-12).

## Topics and languages
Built-in topic keys: `life-story`, `values`, `decisions`, `advice`, `technical`, `voice`, `regrets-hopes`, `work-craft`. `--topic` also accepts custom text. `--lang` accepts `fa`, `en`, `both` (default `both`). In-session commands: `/next`, `/skip`, `/topics`, `/quit`, `/help`; end a line with `\` to continue it.

## Backends
- `ollama` (default) — local model, example in the script docstring: `ollama pull qwen2.5:14b`.
- `anthropic` — Claude API, requires `ANTHROPIC_API_KEY`.
Defaults are `qwen2.5:14b` (Ollama) and `claude-sonnet-5-5` (Anthropic); override with `--model`.

## Run
No third-party packages are needed for the script.

```sh
python interview.py --list
python interview.py --topic values --lang fa
python interview.py --topic life-story --lang both --provider anthropic
```

## Config and status
`data/interviews/` is created at runtime; no `data/` directory or `.env` file is committed. The script warns about answers that look like keys or card numbers, and both the script and handoff require the repository to stay private. No ingest, ask, or index scripts are committed yet. Default branch: `main`.

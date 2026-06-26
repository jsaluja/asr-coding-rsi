# ASR for Coding Speech — Recursive Self-Improvement Pipeline

**Hackathon:** AI Engineer World's Fair 2026 (Jun 27–28, Shack15, SF)
**Theme:** Recursive Self-Improvement — AI that becomes more capable through continuous iteration

---

## The Problem

Whisper fails on coding-specific speech:
- Package names: `asyncio`, `kubectl`, `PyPI`, `venv`, `pydantic`
- Version strings: "torch two dot two dot zero"
- CLI commands: "git rebase dash dash onto", "pip install dash r requirements"
- CamelCase APIs: `FastAPI`, `numpy.ndarray`, `TypedDict`

General WER on these terms is poor. A room of AI engineers recognizes this immediately.

---

## The RSI Loop

```
Eval Whisper (small) on coding test set
    → WER breakdown by failure category
    → Meta-agent (Claude) analyzes failures
    → Generates targeted YouTube search queries
    → yt-dlp fetches real audio + auto-captions
    → Filter high-confidence segments
    → LoRA fine-tune Whisper small
    → Re-eval → repeat
```

The meta-agent decides *what to search for* based on *where the model fails*. That's the self-improvement signal.

---

## Stack

| Layer | Tool |
|---|---|
| ASR model | `openai/whisper-small` (HuggingFace) |
| Fine-tuning | HuggingFace PEFT + LoRA (~10 min/run on GPU) |
| Pseudo-labeler | `openai/whisper-large-v3` (labels data for small model) |
| Real audio data | `yt-dlp` — YouTube coding tutorials |
| Caption alignment | VTT timestamps → audio segments |
| Meta-agent | Claude (analyzes WER report, writes search queries) |
| Eval metric | WER overall + per category (packages, CLI, versions, APIs) |

---

## Data Pipeline

```bash
# Fetch audio + auto-captions from YouTube
yt-dlp "ytsearch10:python asyncio tutorial" \
  --extract-audio --audio-format wav \
  --write-auto-sub --sub-format vtt \
  --output "data/raw/%(id)s.%(ext)s"
```

### Confidence Filtering
- Run Whisper-large-v3 on raw audio → pseudo-labels
- Compare pseudo-labels vs YouTube auto-captions
- Keep segments where WER delta < 20% — high-confidence pairs
- Discard the rest

### Segmentation
- Align VTT timestamps to 10–30s audio chunks
- Each chunk = `(wav_segment, transcript)` training pair

---

## Meta-Agent Design

**Input:** WER report broken down by category
```
Package names:    34% WER
CLI commands:     28% WER  
Version strings:  41% WER
General speech:    8% WER
```

**Output:** YouTube search queries targeting worst categories
```
"pip install tutorial python packages 2024"
"semantic versioning python release"
"kubernetes kubectl command line walkthrough"
```

**Per iteration:**
1. Read WER breakdown
2. Rank categories by WER
3. Generate 5–10 search queries for top 2 worst categories
4. Fetch ~2h of audio per category
5. Filter, segment, fine-tune
6. Check if category improved → adjust strategy next round

---

## Evaluation

### Test Set (build once, freeze)
- 100 hand-curated sentences covering:
  - Python package names (50 unique packages)
  - pip/git/kubectl CLI commands
  - Version strings and numbers
  - CamelCase API names
  - Mixed coding + natural language

### Metrics
- WER per category (primary)
- Overall WER (secondary)
- WER vs Whisper-large-v3 (ceiling reference)

---

## 30h Timeline

| Hours | Task |
|---|---|
| 0–4 | Whisper LoRA fine-tuning pipeline (HF PEFT), verify end-to-end |
| 4–8 | Eval pipeline: WER broken down by category |
| 8–12 | yt-dlp fetch + VTT alignment + confidence filter |
| 12–16 | Meta-agent: Claude reads WER report, outputs search queries |
| 16–24 | Run 3–4 full RSI iterations, log WER curve per category |
| 24–30 | Demo polish: WER chart + agent reasoning trace per iteration |

---

## Demo Artifact

- **Chart:** WER per category across 4 generations
- **Agent trace:** written reasoning at each step ("model fails on package names → searched for pip tutorials → improved from 34% → 18%")
- **Live demo:** speak a code-heavy sentence, show before/after transcription

---

## Key Papers

- [Hyperagents (arXiv:2603.19461)](https://arxiv.org/abs/2603.19461) — Meta + task agent as editable code, DGM-H framework. Direct inspiration.
- [PostTrainBench — ICLR 2026 RSI Workshop](https://recursive-workshop.github.io/papers.html) — Can LLM agents automate LLM post-training? Closest analog.
- [Agent0 — ICLR 2026 RSI Workshop](https://recursive-workshop.github.io/papers.html) — Self-evolving agents from zero data via tool-integrated reasoning.
- [ICLR 2026 Workshop on Recursive Self-Improvement](https://recursive-workshop.github.io/)

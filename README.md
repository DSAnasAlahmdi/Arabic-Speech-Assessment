# Arabic Speech Assessment using LLMs

**Automated entry exam for an Arabic learning platform, powered by Google Gemini.**

> Course Project · B.Sc. Data Science · Umm Al-Qura University · 2026

---

## Overview

Placement interviews for Arabic learners are slow, need trained examiners, and vary between evaluators. This project is a proof-of-concept that automates the first placement decision: a learner uploads one spoken Arabic answer, and the system transcribes it and scores it against a structured, CEFR-aligned rubric in seconds.

The project also compares three models from the same family — **Gemini 2.5 Pro**, **Gemini 2.5 Flash** and **Gemini 2.5 Flash-Lite** — on both transcription and assessment, under one consistent API workflow.

---

## How It Works

```
Arabic audio upload
      │
      ▼
Normalize to mono 16 kHz WAV (ffmpeg)
      │
      ▼
Stage 1 — Transcription      Gemini 2.5 Pro / Flash / Flash-Lite
      │                      best successful transcript chosen by model priority
      ▼
Stage 2 — Assessment         same rubric, same prompt, every selected model
      │
      ▼
Scores table · comparison chart · Arabic & English feedback · downloadable ZIP bundle
```

Separating **transcription** from **assessment** keeps the comparison fair: a weak transcript should not be mistaken for weak assessment reasoning. Gemini 2.5 Pro can also act as a **common judge** to reduce self-evaluation bias.

---

## Assessment Rubric

Each criterion is scored as an integer from 0 to 10, and the model also returns a CEFR estimate, strengths, weaknesses and detailed feedback.

| Criterion | What it measures |
|-----------|------------------|
| Grammar | Control of Arabic sentence structure and agreement |
| Vocabulary | Range and appropriateness of word choice |
| Fluency | Smoothness and continuity, inferred from the transcript |
| Coherence | Logical organization of the answer |
| Task Completion | Whether the learner actually answered the prompt |
| Pronunciation Proxy | Transcript-based approximation (no acoustic analysis) |
| Overall | Final summary score used for placement |

---

## Pilot Result

| Model | Stage | Latency | Result |
|-------|-------|---------|--------|
| Gemini 2.5 Flash | Transcription | 2.19 s | Accurate Arabic transcript (279 characters) |
| Gemini 2.5 Flash | Assessment | 14.07 s | Overall **8/10**, CEFR **A2**, detailed Arabic feedback |

---

## Gradio Interface

The notebook launches an interactive web app where you can:
- Upload an Arabic audio file
- Edit the exam prompt and choose a target CEFR level (A1–C1)
- Toggle which Gemini models run transcription and assessment
- View transcripts, feedback, a score table and a comparison chart
- Download a ZIP bundle with JSON, CSV, Markdown and chart outputs

---

## Getting Started

### Google Colab (recommended)
1. Open `Arabic_Speech_Assessment.ipynb` in [Google Colab](https://colab.research.google.com)
2. Run all cells
3. Enter your Gemini API key when prompted (get one from [Google AI Studio](https://aistudio.google.com))
4. Open the public Gradio link that appears

### Local
```bash
pip install -r requirements.txt
# ffmpeg is also required: https://ffmpeg.org/download.html
export GEMINI_API_KEY="your-key"
jupyter notebook Arabic_Speech_Assessment.ipynb
```
The app runs at `http://127.0.0.1:7860`.

> Your API key is read from the `GEMINI_API_KEY` environment variable or a hidden prompt — it is never stored in the notebook.

---

## Repository Structure

```
Arabic-Speech-Assessment/
├── Arabic_Speech_Assessment.ipynb          ← Full pipeline + Gradio app
├── Arabic_Speech_Assessment_Final_Report.pdf ← Project report
├── requirements.txt
└── README.md
```

---

## Limitations & Future Work

- Scoring is transcript-based, so pronunciation is approximated rather than measured acoustically
- Results depend on audio quality, speaking style and API availability
- A stronger study would use multiple speakers, multiple prompts and gold-standard transcripts
- Future versions could add pause statistics, speaking rate and phoneme-level analysis

---

## Tech Stack

`Python` `Google Gemini API` `Gradio` `Pandas` `Matplotlib` `ffmpeg`

---

## Authors

| Name | GitHub |
|------|--------|
| Anas Mohammed Alahmdi | [@DSAnasAlahmdi](https://github.com/DSAnasAlahmdi) |
| Ahmed Nawaf Almufarriji | [@AhmedAlmufarriji](https://github.com/AhmedAlmufarriji) |

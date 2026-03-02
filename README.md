# 🎬 ContentPilot

> Fully automated faceless video pipeline — from topic research to YouTube upload, controlled entirely from Telegram.

![Python](https://img.shields.io/badge/Python-3.10+-3776ab?style=flat-square&logo=python&logoColor=white)
![Claude](https://img.shields.io/badge/Claude_Opus-Scripts-cc785c?style=flat-square)
![Vertex AI](https://img.shields.io/badge/Vertex_AI-Imagen_+_Veo-4285F4?style=flat-square&logo=google-cloud&logoColor=white)
![ElevenLabs](https://img.shields.io/badge/ElevenLabs-Voice-orange?style=flat-square)
![Status](https://img.shields.io/badge/Status-Production-00e87a?style=flat-square)

---

## What It Does

Pick a topic on Telegram. Get a finished YouTube Short uploaded 30 minutes later. No editing, no manual steps, no studio.

**Cost per video: ~£3–4**

---

## Pipeline

```
Telegram command
    ↓
Researcher — Reddit + Google Trends → scored topic list
    ↓
You pick a topic (reply with number)
    ↓
Claude Opus — generates 3 hook options
    ↓
You pick a hook (reply with 1/2/3)
    ↓
Claude Opus — full script + character design + scene plan
    ↓
Vertex AI Imagen 4 + Veo 3.1 — generates clips per scene
    ↓
ElevenLabs — AI voiceover with word timestamps
    ↓
Assembler — video + captions + sound design (MoviePy)
    ↓
Preview sent to Telegram → reply "upload" or "skip"
    ↓
YouTube Data API → live
```

---

## In Action

**Step 1 — AI researches and scores daily topics**

![Topic Selection](contentpilot-1-topics.png)
*Researcher pulls from Reddit + Google Trends, scores each topic 1–10, suggests hooks and target audience*

**Step 2 — Hook generation and script writing**

![Script Generation](contentpilot-2-script.png)
*Claude Opus generates 3 hook options. Pick one. Full script + character design + scene plan in ~45 seconds.*

**Step 3 — Assembled and uploaded**

![Upload](contentpilot-3-upload.png)
*Video assembled with AI visuals, captions, and voice. Preview sent to Telegram. One word to publish.*

---

## Tech Stack

| Stage | Technology |
|-------|-----------|
| Interface | Telegram Bot API |
| Research | Reddit RSS + Google Trends + GPT-4o mini scoring |
| Scripting | Claude Opus 4.6 |
| Visuals | Vertex AI Imagen 4 + Veo 3.1 |
| Voice | ElevenLabs TTS |
| Assembly | MoviePy + PIL |
| Upload | YouTube Data API v3 |
| Platform | Windows 10/11, Python 3.10 |

---

## Key Features

- **2-gate approval** — approve topic, then approve final video before anything uploads
- **Hook Engine** — 3 hook options per video, optimised for short-form retention
- **Character POV format** — first-person storytelling (Cancer Cell, White Blood Cell, Cortisol Molecule)
- **Persistent memory** — tracks characters used, avoids repeats within 7 days
- **Performance scoring** — YouTube analytics feed back into topic selection over time
- **Cost tracking** — per-video cost breakdown printed after every run

---

## Built By

**Malik Ibrahim** — Technical PM & Automation Engineer  
[malikibrahim.dev](https://malikibrahim.dev) · [LinkedIn](https://linkedin.com/in/ialmuqeet) · [GitHub](https://github.com/maliksystems)

> Part of the Nezaam Infrastructure automation stack.

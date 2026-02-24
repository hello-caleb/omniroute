# OmniRoute

> Talk to one AI. Get the best AI.

![Status](https://img.shields.io/badge/status-in%20development-yellow)
![TypeScript](https://img.shields.io/badge/TypeScript-5.x-blue)
![License](https://img.shields.io/badge/license-MIT-green)

---

## The Problem

There are now dozens of capable AI models — Claude for reasoning and writing, Gemini for multimodal tasks, Stability AI for images, Whisper for transcription, and more arriving every month. Each is genuinely better at certain things than the others.

But the interface model is still: pick a tool, open it, type or paste, get an answer. Switching between models is manual. Knowing which model to use requires staying current on a rapidly moving landscape. And anything that needs multiple models requires even more manual coordination.

The proliferation of AI tools has created a new kind of friction.

---

## What OmniRoute Is

OmniRoute is a voice-first interface that sits above the entire AI ecosystem. You talk to it naturally. It figures out what you actually need, routes your request to the optimal model (or chain of models), and returns a unified result.
```
"I need to create a pitch deck for my startup."
        │
        ▼
OmniRoute parses intent → asks smart follow-up questions
        │
        ▼
Claude writes the slide copy
Stability AI generates the hero image
Results come back unified, in one place
```

The intelligence behind routing is powered by Elasticsearch — a living, searchable knowledge base of the AI landscape: every major model's capabilities, strengths, pricing, context limits, and latest updates, all indexed and queryable through hybrid semantic search.

---

## How It Works
```
┌─────────────────────────────────────────────┐
│            Voice / Text Input               │
└──────────────────┬──────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────┐
│            Intent Parser                    │
│   Disambiguates request, asks follow-ups    │
│   when needed                               │
└──────────────────┬──────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────┐
│         Elasticsearch Model Registry        │
│   Capabilities, strengths, pricing,         │
│   context limits — all indexed              │
│   Hybrid semantic search for matching       │
└──────────────────┬──────────────────────────┘
                   │
          ┌────────┴──────────────┐
          ▼                       ▼
┌──────────────────┐    ┌────────────────────┐
│  Single Model    │    │   Model Chain       │
│  Routing         │    │   (sequential or    │
│                  │    │   parallel)         │
└──────────────────┘    └────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────┐
│           Unified Output                    │
└─────────────────────────────────────────────┘
```

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| Language | TypeScript |
| Model registry | Elasticsearch (hybrid semantic search) |
| Orchestration | Elastic Workflows |
| Voice input | Voice AI (TBD) |
| LLM routing targets | Claude, Gemini, GPT-4, Stability AI, and others |
| Frontend | Next.js (App Router) |

---

## Status

🟡 **In active development.** Core routing architecture and Elasticsearch model registry are being designed. No public demo yet.

Follow this repo or check [calebhunter.dev/projects/omniroute](https://calebhunter.dev/projects/omniroute) for updates.

---

## Background

OmniRoute started as a practical frustration: as someone building across Claude, Gemini, and other models, the model-switching overhead compounds quickly. The interesting design challenge is that a good meta-router needs a structured, up-to-date understanding of the entire AI model landscape — which is why Elasticsearch as a queryable capability registry is central to the architecture, rather than hardcoded routing logic that goes stale.

---

## License

MIT

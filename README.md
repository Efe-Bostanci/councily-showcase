# Councily.ai

> **Multi-agent AI council platform** — assemble a panel of AI personas with distinct expertise and let them debate, challenge, and synthesize answers to your questions.

🔗 **Live:** [councily.ai](https://councily.ai)

---

## What It Does

Instead of asking a single AI model, Councily convenes a **council of AI agents** — each with a defined role, perspective, and reasoning style. You pose a question, the council deliberates, and you get a richer, more multi-dimensional response than any single model provides.

Key behaviors built in:
- **Anti-sycophancy prompting** — agents are explicitly designed to challenge each other, not agree
- **Debate mode** — structured multi-round argumentation between opposing positions
- **Language detection** — council responds in the user's language automatically
- **BYOK support** — bring your own OpenRouter API key

---

## Architecture

```
User Query
    │
    ▼
Council Orchestrator (Next.js API Routes)
    │
    ├── Agent 1: [Role / Persona]
    ├── Agent 2: [Role / Persona]  ──► OpenRouter (multi-model)
    ├── Agent 3: [Role / Persona]
    └── ...
    │
    ▼
Synthesis Layer → Response
```

**Frontend:** Next.js 14 (App Router) · TypeScript · Tailwind CSS  
**Backend:** Firebase (Auth + Firestore)  
**AI:** OpenRouter API (model-agnostic routing)  
**Payments:** Lemon Squeezy  
**Auth:** Google OAuth · Firebase Auth  

---

## Monetization Model

| Tier | Description |
|------|-------------|
| Free | Limited council sessions per month |
| Pro (Subscription) | Unlimited sessions, more agents, advanced debate mode |
| BYOK | Bring your own OpenRouter key — bypass usage limits |

---

## Solo Development

This is a solo-built product. Every layer — product design, frontend, backend, AI orchestration, infrastructure, DNS, OAuth, payments — built and maintained by one person.

> The codebase is private. This repo exists to document the project architecture and showcase the product.

---

## Screenshots

*Coming soon*

---

## Status

🟢 **Live and accepting users**

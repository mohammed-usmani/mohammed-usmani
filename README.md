### Mohammed Usmani — AI Engineer, Mumbai

I build AI systems that run in production: voice agents, multi-agent pipelines, retrieval, fine-tuned small models, and the backends under them. **The model proposes; deterministic code decides.**

[Portfolio](https://www.mohammedusmani.com) · [Write-ups](https://www.mohammedusmani.com/work) · [Résumé](https://www.mohammedusmani.com/resume) · [LinkedIn](https://linkedin.com/in/mohammed-usmani) · mohammedusmani2005@gmail.com

#### Open source

| Project | What it does | Proof |
|---|---|---|
| **[Clipwright](https://github.com/mohammed-usmani/clipwright)** | A 4B model that runs ffmpeg, ImageMagick, SoX and ExifTool jobs end to end, trained with SFT + GRPO against a verifier that checks the output files, not the command | 137/154 on test_v2, above its 27B teacher (119); runs on a 16 GB Mac · [model](https://huggingface.co/mohammed-usmani/clipwright-4b) |
| **[voiceAgent](https://github.com/mohammed-usmani/voiceAgent)** | AI phone screener on LiveKit that scores each answer with the candidate's own words as evidence · [recruiter dashboard](https://github.com/mohammed-usmani/voiceAgent-web) | 1.22 s median reply; stopped for 15/15 interruptions on real calls · [demo (5 min)](https://www.youtube.com/watch?v=UO8bbi6Go_w) |
| **[Engram](https://github.com/mohammed-usmani/engram)** | One self-hosted memory for Claude Code, ChatGPT, Gemini and Cursor over MCP | typed memories, token-budgeted recall, built-in evals |
| **[driftless](https://github.com/mohammed-usmani/driftless)** | Keeps a pgvector index in sync with Postgres via Debezium and Kafka | zero-downtime embedding-model migrations, drift repair |
| **[OrderManager](https://github.com/mohammed-usmani/OrderManagerBackend)** | Voice-first restaurant: guests order by talking to an AI host whose tool calls drive a live UI | Pipecat + Gemini Live, FastAPI, Postgres, Redis |

#### At work (closed source)

- **DeployMachine** — designed and built a control plane that deploys open-weight LLMs on GPUs in the customer's own cloud and returns an OpenAI-compatible endpoint. It serves our production backend: three models on one AMD MI325X, batch throughput ~350 → ~3,900 jobs/hr.
- **EarnGPT** — tool-calling sales copilot over a layered context stack; replacing a relevance score with an LLM judge allowed to say "nothing fits" cut forced product pitches from 100% to 8%.
- The AI layer of **Garage Connect**, a live relationship-selling platform. Write-ups at [mohammedusmani.com/work](https://www.mohammedusmani.com/work).

**Stack:** Python · FastAPI · LangGraph · LiveKit · MCP · Postgres/pgvector · Qdrant · vLLM · LoRA/GRPO · llama.cpp · TypeScript · Next.js · Go · Spring Boot

[![Mohammed Usmani: production output and contribution history](https://www.mohammedusmani.com/api/card?v=3)](https://www.mohammedusmani.com)

# Felipe Rassati

Full-Stack & Backend Software Engineer based in São Paulo, Brazil (`UTC-3`, full US & EU overlap).  
Focused on **TypeScript, Node.js, Next.js, NestJS, PostgreSQL, Docker, Linux**, and **AI-native systems** (MCP servers, local RAG, and reliable agent workflows with automated verification).

Open to remote roles worldwide (USD/EUR or BRL).

---

## Selected Projects

| Project | Highlights |
| --- | --- |
| **[EspetoHub](https://github.com/Rassati/EspetoHub)** | Mobile-first order & catalog management app built for real small-business operations (**Next.js, TypeScript, Supabase/PostgreSQL**). Server-side transactional pricing (`create_order` RPC with integer `price_cents`), multi-tenant RLS, PDF receipt generation, in-memory `pglite` migration tests, and GitHub Actions CI. **[Live demo](https://espeto-hub.vercel.app/#demonstracao)** |
| **[SubtitleClick](https://github.com/Rassati/SubtitleClick)** | Zero-dependency Chrome Extension (**Manifest V3, vanilla JS**) for local YouTube subtitle translation and spaced vocabulary review. Strict CSP, keyboard accessibility, and automated **Playwright + `node --test`** suites. |
| **[Mod3D_9Kings](https://github.com/Rassati/Mod3D_9Kings)** | First-person exploration mod in **C# (`.NET 6`, Unity IL2CPP + BepInEx 6)** with automated UI regression tooling. |

## Architecture & Systems Engineering

- **Technical Case Study — [jungle-backend-challenge](https://github.com/Rassati/jungle-backend-challenge):** Transactional payment/ledger backend implemented with **NestJS, MikroORM/PostgreSQL, LocalStack SQS (FIFO/DLQ), and Docker**. Uses `decimal.js` (no floating-point money), immutable ledger entries, wallet locking, transactional inbox/outbox, and tests running 50 concurrent requests across multiple processes.
- **Active Local Labs *(sanitizing for public release)*:**
  - **Local AI Agent Hub & Telegram Automation:** Zero-dependency **Node.js 24** runtime connecting multimodal voice/audio, multi-LLM fallback, **local vector RAG exposed over MCP (`qmd`)**, anti-SSRF/CSRF guardrails, PII redaction, and automated tests (`node --test`).
  - **Zero-Touch Homelab Server:** Headless **Ubuntu Server 24.04 LTS** provisioned via `cloud-init`/`autoinstall`, SSH `ed25519`, **UFW**, **Tailscale**, and **Docker Compose** (AdGuard Home, Jellyfin with hardware transcoding).

## Core Stack

- **Languages:** TypeScript, JavaScript, SQL, Java, C#
- **Backend & Data:** Node.js, NestJS, PostgreSQL, Supabase (Auth / RLS / RPC), MikroORM, SQS, Spring Boot
- **Frontend & Runtime:** React, Next.js, HTML5, CSS3, Chrome Extensions (MV3), Playwright
- **AI & Infrastructure:** MCP (Model Context Protocol), Local RAG, Ollama, Whisper.cpp, Docker, Linux, GitHub Actions

## Contact

- **LinkedIn:** [linkedin.com/in/rassati](https://www.linkedin.com/in/rassati)
- **Email:** feliperassati@gmail.com

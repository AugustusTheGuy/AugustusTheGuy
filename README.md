# Robert Heinz

**Senior Full-Stack, Systems & AI Engineer** · U.S. Citizen · Remote  
`Python` · `Go` · `Rust` · `C++20` · `Java 21` · `TypeScript / Next.js / React` · `Swift` · `LLM Evals & MCP` · `PostgreSQL` · `Kubernetes & Terraform`

I build deterministic, test-gated backend, systems, and AI software—verified with sanitizers, race detectors, offline LLM eval CI gates, measured database/cluster benchmarks, and fail-closed safety guarantees. I use AI coding tools (Claude Code, Cursor) daily and review every AI-generated change against automated tests before it ships.

---

## Verified Engineering Portfolio

| Repository | Stack | Verified Proof & Highlights |
|---|---|---|
| [**`automation-starter-kits`**](https://github.com/AugustusTheGuy/automation-starter-kits) | Python, Go, Rust, C++20, Java 21, TS/Next.js, Anchor, Solidity, K8s, Terraform, Postgres | **20+ CI-tested kits**: multi-replica Go webhook relay (`go test -race`, 90.6%+ coverage, 8 scripted k3d failure drills), `k8s-debug-arena` (38/38 grader checks across 8 broken clusters), **10M-row PostgreSQL** tuning (`465 ms → 0.055 ms` + zero-downtime `CONCURRENTLY` index migration: 56 ms max concurrent insert vs. 22.9 s plain build), **C++20** ASan/UBSan/TSan puzzle & `gdb` debug arena, **25-case LLM eval CI gate** + FastAPI guarded agent, **MCP server** (5 tools), **Java 21 Spring Boot** Docker relay, **Rust** wallet alerter, **Solana devnet** Anchor 0.32.1 registry (`Cy8SDxDGjFoxsiYvePXq67pdfiLgfJurcqUaTPD557a3`), and **Terraform** (GCP Cloud Run, AWS ECS Express Mode, AWS EKS/RDS — mocked-provider `terraform test`, not deployed to live cloud). |
| [**`delphi-nox-dark`**](https://github.com/AugustusTheGuy/delphi-nox-dark) | Python, FastAPI, PyTorch, scikit-learn, Ollama, pytest | Paper-trading research engine & **offline LLM eval / replay / guarded tool-agent harness** with strict safety defaults (14/14 pytest). *Paper/dry-run only; no private keys or live trading.* |
| [**`lead-scanner`**](https://github.com/AugustusTheGuy/lead-scanner) | Python, MCP, Slack, CLI | Zero-dependency Python CLI, **MCP server**, and Slack digest that scores contract leads by $/hr fit, with unit tests and CI. |
| [**`exec-tech-decks`**](https://github.com/AugustusTheGuy/exec-tech-decks) | Python, `python-pptx`, `lxml` | Programmatic presentation design system generating **4 editable executive technical decision decks** (33 slides, native editable charts, speaker notes). |
| [**`fail-closed-protect-gate`**](https://github.com/AugustusTheGuy/fail-closed-protect-gate) | Python, macOS networking | **Fail-closed security gating** & verification engine for a self-hosted macOS VPN client—ensuring protection claims cannot silently fail open. |
| [**`remote-max-core`**](https://github.com/AugustusTheGuy/remote-max-core) | TypeScript, Swift, Capacitor 7 | Resilient multi-transport device-control state layer and native **Swift** Capacitor plugin for iPhone and Apple Silicon Mac. |
| [**`pub-crawl-hd-recovery`**](https://github.com/AugustusTheGuy/pub-crawl-hd-recovery) | TypeScript, React, Vite, Swift, Web Workers | Offline **BIP-39 HD wallet derivation-path self-recovery** app with Web Worker scanning, native Swift macOS & Capacitor iOS builds, and unit tests. |
| [**`delphi-command-center`**](https://github.com/AugustusTheGuy/delphi-command-center) | Python, Streamlit, Ollama | Self-hosted Apple Silicon dev & home command center with local LLM routing and agent orchestration. |
| [**`react-desk-slice`**](https://github.com/AugustusTheGuy/react-desk-slice) | TypeScript, React 19, TanStack Router, Vite | Typed frontend architecture slice with clean routing and fixture-driven state. |

---

## Core Technical Stack

- **Backend & Systems:** Python (FastAPI, asyncio, pytest), Go (`-race`, Prometheus, pgx), Rust (`tokio`, `reqwest`, Anchor), C++20 (ASan/UBSan/TSan, `gdb`), Java 21 (Spring Boot, Maven, MockMvc)
- **AI & LLM Engineering:** Guarded tool-calling agents, structured outputs, offline evaluation harnesses & CI regression gates, RAG pipelines, MCP (Model Context Protocol) servers, PyTorch, TensorFlow, pandas, NumPy, Ollama. Shipped an LLM app to a group of traders who used and beta-tested it, with verdicts scored for parse rate, precision, recall, and timeouts.
- **Frontend & Mobile:** TypeScript, React, Next.js (App Router), TanStack Router, Vite, Playwright, Vitest, Swift / Capacitor (iOS & macOS)
- **Data, Cloud & Infra:** PostgreSQL (partitioning, `EXPLAIN ANALYZE`, online `CONCURRENTLY` migrations), ClickHouse, Redpanda/Kafka, Temporal, Docker, GitHub Actions CI/CD, Kubernetes & Helm *(local kind/k3d labs)*, Terraform for AWS & GCP *(validated with mocked-provider tests, not live cloud deployments)*

---

## Engineering Principles

1. **Proof over prose** — every claim maps to runnable code, sanitizers, unit/integration tests, or measured benchmarks in CI.
2. **Fail-closed & dry-run by default** — security gates refuse to lie; research and automation tools default to paper/dry-run with zero embedded secrets.
3. **Honest scope** — local Kubernetes labs and mocked Terraform tests are labeled clearly as such.
4. **High-leverage AI-native workflow** — daily Cursor & Claude Code development backed by strict test and eval gates before merge.

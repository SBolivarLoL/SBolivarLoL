# Mikel Diaz

**Forward Deployed Engineer** at **Invisible Technologies** · Belgium (Remote)  
[mikeldiaz.eu](https://mikeldiaz.eu) · [Résumé](https://mikeldiaz.eu/resume/) · [LinkedIn](https://www.linkedin.com/in/mikel-diaz-velasquez)

I take enterprise AI applications, governed Snowflake pipelines, and MCP integrations from discovery with business users through acceptance testing and production rollout.

---

### Flagship Systems

#### Enterprise AI Assistant & Box-to-Snowflake Pipeline — *Invisible Technologies*
*Production enterprise system · ~500 active business users · ~100h/month saved*

- Built end to end with **FastAPI**, **Azure OpenAI**, **Snowflake**, and **Next.js**.
- Designed a governed semantic layer with verified queries, RBAC, schema validation, read-only SQL checks, bounded repair, source-backed answers, evaluation, and telemetry.
- Hardened report ingestion against shifting IDs and missing fields, aligned query handling with real user phrasing during UAT, and added a ZIP-extraction agent with Data Engineering for scheduled Box-to-Snowflake CSV/XLSX loads.
- [Enterprise case study](https://mikeldiaz.eu/forward-deployed-engineering/#enterprise-assistant) · [Box-to-Snowflake notes](https://mikeldiaz.eu/forward-deployed-engineering/#box-pipeline)

#### [Clover MCP Server](https://github.com/SBolivarLoL/clover-mcp-server) — *Open Source · PyPI (`clover-mcp`) · MIT*
*Python · FastMCP · OAuth 2.1 · Clover REST API*

- Open-source MCP server connecting AI assistants to Clover POS data over local `stdio` or hosted multi-merchant HTTP with **OAuth 2.1** token validation and merchant isolation.
- Keeps net-sales arithmetic deterministic in Python (`payments − refunds`, voids isolated) so the model explains verified figures rather than estimating totals.
- Guards inventory writes with fresh-read pre-checks, dry-run diffs, and operator-level write disablement.
- [Live simulated demo](https://clover-mcp-demo.pages.dev/interactive/) · [PyPI package](https://pypi.org/project/clover-mcp/) · [Architecture & case study](https://mikeldiaz.eu/work/clover-mcp/)

#### [AI Broker](https://github.com/SBolivarLoL/ai-broker-v2) — *Open Source*
*Bun · TypeScript · Alpaca Paper API · SQLite · OpenAI Agents SDK*

- Paper-only investing workstation and Strategy Lab for deterministic backtests, shadow runs, and guarded paper-order workflows (HMAC-signed previews, fresh-state checks, idempotency, and explicit paper-only boundaries).

---

### Independent Engineering & Verification Bounds

Focused prototypes and benchmarks documented with both what shipped and what remains unverified ([full dossier](https://mikeldiaz.eu/work/independent/)):

| System | Stack | Verified Scope & Bounds |
| --- | --- | --- |
| **Acceptance Lab** | Python, SQLite, JS | Browser adjudication UI + import validator. Two-model comparison across 50 synthetic dev cases; 50 held-out cases untouched; human adjudication pending. |
| **Flemish Dutch Voice Tutor** | Kotlin, Swift, Gradle | 6 teaching stages & 8 Belgian Dutch scenarios via Swift-to-Kotlin exporter. 275 Android unit tests + signature-verified debug APK; live voice & on-device checks pending. |
| **Windows File-Transfer Benchmark** | Rust, Rustls, Bao, PowerShell | Encrypted loopback prototype with verified resume & SHA-256 readback. 60 trials at 256 MiB: 138.8 MiB/s vs. 303.4 MiB/s (`croc`); write-batching reverted after no consistent gain. |
| **Gaming Mode** | C#, WinForms, PowerShell | Tray utility with intent-logged state recovery. Mocked apply, restore, partial-cleanup, and restart tests passed; gameplay FPS not measured. |

---

### Technical Stack

- **Engineering:** Python, TypeScript, JavaScript, SQL, FastAPI, Next.js, React, Node.js, REST APIs, Astro, Kotlin
- **AI Systems:** Azure OpenAI, OpenAI Agents SDK, MCP, FastMCP, Pydantic, structured outputs, RAG, LLM evaluation
- **Data & Pipelines:** Snowflake, PostgreSQL, SQLite, Google Cloud Storage, Encord SDK, ETL, schema validation
- **Delivery & Verification:** Docker, Kubernetes, Helm, GitHub Actions, pytest, Playwright, OAuth 2.1, Cloudflare Workers/Pages

---

*Spanish (native) · English (fluent) · Full history & PDF résumé at [mikeldiaz.eu/resume](https://mikeldiaz.eu/resume/).*
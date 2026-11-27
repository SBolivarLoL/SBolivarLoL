<p align="center">
  <a href="https://mikeldiaz.eu">
    <img src="./assets/terminal-hero.svg" width="100%" alt="Mikel Diaz — Forward Deployed Engineer workstation terminal" />
  </a>
</p>

<p align="center">
  <a href="https://mikeldiaz.eu"><code>mikeldiaz.eu</code></a>
  &nbsp;·&nbsp;
  <a href="https://mikeldiaz.eu/resume/"><code>résumé</code></a>
  &nbsp;·&nbsp;
  <a href="https://clover-mcp-demo.pages.dev/interactive/"><code>clover-mcp demo</code></a>
  &nbsp;·&nbsp;
  <a href="https://pypi.org/project/clover-mcp/"><code>pypi/clover-mcp</code></a>
  &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/mikel-diaz-velasquez"><code>linkedin</code></a>
</p>

> Taking enterprise AI applications, governed Snowflake pipelines, and MCP integrations from discovery with business users through acceptance testing and production rollout.

---

### `01` · Flagship Systems

<p align="center">
  <a href="https://mikeldiaz.eu/forward-deployed-engineering/">
    <img src="./assets/system-architecture.svg" width="100%" alt="Architecture schematics for Enterprise AI Assistant and Clover MCP Server" />
  </a>
</p>

- **Enterprise AI Assistant & Box-to-Snowflake Pipeline** *(Invisible Technologies · `~500 active business users` · `~100h/month saved`)*  
  Built end to end with **FastAPI**, **Azure OpenAI**, **Snowflake**, and **Next.js**. Designed a governed semantic layer (verified queries, RBAC, schema validation, read-only SQL checks, bounded repair, source-backed answers, evaluation, telemetry), hardened ingestion against shifting IDs and missing fields, aligned UAT with real user phrasing, and partnered with Data Engineering to add a ZIP-extraction agent for scheduled Box-to-Snowflake CSV/XLSX loads.  
  → [Enterprise case study](https://mikeldiaz.eu/forward-deployed-engineering/#enterprise-assistant) · [Box-to-Snowflake notes](https://mikeldiaz.eu/forward-deployed-engineering/#box-pipeline)

- **[Clover MCP Server](https://github.com/SBolivarLoL/clover-mcp-server)** *(Open Source · PyPI `clover-mcp` · MIT)*  
  Python + **FastMCP** server connecting AI assistants to Clover POS data over local `stdio` or hosted multi-merchant HTTP with **OAuth 2.1** token validation and merchant isolation. Keeps net-sales arithmetic deterministic in code (`payments − refunds`, voids isolated) and guards inventory mutations with fresh-read pre-checks, dry-run diffs, and operator-level write disablement.  
  → [Live simulated demo](https://clover-mcp-demo.pages.dev/interactive/) · [PyPI](https://pypi.org/project/clover-mcp/) · [Case study](https://mikeldiaz.eu/work/clover-mcp/)

- **[AI Broker](https://github.com/SBolivarLoL/ai-broker-v2)** *(Open Source · Bun · TypeScript · Alpaca Paper API · SQLite · OpenAI Agents SDK)*  
  Paper-only investing workstation and Strategy Lab for deterministic backtests, shadow runs, and guarded paper-order workflows with HMAC-signed previews, fresh-state checks, idempotency, and explicit paper-only boundaries.

---

### `02` · Independent Engineering & Verification Bounds

Focused prototypes and systems benchmarks documented with both what shipped and what remains unverified ([full verification dossier](https://mikeldiaz.eu/work/independent/)):

| System | Stack | Verified Scope & Bounds |
| --- | --- | --- |
| **Acceptance Lab** | `Python` `SQLite` `JS` | Browser adjudication UI + import validator. Two-model comparison across 50 synthetic dev cases; 50 held-out cases untouched; human adjudication pending. |
| **Flemish Dutch Voice Tutor** | `Kotlin` `Swift` `Gradle` | 6 teaching stages & 8 Belgian Dutch scenarios via Swift-to-Kotlin exporter. 275 Android unit tests + signature-verified debug APK; live voice & on-device checks pending. |
| **Windows File-Transfer Benchmark** | `Rust` `Rustls` `Bao` `PowerShell` | Encrypted loopback prototype with verified resume & SHA-256 readback. 60 trials at 256 MiB: `138.8 MiB/s` vs. `303.4 MiB/s` (`croc`); write-batching reverted after no consistent gain. |
| **Gaming Mode** | `C#` `WinForms` `PowerShell` | Tray utility with intent-logged state recovery. Mocked apply, restore, partial-cleanup, and restart tests passed; gameplay FPS not measured. |

---

### `03` · Toolchain

```toml
[engineering]
languages   = ["Python", "TypeScript", "JavaScript", "SQL", "Kotlin"]
frameworks  = ["FastAPI", "Next.js", "React", "Node.js", "Astro", "REST APIs"]

[ai_systems]
stack       = ["Azure OpenAI", "OpenAI Agents SDK", "MCP", "FastMCP", "Pydantic"]
practices   = ["structured outputs", "RAG", "governed semantic layers", "LLM evaluation"]

[data_and_delivery]
data        = ["Snowflake", "PostgreSQL", "SQLite", "GCS", "Encord SDK", "ETL"]
infra       = ["Docker", "Kubernetes", "Helm", "GitHub Actions", "Cloudflare Workers/Pages", "OAuth 2.1", "pytest", "Playwright"]
```

<p align="center">
  <a href="https://mikeldiaz.eu/resume/">
    <img src="./assets/terminal-footer.svg" width="100%" alt="Mikel Diaz — Belgium (Remote) · mikeldiaz.eu" />
  </a>
</p>
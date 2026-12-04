# Jonathan Mathurin

**Software Engineer — AI Agents, Local Inference & Production Systems**

By day I lead delivery on mission-critical financial-services platforms where releases are audited, P2 incidents get solved on live bridges, and reliability isn't optional. Outside work I build local-first AI agent harnesses, inference benchmarking rigs, and calm full-stack applications — focusing on what happens **after** the demo: state persistence across failed tool calls, deterministic verification harnesses, and production eval gates.

---

## Focus Areas & Measured Work

### Local LLM Inference & Evaluation
- **KV-cache preemption & long-context tuning:** Configured 64 GiB host-RAM KV-cache offloading (`70g` shared memory) on a single 32 GB RTX 5090 node, eliminating ~1.3 preemptions/request and cutting worst-case long-context TTFT by **89.2%**.
- **262k-context needle retrieval & throughput:** Benchmarked quantized local engines across speed, batch-slot concurrency, and safety gates — holding **170–196 tok/s** decode at 262k context with exact needle retrieval at **259,618 tokens**.
- **Production regression gates:** Built tool-schema fidelity (`B4`) and destructive-command safety (`G6`) gates after catching a **5×** tool-schema error spike and **7.3×** p90 latency regression (`7.1s -> 52s`) in live traffic that standard 17/17 benchmark suites missed completely.

### Agentic Harnesses & Multi-Agent Governance
- **Zero-token deterministic wake-gates:** Replaced polling LLM loops with deterministic `no_agent` Python pre-checks and end-to-end state verification, reclaiming **13.4M prompt tokens/day** (~79% of daily local GPU workload).
- **Multi-agent memory consolidation:** Consolidated overlapping memory stores across isolated agent profiles onto a single Hindsight memory bank with bounded 1-slot concurrency controls, cutting `sync_retain` latency **14×** (`259s -> 17.8s`) without starving interactive sessions.
- **Sanitized Hermes harness patterns:** Two-phase watermark collectors, fail-closed pre-publish privacy gates, and audit-logged tool execution across multi-profile agent setups.

### Verification-First Full-Stack Systems
- **Read-only SQLite overlays:** Built `lifeos`, a calm dark-glass PWA and SQLite readmodel (`12` tables) aggregating calendar, messages, notifications, and memory stores without mutating upstream append-only evidence chains.
- **Self-evolution & contract invariants:** Paired deterministic proposal appliers with schema/contract guards and mutation-plant verification rather than trusting unverified end-to-end runs.

---

## Featured Projects

- **[`inference-optimization`](https://github.com/jmathurin2/inference-optimization)**
  Reproducible local-LLM workload-replay harness, quiet-hour load gates, drift probes, and quantized engine/KV-offload evaluation reports.
- **[`lifeos`](https://github.com/jmathurin2/lifeos)**
  Personal AI life overlay built as a read-only SQLite readmodel + calm PWA with synthetic demo fixtures, schema invariants, and a two-tier proposal loop.

---

## Stack & Links

`Python (FastAPI)` · `Java (Spring Boot)` · `React` · `SQLite / PostgreSQL / SQL Server` · `vLLM / llama.cpp` · `Docker / Linux / systemd` · `Prometheus / Grafana`

- GitHub: [github.com/jmathurin2](https://github.com/jmathurin2)
<!-- Optional: add LinkedIn URL here once confirmed -->

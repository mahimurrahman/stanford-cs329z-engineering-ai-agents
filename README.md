# Stanford CS329Z: Engineering AI Agents — 20-Day War Tracker & Learning Hub

> **Building production-grade AI agents from first principles (Dec 13, 2026 – Jan 1, 2027).**  
> Concise 1-page engineering notes, raw Python agent harnesses, MCP servers, held-out evaluations, and two shipped projects following **Stanford CS329Z: Engineering AI Agents** (Fall 2026 — Diyi Yang, Michael Ryan, John Yang).

🌐 **Lecture 1 Live Interactive 3D Atlas:** [cs329zlecture1.netlify.app](https://cs329zlecture1.netlify.app/)  
🎓 **Official Course Website:** [cs329z.stanford.edu](https://cs329z.stanford.edu/)  
📺 **Official Video Lectures:** [Stanford CS329Z YouTube Playlist](https://www.youtube.com/playlist?list=PLPRcF5HR02_U)  
💻 **Official Course GitHub:** [github.com/cs329z](https://github.com/cs329z)

---

## Why This Repo Exists

Most AI agent tutorials wrap a framework around a prompt and skip reliability. Stanford CS329Z treats AI agents as a **systems engineering discipline**—combining LLM modeling intuition with harnesses, tool interfaces, context engineering, evaluation benchmarks, and safety guardrails.

**Sprint Rules (20 Days War):**
1. **Mechanism Before Wrapper:** Build deterministic workflows and raw ReAct loops before touching heavy frameworks.
2. **Evals First:** Every agent upgrade must beat the baseline on `pass@1`, token cost, latency, and trace reliability (`15 dev / 10 held-out test`).
3. **1-Page Notes Rule:** Lecture 1 has a flagship 3D Atlas; Lectures 02–19 stay crisp 1-page engineering notes focused on mechanisms, failure modes, and direct transfer to P1 & P2.

---

## Course Progress Tracker (1 / 19 Sessions Complete)

| ID | Session / Topic | Target Day | Status | Notes & Assets |
| :-: | :--- | :-: | :---: | :--- |
| **S01** | **L01: What Are AI Agents?** | D01 (Dec 13) | ✅ Done | [`lectures/01-what-are-ai-agents/`](./lectures/01-what-are-ai-agents/) · [3D Atlas](https://cs329zlecture1.netlify.app/) |
| **S02** | L02: LLMs for Agent Builders — Context Engineering | D02 (Dec 14) | ⏳ Next | `lectures/02-llms-for-builders/` |
| **S03** | L03: RAG — BM25 to Agentic RAG | D02 (Dec 14) | ⏳ Next | `lectures/03-rag-and-variants/` |
| **S04** | L04: Tool Use — Function Calling & MCP | D03 (Dec 15) | ⬜ Planned | `lectures/04-tools-and-mcp/` |
| **S05** | L05: Agent Frameworks — DSPy vs. LangGraph | D03 (Dec 15) | ⬜ Planned | `lectures/05-dspy-vs-langgraph/` |
| **S06** | L06: Design Patterns & Scaffolds (ReAct, CodeAct, Pi) | D04 (Dec 16) | ⬜ Planned | `lectures/06-design-patterns-scaffolds/` |
| **S07** | L07: Agent Memory (CoALA, MemGPT, Types) | D04 (Dec 16) | ⬜ Planned | `lectures/07-agent-memory/` |
| **S08** | L08: Multi-Agent Systems | D05 (Dec 17) | ⬜ Planned | `lectures/08-multi-agent-systems/` |
| **S09** | L09: Optimizing Agents (GEPA & GRPO) | D06 (Dec 18) | ⬜ Planned | `lectures/09-optimization-and-harness/` |
| **S10** | Guest: Terminal-Bench & Harbor | D06 (Dec 18) | ⬜ Planned | `lectures/10-guest-terminal-bench/` |
| **S11** | L10: What Data Do Agents Need? | D07 (Dec 19) | ⬜ Planned | `lectures/11-agent-data/` |
| **S12** | L11: Data Selection & Quality | D07 (Dec 19) | ⬜ Planned | `lectures/12-data-selection/` |
| **S13** | L12: Benchmark Design | D08 (Dec 20) | ⬜ Planned | `lectures/13-benchmark-design/` |
| **S14** | Fireside: Andrew Ng on AI Agents | D08 (Dec 20) | ⬜ Planned | `lectures/14-fireside-andrew-ng/` |
| **S15** | L13: LLM-as-a-Judge & `pass@k` | D09 (Dec 21) | ⬜ Planned | `lectures/15-llm-as-a-judge/` |
| **S16** | Guest: How SWE-bench Was Built | D09 (Dec 21) | ⬜ Planned | `lectures/16-guest-swe-bench/` |
| **S17** | L14: Safety — Prompt Injection & Guardrails | D10 (Dec 22) | ⬜ Planned | `lectures/17-agent-safety/` |
| **S18** | L15: Coding Agents — SWE-agent & Claude Code | D11 (Dec 23) | ⬜ Planned | `lectures/18-coding-agents/` |
| **S19** | L16: Proactive Agents & GUM | D11 (Dec 23) | ⬜ Planned | `lectures/19-proactive-agents/` |

---

## Shipped Projects & Evaluations (20-Day Sprint)

| Project | Target Ship | Scope & Verification Standard | Status |
| :--- | :---: | :--- | :---: |
| **P1: Monetizable AI Agent + MCP Server** | D12 (Dec 24) | Deterministic workflow baseline → standalone MCP server → minimal ReAct loop → hardened ReAct with retries/crash recovery, evaluated on `15 dev / 10 held-out test` tasks (`pass@1`, cost, tokens, latency) + live demo & 90s video. | 🟡 Spec Ready (D01) |
| **P2: FDE Failure-Mode Eval Study** | D16 (Dec 28) | Reproducible 1-command benchmark harness (20–25 messy tasks & verifiers), comparing 2–3 agent configs, manual trace failure taxonomy, 1 targeted harness fix, before/after charts & teardown. | ⬜ Planned |
| **Assignments (HW1 / HW2 / Capstone)** | Rolling | Raw chat-completion agent harness, Docker/Harbor graders, and safety guardrails in [`assignments/`](./assignments/). | ⬜ Planned |

---

## Repository Structure

```text
stanford-cs329z-engineering-ai-agents/
├── README.md                              # Course hub, live links & 19-session progress tracker
├── ROADMAP.md                             # Detailed study & hands-on engineering plan
├── .gitignore                             # Python / Node / env ignores
├── lectures/
│   └── 01-what-are-ai-agents/
│       ├── README.md                      # Lecture 1 structured notes, failure modes & trade-offs
│       └── index.html                     # Live 3D Mind Map & Agentic Systems Atlas
└── assignments/
    └── README.md                          # HW1, HW2 & Capstone specs and progress
```

---

## Lecture 1 Highlights (`cs329zlecture1.netlify.app`)

> **Lecture 1 in 30 Words:** Modern AI agents combine an LLM core, planning, memory, tools, and an environment in an iterative loop, trading predictability and cost for autonomy despite compounding errors.

* **3D Knowledge Constellation:** 23 interactive nodes across 6 clusters built with Three.js.
* **ReAct & Toolformer Trace Simulator:** Step-by-step walkthrough of `Think[...] → Act → Obs → Memory`.
* **Workflows vs. Agents:** Fixed deterministic stages (*Agentless*, *AlphaCode 2* — 87th percentile) vs. dynamic model control (*SWE-agent*).
* **Three Debugging Layers:** Isolating failures across **System**, **Data**, and **Evals (+ Metric)**.
* **Compounding Step Error Simulator:** Interactive proof of why 95% per-step accuracy collapses to **46.3%** trajectory success ($53.7\%$ failure) over 15 steps ($p^N$).

---

## Preview the Lecture 1 3D Atlas Locally

```bash
python -m http.server 8000 --directory lectures/01-what-are-ai-agents
```

Then visit `http://localhost:8000` in your browser.

---

## Author & Learning Log

* **Maintainer:** Mahimur Rahman ([GitHub](https://github.com/mahimurrahman) · [X / Twitter](https://x.com/MAHIMURRAHMAN01) · [Website](https://mahimurrahman.me))
* **Engineering Rules:** *Mechanism before wrapper · Trace every line of code · Pair every lecture with working tests/evals.*
* Full study & build schedule: [`ROADMAP.md`](./ROADMAP.md)

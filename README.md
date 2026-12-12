# Stanford CS329Z: Engineering AI Agents — Learning Hub & Interactive Atlases

> **Building production-grade AI agents from first principles.**  
> Interactive visual atlases, study notes, raw Python agent harnesses, evaluations, and capstone builds following **Stanford CS329Z: Engineering AI Agents** (Fall 2026 — Diyi Yang, Michael Ryan, John Yang).

🌐 **Lecture 1 Live Interactive 3D Atlas:** [cs329zlecture1.netlify.app](https://cs329zlecture1.netlify.app/)  
🎓 **Official Course Website:** [cs329z.stanford.edu](https://cs329z.stanford.edu/)  
📺 **Official Video Lectures:** [Stanford CS329Z YouTube Playlist](https://www.youtube.com/playlist?list=PLPRcF5HR02_U)  
💻 **Official Course GitHub:** [github.com/cs329z](https://github.com/cs329z)

---

## Why This Repo Exists

Most AI agent tutorials wrap a framework around a prompt and skip reliability. Stanford CS329Z treats AI agents as a **systems engineering discipline**—combining LLM modeling intuition with harnesses, tool interfaces, context engineering, evaluation benchmarks, and safety guardrails.

Every completed module in this repository includes:
1. **Concise Engineering Notes** (`README.md` per lecture)
2. **Interactive Visual Explorers / Atlases** (`index.html`, deployed live on Netlify)
3. **From-Scratch Python Implementations & Evals** (mechanism before framework wrapper)

---

## Course Progress Tracker

### Lectures & Interactive Notes

| # | Lecture / Topic | Status | Folder & Notes | Live Interactive App |
| :-: | :--- | :---: | :--- | :--- |
| **01** | **Foundations & Landscape: What Are Agentic Systems?** | ✅ Done | [`lectures/01-what-are-ai-agents/`](./lectures/01-what-are-ai-agents/) | [Launch 3D Atlas](https://cs329zlecture1.netlify.app/) |
| **02** | LLMs for Builders: Context Engineering | ⏳ Next | `lectures/02-llms-for-builders/` | — |
| **03** | Retrieval-Augmented Generation (RAG) & Variants | ⬜ Planned | `lectures/03-rag-and-variants/` | — |
| **04** | Tool Use, Function Calling & MCP | ⬜ Planned | `lectures/04-tools-and-mcp/` | — |
| **05** | Agent Frameworks (DSPy vs. LangGraph) | ⬜ Planned | `lectures/05-dspy-vs-langgraph/` | — |
| **06** | Agent Design Patterns & Scaffolds (ReAct, CodeAct, Pi Harness) | ⬜ Planned | `lectures/06-design-patterns-scaffolds/` | — |
| **07** | Agent Memory (CoALA, MemGPT, Mem0, Generative Agents) | ⬜ Planned | `lectures/07-agent-memory/` | — |
| **08** | Multi-Agent Systems (Topologies, Handoffs, A2A, Failure Modes) | ⬜ Planned | `lectures/08-multi-agent-systems/` | — |
| **09** | Optimization & Harness (Prompts vs. Weights) | ⬜ Planned | `lectures/09-optimization-and-harness/` | — |
| **10–11** | Data for Agentic Systems (Agents Learn From Labs, Not Textbooks) | ⬜ Planned | `lectures/10-agent-data/` | — |
| **12** | Benchmark Design (Terminal-Bench, SWE-bench) | ⬜ Planned | `lectures/12-benchmark-design/` | — |
| **13** | LLM-as-a-Judge & Trace Debugging | ⬜ Planned | `lectures/13-llm-as-a-judge/` | — |
| **14** | AI Agent Safety & Guardrails (Dual-LLM Pattern) | ⬜ Planned | `lectures/14-agent-safety/` | — |
| **15** | Coding & Software Agents | ⬜ Planned | `lectures/15-coding-agents/` | — |
| **16** | Personal & Proactive Agents + Demo Day | ⬜ Planned | `lectures/16-proactive-agents/` | — |

### Assignments & Capstone

| Milestone | Scope | Status | Directory |
| :--- | :--- | :---: | :--- |
| **HW1** | Build an Agentic Harness (raw chat-completion API, no frameworks, HITL) | ⬜ Planned | [`assignments/`](./assignments/) |
| **HW2** | Evaluate an Agent (benchmarks, Docker/Harbor graders, trace debugging) | ⬜ Planned | [`assignments/`](./assignments/) |
| **Capstone** | Production Compound AI System + `pass^k` Eval Suite + Safety Firewall | ⬜ Planned | [`assignments/`](./assignments/) |

---

## Repository Structure

```text
stanford-cs329z-engineering-ai-agents/
├── README.md                              # Course hub, live links & progress tracker
├── ROADMAP.md                             # Detailed study & hands-on engineering plan
├── .gitignore                             # Python / Node / env ignores
├── lectures/
│   └── 01-what-are-ai-agents/
│       ├── README.md                      # Lecture 1 structured notes & key takeaways
│       └── index.html                     # Live 3D Mind Map & Agentic Systems Atlas
└── assignments/
    └── README.md                          # HW1, HW2 & Capstone specs and progress
```

---

## Lecture 1 Highlights (`cs329zlecture1.netlify.app`)

* **3D Knowledge Constellation:** 23 interactive nodes across 6 clusters built with Three.js.
* **ReAct & Toolformer Trace Simulator:** Step-by-step walkthrough of `Think[...] → Act → Obs → Memory`.
* **Workflows vs. Agents:** Fixed deterministic stages (*Agentless*, *AlphaCode 2* — 87th percentile) vs. dynamic model control (*SWE-agent*).
* **Three Debugging Layers:** Isolating failures across **System**, **Data**, and **Evals (+ Metric)**.
* **Compounding Step Error Simulator:** Interactive proof of why 95% per-step accuracy collapses to **46.3%** trajectory success ($53.7\%$ failure) over 15 steps ($p^N$).

---

## Preview Any HTML Atlas Locally

```bash
# Option 1: Open directly in your browser
# lectures/01-what-are-ai-agents/index.html

# Option 2: Serve cleanly over localhost
python -m http.server 8000 --directory lectures/01-what-are-ai-agents
```

Then visit `http://localhost:8000` in your browser.

---

## Author & Learning Log

* **Maintainer:** Mahimur Rahman ([GitHub](https://github.com/mahimurrahman) · [X / Twitter](https://x.com/MAHIMURRAHMAN01) · [Website](https://mahimurrahman.me))
* **Engineering Rules:** *Mechanism before wrapper · Trace every line of code · Pair every lecture with working tests/evals.*
* Full study & build schedule: [`ROADMAP.md`](./ROADMAP.md)

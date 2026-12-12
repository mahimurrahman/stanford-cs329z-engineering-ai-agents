# CS329Z Study & Engineering Roadmap

This roadmap tracks my end-to-end execution plan for **Stanford CS329Z: Engineering AI Agents** (combining the official 16+ Stanford sessions with hands-on Python implementations, raw harnesses, and evaluation suites).

## Guiding Engineering Principles

1. **Mechanism Before Wrapper:** Implement the raw API loop, tool parser, and memory store in pure Python before adopting DSPy, LangGraph, or ADK.
2. **Visual + Practical Mastery:** Summarize every lecture into clean notes and interactive visual tools (deployed on Netlify) alongside runnable code.
3. **Evaluate Everything:** Every agent build gets reproducible assertions, trace logs, and error analysis—never rely on "vibes."
4. **Build in Public:** Share real engineering insights, interactive artifacts, and working demos as each module completes.

---

## Phase 1: Foundations, Context & Retrieval (Lectures 1–3)

- [x] **Lecture 1 — What Are Agentic Systems?**
  - Interactive 3D Mind Map & Simulator: [cs329zlecture1.netlify.app](https://cs329zlecture1.netlify.app/)
  - Notes & code folder: [`lectures/01-what-are-ai-agents/`](./lectures/01-what-are-ai-agents/)
- [ ] **Lecture 2 — LLMs for Builders: Context Engineering**
  - Focus: Decoding, attention & context limits, structured JSON outputs, prompt caching, avoiding context rot.
- [ ] **Lecture 3 — Retrieval-Augmented Generation (RAG) & Variants**
  - Focus: BM25 + dense embeddings, hybrid RRF, reranking, Agentic RAG (Self-RAG / Search-R1), retrieval precision/recall/NDCG evals.

---

## Phase 2: Tools, Scaffolds, Memory & Multi-Agent (Lectures 4–8 + HW1)

- [ ] **Lecture 4 — Tool Use, Function Calling & MCP**
  - Focus: Strict tool schemas, Model Context Protocol (MCP) servers/clients, Toolformer patterns.
- [ ] **Lecture 5 — Frameworks: DSPy vs. LangGraph**
  - Focus: Programmatic prompt optimization vs. stateful graph orchestration.
- [ ] **Lecture 6 — Agent Design Patterns & Scaffolds**
  - Focus: ReAct, Reflexion, CodeAct, ReWOO, observation masking, context compaction, Pi harness study.
- [ ] **HW1 — Build an Agentic Harness (No Frameworks)**
  - Build a raw API corporate assistant from scratch with tool calling, memory masking, and Human-in-the-Loop (HITL) controls.
- [ ] **Lecture 7 — Agent Memory Architectures**
  - Focus: Working, episodic, semantic, and procedural memory (CoALA, MemGPT, Mem0, Generative Agents).
- [ ] **Lecture 8 — Multi-Agent Systems**
  - Focus: Orchestrator, swarm, and hybrid topologies; handoffs, message boards, A2A protocol, worktree isolation, and collusion risks.

---

## Phase 3: Data, Evals, Safety & Coding/Proactive Agents (Lectures 9–16 + HW2)

- [ ] **Lecture 9 — Optimization & Harness (Prompts vs. Weights)**
- [ ] **Lectures 10–11 — Data for Agentic Systems (John Yang)**
  - Focus: Trajectory synthesis, verifiable environments, and lab-based data generation.
- [ ] **Lecture 12 — Benchmark Design (HW2)**
  - Focus: Terminal-Bench, SWE-bench, Dockerized eval harnesses, reproducible task suites.
- [ ] **Lecture 13 — LLM-as-a-Judge & Trace Debugging**
  - Focus: JSONL trace spans, code graders vs. model graders, failure taxonomy.
- [ ] **Lecture 14 — AI Agent Safety & Guardrails**
  - Focus: Prompt-injection defense, Dual-LLM pattern, tool-call firewalls, sandboxing.
- [ ] **Lecture 15 — Coding & Software Agents**
- [ ] **Lecture 16 — Personal & Proactive Agents + Demo Day**

---

## Phase 4: Capstone Deployment

- [ ] **Capstone Build:** End-to-end production compound AI system combining Hybrid RAG, MCP tools, persistent memory, trace observability, safety firewall, and a 25+ case `pass^k` evaluation suite.

# Lecture 1: Foundations & Landscape — What Are Agentic Systems?

* **Live Interactive 3D Atlas:** [cs329zlecture1.netlify.app](https://cs329zlecture1.netlify.app/)
* **Official Course Page:** [cs329z.stanford.edu](https://cs329z.stanford.edu/)
* **Official Slides:** [lecture01.pdf](https://web.stanford.edu/class/cs329z/slides/lecture01.pdf)
* **Instructors:** Diyi Yang, Michael Ryan, John Yang

> **Lecture 1 in 30 Words:** Lecture 1 teaches that modern AI agents combine an LLM core, planning, memory, tools, and an environment in an iterative loop, trading predictability and cost for autonomy despite compounding errors.

---

## Files in This Folder

* [`index.html`](./index.html) — Self-contained interactive 3D Mind Map (Three.js), historical timeline, ReAct & Toolformer trace simulator, Workflows vs. Agents comparison, 3 Debugging Layers explorer, and Compounding Step Error calculator.

---

## Core Ideas

### 1. The ReAct Loop & Prerequisites
Modern LLM agents emerged from combining **step-by-step reasoning** with **external tool use**, shifting models from single-shot answers to an iterative **Reason + Act** loop. Building them bridges two disciplines:
* **Modeling perspective:** pretraining, post-training, prompting, alignment, and model evaluation.
* **Systems perspective:** reliable tools, APIs, execution sandboxes, harnesses, and state management.

### 2. Five-Part Agent Anatomy
Across Lilian Weng (2023), CoALA (Sumers & Yao, 2024), and CS329Z, every agent—whether for coding, web browsing, or terminal tasks—shares the same skeleton:
1. **LLM Core** — step-by-step control conditioned on context
2. **Planning & Reasoning** (`Think[...]`) — internal actions updating the agent's own state
3. **Memory** (`Traces so far`) — carrying state across steps (short-term context + procedural/semantic read-write memory)
4. **Tools & APIs** (`Act:`) — retrieval, code execution, search, file ops, calculators, MCP
5. **Environment** (`Obs:`) — desktop OS, browser, terminal, databases, or external APIs to observe and act upon

### 3. Compound AI Systems (Workflows vs. Agents)
Real-world systems pair LLMs with external components in two main ways:
* **Workflows (program code dictates fixed stages):** Deterministic stage transitions where LLMs execute inside bounded steps—such as RAG, *Agentless* (`find file → write patch → run tests`), and *AlphaCode 2* (sampling up to 1M candidates, beating ~87% of human competitors).
* **Agents (LLM dynamically controls next steps):** Dynamic control flow where the model chooses tools, files, and decides when to stop at runtime (e.g., *SWE-agent*).

### 4. Principled Engineering Layers
Building and debugging agents systematically means isolating failures across three layers:
1. **System Layer** — architecture, component wiring, tool schemas, loop control, context compaction
2. **Data Layer** — prompting, learning signals, training trajectories, demonstrations, runtime RAG context
3. **Evaluation Layer** — task suites, consistency metrics, and safety vs. task success

---

## Key Failure Modes

* **Compounding Errors:** In multi-step agent loops, small early mistakes cascade into larger downstream failures. Even at $p = 0.95$ per-step accuracy, a $15$-step trajectory succeeds end-to-end with probability:

$$P(\text{success}) = 0.95^{15} \approx 46.3\% \quad (\text{53.7\% failure rate})$$

* **Long-Horizon Context Drift:** As tasks stretch across many steps, context grows rapidly and can drift off track.
* **Sparse Rewards & Costly Rollouts:** Training agents on long-horizon tasks yields sparse reward signals while making rollouts very expensive.
* **Unpredictable & Inconsistent Failures:** Agents often struggle with consistency across runs, sensitivity to small perturbations, and failing in unrecoverable ways (Princeton HAL).
* **Safety & Multi-Agent Collusion:** Completing a task does not guarantee safe behavior, and interacting agents introduce emergent risks such as collusion.

---

## Core Trade-offs

* **Predictability vs. Autonomy (Workflows vs. Agents):** Workflows offer **predictability, consistency, and easier debugging** because control flow lives in code, whereas agents provide **flexibility and adaptability** at the cost of being harder to evaluate and control.
* **Latency & Cost vs. Task Performance:** Giving an agent autonomy to loop and call tools typically **trades higher latency and compute cost** for stronger performance on open-ended tasks.
* **Capability vs. Reliability:** High raw capability does not equal reliability—the most capable agent on a benchmark is not always the most consistent or recoverable in practice.

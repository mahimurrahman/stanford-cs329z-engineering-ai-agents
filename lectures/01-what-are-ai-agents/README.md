# Lecture 1: Foundations & Landscape — What Are Agentic Systems?

* **Live Interactive 3D Atlas:** [cs329zlecture1.netlify.app](https://cs329zlecture1.netlify.app/)
* **Official Course Page:** [cs329z.stanford.edu](https://cs329z.stanford.edu/)
* **Official Slides:** `web.stanford.edu/class/cs329z/slides/lecture01.pdf`
* **Instructors:** Diyi Yang, Michael Ryan, John Yang

---

## Files in This Folder

* [`index.html`](./index.html) — Self-contained interactive 3D Mind Map (Three.js), historical timeline, ReAct & Toolformer trace simulator, Workflows vs. Agents comparison, 3 Debugging Layers explorer, and Compounding Step Error calculator.

---

## Core Takeaways

### 1. Modeling vs. Systems Engineering
Building AI agents bridges two disciplines:
* **Modeling perspective:** pretraining, post-training, prompting, alignment, and model evaluation.
* **Systems perspective:** reliable tools, APIs, execution sandboxes, harnesses, and state management.

### 2. The 5-Module Agent Skeleton
Across Lilian Weng (2023), CoALA (Sumers & Yao, 2024), and CS329Z, modern agents converge on the same loop:
1. **LLM Core** — step-by-step control conditioned on context
2. **Planning & Reasoning** (`Think[...]`) — internal actions updating the agent's own state
3. **Memory** (`Traces so far`) — short-term context plus procedural/semantic read-write memory
4. **Tools & APIs** (`Act:`) — retrieval, code execution, search, file ops, calculators, MCP
5. **Environment** (`Obs:`) — desktop OS, browser, terminal, databases, or external APIs

### 3. Workflows vs. Agents: Who Decides the Next Step?
* **Workflows (code fixes the steps):** Deterministic stage transitions where LLMs execute inside bounded steps. Examples: *Agentless* (`find file → write patch → run tests`) and *AlphaCode 2* (sampling up to 1M candidates, beating ~87% of human competitors).
* **Agents (LLM decides the steps):** Dynamic control flow where the model chooses tools, files, and termination criteria at runtime (e.g., *SWE-agent*).

### 4. Three Diagnostic Layers & Five Bottlenecks
When an agent fails, isolate which layer broke:
1. **The System** (architecture, tool schemas, loop control, context compaction)
2. **The Data** (training trajectories, demonstrations, runtime RAG context)
3. **The Evals (+ Metric)** (task suite, consistency, safety vs. task success)

Five open challenges: **Reliability**, **Training** (sparse rewards / expensive rollouts), **Long-horizon drift**, **Safety**, and **Evaluation**.

### 5. Why Compounding Step Error Matters
Even if each step succeeds with probability $p = 0.95$, a $15$-step trajectory only succeeds end-to-end with probability:

$$P(\text{success}) = 0.95^{15} \approx 46.3\% \quad (\text{53.7\% failure rate})$$

Evaluating agents requires **consistency across runs**, **robustness to perturbations**, and **predictable failure modes** (Princeton HAL).

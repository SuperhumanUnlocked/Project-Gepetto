# Gepetto

Gepetto is a local-first AI orchestration framework for running language models, tools, file access, and runtime routing under a governance layer. Local models do the work, cloud models can be brought in for harder reasoning, and anything with real consequences — reading a protected file, writing to disk, using a governed tool, routing a request to another model — goes through policy checks first. The riskier ones need explicit approval before they run.

The point is control: a model shouldn't get to touch the filesystem or hand data to a cloud API just because it produced a plausible request. Gepetto treats those as governed actions, with the rules kept in one place instead of scattered through prompt text.

It's a personal research project, not a product — there's no hosted service or public API behind it.

## What works today

- **File service** — local models read and write inside a defined workspace; writes go through an approval queue.
- **Router** — routes chat and requests across local runtimes (Ollama, vLLM, TensorRT-LLM) and can reach external models.
- **Worker Bee** — a local model that uses tools and runs under explicit limits.
- **M² (governance)** — policy checks, trust and session handling, and the approval flow the other services call into.
- **Workbench UI** — chat, launching runtimes, and approving pending actions.

It runs across a Windows development machine and a separate local inference node. The core services are covered by an automated Python test suite.

## What isn't there yet

The governance and execution side is the most developed part. The rest is mostly design and early scaffolding: a knowledge layer (CORDIS), an observation and telemetry layer (Epoptis), a self-improvement layer (E³), and a relational-memory layer (Kalliope). Where the architecture talks about full traceability or self-improvement, that describes the target, not what runs today.

## Architecture

Gepetto splits responsibilities across seven domains, each named for the one thing it is responsible for. Six of them govern, remember, and observe; the seventh, EC, is the hand that runs the actual services. The naming is deliberate: every module answers one question and isn't allowed to answer anyone else's.

| Module | Name, and the question it answers | Status |
|--------|-----------------------------------|--------|
| **M²** | *Mesítēs Membrane* — the mediator. Who may do what, right now? Trust, sessions, approval, flow control. | Running |
| **MK** | *Melissokómos* — the beekeeper. What are the rules, and who approves? Governance authority over the hive. | Running (human-managed) |
| **EC** | *Ergon Cheir* — the executing hand. Carries out the work; never decides whether it's allowed. | Running, core services tested |
| **CORDIS** | *COherent Relational Dialectical Integrated System.* Is this knowledge still true? Evidence, decay, contradiction. | In redesign |
| **Epoptis** | *Epóptis* — the observer. What is happening across the system? Telemetry, traceability, audit. | Early stage |
| **E³** | *Energo Eudaimonia Engine.* How could the system work better? Experiments, process optimization. | Planned |
| **Kalliope** | The muse of eloquence — relational memory and communication context. Who are we dealing with, and how? Actor profiles, style, history. | Planned |

The one rule behind the split — one module, one question — is what keeps Gepetto from collapsing into a single process that decides, acts, remembers, and grades its own work all at once.

## Background

Gepetto started as the engineering side of a book project on how local and cloud AI might actually cooperate, and out of frustration with agent setups that look smart until something touches a file it shouldn't. The longer-term aim is to let the system take on more of its own governance over time. Right now it's fully human-controlled, by design — and that's the part being built carefully first.

---

**Status:** Active development · personal research project
**License:** to be determined
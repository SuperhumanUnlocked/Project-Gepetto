<p align="center">
  <img src="assets/brand/Os_Brand_Logo_Master.png" alt="Os — the Organism" width="120">
</p>

# Project Gepetto — Creating Os, the AI Organism

**Can human and artificial intelligences evolve together, creating insights and capabilities that none of them could achieve alone?**

Project Gepetto is a long-term research experiment into **Third Intelligence**: a volatile, emergent state of collective intelligence arising through productive friction between distinct intelligences.

We are building **Os — the Organism**, a local-first AI system designed to work with different models and providers. It provides a foundation for controlled tool use, self-observation and future human–AI experiments.

**Current phase: Building the experimental workbench, not claiming the realization of Third Intelligence.**

Our development strategy distinguishes the quality of the current system from its capacity to observe, evaluate and improve itself. We prioritize the foundations for that capacity, deliberately deferring selected known limitations until we can investigate them empirically through real workloads and automated observation. This is a controlled research environment, not a claim of general production readiness. See [Engineering & Quality](docs/03_Engineering_and_Quality.md).

[![Os — The Organism home interface](assets/graphics/Os_Screenshot_HOME.png)](assets/graphics/Os_Screenshot_HOME.png)

*Os v1.9.1 · UI snapshot: December 2, 2026.*

[Official website](https://superhumanunlocked.com/) · [Research challenges](#research--engineering-challenges) · [Explore the architecture](docs/02_Os_Target_Architecture.md) · [More screenshots](#inside-os) · [All documentation](#explore-project-gepetto)

## Where Os stands today

*Capability snapshot: December 15, 2026 · Project's operational release v1.12.3.*

The experimental workbench already provides the following operational capabilities:

| Area | Implemented capabilities |
|---|---|
| **Independent development lifecycles** | Two parallel product development lanes with separate code, dependency environments and application state; independently versioned DevInfra; production operates from a sealed release, not a development checkout. |
| **Production release lifecycle** | Blue/Green-inspired release switching between current and previous sealed releases, with separate database generations, validated migrations and controlled rollback. |
| **Granular verification** | Change-impact analysis, semantic Test Families, local T0 checks and three planned verification gates (T1–T3) and candidate-bound evidence. Already selective, but test-suite growth and repeated execution increasingly constrain development speed. |
| **External AI integration** | MCP connections from the subscription-based ChatGPT, Claude and Grok applications rather than separate metered model API integrations. |
| **Local inference & execution** | Flexible start and stop of different LLM and inference runtime configurations; operational chat with local models, including governed tool calls and HTTP-based file access. E³ Assessment Center evaluates model/runtime configurations against workloads. |
| **Client-specific governance** | Individual permissions, workspace boundaries and approval policies for ChatGPT, Claude, Grok and local LLM clients. Tool access is governed independently of the intelligence requesting it. |
| **Structural self-observation** | Two operational Epoptis Guards: Dependency Guard for software dependencies and environment drift; Database Guard for database integrity and structural deviations. Foundations for future autonomous self-improvement. |

Blue/Green-inspired switching provides controlled recovery, not zero-downtime deployment. Autonomous self-regulation, self-improvement and automatic model renewal remain research objectives; CORDIS (epistemics) and Kalliopē (relational intelligence) remain to be developed.

## Research & Engineering Challenges

### Scalable Verification in AI-Assisted Development

Our latest integrated release was verified by a candidate-bound test run with **11,856 passed and 7 skipped** (December 15, 2026). AI-assisted implementation rapidly expands the test suite with each new development, while repeated test execution increasingly slows development.

**Research questions:**

- How can we assess test quality and necessity with minimal effort?
- How can we prevent unnecessary new tests and identify redundant existing tests?
- How can we select and execute only the tests required for a particular change without reducing defect protection?

[Research background, findings and validation approach →](docs/01_Research_and_Engineering_Challenges.md#2-self-regulating-verification-test-admission-pruning-and-evidence-reuse)

### Further research directions

| Practical problem | Research question |
|---|---|
| **Model and runtime renewal:** New model builds and inference runtimes require evaluation; limited local GPU memory restricts parallel trials. | How can Os qualify and replace its cognitive infrastructure while preserving operational integrity? |
| **Progressive Tool Disclosure:** Full schemas of selected, authorized tools consume context on every model turn. | Can on-demand tool discovery and schema retrieval reduce total inference cost without impairing tool selection, execution or authorization? |
| **Semantic Prompt Deconstruction:** Models process linguistic detail alongside intent, constraints and facts. | Can a less expensive processing stage extract the meaning needed for a task without losing essential information? |

[Research questions, related work and experimental objectives →](docs/01_Research_and_Engineering_Challenges.md)

## Explore Project Gepetto

| Explore | Discover |
|---|---|
| [Research & Engineering Challenges](docs/01_Research_and_Engineering_Challenges.md) | Research questions, findings, related work |
| [Os — Target Architecture](docs/02_Os_Target_Architecture.md) | Seven domains, fourteen principles |
| [Engineering & Quality](docs/03_Engineering_and_Quality.md) | AI-assisted development and verification |
| [Operational & Development Architecture](docs/04_Operational_and_Development_Architecture.md) | Development isolation, releases and recovery |
| [Project Organization](docs/05_Project_Organization.md) | Human–AI teams and independent review |
| [Vision & Evolution](docs/06_Vision_and_Evolution.md) | Third Intelligence and collective evolution |

## Inside Os

<details>
<summary><strong>Explore all seven additional UI screenshots</strong></summary>

*Os v1.9.1 — UI screenshots, December 2, 2026. Click an image to view its original resolution.*

| Runtime Launcher | Governance & Authority |
|---|---|
| [![Local model and runtime management](assets/graphics/Os_Screenshot_Runtime_Launcher.png)](assets/graphics/Os_Screenshot_Runtime_Launcher.png) | [![Client approval and workspace permissions](assets/graphics/Os_Screenshot_Governance.png)](assets/graphics/Os_Screenshot_Governance.png) |

| Epoptis Observer | Dependency Guard |
|---|---|
| [![Overview of observer guards](assets/graphics/Os_Screenshot_Observer.png)](assets/graphics/Os_Screenshot_Observer.png) | [![Dependency observations and available updates](assets/graphics/Os_Screenshot_Observer_Dependency_Guard.png)](assets/graphics/Os_Screenshot_Observer_Dependency_Guard.png) |

### Database Guard

[![Database observations, backup evidence and deviations](assets/graphics/Os_Screenshot_Observer_Database_Guard.png)](assets/graphics/Os_Screenshot_Observer_Database_Guard.png)

### AI interaction — Ergon Cheir

| Worker executing a task | Worker response and tool calls |
|---|---|
| [![Worker executing a document-reading task](assets/graphics/Os_Screenshot_Chat1.png)](assets/graphics/Os_Screenshot_Chat1.png) | [![Worker response with tool-call summary](assets/graphics/Os_Screenshot_Chat2.png)](assets/graphics/Os_Screenshot_Chat2.png) |

</details>

<details>
<summary><strong>Seven strategic development campaigns</strong></summary>

The project organizes related development objectives into seven strategic campaigns:

| Campaign | Focus |
|---|---|
| Assessment Center | Evidence-based evaluation of AI models and runtimes |
| Dependency Renewal | Controlled evolution of technical dependencies |
| Governance & Authority Management | Trust, permissions and delegated autonomy |
| Governed Release Lifecycle | Reliable integration, activation and recovery |
| Host Process Management | Governed lifecycle of system processes |
| Tool Capability Shop | Evolution of reusable, governed capabilities |
| UI Refurbishing | Accessible, coherent interaction with the organism |

</details>

## Publication & participation

The source repositories are available for research and independent development: [Os](https://github.com/SuperhumanUnlocked/Os) — the organism; [Os-DevInfra](https://github.com/SuperhumanUnlocked/Os-DevInfra) — its development and verification infrastructure. Fresh-machine installation is not yet supported. See the repository documentation for current capabilities and limitations.

We welcome constructive criticism, counterexamples and relevant research.

## Licensing & support

Original project documentation and explanatory graphics are available under [CC BY-NC-SA 4.0](LICENSE), within the scope and exceptions defined in [Licensing & Project Identity](LICENSING.md). Brand assets, screenshots and separately licensed material are excluded from this grant. Os and Os-DevInfra are licensed under PolyForm Noncommercial 1.0.0 for first-party software, subject to their respective LICENSE and NOTICE files. See also [Third-party notices for Os](THIRD_PARTY_NOTICES.md), including historical Git materials.

Project Gepetto is independently developed. Sponsorship, hardware support, research cooperation and commercial licensing inquiries are welcome: [contact@superhumanunlocked.com](mailto:contact@superhumanunlocked.com).

Mirko Kubin · Independent AI Researcher · [ORCID: 0009-0006-8772-933X](https://orcid.org/0009-0006-8772-933X)

Copyright © 2025–2026 Mirko Kubin — SuperhumanUnlocked / Project Gepetto.

---

**The vision is our starting point. The architecture is our hypothesis. The software is our experiment.**

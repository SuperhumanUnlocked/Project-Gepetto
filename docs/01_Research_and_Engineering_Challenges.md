# Resource-Constrained Intelligence

*Research & Engineering Challenges of a Locally Evolving AI Organism*

Os is intended to evolve on locally available hardware, where productive inference, experimentation and verification compete for finite compute, memory and storage. Resource efficiency is therefore a prerequisite for decentralized intelligence, not merely a performance optimization.

Two principles from the Os Target Architecture govern these challenges:

- **Autopoiesis:** Os increasingly produces and renews the structures required for its own continued operation and development.
- **Homeostasis:** Os observes its own condition and regulates drift through continuous feedback.

Autopoiesis without Homeostasis risks uncontrolled growth; Homeostasis without Autopoiesis cannot provide the capacity for renewal. Their interaction is a design objective, not a claim that Os already autonomously maintains or evolves itself.

The following four challenges build on existing research and engineering practice. Our question is not whether these problems have ever been addressed, but which available solutions can be adopted or adapted to Os, which assumptions fail under local constraints, and what genuinely remains to be solved. We prefer demonstrated mechanisms over new infrastructure wherever they satisfy our requirements.

*Related-work snapshot: November 30, 2026. External results are reported under their original experimental conditions; applicability to Os remains to be established.*

## Current Research & Engineering Focus

*Status snapshot: December 3, 2026 · Experimental foundations phase.*

The immediate engineering priority is to make the workbench portable, trustworthy and economical enough to support continuous human–AI experimentation. The following investigations describe current work and unresolved questions, not a schedule of promised capabilities. This dated snapshot will be revised as evidence and priorities change.

### Active investigations

#### Intelligent qualification and incremental evidence reuse (BL-201)

**Status:** Pre-concept feasibility analysis; no new execution or evidence-reuse policy approved.

**Problem:** Change-aware test selection already exists, but broad qualification, repeated execution and invalid execution contexts can still consume substantial development time. The question is whether valid evidence can be retained without weakening defect detection or transferring cost into an equally expensive validation mechanism.

**Recent finding (December 1):** A static reconciliation covered all 117 committed policy Test Families. Technical qualification ownership also determines containment and blocking obligations; it is not simply a label for a behavioral domain. Consequently, regrouping tests by the organism's seven architectural domains could change which obligations are enforced. The analysis does not establish seven independently omissible domain groups, and neither isolation nor execution savings have been demonstrated.

**Next experimental objective:** First investigate early rejection of malformed provider environments and duplicated inventory validation. Then assess dependency closure and invalidation at progressively finer levels, using actual local workloads and independent checks for stale or missing evidence. Existing mandatory qualification remains in force until a safer, demonstrably economical alternative is approved.

See [Self-Regulating Verification](#2-self-regulating-verification-test-admission-pruning-and-evidence-reuse) for the wider research question, previous execution-cost observations and related work.

#### Operational identity and structural independence (BL-203)

**Status:** Active engineering investigation and phased structural optimization; relocation not yet qualified.

**Problem:** An evolving organism should not depend unnecessarily on the physical locations of its software and development environments. Relocation must preserve its persistent identity, authority, isolation, history and recovery guarantees. Renaming directories alone does not establish independence.

**Recent findings (December 2–3):** Existing relative configuration and provisioning mechanisms provide a basis for reconstruction. Static analysis nevertheless identified a fixed default Observer configuration location and path-bound interpreter environments. Lane provisioning can reconstruct store schemas and reference data, but does not reproduce all accumulated development state or execution history. These are concrete constraints on portability, not evidence of a production incident.

**Next experimental objective:** Remove or simplify unnecessary location bindings where the benefit is demonstrated; retain independent safety checks. Rehearse provisioning and relocation at distinct roots, including wrong-instance refusal, integrity of state and verification evidence, recovery, downtime and resource cost. Preserve repository identities and history. Do not claim portability until the composed transition has been qualified.

### Strategic research directions

These themes provide the longer-term context for the current investigations; they are not all active implementation assignments.

| Direction | Present position | Open question / evidence target |
|---|---|---|
| Cognitive infrastructure renewal | Runtime management and workload-specific assessment foundations exist. | Can discovery, isolated trials, qualification, adoption and recovery form a governed renewal cycle under local memory and compute constraints? Compare continuity, workload quality and resource cost. See [Replacing the Brain](#1-replacing-the-brain-without-endangering-the-organism). |
| Cognitive resource efficiency | Authorized tool schemas are still disclosed in full for the selected tools; progressive disclosure and programmatic orchestration are proposed directions. Semantic prompt deconstruction remains exploratory. | Can context and execution cost be reduced while preserving meaning, authority and reliable tool use? Measure end-to-end cost and correctness against direct interaction. See [Progressive Tool Disclosure](#3-progressive-tool-disclosure) and [Semantic Prompt Deconstruction](#4-semantic-prompt-deconstruction). |
| Self-observation and regulation | Epoptis provides dependency, change and database observation foundations. Autonomous correction and self-improvement are not established. | Can trustworthy observation support proportionate, governed corrective decisions without allowing the observer to become an unrestricted authority? Demonstrate detection quality, appropriate refusal, bounded intervention and recovery. |

### Reporting results

We distinguish observed facts, hypotheses, proposed mechanisms and experimentally validated outcomes. Negative results, abandoned approaches and unresolved risks are part of the research record. A finding is not proof of an optimization; a smaller test suite, shorter path or smaller prompt is not an improvement unless the required properties remain protected and total cost is demonstrably reduced.

## 1. Replacing the Brain Without Endangering the Organism

**How can an intelligent system replace its underlying model and inference runtime without compromising its operational integrity?**

An LLM is not the organism. Replacing a model, a quantized build or an inference runtime should not require reconstructing the system's identity, knowledge, relationships, permissions or operative capabilities. Nor should an apparently superior benchmark result automatically justify replacing a working configuration.

Os already separates model interaction, runtime lifecycle, governance and persistent state. Its E³ Assessment Center qualifies executable configurations for actual workloads and preserves the evidence behind a selection. Qualified configurations can be transferred into EC through a governed handoff where the configuration is representable.

### Existing research and technology

| Reference | Relevant mechanism |
|---|---|
| [vLLM — Sleep Mode](https://docs.vllm.ai/en/stable/features/sleep_mode/) | Release device memory and selectively restore weights and cache allocations without terminating the serving process. |
| [Xinference — Zero-downtime upgrades (experimental)](https://inference.readthedocs.io/en/v4.2.0/user_guide/zero_downtime_upgrade.html) | Controlled engine replacement under compatible runtime and GPU-memory conditions. |
| [Fast Recovery for LLM Serving via Decoupled Device Memory Lifetime in Dynamo (2026)](https://arxiv.org/abs/2609.25451) | Retain weights across engine failures; the authors report recovery below seven seconds in their evaluated configurations. |
| [RSIBox — Towards Live-Editable LLM Infra for RSI (2026)](https://haoailab.com/blogs/rsibox/) | Edit and validate selected engine components in warm processes while retaining GPU state, with recovery mechanisms. |

### Os perspective and validation

These mechanisms address different layers: memory management, engine replacement, process recovery and live engine editing. None by itself establishes behavioral equivalence between different models or preserves all organism-level obligations. On local hardware, a second engine, additional KV cache or incompatible weight allocation may exceed available capacity. We will assess whether existing mechanisms support our actual device and runtime combinations, including controlled stop-and-switch where simultaneous residency is impractical. Compare recovery time, peak memory, downtime, workload quality and governance/tool compatibility against the existing lifecycle.

The next challenge is to connect discovery of new runtime versions and model builds with reproducible provisioning, isolated trials, workload-specific qualification and controlled adoption. BL-039 addresses runtime-container update discovery; BL-167 addresses verified runtime overlays, artifact provisioning and trial execution. The Assessment Center Campaign supplies the broader decision framework.

**Open questions:** How can a system establish that a new model/runtime combination preserves required behavior, tool-use reliability and governance while improving capability or cost? Which configurations can coexist during evaluation, and which require a controlled transition because hardware resources are shared? How can the previous working configuration be recovered if the replacement fails?

The objective is continuity of the organism, not an unsupported promise of interruption-free inference. This is Autopoiesis in the cognitive infrastructure: renewal of the structures on which intelligence depends. Homeostasis supplies the complementary feedback principle — observe operating condition, qualify changes against required properties and detect degradation so that governed corrective action or recovery remains possible. Autonomous adoption and regulation remain research and development objectives.

*Related work: Assessment Center, Host Process Management, Dependency Renewal; BL-039, BL-167.*

## 2. Self-Regulating Verification: Test Admission, Pruning and Evidence Reuse

**How can an AI-developed system control the growth of its test population, continuously justify its protection and decide which tests must run, when, and why?**

Our experience with AI-assisted development reveals two distinct sources of verification cost. AI can generate tests extensively, sometimes protecting the same failure mechanism two or three times through different assertions or fixtures. The resulting maintenance obligations accumulate even when individual tests are inexpensive. Repeated execution of the growing population then constrains development throughput on local hardware.

We therefore distinguish the necessity of a test from the necessity of running it again. Optimizing execution alone leaves uncontrolled test creation untouched; pruning alone does not eliminate unnecessary repetition of justified tests.

This is a practical application of Autopoiesis and Homeostasis to the engineering foundations of Os: produce and renew necessary verification structures, observe their cost and effectiveness, and correct unjustified growth through governed feedback.

A real example: on November 29, 2026, three global root-provider runs during BL-202 consumed approximately 91.5 minutes of execution time (two failed runs and a subsequent successful run, across evolving candidates and execution contexts). A malformed child-process Git environment was established in one failure. This illustrates both the cost of broad verification and the importance of trustworthy execution contexts. It does not establish that 91.5 minutes could have been saved.

Our current Test Center already selects semantic Test Families according to change impact and binds evidence to a defined candidate and execution context. Incomplete impact mapping expands the verification scope conservatively.

### Test Justification — prevent unnecessary tests before they exist

Our current Test Strategy & Admission defines the objective: **maximum relevant defect protection at minimum total development, execution and maintenance cost.** New or changed code does not automatically justify a new permanent test. Select the verification method before designing a permanent regression test.

| Admission criterion (first failure stops) | Required justification |
|---|---|
| Subject | Protect actual consequential Product or DevInfra behavior, not another test, a mirrored inventory or a trivial guarantee. |
| Detection | Establish a gap in existing evidence that would allow the failure to escape detection sufficiently early. |
| Uniqueness | Demonstrate a distinct relevant failure mechanism; merge equivalent protection where that is cheaper. |
| Impact | Establish a concrete plausible failure with critical or independently justified functional consequences. |
| Economics | Show that additional protection outweighs recurring execution, setup, maintenance, coupling and diagnosis cost. |

ADMIT only when all five criteria pass. MERGE equivalent protection where cheaper; REJECT unjustified tests; ESCALATE consequential unresolved risks beyond authorized scope. Temporary development checks, existing integration/smoke evidence and visual acceptance may suffice depending on consequence. Critical uncovered failure mechanisms require proportionate permanent protection. Observation may substitute only if it detects the fault reliably before consequential damage.

### From textual rules to a preventive TestGuard

Today the admission decision is made by PM and executor under textual policy. Existing test-justification diagnostics supply observations, not binding necessity or retirement decisions.

The proposed **TestGuard** would move this assessment before implementation of a new permanent test. A proposed failure mechanism and intended proof would be evaluated against existing test and evidence obligations before the executor writes another regression. Investigate how much of the admission matrix can be enforced deterministically, how semantic overlap and detection gaps can be assessed with proportionate local analysis, and where human or AI review is indispensable. An admission decision should be scoped to the actual proposed protection; it cannot authorize a different test or weaken existing obligations.

The guard must not become a second policy authority, an expensive administrative workflow, or a generator of tests that merely test other tests. Its own cost, false admissions and false rejections must be measured. Executable admission enforcement is a future design objective, not an existing capability or an approved gate-policy change.

### Continuous self-observation and pruning

Even a justified test can become redundant or obsolete as the software and other tests evolve. The intended feedback loop is:

```text
Proposed protection → TestGuard → Necessary tests
                         ↑              |
                  Policy/evidence       v
                  feedback ← Observe effectiveness and cost
                                        |
                              Governed merge / retirement
```

Existing justification reporters can reveal suspicious growth, duplication candidates and inventory changes. BL-200 investigates execution-efficiency anomaly observation; it does not own admission, retirement or execution authority. Findings should guide semantic review of redundant, obsolete or unjustified tests rather than automatic deletion. Preserve independently justified critical protection and mandatory proof slots; retirement of the last required carrier needs an approved policy change.

The objective is an evolving, economically sustainable test population, not a fixed maximum test count.

### Existing research and technology

| Reference | Relevant mechanism |
|---|---|
| Harrold, Gupta and Soffa, [A Methodology for Controlling the Size of a Test Suite (1993)](https://doi.org/10.1145/152388.152391) | Classical suite reduction by selecting representatives of existing coverage requirements. |
| Rothermel et al., [Empirical Studies of Test-Suite Reduction (2002)](https://doi.org/10.1002/stvr.256) | Investigate the trade-off between suite reduction and fault-detection capability; coverage equivalence is not sufficient evidence of equal protection. |
| Alshahwan et al., [Automated Unit Test Improvement using Large Language Models at Meta (2024)](https://arxiv.org/abs/2402.09171) | TestGen-LLM filters generated tests for build success, reliable execution and increased coverage. Relevant prior art for admission, although filtering generated code is different from justifying necessity before implementation. |
| [Bazel — Test caching](https://bazel.build/docs/user-manual#cache_test_results) and [test execution contract](https://bazel.build/reference/test-encyclopedia) | Reuse prior results when tracked inputs remain valid; explicit exceptions require fresh execution. Reproducibility depends on declared dependencies and hermetic behavior. |
| [pytest-testmon](https://www.testmon.org/) | Local Python test selection using observed execution dependencies. Its documented tracking excludes static assets and external services. |
| Gligoric et al., [Practical Regression Test Selection with Dynamic File Dependencies (ISSTA 2015)](https://doi.org/10.1145/2771783.2771784) | Ekstazi: dynamic file dependencies for regression test selection in Java. |
| [Regression Test Selection at Scale (Google Research, 2026)](https://research.google/pubs/regression-test-selection-at-scale-4/) | Hybrid call graph and learned failure ranking. A budget of 0.9% of execution cost detected regressions in 40% of failing commits in the reported evaluation. |
| [Develocity — Predictive Test Selection](https://docs.develocity.ai/2026.2/guides/predictive-test-selection/) | Prioritize/select tests through historical changes and outcomes, supplemented by later comprehensive testing. |

### Os perspective and validation

Admission, continuous suite maintenance, selection, prioritization and result reuse are different optimization problems. Compare existing suite-reduction and generated-test filtering techniques with our semantic admission criteria; neither coverage gain nor a smaller suite proves preservation of consequential failure detection. TestGuard feasibility and governed pruning need their own validation, separate from BL-201's execution and evidence-reuse research. Predictive selection can accelerate feedback without proving complete mandatory coverage. Existing caching and dependency-tracking mechanisms are promising, but Os combines Python, Rust, JavaScript and PowerShell with separate interpreters, real processes, stateful tests and AI-authored test changes. A local solution must reduce total elapsed time and resource consumption without relying on a remote CI farm, an additional service or a costly build-system migration by default.

BL-201 will compare adoption, bounded adaptation, reuse of existing principles and the current architecture before committing to a new mechanism. Evaluate actual local wall time, collection and invalidation overhead, memory/storage cost, maintenance cost and independent detection of stale or incomplete evidence. Mandatory fresh execution and conservative fallback remain necessary where equivalence cannot be established.

BL-201 investigates a further distinction:

> A new candidate requires a complete set of valid evidence. It does not necessarily require every piece of evidence to be generated again.

One research hypothesis is a dependency-aware evidence graph, potentially implemented as a Merkle DAG. Consider the following simplified example:

```text
                 Candidate evidence
                  /              \
              Family A         Family B
              /      \             |
           Test 1   Test 2       Test 3
              \      /             |
            Dependency X       Dependency Y
```

Changing Dependency X invalidates the associated evidence. Evidence for Test 3 might remain valid if every relevant input and required execution condition is demonstrably equivalent. Real dependency sets must also include fixtures, parameters, configuration, runtime and toolchain identity, policy, state and non-import consumers. A hash proves the identity of known inputs; it cannot prove that the input set is complete.

The research compares workflow-only reductions, provider- or Family-level reuse, finer-grained reuse and retention of the current approach. Any reused evidence must retain its actual provenance; unknown dependencies, changed contexts and mandatory fresh proofs must trigger conservative execution or refusal.

| Related work | Contribution |
|---|---|
| BL-181 | Hierarchical content identity and delta materialization for releases — a related integrity problem, not a test-cache implementation. |
| BL-182 | Delivered candidate-bound proof discovery and dynamic test membership. |
| BL-188 | Source identity and reduced qualification for demonstrably test-only changes. |
| BL-197 | Native Cargo evidence and proportionate verification of Rust changes. |
| BL-200 | Observation of test-execution inefficiencies. |
| BL-201 | General feasibility of intelligent execution and incremental evidence reuse. |

**Open question:** Can the cost of proving evidence equivalence remain substantially lower than the cost of producing that evidence again? The required outcome is complete, trustworthy qualification, not a smaller number of tests at any price.

## 3. Progressive Tool Disclosure

**How can an intelligence use a growing toolset without consuming an increasing share of its context on tool definitions?**

The current Worker filters tools by authorization, but sends the full schemas of the selected authorized tools on each LLM turn. A historical communication-harness baseline from BL-165 measured 8,427 serialized bytes for the Worker tool block. That is a payload measurement, not a current token count or a demonstrated saving.

### Existing research and technology

| Reference | Relevant mechanism |
|---|---|
| [Anthropic — Advanced tool use (2025)](https://www.anthropic.com/research/advanced-tool-use) | Tool Search and Programmatic Tool Calling address discovery and multi-tool execution separately. |
| [Cloudflare — Code Mode (2026)](https://blog.cloudflare.com/code-mode-mcp/) | Expose a large API through a small search/execution surface; its demonstration uses approximately 1,000 initial tokens. |
| [Training Small Language Models for Transferable Tool Selection (2026, preprint)](https://arxiv.org/abs/2610.31483) | Train a smaller model to decompose instructions and select tools across domains. |
| [Don't Adapt Small Language Models for Tools; Adapt Tool Schemas to the Models (ACL 2026)](https://aclanthology.org/2026.acl-long.948/) | Investigate schema adaptation to improve small-model tool invocation. |

### Os perspective and validation

Provider-managed features demonstrate useful patterns, but do not guarantee that our local quantized models or existing MCP hosts can use them reliably. Compare deterministic or retrieval-based discovery, specialized small-model selection, native provider support and bounded program execution, preserving canonical tool semantics and authority. Measure total tokens, peak memory, end-to-end latency, correct tool selection and invocation, refusal behavior and additional inference calls. A smaller model is only beneficial if its own resource cost and errors do not outweigh the savings.

BL-091 investigates a different approach:

```text
Capability discovery → Semantic selection
                     → Schema on demand → Governed execution
```

An intelligence would initially receive a concise description of available capabilities, discover the relevant tool or cluster, and obtain callable detail only when necessary. Tool definitions, permissions and execution semantics remain canonical. Unauthorized capabilities must not become discoverable through this mechanism.

BL-198 extends the question: can bounded programs coordinate several existing tools without bringing every intermediate result back into the model context? Could an independently qualified program later become an approved reusable capability?

**Open questions:** Does progressive disclosure actually reduce total model-visible tokens and latency after accounting for discovery calls, selection mistakes and extra roundtrips? Which models and hosts support on-demand callable schemas? Can programmatic orchestration preserve individual authorization, confirmation, revocation, isolation and traceability?

Both approaches must be compared against direct tool calls using real workloads. Neither is an implemented general-purpose solution in Os today.

*Related work: BL-091, BL-198; Tool Capability Shop.*

## 4. Semantic Prompt Deconstruction

**What is meaning, and how much of it actually needs to enter an expensive reasoning process?**

A prompt combines intent, factual assertions, constraints, references, relationships, uncertainty and linguistic expression. These elements may have different relevance to the reasoning task. Today they are often transferred together as a single token sequence.

### Existing research and technology

| Reference | Relevant mechanism |
|---|---|
| [LLMLingua / LongLLMLingua / LLMLingua-2 — Microsoft Research](https://www.microsoft.com/en-us/research/project/llmlingua/) | Model-assisted token selection, task-aware context compression and lightweight task-agnostic token classification. |
| [Telegraph English: Semantic Prompt Compression via Structured Symbolic Rewriting (2026, preprint)](https://arxiv.org/abs/2605.04426) | Rewrite language into compact structured symbolic statements instead of only deleting tokens. |
| [Context Compression Is Not One Thing: Readable Symbolic Re-expression vs. Coherent Summary at Matched Budget (2026, preprint)](https://arxiv.org/abs/2606.14875) | Compare structured relational representations and summaries under comparable token budgets for small-model reasoning. |
| [SDP-Compress: Semantic Dependency Guided Context Compression for Large Language Models (2026)](https://www.sciengine.com/doi/10.3724/2096-7004.di.2026.0417) | Select context using semantic dependencies; evaluates both model-side gains and end-to-end cost including preprocessing. |

### Os perspective and validation

We want to assess whether the expensive reasoning model must perform every stage of semantic processing itself. Evaluate existing compressors and structured representations alongside deterministic parsing, retrieval and small specialized models. Under limited local resources, preprocessing must earn its own compute and memory cost. Evaluate actual model tokenization, total inference and preprocessing latency, peak memory, preservation of intent, negation, constraints and provenance, and usefulness in later turns. Successful benchmark compression is not proof of faithful general-purpose meaning preservation.

Could a less expensive processing stage extract and structure the relevant semantic elements, resolve references and select the necessary context before invoking a more expensive inference?

This differs from simply shortening a prompt. Consider a request to change a system component while preserving its authority boundaries. The essential information includes not only the desired change, but also the negative constraints, precedence rules, unresolved assumptions and references to existing contracts. Removing those relationships may preserve the topic while destroying the actual instruction.

The research would need to compare original and reconstructed inputs on task success, constraint preservation, ambiguity, uncertainty, provenance, cost and latency. The original representation should remain accessible when decomposition is incomplete or disputed. The processing stage must not silently reinterpret an instruction or promote untrusted content into authority.

**Open questions:** Is there a useful intermediate semantic representation that preserves what matters across different models and tasks? Which elements can be resolved deterministically, which require inexpensive inference, and which cannot be separated from the main reasoning process without loss?

This is an exploratory research question, not an approved Backlog Item or existing Os capability.

---

Taken together, these challenges illustrate the relationship between Autopoiesis, Homeostasis and resource efficiency: renewal must be accompanied by continuous observation and governed correction, or the structures that enable evolution can themselves become its limiting factor.

The four challenges share an architectural hypothesis: **decouple what must be preserved from the particular mechanism that currently realizes it.** Preserve the organism when replacing its cognitive implementation, preserve valid evidence without unnecessary re-execution, preserve access to capabilities without permanent full disclosure, and investigate whether meaning can be preserved independently of its original linguistic representation.

These are adaptation and research directions, not assertions that the underlying problems are novel or solved. We welcome existing implementations, counterexamples and evidence that challenges our assumptions. Each investigation should end with a justified decision to adopt, adapt, develop or retain the existing approach.

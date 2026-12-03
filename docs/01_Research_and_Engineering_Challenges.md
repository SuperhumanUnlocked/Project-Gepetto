# Resource-Constrained Intelligence

*Research & Engineering Challenges of a Locally Evolving AI Organism*

On local hardware, inference, experimentation and verification compete for compute, memory and storage. The research question is how an AI organism can evolve under these constraints without sacrificing reliability, authority or meaning.

Os provides an experimental environment for four investigations. We distinguish existing mechanisms, open hypotheses and validated outcomes; we seek useful solutions rather than claiming that these problems are new.

| Research area | Central question |
|---|---|
| [Scalable verification](#2-self-regulating-verification-test-admission-pruning-and-evidence-reuse) | How can AI-assisted development remain fast as its test population grows? |
| [Cognitive infrastructure renewal](#1-replacing-the-brain-without-endangering-the-organism) | How can an organism evaluate and replace its models and runtimes under local resource constraints? |
| [Progressive Tool Disclosure](#3-progressive-tool-disclosure) | How can available capabilities grow without proportional growth in model context? |
| [Semantic Prompt Deconstruction](#4-semantic-prompt-deconstruction) | Can meaning be extracted before expensive inference without losing essential information? |

## 1. Replacing the Brain Without Endangering the Organism

**Problem.** New model builds, quantizations and inference runtimes require evaluation. Local GPU memory restricts simultaneous trials, and a better benchmark score alone does not establish that a replacement can perform the existing system's tasks reliably.

**Starting point.** Os separates model interaction, runtime lifecycle, governance and persistent state. The E³ Assessment Center evaluates executable configurations on workloads and supports a governed handoff to EC where the configuration is representable.

**Research objective.** Connect discovery, reproducible provisioning, isolated trials, qualification, controlled adoption and recovery. Investigate whether existing techniques for memory management and runtime replacement can support a practical renewal cycle under local resource constraints.

**Validation.** Compare workload quality, tool reliability, policy compliance, peak memory, transition time and recovery against the existing lifecycle. Preserve the organism's identity and state; interruption-free inference is not a requirement.

<details>
<summary><strong>Existing research and technology</strong></summary>

| Reference | Relevant mechanism |
|---|---|
| [vLLM — Sleep Mode](https://docs.vllm.ai/en/stable/features/sleep_mode/) | Release device memory and selectively restore weights and cache allocations without terminating the serving process. |
| [Xinference — Zero-downtime upgrades (experimental)](https://inference.readthedocs.io/en/v4.2.0/user_guide/zero_downtime_upgrade.html) | Controlled engine replacement under compatible runtime and GPU-memory conditions. |
| [Fast Recovery for LLM Serving via Decoupled Device Memory Lifetime in Dynamo (2026)](https://arxiv.org/abs/2609.25451) | Retain weights across engine failures; the authors report recovery below seven seconds in their evaluated configurations. |
| [RSIBox — Towards Live-Editable LLM Infra for RSI (2026)](https://haoailab.com/blogs/rsibox/) | Edit and validate selected engine components in warm processes while retaining GPU state, with recovery mechanisms. |

</details>

<details>
<summary><strong>Experimental design and unresolved questions</strong></summary>

Compare existing techniques rather than assuming a new serving architecture is required. Sleep modes, engine recovery, live engine editing and replacement solve different layers of the problem. Retaining weights does not prove behavioral equivalence; keeping two engines resident may exceed local memory.

- Establish which device, model and runtime combinations can coexist and which require controlled stop-and-switch.
- Evaluate reproducible runtime overlays, model artifacts and isolated trials.
- Qualify new configurations against actual tasks, tool execution and governance obligations, not benchmark averages alone.
- Demonstrate recovery of the previous working configuration when adoption fails.

The intended result is a governed renewal mechanism. Autonomous adoption is not an implemented capability.

</details>

## 2. Self-Regulating Verification: Test Admission, Pruning and Evidence Reuse

**Problem.** Os has approximately **11,000 tests** (December 2026). AI-assisted development adds tests rapidly, including tests that may cover the same failure mechanism. Their creation, maintenance and repeated execution increasingly constrain development speed.

**Starting point.** DevInfra already provides semantic Test Families, change-impact analysis, differentiated verification scopes and candidate-bound evidence. Test admission is governed by criteria, but automated preventive assessment and safe incremental evidence reuse remain open.

| Research question | Objective |
|---|---|
| Test quality and necessity | Assess relevant defect protection and detection gaps with minimal effort. |
| Test admission and pruning | Prevent unnecessary new tests and identify redundant existing tests without losing required protection. |
| Targeted execution | Execute only the tests necessary for a particular change; reuse prior evidence only when its continuing validity can be established. |

**Validation.** Measure total development, execution and maintenance cost, admission errors, relevant failures detected or missed, dependency coverage and evidence-invalidation overhead. Compare against existing verification, preserving mandatory proof obligations. A smaller test suite or faster execution is not sufficient evidence of improvement.

<details>
<summary><strong>Observed findings and limitations</strong></summary>

| Observation | Consequence |
|---|---|
| November 29, 2026: three global root-provider runs consumed approximately 91.5 minutes across changing candidates and contexts; two failed, one passed. | Broad qualification has substantial cost. One failure involved a malformed child-process Git environment. The total is not an estimate of avoidable time. |
| December 1, 2026: static reconciliation of all 117 committed policy Test Families. | Technical qualification ownership also determines containment and blocking obligations. Semantic domain labels alone cannot establish safe independent verification scopes. |

These observations motivate earlier refusal of invalid execution contexts, removal of duplicated validation and investigation of dependency-based evidence reuse. The reconciliation did not establish safe omissions or measured savings.

</details>

<details>
<summary><strong>Test quality, preventive admission and continuous pruning</strong></summary>

Our Test Strategy defines the objective: **maximum relevant defect protection at minimum total development, execution and maintenance cost.**

| Admission criterion | Required justification |
|---|---|
| Subject | Protect consequential Product or DevInfra behavior, not another test or a trivial guarantee. |
| Detection | Establish an existing evidence gap that would allow a relevant failure to escape detection. |
| Uniqueness | Demonstrate a distinct failure mechanism; merge equivalent protection when cheaper. |
| Impact | Establish plausible, critical or independently justified functional consequences. |
| Economics | Additional protection must justify execution, setup, maintenance, coupling and diagnosis cost. |

The first failed criterion stops admission. Admit only when all pass; merge equivalent protection, reject unjustified tests, and escalate unresolved consequential risks. Temporary checks and existing evidence can suffice. Critical uncovered failure mechanisms require protection.

The proposed **TestGuard** evaluates the intended protection before a permanent regression test is written. Investigate deterministic checks, semantic comparison against existing protection, and when human or AI review is necessary. Measure false admissions, false rejections and the guard's own cost. It must not create another expensive administrative layer or acquire independent policy authority.

Existing tests also need reassessment as the codebase evolves:

```text
Propose protection → Justify / admit → Verify
                         ↑              |
                  Policy feedback ← Observe cost and effectiveness
                                        |
                              Governed merge / retirement
```

Existing diagnostics identify candidates for review; they do not authorize automatic deletion. Preserve mandatory proof slots and independently justified critical protection. The goal is not a fixed test-count ceiling.

See [Engineering & Quality](03_Engineering_and_Quality.md) for the established engineering and admission policy.

</details>

<details>
<summary><strong>Selective execution and incremental evidence reuse</strong></summary>

A new candidate requires complete valid evidence. It does not necessarily require every piece of evidence to be generated again.

One hypothesis is a dependency-aware evidence graph, potentially a Merkle DAG:

```text
                 Candidate evidence
                  /              \
              Family A         Family B
              /      \             |
           Test 1   Test 2       Test 3
              \      /             |
            Dependency X       Dependency Y
```

Changing Dependency X invalidates its dependent evidence. Test 3 might remain valid if all relevant inputs and execution conditions are equivalent. The hard problem is proving completeness of those inputs, not hashing them. Include fixtures, configuration, parameters, policy, state, toolchain and runtime identity, external services and non-import consumers.

Compare workflow-only reductions, provider- or Family-level reuse, finer-grained dependency tracking and retaining the current approach. Python, Rust, JavaScript and PowerShell, separate interpreters and stateful integration tests must be considered. Avoid requiring a remote CI farm or a costly build-system migration by default.

Preserve actual provenance. Unknown dependencies, changed contexts or mandatory fresh evidence require conservative execution or refusal. A fresh complete integration qualification remains required under the existing policy.

The unresolved question is whether establishing continuing evidence validity costs substantially less than generating the evidence again.

</details>

<details>
<summary><strong>Existing research and technology</strong></summary>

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

</details>

## 3. Progressive Tool Disclosure

**Problem.** On every Worker model turn, Os sends full schemas for the selected authorized tools, even when the task needs only a small subset. As capabilities grow, so does model context consumption.

**Starting point.** Tool authorization already limits the available tools. A historical communication-harness measurement recorded 8,427 serialized bytes for the Worker tool block; this is neither a current token count nor a measured saving.

**Research objective.** Expose concise capability descriptions first, retrieve callable schemas only when needed, and investigate bounded programmatic orchestration to avoid sending every intermediate tool result back into model context.

```text
Capability discovery → Semantic selection → Schema on demand → Governed execution
```

**Validation.** Compare total tokens, inference calls, peak memory, latency, selection and invocation accuracy, and authorization/refusal behavior against direct tool calls. Discovery overhead and additional calls must not erase the benefit.

<details>
<summary><strong>Existing research and technology</strong></summary>

| Reference | Relevant mechanism |
|---|---|
| [Anthropic — Advanced tool use (2025)](https://www.anthropic.com/research/advanced-tool-use) | Tool Search and Programmatic Tool Calling address discovery and multi-tool execution separately. |
| [Cloudflare — Code Mode (2026)](https://blog.cloudflare.com/code-mode-mcp/) | Expose a large API through a small search/execution surface; its demonstration uses approximately 1,000 initial tokens. |
| [Training Small Language Models for Transferable Tool Selection (2026, preprint)](https://arxiv.org/abs/2610.31483) | Train a smaller model to decompose instructions and select tools across domains. |
| [Don't Adapt Small Language Models for Tools; Adapt Tool Schemas to the Models (ACL 2026)](https://aclanthology.org/2026.acl-long.948/) | Investigate schema adaptation to improve small-model tool invocation. |

</details>

<details>
<summary><strong>Experimental design and unresolved questions</strong></summary>

Compare deterministic and retrieval-based discovery, specialized small-model selection, native provider support and bounded program execution on real local workloads. Provider-managed mechanisms do not establish compatibility with local quantized models or existing MCP hosts.

- Keep canonical tool definitions, execution semantics and permissions unchanged. Unauthorized capabilities must not become discoverable.
- Determine which models and hosts support on-demand callable schemas reliably.
- Evaluate multi-tool execution without exposing all intermediate results to the reasoning model. Preserve authorization, confirmation, revocation, isolation and traceability for each operation.
- Assess whether independently qualified programs can become approved reusable capabilities.

Neither progressive disclosure nor general-purpose programmatic orchestration is an implemented Os solution.

</details>

## 4. Semantic Prompt Deconstruction

**Problem.** Prompts combine intent, facts, constraints, references, uncertainty and linguistic expression in a single token sequence. Shortening that sequence can remove important meaning, while transferring everything increases inference cost.

**Research objective.** Investigate whether a less expensive processing stage can extract relevant semantic elements, resolve references and select necessary context before expensive reasoning. The objective is meaning preservation, not token deletion alone.

**Validation.** Compare original and reconstructed inputs on task success, preservation of intent, negation, constraints, ambiguity and provenance; measure actual model tokenization, preprocessing and inference latency, memory and usefulness across subsequent turns.

<details>
<summary><strong>Existing research and technology</strong></summary>

| Reference | Relevant mechanism |
|---|---|
| [LLMLingua / LongLLMLingua / LLMLingua-2 — Microsoft Research](https://www.microsoft.com/en-us/research/project/llmlingua/) | Model-assisted token selection, task-aware context compression and lightweight task-agnostic token classification. |
| [Telegraph English: Semantic Prompt Compression via Structured Symbolic Rewriting (2026, preprint)](https://arxiv.org/abs/2605.04426) | Rewrite language into compact structured symbolic statements instead of only deleting tokens. |
| [Context Compression Is Not One Thing: Readable Symbolic Re-expression vs. Coherent Summary at Matched Budget (2026, preprint)](https://arxiv.org/abs/2606.14875) | Compare structured relational representations and summaries under comparable token budgets for small-model reasoning. |
| [SDP-Compress: Semantic Dependency Guided Context Compression for Large Language Models (2026)](https://www.sciengine.com/doi/10.3724/2096-7004.di.2026.0417) | Select context using semantic dependencies; evaluates both model-side gains and end-to-end cost including preprocessing. |

</details>

<details>
<summary><strong>Experimental design and unresolved questions</strong></summary>

Compare existing prompt compressors, structured representations, deterministic parsing, retrieval and smaller specialized models.

A request to modify a system component may contain authority boundaries, negative constraints, priority rules, unresolved assumptions and references to existing contracts. A shorter representation that preserves the topic but loses these relationships has changed the instruction.

Investigate whether a useful intermediate semantic representation can preserve what matters across models and tasks. Determine which elements can be resolved deterministically, which require inexpensive inference and which cannot be separated from reasoning without loss. Preprocessing must earn its own compute and memory cost.

Keep the original representation accessible if extraction is incomplete or disputed. Do not silently reinterpret instructions or promote untrusted context into authority.

This is an exploratory research direction, not an existing Os capability.

</details>

---

## Research principles

**Autopoiesis** concerns the renewal of the structures required for continued operation and evolution. **Homeostasis** concerns observation and regulation of drift. Both require resource efficiency; autonomous realization remains a research objective.

The four investigations share a hypothesis: decouple the properties that must be preserved from the mechanisms currently realizing them. Preserve the organism while replacing cognitive infrastructure, valid evidence while reducing execution, tool capability while reducing schema exposure, and meaning while reducing inference input.

We compare existing solutions before developing new mechanisms. Negative results and counterexamples are valuable; adopt, adapt, develop or retain an approach according to measured outcomes.

*Related-work snapshot: November 30, 2026. External results are reported under their original experimental conditions; applicability to Os remains to be established.*

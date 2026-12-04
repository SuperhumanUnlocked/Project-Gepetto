# Engineering & Quality

AI-assisted implementation can increase development speed while also increasing verification cost, maintenance obligations and architectural complexity. Project Gepetto develops its engineering and verification infrastructure alongside Os to regulate this imbalance.

## 1. Engineering as an Evolutionary Learning Process

![Project Gepetto — Engineering Lifecycle](../assets/graphics/03_01_Os_Engineering_Lifecycle.png)

| Mechanism | Purpose |
|---|---|
| **Justification Gate** | Establish concrete value before development begins. |
| **Current-State Analysis** | Understand existing mechanisms before creating new ones. |
| **Triangle Review Board** | Independent architectural review and constructive opposition. |
| **Bounded Executor Autonomy** | Specify objectives, invariants and evidence, not every implementation step. |
| **Engineering Feedback Loop** | Feed accepted findings back into concepts, standards and architecture. |

<a name="bounded-executor-autonomy"></a>

<details>
<summary><strong>Development workflow and bounded executor autonomy</strong></summary>

The Target Architecture defines responsibilities and boundaries. Campaigns provide optional strategic direction; Backlog Items define bounded development projects.

The Justification Gate requires demonstrable simplification, complexity elimination, resolution of an evidenced problem or architectural mismatch, or removal of a concrete development blocker. Reuse and extension are preferred where they meet the objective without unnecessary coupling. Independent critical review precedes Project Lead authorization.

A development project is divided into atomic work packages (APs), each establishing a stable, verifiable checkpoint. Work Orders (WOs) define bounded executor assignments within those packages.

A Work Order specifies the target, invariants, scope, required evidence and escalation boundaries rather than prescribing every implementation step. The executor verifies the current state, chooses the implementation method and resolves relevant local defects within the authorized scope. Architectural conflicts, scope expansion and consequential unresolved decisions return to the responsible authority.

This distinction is essential: autonomy means the freedom to find a better implementation within understood boundaries, not the freedom to redefine those boundaries.

Accepted implementation findings feed back into concepts, engineering standards and, where explicitly approved, the Target Architecture. The development process is therefore a learning loop rather than a fixed production line.

</details>

## 2. Independent Verification Infrastructure

![Project Gepetto — Quality & Verification Architecture](../assets/graphics/03_02_Os_Quality_Architecture.png)

**DevInfra is independently developed, versioned and qualified.** Product verification is performed under explicit evidence and execution contracts by the independently qualified infrastructure.

| Mechanism | Technical purpose |
|---|---|
| Revision binding | Each qualification uses an explicitly activated DevInfra revision. |
| Semantic Test Families | Protect behavior and invariants rather than individual files. |
| Change-impact analysis | Select the smallest demonstrably sufficient verification scope. |
| Candidate-bound evidence | Bind results to software identity and execution context. |
| Independent qualification | DevInfra has its own self-tests and controlled activation. |

<a name="semantic-test-selection"></a>

<details>
<summary><strong>Semantic test selection and evidence integrity</strong></summary>

DevInfra provides the Test Center, quality planning and execution, lane lifecycle controls and evidence validation. Independent evolution preserves explicit compatibility and execution contracts; active qualifications never silently adopt a new DevInfra revision.

The Test Center selects evidence according to the behavior and invariants that a change can affect, rather than treating every changed file as an independent testing obligation.

Semantic Test Families represent properties requiring protection. Change-impact analysis, consumer relationships and the candidate's collected test inventory determine the required evidence. Semantic proof slots allow test implementations to evolve without requiring the verification policy to enumerate every individual test.

Where complete impact mapping cannot be demonstrated, verification expands to a proven sufficient owner or domain scope, or to global scope. Unknown coverage does not silently become permission to run fewer tests.

Execution batches bind the applicable candidate or development state, catalog, provider, interpreter, test environment and selected DevInfra revision. Results are validated against those bindings. Missing, stale or invalid evidence cannot authorize integration.

</details>

### Quality Gates

| Gate | Purpose |
|---|---|
| **T0 — Focused Feedback** | Local development verification. Fast, relevant checks support implementation and repair but are not plan-bound acceptance evidence. |
| **T1 — Targeted Verification** | Complete change-impact mapping to the smallest sufficient set of semantic Test Families. |
| **T2 — Extended Verification** | Broader qualification when complete bounded mapping cannot be established. |
| **T3 — Integration Qualification** | Fresh, candidate-bound verification of the exact proposed Product integration, requiring every mandatory batch and a validated evidence bundle. |

T1 and T2 represent alternative verification scopes, not mandatory consecutive stages. Under current policy, T3 retains mandatory full Product pytest coverage and the applicable separate Assessment evidence.

The system distinguishes **PASS** (valid successful evidence), **FAIL** (a genuine assertion failure) and **BLOCKED** (verification cannot establish valid, sufficient evidence). Neither a timeout nor an incomplete plan is treated as a successful test.

A T3 VERIFIED result permits controlled integration. It does not authorize production activation; that remains a separate Project Lead decision.

## 3. Maximum Protection at Minimum Lifecycle Cost

Permanent tests must justify their existence. Admission evaluates five criteria in order:

| Criterion | Question |
|---|---|
| **Subject** | Does the test protect actual consequential behavior? |
| **Detection** | Is there a demonstrated gap in existing protection? |
| **Uniqueness** | Does it address a distinct failure mechanism? |
| **Impact** | Would the failure have a sufficiently meaningful consequence? |
| **Economics** | Does the additional protection justify its total lifecycle cost? |

The first failed criterion stops admission. Merge equivalent protection, reject or retire unjustified tests, and escalate consequential unresolved risks beyond authorized scope.

| Test tier | Protection and execution |
|---|---|
| A | Critical invariants; applicable selected gates. |
| B | Justified noncritical behavior; T3 only. |
| C | Pure form without consequential behavior; not admitted. |

Temporary checks and visual acceptance need not create permanent regression obligations. Retirement of the last mandatory proof carrier requires an approved policy change.

**Objective:** Maximum relevant defect protection at minimum total development, execution and maintenance cost.

[Research into scalable verification, preventive admission and evidence reuse →](01_Research_and_Engineering_Challenges.md#2-self-regulating-verification-test-admission-pruning-and-evidence-reuse)

## 4. Continuous Simplification and Recursive Improvement

Every abstraction, dependency, test and unresolved proposal creates a potential lifecycle obligation. Complexity must earn its place through demonstrated value. Existing mechanisms, engineering rules and verification infrastructure remain subject to evidence, critical review and improvement.

### The AI Guivana Session

**Guivana — Liberation through Guided Consolidation.**

AI-assisted development can generate ideas, architectural alternatives and implementation proposals faster than they can be evaluated, realized and verified. Without deliberate regulation, accumulated possibilities become obligations, consuming resources and increasing systemic complexity.

A Guivana Session is a temporary, deliberately initiated development mode in which conceptual expansion is suspended within a defined scope. Existing possibilities are resolved through implementation, consolidation or deliberate elimination.

Its completion is determined by explicit exit criteria rather than a predetermined duration.

**Expansion → Guivana → Renewed Expansion**

In Project Gepetto, Guivana represents a practical application of Homeostasis to AI-assisted development. The long-term objective is for Os to recognize such imbalances and initiate governed consolidation autonomously.

**The ability of an intelligence to free itself from self-generated complexity is as fundamental to its evolution as its ability to create.**

<details>
<summary><strong>Etymology & philosophy</strong></summary>

Guivana is a neologism combining two conceptual roots:

- **Gui — Guidance:** Direction, orientation, and purposeful action.
- **Vana — Nirvana:** Inspired by the Buddhist concept of liberation from attachments and the causes of suffering. In system development, it symbolizes liberation from accumulated complexity and unnecessary obligations.

The ability to create new possibilities must be balanced by the ability to realize or deliberately abandon them. Otherwise, the space of possibilities grows faster than realized reality.

Not every conceivable possibility deserves realization. Deliberate abandonment is an equally legitimate outcome as successful implementation.

</details>

<details>
<summary><strong>Operational mechanism</strong></summary>

A Guivana Session restores systemic coherence and a sustainable balance between conceptual expansion and realization capacity.

| Step | Purpose |
|---|---|
| Initiate | Recognize an imbalance between exploration and realization. |
| Define scope and exit criteria | Establish which accumulated possibilities must be resolved and what constitutes completion. |
| Suspend expansion | Stop adding new possibilities within the defined scope. |
| Consolidate | Evaluate existing possibilities and resolve them through realization, consolidation or deliberate elimination. |
| Verify exit criteria | End the session when the defined outcome is achieved, not when a fixed duration expires. |
| Renew expansion | Resume exploration with restored coherence. |

Today Guivana is a consciously initiated development mode. A possible future autonomous mechanism would have Epoptis observe accumulating complexity, E³ evaluate the need for consolidation and propose measures, and MK authorize a bounded session. This domain allocation is a research hypothesis, not an approved architectural change or an implemented capability.

The goal is to restore the ability of human and artificial intelligence to evolve together, not simply to reduce a backlog count.

</details>

<details>
<summary><strong>Relation to established concepts</strong></summary>

| Established concept | Similarity | Distinction |
|---|---|---|
| Backlog Burn-down | Reduction of accumulated work | Guivana explicitly includes deliberate elimination and consolidation. |
| Backlog Freeze | Suspension of new initiatives | Guivana additionally requires resolution of the existing backlog within its defined scope. |
| Consolidation Phase | Stabilization before further expansion | Guivana operates with explicit exit criteria. |
| Backlog Refinement | Evaluation and prioritization | Guivana requires resolution rather than merely reorganization. |
| Kanban | Stop starting, start finishing | Guivana represents a temporary, strategic, system-wide development mode. |
| Exploration vs. Exploitation | Balance between discovery and realization | Guivana establishes a deliberate mechanism for restoring this balance. |
| Divergence and Convergence | Alternation between expansion and reduction | Guivana translates convergence into an operational development mode with defined outcomes. |

These comparisons describe the intended emphasis of Guivana rather than claiming that its individual mechanisms are novel or absent from established approaches.

</details>

### Recursive Resource Allocation

The development of Os follows a recursive resource allocation strategy.

Rather than attempting to create a fully autonomous intelligence from the outset, we use the currently superior capabilities of human intelligence and external AI systems to progressively expand the capabilities of local artificial intelligence.

The initial objective is deliberately pragmatic: transfer recurring, resource-consuming tasks to Os as soon as its local capabilities can perform them with sufficient reliability.

The first areas of progressive delegation include:

- Software dependency monitoring and qualification.
- Discovery, assessment and qualification of new language models.
- Evaluation and renewal of inference runtimes.
- Continuous structural code quality assessment.
- Identification of excessive, redundant or unnecessary code comments.
- Identification of redundant, unnecessarily expensive or insufficiently effective tests.
- Optimization of verification effort without compromising defect protection.

None of these activities requires artificial general intelligence. They require bounded responsibilities, suitable local models, reliable assessment mechanisms and governed execution.

Every successfully delegated activity should release human and external AI resources that can be reinvested in expanding the capabilities of Os. The net benefit must exceed the resources required for supervision, maintenance and correction.

The development process therefore becomes recursive:

**Expansion → Compression → Qualification → Delegation → Resource Reallocation → Renewed Expansion**

Guivana provides the deliberate consolidation mechanism within this cycle, preventing accumulated complexity from consuming the resources required for further evolution.

A further advantage of building Os incrementally is the detailed knowledge accumulated about its foundations. Architectural decisions, dependencies, capabilities and limitations are understood within their developmental context, allowing the organism to be systematically extended, tested, reconstructed and improved.

This structural understanding must remain accessible as autonomy increases, without requiring the original developers to participate in every future modification.

The objective is not simply to automate an increasing number of tasks, but to continuously increase the resources available for exploration, discovery and further intelligence development.

**We invest intelligence in creating capabilities that liberate intelligence for its next evolutionary step.**

---

*Engineering basis: Project Gepetto development governance, Test Strategy v0.5 and the DevInfra quality contracts, November 2026. The diagrams are simplified conceptual overviews; the text distinguishes Product integration from DevInfra qualification and production activation.*

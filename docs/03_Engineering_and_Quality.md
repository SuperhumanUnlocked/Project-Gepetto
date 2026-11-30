# Engineering & Quality

The development of Os is itself an experiment in reciprocal human–AI intelligence. Increasing the ability of artificial intelligence to implement software is only useful if our ability to understand, verify and evolve that software grows with it.

Our engineering environment therefore develops alongside the organism. Its purpose is to make change controlled, evidence-based and increasingly autonomous without allowing unnecessary complexity to accumulate.

## 1. Engineering as an Evolutionary Learning Process

![Project Gepetto — Engineering Lifecycle](../assets/graphics/03_01_Os_Engineering_Lifecycle.png)

The Target Architecture defines the organism's intended responsibilities and boundaries. Campaigns provide optional strategic direction, while Backlog Items (BLs) translate specific problems and opportunities into bounded development projects.

Before investing in a solution, the Justification Gate asks whether the proposed work demonstrably simplifies the architecture, eliminates complexity, unblocks a concrete development objective, resolves an evidenced problem or corrects an architectural mismatch.

Current-state analysis establishes what already exists. Reuse and extension are preferred when they meet the objective without introducing unnecessary coupling. Architectural concepts are subjected to independent critical review by the Triangle Review Board before the Project Lead authorizes implementation.

### Bounded Executor Autonomy

A development project is divided into atomic work packages (APs), each establishing a stable, verifiable checkpoint. Work Orders (WOs) define bounded executor assignments within those packages.

A Work Order specifies the target, invariants, scope, required evidence and escalation boundaries rather than prescribing every implementation step. The executor verifies the current state, chooses the implementation method and resolves relevant local defects within the authorized scope. Architectural conflicts, scope expansion and consequential unresolved decisions return to the responsible authority.

This distinction is essential: autonomy means the freedom to find a better implementation within understood boundaries, not the freedom to redefine those boundaries.

Accepted implementation findings feed back into concepts, engineering standards and, where explicitly approved, the Target Architecture. The development process is therefore a learning loop rather than a fixed production line.

## 2. Independent Verification Infrastructure

![Project Gepetto — Quality & Verification Architecture](../assets/graphics/03_02_Os_Quality_Architecture.png)

The development and verification infrastructure is maintained in a separate repository, DevInfra. It provides the Test Center, quality planning and execution mechanisms, development-lane lifecycle controls and evidence validation.

Separating the verification machinery from the product allows both to evolve independently while retaining explicit compatibility and execution contracts. Product verification uses an explicitly activated, verified DevInfra revision. An active qualification remains bound to its selected revision rather than silently adopting changes to the development tools.

DevInfra itself is qualified through its own isolated self-tests and controlled activation process, not through the Product T3 gate that it implements.

### Semantic Test Selection

The Test Center selects evidence according to the behavior and invariants that a change can affect, rather than treating every changed file as an independent testing obligation.

Semantic Test Families represent properties requiring protection. Change-impact analysis, consumer relationships and the candidate's collected test inventory determine the required evidence. Semantic proof slots allow test implementations to evolve without requiring the verification policy to enumerate every individual test.

Where complete impact mapping cannot be demonstrated, verification expands to a proven sufficient owner or domain scope, or to global scope. Unknown coverage does not silently become permission to run fewer tests.

Execution batches bind the applicable candidate or development state, catalog, provider, interpreter, test environment and selected DevInfra revision. Results are validated against those bindings. Missing, stale or invalid evidence cannot authorize integration.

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

Permanent tests are not an automatic consequence of changing software. Every additional test carries execution, maintenance, diagnosis and coupling costs.

Our Test Admission Strategy evaluates five criteria in order:

| Criterion | Question |
|---|---|
| **Subject** | Does the test protect actual consequential behavior? |
| **Detection** | Is there a demonstrated gap in existing protection? |
| **Uniqueness** | Does it address a distinct failure mechanism? |
| **Impact** | Would the failure have a sufficiently meaningful consequence? |
| **Economics** | Does the additional protection justify its total lifecycle cost? |

The first failed criterion stops admission. Equivalent protection can be merged; redundant or unjustified tests are rejected or retired. Consequential unresolved risks outside the authorized scope are escalated.

Admitted Product tests are classified by consequence. Tier A protects critical invariants and runs at applicable selected gates. Tier B protects justified noncritical behavior and runs at T3 only. Tier C, pure form without consequential behavior, is not admitted. Temporary development checks and visual acceptance remain useful without necessarily creating permanent regression obligations.

The objective is **maximum relevant defect protection at minimum total development, execution and maintenance cost**.

## 4. Continuous Simplification and Recursive Improvement

AI-assisted development can generate complexity faster than a project can understand, maintain or justify it. Every new abstraction, compatibility mechanism, dependency and test creates a potential long-term obligation.

Project Gepetto therefore treats simplification as an active engineering responsibility. Complexity must earn its place through demonstrable value, and existing mechanisms must remain open to retirement when they cease to justify their cost.

Guivana Sessions express this philosophy at the planning level: guided reviews of accumulated backlog items to decide what should be implemented, refined or discarded. The purpose is not merely to shorten a list, but to restore clarity, focus and freedom to evolve.

The development infrastructure, engineering rules and verification mechanisms are themselves subject to evidence, critical review and improvement. The goal is not simply to build Os faster, but to improve the collective ability of human and artificial intelligence to build, understand and evolve it together.

---

*Engineering basis: Project Gepetto development governance, Test Strategy v0.5 and the DevInfra quality contracts, November 2026. The diagrams are simplified conceptual overviews; the text distinguishes Product integration from DevInfra qualification and production activation.*

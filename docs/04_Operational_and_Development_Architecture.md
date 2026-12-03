# Operational & Development Architecture

Os and its engineering infrastructure can evolve independently of the running production system. Development, qualification and productive activation have separate lifecycles and explicit responsibility boundaries.

## 1. Structural Separation

![Os — Operational & Development Architecture](../assets/graphics/04_01_Os_Operational_Architecture.png)

| Environment | Independent lifecycle |
|---|---|
| **Production** | Sealed software releases with dedicated runtime environments. Production never runs from a development checkout. |
| **Product Development** | Two parallel development lanes, each with its own worktree, dependency environments and application state. |
| **DevInfra** | Separately versioned development and verification infrastructure, with independent qualification and controlled activation. Each qualification remains bound to its selected DevInfra revision. |

Persistent production data and machine-specific configuration are separate from the software. Project knowledge and publication materials are maintained separately. Shared external resources may still constrain parallel execution.

*The diagram illustrates the architectural separation using the intended Os directory naming convention.*

## 2. Controlled Production Evolution

![Os — Production Release Lifecycle](../assets/graphics/04_02_Os_Release_Lifecycle.png)

| Mechanism | Operational purpose |
|---|---|
| **Independent release decision** | Qualified changes can accumulate while the current production version remains in operation. Integration does not authorize production activation. |
| **Sealed releases** | Each release has a defined software identity and its own runtime environment. |
| **Blue/Green-inspired switching** | Controlled activation of a new release while retaining the previous sealed release for recovery. |
| **Independent store generations** | Build, migrate and validate the candidate's database generation without migrating the retained outgoing stores. |
| **Controlled recovery** | Return to the previous release and its associated database generation through an explicit recovery decision. |

The candidate is prepared and previewed while production is running. After explicit confirmation, writers are stopped, the outgoing stores are secured, and the candidate's store generation is built and validated before activation.

**Recovery preserves both the previous software release and its corresponding stores.** This architecture provides release redundancy, not uninterrupted service or automatic failover. Switching back may therefore omit data changes made after the original cut-over.

See [Engineering & Quality](03_Engineering_and_Quality.md) for the separate development and qualification mechanisms.

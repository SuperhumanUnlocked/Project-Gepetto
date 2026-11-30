# Operational & Development Architecture

Os is designed to evolve without making its productive operation dependent on the changing state of its development environment. Development, qualification and production are therefore separated, with explicit boundaries between their responsibilities.

## 1. Structural Separation

![Os — Operational & Development Architecture](../assets/graphics/04_01_Os_Operational_Architecture.png)

The productive system runs from a sealed software release with its own runtime environment, rather than from a development checkout. A previous release and its corresponding stores are retained for controlled recovery.

Two product development lanes allow different changes to be developed and qualified in parallel. Each lane has its own worktree, dependency environments and local application state. This separation does not imply complete isolation of shared external resources.

Development infrastructure is itself an independently versioned system. Its qualification mechanisms can evolve separately from the product, while individual qualification runs remain bound to a specific infrastructure revision. Changes to the infrastructure used by both product lanes are activated through a controlled process.

Persistent production data and machine-specific configuration are maintained separately from the software. Project knowledge and publication materials have their own dedicated repositories or directory structures.

*The diagrams use the proposed Os_ directory naming convention. The underlying architecture already exists; the transition from the historical Gepetto directory names remains subject to a separate migration assessment.*

## 2. Controlled Production Evolution

![Os — Production Release Lifecycle](../assets/graphics/04_02_Os_Release_Lifecycle.png)

Successful qualification and integration establish a release candidate, but do not authorize its productive activation. The release decision remains independent: qualified changes may accumulate while the current production version remains in operation.

The release process prepares and previews the candidate while production is running. After explicit confirmation, writers are stopped, the outgoing stores are secured, and the candidate's store generation is built and validated before activation. Migrations are performed on the new generation, not on the retained outgoing stores.

The Blue/Green-inspired architecture provides release redundancy and a controlled rollback path rather than uninterrupted service or automatic failover. Switching back also returns to the previous release's stores; changes made after the original cut-over may therefore be absent. Recovery is an explicit decision, not an automatic response to failure.

The objective is to make continuous evolution operationally manageable: parallel development, independent qualification and deliberate production transitions without sacrificing the ability to return to a known previous release.

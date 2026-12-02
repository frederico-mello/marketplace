---
name: use-case-diagram
description: "Use when a GSD phase needs a UML use-case diagram."
---

<!--
Copyright 2025-2026 Simon Martinelli and the AI Unified Process contributors.
Originally part of the AI Unified Process — https://unifiedprocess.ai
Licensed under the Apache License, Version 2.0. See LICENSE and NOTICE.
Modified in this fork for fluxo-dev (GSD → GitHub), Agile mode.
-->

# Use Case Diagram for fluxo-dev

Create or update an optional PlantUML view of **who uses the system, for what goal, and where the system boundary is**. It is not a sequence diagram, a replacement for the phase issue or UAT, or an Archify before/after diagram for a PR.

## When to use

Use on demand. In Ágil mode, suggest a diagram only when several actors, permissions, integrations, or responsibilities make the boundary hard to understand from the issue alone. For a localized change with clear expected behavior, skip the diagram and continue the normal implementation and verification. An explicit request can justify a diagram even for a simple scope. No new phase or required checklist item.

After `gsd-mvp-phase`, use it during `gsd-discuss-phase` if a visual would clarify a delivery decision before planning. Keep an exploratory draft in the response if the behavior is not agreed or only the roadmap is in scope. For durable documentation, create or refresh it during hygiene, alongside `gsd-docs-update`, using the agreed requirements and the behavior validated by `gsd-verify-work` on the current revision. Do not run any of these steps implicitly.

## Workflow

1. Identify the repository, phase, and existing phase issue. Read the relevant entries in `.planning/REQUIREMENTS.md`, the phase story or context, and the agreed acceptance criteria from that issue when available. Read the existing diagram before editing. Do not create `docs/requirements.md`, per-case specs, or a second backlog. If a source is unavailable, say what was not checked; if a missing or conflicting decision changes who can do what, leave it out and flag the question. Never infer product intent from implementation alone.
2. Map primary actors to observable goals (one use case per goal, not per screen, technical step, or scenario). Show external systems and supporting roles only when they interact with the system at that boundary. Use `<<include>>` only for shared mandatory behavior and `<<extend>>` only for a conditional extension worth showing. Keep paths and exceptions that affect delivery in the existing phase issue as acceptance criteria for UAT; if something is missing, suggest wording rather than editing the issue.
3. For an authorized documentation update, write `docs/use_cases.puml` or use the existing equivalent path outside `.planning/`. Preserve existing IDs, unrelated cases and established module splits. Allocate unused `UC-XXX` IDs for new cases. Record traceability in PlantUML comments using the actual requirement IDs and the phase issue reference when available (use the exact requirement heading if there is no ID). If an issue reference cannot be shared in the target repo, use only a publishable requirement reference; do not copy issue text or expose private metadata. Status comes from the phase issue and UAT, not a parallel colour or status scheme. Leave the file unchanged if nothing needs updating.
4. Check that every actor is connected, every case traces to agreed requirements, identifiers are unique within the diagram set, and associations and UML relationships match the documented behavior. For durable docs, report discrepancies with verified behavior instead of silently promoting unverified paths. If the project provides a local PlantUML renderer, render or syntax-check the affected files with it. Otherwise check structure and references manually and report that rendering was not verified. Do not send source to an external renderer or install tooling as part of this skill.
5. Report the path (or that there was no file change), sources used, checks actually run, and any unresolved decisions. This skill does not commit, push, publish, change issues or Projects, or attest UAT. `fluxo-dev` remains the verifier of the existing flow.

## Minimal example

The IDs are illustrative. Here, the member requests an appointment and the scheduling service supports that goal; the unavailable-slot scenario belongs in the phase issue.

```plantuml
@startuml
left to right direction
actor "Membro" as Member
actor "Serviço de agenda" as Scheduler
rectangle "Portal" {
    ' UC-001: AGD-01; phase issue #42
    usecase "UC-001\nSolicitar agendamento" as UC001
}
Member --> UC001
Scheduler -- UC001
@enduml
```

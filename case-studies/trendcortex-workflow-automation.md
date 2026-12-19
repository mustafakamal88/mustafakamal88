# TrendCortex — Backend-driven workflow automation

**Role:** Software Engineer  
**Focus:** Go APIs, PostgreSQL, React/TypeScript, asynchronous workflow state, provider integrations  
**Maturity:** Development repository; provider-dependent product functionality

[Public source and development documentation](https://github.com/mustafakamal88/Reel_Automation)

## Problem

Short-form content planning and generation involves multiple stages: discovering trends, scoring topics, planning content, rendering assets, and exporting or publishing them. Treating these stages as independent screens without a shared source of truth can create inconsistent status and misleading results.

TrendCortex approaches this as a backend-driven workflow, with interface states grounded in actual available data.

## System overview

```mermaid
flowchart LR
    P[External trend sources] -. connection required .-> A[Go API]
    U[React / TypeScript workspace] <--> A
    A <--> D[(PostgreSQL)]
    A --> J[Workflow and job state]
    J --> R[Render / export]
    R --> U
```

The public project documentation identifies signals, scoring, planning, rendering, exporting and publishing state; the diagram represents the logical workflow, not a claim that all providers or publishing integrations are operational.

## Technical decisions

| Decision | Rationale | Trade-off |
| --- | --- | --- |
| Backend owns data and pipeline status | Avoids a UI presenting screens as completed without real records | Requires clear API contracts and error states |
| React and TypeScript workspace | Provides typed interface development across workflow views | API data types still need validation at the boundary |
| Go and PostgreSQL | Separates service logic from persistent workflow data | Database migrations and consistency need disciplined operation |
| Server-side provider credentials | Reduces exposure of sensitive values to the browser | Requires backend configuration and secure credential lifecycle |
| Explicit empty states | Preserves confidence when data sources are not connected | A development demo is less visually impressive than fake sample production data |

## Implemented and documented

- Go backend and PostgreSQL-backed interface.
- React/TypeScript frontend with real pipeline state rather than invented trend or reel records.
- Development flow for database migrations, API health checks and frontend build.
- A documented render-and-ZIP-export test flow.
- Playwright browser smoke checks and product UI guidance.
- Local development setup that separates environment-specific data and credentials.

Not all external providers and accounts are connected by default. No claim is made that the platform autonomously generates or publishes content at production scale.

## Evidence and validation

The [public README](https://github.com/mustafakamal88/Reel_Automation#readme) documents the stack, local launch procedure, health endpoints, frontend build, and expected empty states. A technical reviewer can inspect the source and follow the documentation in a local environment. This case study did not run the application, provider calls or performance tests.

The next meaningful evidence is a reproducible synthetic end-to-end workflow: transition a job from planning to export, test failed/retried work, and record measured success rate and processing latency. These are proposed tests, not current results.

## Technical discussion

The project highlights a practical distinction between displaying data and maintaining authoritative workflow state. A natural next step is formalising idempotency, retry behaviour, concurrency and observability under failures.

[Back to case studies](README.md) · [Portfolio](../README.md)

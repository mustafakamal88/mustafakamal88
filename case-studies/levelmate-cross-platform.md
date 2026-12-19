# LevelMate — Cross-platform mobile engineering

**Role:** Founder & Software Engineer, Ceyrix Limited  
**Focus:** Kotlin Multiplatform, Compose, native device capabilities, testability  
**Maturity:** Android/iOS product development; proprietary repository

> This public summary describes the architectural approach. Source code and unpublished product assets are private.

## Problem

A measurement utility for Android and iOS needs consistent calculations, interaction patterns and settings while interacting with device-specific capabilities. Maintaining entirely separate implementations creates duplication and risks divergent behaviour.

LevelMate uses Kotlin Multiplatform to share core behaviour and interface code where appropriate, while preserving native application entry points and platform integrations.

## Architecture

```mermaid
flowchart TB
    S[Shared Kotlin and Compose layer]
    S --> L[Measurement logic and shared UI]
    S --> I[Platform capability interfaces]
    I --> A[Android adapters]
    I --> B[iOS adapters]
    A --> C[Android application]
    B --> D[iOS application]
    L --> T[Shared tests]
    A --> U[Android validation]
    B --> V[iOS validation]
```

Conceptual view: platform-specific implementations remain distinct where operating-system capabilities differ.

## Design decisions

| Decision | Rationale | Trade-off |
| --- | --- | --- |
| Shared domain logic | Consistent calculations and behaviour across two platforms | Shared APIs must avoid unnecessary platform assumptions |
| Shared Compose UI | Reduces repeated screen implementation | Native integration and platform conventions still require care |
| Separate platform entry points and adapters | Access platform-specific hardware and OS services | Requires platform-specific lifecycle and hardware testing |
| Platform-aware automated testing | Allows shared behaviour to be checked across target environments | Simulator tests cannot establish physical sensor accuracy |

## Evidence

The private repository was checked on 19 December 2026. Its documentation confirms Android and iOS targets, shared Kotlin source sets, platform-specific source layout, separate build workflows and documented Android host and iOS simulator test commands.

This confirms the architecture and test approach; the current public case study does not contain a live build, app-store status, test execution logs or measured device accuracy. It does not claim that every physical-device issue is resolved.

## Validation strategy

- Unit tests for deterministic conversions and calculation edge cases.
- Platform-specific tests for integration and persisted application preferences.
- Simulator/emulator checks for supported UI flows.
- Physical-device regression testing for sensor orientation and real-world hardware behaviour. These checks matter especially when equivalent simulator results can hide device-specific defects.

A future public demo should use synthetic measurement inputs, a small shared calculation module, cross-platform tests and a video of equivalent interactions on both operating systems.

## Technical discussion

This project demonstrates the trade-offs between code reuse and platform correctness. Shared architecture is useful only if platform-specific edge cases remain observable and testable.

[Back to case studies](README.md) · [Portfolio](../README.md)

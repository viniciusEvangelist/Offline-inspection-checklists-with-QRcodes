# 0001 – Record architecture decisions

- **Status:** Proposed
- **Date:** 2026-12-16

## Context

Choices such as making inspections immutable or generating IDs on the phone shape the whole system. Without a record, the reasons get lost. A new team member, or someone reading the project in a portfolio, cannot tell a deliberate choice from an accident.

## Decision

We will record each significant decision as an architecture decision record (ADR), in the format proposed by Michael Nygard: context, decision and consequences. ADRs live in `docs/decisions/`, are numbered in order and are never rewritten. A decision that changes gets a new ADR that supersedes the old one.

## Consequences

- A pull request that makes a significant decision adds an ADR.
- The first ADRs to write in M0 cover the offline-first PWA, immutable inspections, IDs generated on the phone and versioned templates.

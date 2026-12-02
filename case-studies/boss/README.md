# Codex Boss

**Focus:** Agent infrastructure

**Portfolio status:** Public source inventory reviewed at a pinned revision.

## Problem and scope
Task coordination, qualification and verification of agent work.

Codex Boss is a local-first workspace for multi-model deliberation orchestrated by Codex. Its test map and separate qualification configuration let reviewers distinguish ordinary unit checks from qualification work.

## Design review agenda
- Define the system boundary and intended users.
- Identify alternatives, constraints and design trade-offs.
- Explain component responsibilities and failure boundaries at a non-replicable level.
- Distinguish implemented behavior from planned functionality.

## Verification agenda
Document the actual version reviewed, test environment, expected behavior, observed results, negative cases and limitations. Do not publish unverified metrics.

## Personal contribution
Record personally authored work, design decisions, AI-generated implementation, human review and external contributions separately. No attribution is asserted without review.

## Technical assessment
See [review questions](technical-qa.md) and [evidence register](evidence.md).

## Disclosure
No original implementation files, proprietary mechanisms or raw internal traces are included.


## Repository facts

Source: https://github.com/zhiheng-zhang-Mera/Codex-Boss/tree/8df428eaa437a409368401e95194e40266b83080
Reviewed revision: `8df428eaa437a409368401e95194e40266b83080`. Architecture details, test counts, and contribution percentages require source and run evidence review before publication.

## Architecture diagram

See [architecture.mmd](architecture.mmd). This diagram summarizes public high-level boundaries and omits deployment secrets and internal configuration.

**Reviewed package version:** 1.0.0, pnpm 11.19.0. Package scripts separate type checking, unit, slow, postbuild, platform qualification and real host scale suites.

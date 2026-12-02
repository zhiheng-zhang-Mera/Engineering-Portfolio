# Celestial Research Intelligence

**Focus:** AI systems engineering

**Portfolio status:** Private source inventory reviewed. Public evidence is limited to this scope summary.

## Problem and scope
Local/cloud orchestration, agent supervision, isolation and execution visibility.

CRI is a local-first hybrid research system. A reviewer can assess its local-first design by tracing which research steps depend on external resources and what a user can still complete offline.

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

Source: https://github.com/zhiheng-zhang-Mera/Celestial-Research-Intelligence-CRI/tree/7ceeeb6c0862d3285839a0a17e4dad6d4081875f
Reviewed revision: `7ceeeb6c0862d3285839a0a17e4dad6d4081875f`. Architecture details, test counts, and contribution percentages require source and run evidence review before publication.

## Architecture diagram

See [architecture.mmd](architecture.mmd). This diagram summarizes public high-level boundaries and omits deployment secrets and internal configuration.

**Reviewed toolchain:** .NET SDK 10.0.401, target framework `net10.0`. The repository README documents the local host entry point and describes privacy gateway consent checks and approved candidate scheduling.

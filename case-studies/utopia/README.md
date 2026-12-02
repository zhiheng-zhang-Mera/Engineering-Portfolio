# Utopia

**Focus:** Software systems and product engineering

**Portfolio status:** Public source inventory reviewed at a pinned revision.

## Problem and scope
Modular application design, feature boundaries, integration and delivery.

Utopia separates its applications, services and agents into distinct directories. A shared contracts area gives reviewers a starting point for tracing how a change crosses those boundaries.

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

Source: https://github.com/zhiheng-zhang-Mera/utopia/tree/2ce57e0134565b4080a427ff33008bc38a1af8f0
Reviewed revision: `2ce57e0134565b4080a427ff33008bc38a1af8f0`. Version 0.2.0, Node.js 24 or later. The public architecture document describes a versioned HTTP snapshot API, authenticated WebSocket events, SQLite persistence, a capability-advertising reference agent, Android Compose and browser clients, and a bounded filesystem adapter. See the architecture diagram and evidence register for scope and revision-bound claims.

## Architecture diagram

See [architecture.mmd](architecture.mmd). This diagram summarizes public high-level boundaries and omits deployment secrets and internal configuration.


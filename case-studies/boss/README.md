# Codex Boss

**Focus:** Agent infrastructure

**Reviewed revision:** [`8df428e`](https://github.com/zhiheng-zhang-Mera/Codex-Boss/tree/8df428eaa437a409368401e95194e40266b83080), package version 1.0.0, pnpm 11.19.0.

## Problem and architecture

Codex Boss is a local-first Electron control plane for visible browser AI, APIs, Codex and local tools. The main process owns durable task state, scheduling, runtime adapters, evidence and execution gates. The React and TypeScript renderer uses a typed allowlisted IPC bridge exposed through preload. Provider windows use isolated persistent session partitions. Unit, slow, postbuild and qualification suites have separate entry points, and the test map associates retained tests with protected subsystems and requirements.

See the [architecture diagram](architecture.mmd), [technical questions](technical-qa.md), and [evidence register](evidence.md).

## Personal contribution

Human-led system architecture, UI changes, feature choices and interaction design. Agent-assisted coding, automated testing, feasible option enumeration, self-acceptance and anonymous perspective-shift review. Final decisions were selected by the human. No numeric percentage is claimed without a defined effort or deliverable weighting basis.

## Smoke screenshot

![Codex Boss native smoke screenshot](screenshot-smoke.png)

## Technical assessment

See [review questions](technical-qa.md) and [evidence register](evidence.md).

## Disclosure

No original implementation files, proprietary mechanisms or raw internal traces are included.

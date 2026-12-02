# Evidence register — DS-Hns

## Source and architecture

Reviewed pinned revision [`d3ac693`](https://github.com/zhiheng-zhang-Mera/DS-Hns/tree/d3ac693e2113a56bbb7ce36b9edc8e62bc54b48f), application version `1.0.0-alien-rebuild`, DSH package `0.1.5-rc.1`, Electron `43.4.0`, and plugin lock entries at version `1.0.0` except Health Scheduler `2.0.1` and Restart Supervisor `1.0.1`. Review covered the README architecture contract, runtime/UI separation document, plugin adapter contract, installer/run entry points, unit suite and architecture syntax gate.

The implementation separates a detached plain Node Runtime Host from the Electron Desktop Client through an instance-scoped IPC client. The official DSH renderer receives no custom preload, DOM injection or navigation bridge. Optional Mega features mount after the official UI loads. Health Scheduler observes and requests a restart. Restart Supervisor holds restart authority, validates the request and coordinates a safe boundary, restart readiness and checkpoint continuity.

## Verification on Windows

- `node ../scripts/check-syntax.cjs` passed and checked 307/307 source files.
- Existing `npm test` was run twice on Node.js v24.14.0. Each run had 2,125 tests, 2,122 passed, 2 skipped and 1 failed. `tests/unit/runtime-client-contract.test.js` expects an in-flight request to reject after the child runtime is killed. The assertion failed twice. CI pins Node.js 22, so this local Node 24 result is not equivalent to the CI environment.
- `npm ci --ignore-scripts --prefer-offline` installed dependencies. Its audit reported 14 advisories, including 3 critical, in the resolved dependency tree. Installation did not complete the Electron postinstall download. Running the desktop entry subsequently fetched the Electron binary and started the detached runtime. The downloaded binary is Electron 43.4.0.
- `npm run desktop:alien` launched the app with `DSH_DISABLE_MEGA=1`. Desktop process and runtime-host logs record startup and plugin initialization. A fresh live screenshot attempt captured the unrelated foreground desktop instead of DS-Hns. The checked-in `artifacts/qualification/visual/task5-home.png` is therefore included as a previously recorded qualification screenshot, not represented as a fresh capture from this run. Its companion `task5-ui-acceptance.md` labels the evidence construction-phase and requires final clean-room acceptance.

## Contribution statement

Per the user's role boundary, system structure, UI adjustments, feature selection and interaction design are human work. Agent work includes coding, automated tests, feasible-decision enumeration, self-acceptance and anonymous perspective-shift review. The user retained actual decisions. Numeric contribution percentages require time or weighted-deliverable measurements that are absent from this repository review, so no percentage is invented.

## CI record

[Windows verify workflow](https://github.com/zhiheng-zhang-Mera/DS-Hns/actions/runs/40478293097) succeeded on this exact pinned revision. Its workflow pins Node.js 22 and runs the syntax gate plus unit and architecture tests.

# Evidence register — Celestial Drug Simulator

## Source and version

- Public repository: [celestial-drug-simulator](https://github.com/zhiheng-zhang-Mera/celestial-drug-simulator)
- Reviewed revision: [`a2d2be8151cc962228bb6e3d86ad1bcabe511e76`](https://github.com/zhiheng-zhang-Mera/celestial-drug-simulator/tree/a2d2be8151cc962228bb6e3d86ad1bcabe511e76)
- Runtime: Python 3.14.3 on Windows; source tree is Python desktop app with optional PySide6 view. No release/package version was asserted. `simulation.py` reports schema `1.1` and `simulator_version: 0.3`.

## Test and runtime record

| Check | Command/action | Result |
|---|---|---|
| Existing Python suite | `python -m unittest discover -s tests -v` | PASS — 109 tests, 0.385 s |
| GUI startup | `python -m src.app` | PASS — window initialized and anatomy/evidence workspace rendered |
| Screenshot | Window-only capture using `PrintWindow` | [screenshot-runtime.png](screenshot-runtime.png), 1456×939 |

The repository also contains `tests/web_anatomy.test.mjs`; this run did not execute the Node suite. No claim is made about that suite, packaged installer, clinical validation, or supported deployment matrix.

## Architecture and design observations

The desktop shell composes the application workspace; regimen editing and report generation are separate modules. `exposure.py` implements a synthetic one-compartment IV-bolus kernel with explicit regimen inputs. `simulation.py` validates input entries, limits regimen size and sample grid, checks pairwise evidence coverage, and reports unsupported routes or evidence gaps. `report_model.py` carries source provenance, structural checks, applicability, uncertainty, and review state into local JSON output. A missing or mismatched source does not become an interaction prediction. Optional anatomy rendering is isolated behind the WebView/native-view path; core Tk screens can operate without PySide6.

See [architecture diagram](architecture.mmd) and [source at reviewed revision](https://github.com/zhiheng-zhang-Mera/celestial-drug-simulator/tree/a2d2be8151cc962228bb6e3d86ad1bcabe511e76/src).

## Screenshot disclosure

The screenshot was captured from the live application window during this review. It shows the local anatomy workspace with no drug selected and no patient-specific information. The image demonstrates UI startup/rendering only; it does not validate any model or scientific claim.

## Contribution accounting

Human responsibility: system structure, UI/interaction changes, feature definition and final selection among options. AI-agent responsibility as specified by the project owner: implementation, automated tests, enumeration of feasible choices, self-acceptance, and anonymous role-swapped acceptance. Actual design/selection decisions remain human-owned.

No time logs or activity-level effort data were available, so no effort percentage can be calculated. The owner-provided role list has four human-owned domains (system structure, UI, features, interaction) and five agent execution domains (implementation, tests, feasible-option enumeration, self-acceptance, anonymous role-swapped acceptance). Equal-weighting those nine responsibility labels yields human 44.4% and agent 55.6% by *responsibility-domain count only*. It does not measure hours, code volume, design authorship, or outcome share; final selection of options is human-owned.

## Source-level limits

This evidence confirms code-level behavior for the executed tests and the observed GUI render. It does not establish pharmacological correctness, direct interaction effects, external service availability, or medical suitability. Model-validation fields in source explicitly keep higher validation levels marked `NOT_RUN` and combinations at `HOLD_FOR_REVIEW`.

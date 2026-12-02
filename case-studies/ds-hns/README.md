# DS-Hns

**Focus:** Research engineering and agent runtime

**Reviewed revision:** [`d3ac693`](https://github.com/zhiheng-zhang-Mera/DS-Hns/tree/d3ac693e2113a56bbb7ce36b9edc8e62bc54b48f). Application version `1.0.0-alien-rebuild`.

## Problem and architecture

DS-Hns combines the official DeepSeek Harness web UI with an Alien-derived Electron shell and optional Mega extensions. A detached plain Node Runtime Host owns the Harness process, workers, engineering and plugin hosts, Computer Use core, and task health and recovery state. The Electron client communicates with it through an instance-specific runtime client. The official web UI receives no custom preload or DOM injection. Optional extensions mount after the official page loads.

The built-in Health Scheduler observes system and queue pressure and may request a restart. The Restart Supervisor is the sole restart executor and coordinates request validation, safe boundaries, readiness and checkpoint continuity. See the [architecture diagram](architecture.mmd) and [evidence register](evidence.md).

## Screenshot

![DS-Hns qualification screenshot](screenshot-runtime.png)

The linked image is an existing qualification capture. It is not a screenshot from the local run documented in the evidence register.

## Personal contribution

Human-led system structure, UI changes, feature selection and interaction design. Agent-assisted coding, automated tests, feasible-decision enumeration, self-acceptance and anonymous perspective-shift review. Final decisions remained human-selected. No numeric percentage is asserted without a quantitative allocation basis.

# Evidence register — utopia

Reviewed the [source revision](https://github.com/zhiheng-zhang-Mera/utopia/tree/2ce57e0134565b4080a427ff33008bc38a1af8f0). Inspect [contracts](https://github.com/zhiheng-zhang-Mera/utopia/tree/2ce57e0134565b4080a427ff33008bc38a1af8f0/contracts) and [services](https://github.com/zhiheng-zhang-Mera/utopia/tree/2ce57e0134565b4080a427ff33008bc38a1af8f0/services) alongside the case study.

This was a repository review. Runtime behavior, test outcomes, performance and individual authorship were outside the review.

## Verification scope

No new test suite was executed for this portfolio update. Link only to source-pinned reports or CI records that were independently inspected; repository test commands alone do not establish a passing result.

## Public verification links

- GitHub Actions: [V0.2 checks](https://github.com/zhiheng-zhang-Mera/utopia/actions/runs/37747311973) and [City linkage check](https://github.com/zhiheng-zhang-Mera/utopia/actions/runs/37747311977) succeeded on commit `944f47dd6c7e18b3388b6d769dbbb6dddbe74f00`. These CI results are distinct from the reviewed current source revision `2ce57e0134565b4080a427ff33008bc38a1af8f0`.
- [V0.2 final acceptance report](https://github.com/zhiheng-zhang-Mera/utopia/blob/2ce57e0134565b4080a427ff33008bc38a1af8f0/evidence/en/ACCEPTANCE_V0_2_FINAL.md) reports bounded acceptance on one Windows host and one physical Android device. It explicitly limits the claim to that setup.
Test and runtime attempt. Environment Node.js v24.14.0 on Windows. The repository command node --test tests/*.test.mjs was started against 257 test files. The runner emitted hundreds of passing cases, but the captured session lost its handle before the final TAP summary, so the suite result and totals remain unverified. A development gateway process also started during the attempt, but a health response and UI screenshot were not captured. The source contains GET /api/v0/health and serves the web client from the same gateway. No runtime pass is claimed.

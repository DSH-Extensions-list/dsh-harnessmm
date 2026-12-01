# HarnessMM 0.1.7 verification

On December 1, 2026, both **0.2.1-rc.5** and **0.2.2-rc.5** passed 17 JavaScript tests and 22 Python/native SDK tests each. The runs used matching DeepSeek Harness source and published SDK packages, Node 24.12.0, and isolated Fedora Linux environments.

| Check per SDK version | Result |
| --- | --- |
| Controller and native plugin | 17 passed |
| Python runner and native SDK integration | 22 passed |
| Pinned upstream source doctor | Passed |

The Python suite exercises protected training, validation and paired test lifecycles through scripted callbacks. Six native graph cases use deterministic provider fixtures, the SDK and native tool execution, covering direct and profile-bundle loading, two provider routes, and tool denial. The JavaScript suite checks registered shell schemas, the reasoning block on replay, rejection of altered dispatch arguments, authenticated results, and cancellation.

All 407 tracked upstream vendor paths matched revision `f8c95a8558ec998bf8d31376e783cbea6b9d48c2`. The doctor verified the locked Python modules. The tests used no live provider calls. They do not measure real model quality or token savings.

## Reproduce

Run `node --test tests/*.test.mjs` with the matching host modules resolvable. On Linux, set `PYTHONPATH=python:vendor/harnessmm`, `DSH_SOURCE_ROOT` to a matching built Harness checkout and `DSH_FIXTURE_MODULES` to an isolated module directory containing `@local/dsh-harnessmm`. Then run `python3 -m pytest python/tests` and `python3 -m dsh_harnessmm_rsi doctor`. For the release archives, use the published SHA256SUMS file to verify each download.

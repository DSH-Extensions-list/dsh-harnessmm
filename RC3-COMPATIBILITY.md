# DeepSeek Harness 0.2.2-rc.3 compatibility

Version 0.1.6-rc3.20261114.1 preserves guarded decision reuse and the captured native step model selection fix from the local alpha3 integration. A learned policy cannot silently transfer to another provider, model, or reasoning effort. The manifest accepts the RC3 prerelease explicitly.

Verification: 15 controller/plugin tests against built RC3 schemastery, tools and LLM exports. Run `DSH_SOURCE=/path/to/built/harness node --import ./tests/resolve-host.mjs --test tests/*.test.mjs`. The ownership test launches only a fake idle child; no model calls or training are used. Tests set autoImprove false. Automatic improvement remains configurable and should be disabled where model jobs are not intended.

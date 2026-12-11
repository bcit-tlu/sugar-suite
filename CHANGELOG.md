# Changelog

## [1.3.9](https://github.com/bcit-tlu/sugar-suite/compare/v1.3.8...v1.3.9) (2026-12-11)


### Bug Fixes

* **checklist:** prevent empty @ markers from breaking accordions ([#129](https://github.com/bcit-tlu/sugar-suite/issues/129)) ([2fa9c7d](https://github.com/bcit-tlu/sugar-suite/commit/2fa9c7dab7d43b07224b6e2b65601ffbf3f700b6))
* **knowledge-check:** grade special-character matches correctly ([#130](https://github.com/bcit-tlu/sugar-suite/issues/130)) ([f1ffd91](https://github.com/bcit-tlu/sugar-suite/commit/f1ffd917bfd800dc33f1cd61836a22aafe65758d))
* migrate nginx-unprivileged base image and bump glob to 14 ([#126](https://github.com/bcit-tlu/sugar-suite/issues/126)) ([b2b21a9](https://github.com/bcit-tlu/sugar-suite/commit/b2b21a98d793f8725746e6cac95836ec2f734b58))

## [1.3.8](https://github.com/bcit-tlu/sugar-suite/compare/v1.3.7...v1.3.8) (2026-11-03)


### Bug Fixes

* retrigger CDN upload ([#122](https://github.com/bcit-tlu/sugar-suite/issues/122)) ([d8214b2](https://github.com/bcit-tlu/sugar-suite/commit/d8214b28ab9c227994af239f4a9f39c8b7a87823))

## [1.3.7](https://github.com/bcit-tlu/sugar-suite/compare/v1.3.6...v1.3.7) (2026-11-02)


### Bug Fixes

* add OpenTelemetry browser instrumentation implementation plan ([#52](https://github.com/bcit-tlu/sugar-suite/issues/52)) ([7e10eeb](https://github.com/bcit-tlu/sugar-suite/commit/7e10eebf09daff17377ca3c088fe8b0b2f8b96f8))
* **cdn:** cdn-rewrite initContainer fails rollout on vendor JS false positives ([#118](https://github.com/bcit-tlu/sugar-suite/issues/118)) ([85e268f](https://github.com/bcit-tlu/sugar-suite/commit/85e268f423bab9a8c8a934eb61f3a2f2f6e1f813))
* **cdn:** make experimental asset refs relative for host-agnostic dist ([#116](https://github.com/bcit-tlu/sugar-suite/issues/116)) ([967d6a1](https://github.com/bcit-tlu/sugar-suite/commit/967d6a1a8a0814d0eb667c888b6b511984f49f62))
* migrate CDN workflows to OIDC two-account model ([#109](https://github.com/bcit-tlu/sugar-suite/issues/109)) ([8344722](https://github.com/bcit-tlu/sugar-suite/commit/8344722715f8eb0cc419c96c46003fb10d160409))
* tag beacon events with page host and CDN asset base ([#120](https://github.com/bcit-tlu/sugar-suite/issues/120)) ([0bab258](https://github.com/bcit-tlu/sugar-suite/commit/0bab258d3c395827e5d82b15896cf5e0f5a7149d))

## [1.3.6](https://github.com/bcit-tlu/sugar-suite/compare/v1.3.5...v1.3.6) (2026-09-16)


### Bug Fixes

* add resource limits to cdn-rewrite initContainer ([#101](https://github.com/bcit-tlu/sugar-suite/issues/101)) ([c008150](https://github.com/bcit-tlu/sugar-suite/commit/c008150cbd1c338d01cf8a7de3f61193429de28b))

## [1.3.5](https://github.com/bcit-tlu/sugar-suite/compare/v1.3.4...v1.3.5) (2026-09-10)


### Bug Fixes

* trigger prod and add test case for schemeless cdn.baseUrl validation ([5ad96ec](https://github.com/bcit-tlu/sugar-suite/commit/5ad96ec9b2e6ba13c28535c972dd345f52a062f9))

## [1.3.4](https://github.com/bcit-tlu/sugar-suite/compare/v1.3.3...v1.3.4) (2026-08-12)


### Bug Fixes

* bump GitHub Actions in the actions-minor-patch group ([#80](https://github.com/bcit-tlu/sugar-suite/issues/80)) ([28d397d](https://github.com/bcit-tlu/sugar-suite/commit/28d397dbc27460a83c5c7d3e4440342e85c9e78e))
* remove FORCE_JAVASCRIPT_ACTIONS_TO_NODE24 env var and update PR title lint actions ([#77](https://github.com/bcit-tlu/sugar-suite/issues/77)) ([8d401c8](https://github.com/bcit-tlu/sugar-suite/commit/8d401c891533cbd821428e25840c9f4f6c50b012))
* test 82 migrate to shared reusable workflows ([#83](https://github.com/bcit-tlu/sugar-suite/issues/83)) ([f14d8fd](https://github.com/bcit-tlu/sugar-suite/commit/f14d8fd0dd59aef345426482ada8e157c6e8be3e))

## [1.3.3](https://github.com/bcit-tlu/sugar-suite/compare/v1.3.2...v1.3.3) (2026-07-01)


### Bug Fixes

* **ci:** drop setup-buildx-action from release-retag job ([#72](https://github.com/bcit-tlu/sugar-suite/issues/72)) ([cc5e616](https://github.com/bcit-tlu/sugar-suite/commit/cc5e61670690fa9f3e16b2d6eba44c3b03112dfa))

## [1.3.2](https://github.com/bcit-tlu/sugar-suite/compare/v1.3.1...v1.3.2) (2026-06-23)


### Bug Fixes

* add runtime verification to CDN rewrite initContainer ([#62](https://github.com/bcit-tlu/sugar-suite/issues/62)) ([bdb8857](https://github.com/bcit-tlu/sugar-suite/commit/bdb88574bf4e2527896bb0939da10eae048bd39e))
* harden CDN rewrite and upload verification ([#67](https://github.com/bcit-tlu/sugar-suite/issues/67)) ([162a8eb](https://github.com/bcit-tlu/sugar-suite/commit/162a8eb161f1a309f4d2c184f27d45bae23867a4))
* skip asset-less files in CDN rewrite verification ([94419fa](https://github.com/bcit-tlu/sugar-suite/commit/94419facd9b55d4777f5a970a7b01ea29a4dc194))

## [1.3.1](https://github.com/bcit-tlu/sugar-suite/compare/v1.3.0...v1.3.1) (2026-06-18)


### Bug Fixes

* inject CDN commit SHA when publishing stable charts ([cfa6d8a](https://github.com/bcit-tlu/sugar-suite/commit/cfa6d8a98ccb1888c5dadbac088483ffd7252ddc))

## [1.3.0](https://github.com/bcit-tlu/sugar-suite/compare/v1.2.0...v1.3.0) (2026-06-18)


### Features

* add generic callout containers without icons ([#46](https://github.com/bcit-tlu/sugar-suite/issues/46)) ([66174f1](https://github.com/bcit-tlu/sugar-suite/commit/66174f14f5f754702db1758c2878ce8f37462b74))

## [1.2.0](https://github.com/bcit-tlu/sugar-suite/compare/v1.1.21...v1.2.0) (2026-06-01)


### Features

* add plain reveal ([#22](https://github.com/bcit-tlu/sugar-suite/issues/22)) ([4044f62](https://github.com/bcit-tlu/sugar-suite/commit/4044f62119381de074c71822d1891d1fa146b236))

## [1.1.21](https://github.com/bcit-tlu/sugar-suite/compare/v1.1.20...v1.1.21) (2026-05-26)


### Bug Fixes

* upgrade Alpine packages in runtime stage to reduce CVE exposure ([d78c33c](https://github.com/bcit-tlu/sugar-suite/commit/d78c33c8e916beceb818e4c9958ebbf635d6e43e))

## [1.1.20](https://github.com/bcit-tlu/sugar-suite/compare/v0.5.3...v1.1.20) (2026-05-25)


### Miscellaneous Chores

* release 1.1.20 ([1c734a5](https://github.com/bcit-tlu/sugar-suite/commit/1c734a5d8bf7c279305357d72238ea1302ba1efd))

## [0.5.3](https://github.com/bcit-tlu/sugar-suite/compare/v0.5.2...v0.5.3) (2026-05-25)


### Bug Fixes

* improve hyperlink contrast and unify link styling, rename love-hate to link-states ([#20](https://github.com/bcit-tlu/sugar-suite/issues/20)) ([9cc8ce8](https://github.com/bcit-tlu/sugar-suite/commit/9cc8ce892d1269e7760e1d9c51737ccefb6a442c))

## [0.5.2](https://github.com/bcit-tlu/sugar-suite/compare/v0.5.1...v0.5.2) (2026-05-19)


### Bug Fixes

* Upgrade to jQuery 4, update Node.js and Alpine versions, add production compose file, upgrade dependencies ([2a759b0](https://github.com/bcit-tlu/sugar-suite/commit/2a759b0c54656e5db5c94bedb155c4d748fd3149))

## [0.5.1](https://github.com/bcit-tlu/sugar-suite/compare/v0.5.0...v0.5.1) (2026-05-15)


### Bug Fixes

* use correct release-please output key for root package dispatch ([2e22352](https://github.com/bcit-tlu/sugar-suite/commit/2e22352de68cbf97c27c8d8fbb5f45f898ceda44))
* use correct release-please output key for root package dispatch ([444e1a6](https://github.com/bcit-tlu/sugar-suite/commit/444e1a6b62a40989386cc422aeba811998ba57b9))

## [0.5.0](https://github.com/bcit-tlu/sugar-suite/compare/v0.4.0...v0.5.0) (2026-05-09)


### Features

* **chart:** add ServiceAccount template ([2b2502e](https://github.com/bcit-tlu/sugar-suite/commit/2b2502e44fb6070177fc94073512d8c6c2b8a66d))
* **chart:** make probe paths and timing configurable via values ([938ed2c](https://github.com/bcit-tlu/sugar-suite/commit/938ed2c2daf27837d6e9f69c948f294ae73feb75))


### Bug Fixes

* **chart:** restore nameOverride/fullnameOverride support ([61420c2](https://github.com/bcit-tlu/sugar-suite/commit/61420c263c14b548fd424847e6f17e946e18c92f))
* **chart:** use dedicated health endpoints for probes ([30f9bac](https://github.com/bcit-tlu/sugar-suite/commit/30f9bac4791442b541ffe64c536ac3796040c73c))
* remove component field to fix release-please finalization ([128ebe9](https://github.com/bcit-tlu/sugar-suite/commit/128ebe9475dd12ca37a4564678e28bdbecf554a9))
* remove component field to fix release-please finalization ([f4db82b](https://github.com/bcit-tlu/sugar-suite/commit/f4db82bd92e258b39ac1dbf50c67a87f2227dad9))
* replaces nix shell package; updates Chart description ([f11a3fe](https://github.com/bcit-tlu/sugar-suite/commit/f11a3fe42f9b452d6a5fe91d32e450ded7c39efa))
* replaces nix shell package; updates Chart description ([041ab65](https://github.com/bcit-tlu/sugar-suite/commit/041ab65a16e3cbbc7ed2337d69569fbbdafd0112))
* switch release-please strategy from simple to node ([855e736](https://github.com/bcit-tlu/sugar-suite/commit/855e736d57b2cd51869910e372f8a3654669623f))
* switch release-type from node to simple to fix component auto-derive ([41665da](https://github.com/bcit-tlu/sugar-suite/commit/41665da1233bffa6e6885cc5ae1448f12d2f7176))
* switch release-type from node to simple to fix component auto-derive ([b7f46e6](https://github.com/bcit-tlu/sugar-suite/commit/b7f46e6524084ad3fb6648dc62f6d7c5b3cd8a16))

## [0.4.0](https://github.com/bcit-tlu/sugar-suite/compare/v0.3.0...v0.4.0) (2026-05-04)


### Features

* add flexible alignment system and fixed height to flashcards ([62e5662](https://github.com/bcit-tlu/sugar-suite/commit/62e5662757742981cb53f24f2af95b86652f5102))


### Bug Fixes

* 3 flashcards redevelopment ([#4](https://github.com/bcit-tlu/sugar-suite/issues/4)) ([a5047ed](https://github.com/bcit-tlu/sugar-suite/commit/a5047ed603d8ff4099dd94d8c6f9945d68659110))
* 5 replace gulp with vite ([#6](https://github.com/bcit-tlu/sugar-suite/issues/6)) ([d8bba69](https://github.com/bcit-tlu/sugar-suite/commit/d8bba692363d43cf44b9c5c7bbcc068ac9ba0cf6))
* Add Back to Home navigation across demo pages and tighten compression handling ([#17](https://github.com/bcit-tlu/sugar-suite/issues/17)) ([5d111f2](https://github.com/bcit-tlu/sugar-suite/commit/5d111f2f7adefebebf5ba5af80889676c45d5883))
* add plausible custom props ([c13be6f](https://github.com/bcit-tlu/sugar-suite/commit/c13be6feb3e5705098de7373fcf5aaa288c7e59e))
* adds cdn ([a9a95aa](https://github.com/bcit-tlu/sugar-suite/commit/a9a95aa652cc4edfbb547109291ed693df9937fb))
* adds nginx config; tweaks Dockerfile, docker compose, README ([99e46eb](https://github.com/bcit-tlu/sugar-suite/commit/99e46eb452637d5347cf6bb3862c6194d5cb8b8c))
* **ci:** fetch chart dependencies before helm lint ([0336556](https://github.com/bcit-tlu/sugar-suite/commit/033655671e122205e7711f1620b79b40375a3863))
* disable cdn ([8ea9093](https://github.com/bcit-tlu/sugar-suite/commit/8ea9093f16d85234a857462679d1a8bebfb0e9f7))
* get full url of top window ([55861d7](https://github.com/bcit-tlu/sugar-suite/commit/55861d70edb7af0a787fac5e732d7fe93d6c50ed))
* Remove plausible analytics ([d422ddc](https://github.com/bcit-tlu/sugar-suite/commit/d422ddcc522a1b54b6f6ad19add3336655ba81d9))
* remove warning from knowledge-check ([b535826](https://github.com/bcit-tlu/sugar-suite/commit/b5358264b89c58dc982ae75f62ab6a3f41289467))
* Reorganize project structure, fix build issues, and improve CDN/caching configuration ([#14](https://github.com/bcit-tlu/sugar-suite/issues/14)) ([e4fa87b](https://github.com/bcit-tlu/sugar-suite/commit/e4fa87b4d5144b938bf29ac1540900aa81d25702))
* replace fontAwesome with cloudflare cdn ([e535fc5](https://github.com/bcit-tlu/sugar-suite/commit/e535fc55b58f9800db2b28e9d8a9101a5a580ddb))
* replace tech-ops-docs references with sugar-suite ([c6ffee0](https://github.com/bcit-tlu/sugar-suite/commit/c6ffee05ae707452b131f56c817b1a4bed22eda9))
* serve gzip ([d67699c](https://github.com/bcit-tlu/sugar-suite/commit/d67699c69241cfe221bd2fe2d64555a0af8574c4))
* test pipeline ([b05ffbc](https://github.com/bcit-tlu/sugar-suite/commit/b05ffbce65ff5c530c85c9966ffe7b3c4b182171))
* trigger deployment for the updated github action cdn rewrite ([daf2c23](https://github.com/bcit-tlu/sugar-suite/commit/daf2c2357b5cce8feb8a7cde1e5eef801129aae2))
* trigger github action to build using azure front door ([2627c6b](https://github.com/bcit-tlu/sugar-suite/commit/2627c6b76596ac3a2f930f6acb3b12c5502b4dd1))
* trigger stable build ([c8494ad](https://github.com/bcit-tlu/sugar-suite/commit/c8494ad1ef4defa2f572a8e56c08e8849574ca76))
* trigger stable pipeline ([d84ad08](https://github.com/bcit-tlu/sugar-suite/commit/d84ad08a1aa1dbe6e081482015b7a5301170e633))
* tweaks Makefile targets; updates skaffold config ([6781897](https://github.com/bcit-tlu/sugar-suite/commit/6781897a37ab727318875da7bc7b7e3b21bbc1e0))
* Update flashcards to use fontAwesome icons ([#9](https://github.com/bcit-tlu/sugar-suite/issues/9)) ([fa5fb54](https://github.com/bcit-tlu/sugar-suite/commit/fa5fb54d703da4a534520cf4e9c82a27357494b5))
* update index title ([9525b2b](https://github.com/bcit-tlu/sugar-suite/commit/9525b2bafb2264d3f53013a81ed7e6a212d2e249))
* Update README.md ([d97cde0](https://github.com/bcit-tlu/sugar-suite/commit/d97cde00368e5c55a156335a3cb4edb1fa0d2e0c))
* updates ignore files, docker files, and devcontainer; standardizes README, package.json ([cee8593](https://github.com/bcit-tlu/sugar-suite/commit/cee85936cf17b250c7075e32e32eacd8edd47797))
* upgrade node packages and npm to the latest stable versions ([#2](https://github.com/bcit-tlu/sugar-suite/issues/2)) ([22e9824](https://github.com/bcit-tlu/sugar-suite/commit/22e98247a6987ad8aa936fa36d7b5a5062e513b5))

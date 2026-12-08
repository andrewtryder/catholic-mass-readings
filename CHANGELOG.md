# Changelog

## [1.0.3](https://github.com/andrewtryder/catholic-mass-readings/compare/v1.0.2...v1.0.3) (2026-12-08)


### Bug Fixes

* **deps:** update vulnerable documentation dependency ([#104](https://github.com/andrewtryder/catholic-mass-readings/issues/104)) ([98c245d](https://github.com/andrewtryder/catholic-mass-readings/commit/98c245d3de3ca3cc32397fd9fe7a729decf2b67c))

## [1.0.2](https://github.com/andrewtryder/catholic-mass-readings/compare/v1.0.1...v1.0.2) (2026-11-25)


### Continuous Integration & Tooling Compatibility

* **circleci:** disable healthchecks for daily canary ([b270b97](https://github.com/andrewtryder/catholic-mass-readings/commit/b270b977d940654d1ec640efa0bc5fb52c3bb5dd))
* **docs:** harden github pages deployment workflow ([b0ab5cc](https://github.com/andrewtryder/catholic-mass-readings/commit/b0ab5ccb18c8dcc9b1d41a63458c137f61cfcc60))

## [1.0.1](https://github.com/andrewtryder/catholic-mass-readings/compare/v1.0.0...v1.0.1) (2026-11-24)


### Bug Fixes

* **parser:** handle usccb flat paragraph reading layout ([4959ca0](https://github.com/andrewtryder/catholic-mass-readings/commit/4959ca0b8c8cbf6a3f156b372e0fca4e46ce749d))

## [1.0.0](https://github.com/andrewtryder/catholic-mass-readings/compare/v0.5.6...v1.0.0) (2026-11-14)


### ⚠ BREAKING CHANGES

* comprehensive security, parsing, HTTP, and CI remediation ([#86](https://github.com/andrewtryder/catholic-mass-readings/issues/86))

### Features

* comprehensive security, parsing, HTTP, and CI remediation ([#86](https://github.com/andrewtryder/catholic-mass-readings/issues/86)) ([a018a36](https://github.com/andrewtryder/catholic-mass-readings/commit/a018a3669fd1840d91a426dc8eb4ad80eebc2e27))

## [0.5.6](https://github.com/andrewtryder/catholic-mass-readings/compare/v0.5.5...v0.5.6) (2026-09-02)


### Bug Fixes

* **security:** resolve CodeQL ReDoS and double-escaping alerts ([#80](https://github.com/andrewtryder/catholic-mass-readings/issues/80)) ([207644b](https://github.com/andrewtryder/catholic-mass-readings/commit/207644b8d74fca36f27b6731a3ff04495da56414))
* **usccb:** continue after retryable candidate failures ([#76](https://github.com/andrewtryder/catholic-mass-readings/issues/76)) ([3d200b0](https://github.com/andrewtryder/catholic-mass-readings/commit/3d200b03e11f12c6b47d524236a57a48772d17ff))

## [0.5.5](https://github.com/andrewtryder/catholic-mass-readings/compare/v0.5.4...v0.5.5) (2026-08-07)


### Bug Fixes

* **security:** resolve CodeQL ReDoS alerts ([#71](https://github.com/andrewtryder/catholic-mass-readings/issues/71)) ([b431d24](https://github.com/andrewtryder/catholic-mass-readings/commit/b431d24c6a7721e72878e20cda5b954ab8b30197))

## [0.5.4](https://github.com/andrewtryder/catholic-mass-readings/compare/v0.5.3...v0.5.4) (2026-08-04)


### chore

* **package:** expand npm keywords ([6ae535f](https://github.com/andrewtryder/catholic-mass-readings/commit/6ae535f136a81b0cf7b640c941c36252345b1368))

## [0.5.3](https://github.com/andrewtryder/catholic-mass-readings/compare/v0.5.2...v0.5.3) (2026-07-21)


### Bug Fixes

* **deps:** enforce node 20 compatibility ([4651d35](https://github.com/andrewtryder/catholic-mass-readings/commit/4651d352c56d92df302f0254874fc5c116aeabd0))
* **deps:** enforce node 20 compatibility and enable release-please ([357b6cf](https://github.com/andrewtryder/catholic-mass-readings/commit/357b6cf8993d99751573c97dbf1304bc5ea1dc30))


### Continuous Integration & Tooling Compatibility

* add circleci daily canary and healthchecks monitoring ([fa7a804](https://github.com/andrewtryder/catholic-mass-readings/commit/fa7a804aeb9347eee63219ef9547cf24817b75a5))
* add circleci daily canary and healthchecks monitoring ([c28a8d6](https://github.com/andrewtryder/catholic-mass-readings/commit/c28a8d6ea9cfa34f9eee532e4438c0adb41b936f))
* enforce node 20 compatibility before commits ([d4bc2a9](https://github.com/andrewtryder/catholic-mass-readings/commit/d4bc2a9850594d77f4fbb88e21521498b15542ea))
* enforce Node 20 compatibility before commits ([e82a43b](https://github.com/andrewtryder/catholic-mass-readings/commit/e82a43b7aed5bfaf0bce3db9b3fea4794101a2ba))

## [0.5.2](https://github.com/andrewtryder/catholic-mass-readings/compare/v0.5.1...v0.5.2) (2026-07-21)


### Bug Fixes

* preserve init in head challenge gets, harden withcookie ([b632576](https://github.com/andrewtryder/catholic-mass-readings/commit/b632576fb18cff5f9f48e19c958329026070032a))
* preserve init in head challenge gets, harden withcookie ([0c92abe](https://github.com/andrewtryder/catholic-mass-readings/commit/0c92abe5cef6ffa5345934900f5d4925932f7ffa))

## [0.5.1](https://github.com/andrewtryder/catholic-mass-readings/compare/v0.5.0...v0.5.1) (2026-07-21)


### Bug Fixes

* **deps:** restore @types/node to ^20.0.0 and pin in renovate ([bce6d4d](https://github.com/andrewtryder/catholic-mass-readings/commit/bce6d4ddd38dfb40a3351b06f597c432e1b4714d))
* P2/P3 node types pin, getMassTypes outage detection, obolus global fallback, error constructor ([c2e1475](https://github.com/andrewtryder/catholic-mass-readings/commit/c2e1475661ab443700a37cc443026be5a165cbc5))

## [0.5.0](https://github.com/andrewtryder/catholic-mass-readings/compare/v0.4.1...v0.5.0) (2026-07-20)


### Features

* add typed serialization dtos and option validation ([8322df2](https://github.com/andrewtryder/catholic-mass-readings/commit/8322df24d09895901876c11d14c8be267ac06967))
* add typed serialization dtos, option validation, and dev guide ([f7df482](https://github.com/andrewtryder/catholic-mass-readings/commit/f7df48216277d0847c5630fa9ec7d827e0cd697a))


### Bug Fixes

* for pull request finding 'CodeQL / Incomplete URL substring sanitization' ([bae8ca9](https://github.com/andrewtryder/catholic-mass-readings/commit/bae8ca956077c5e80cb9787b00d34a8417b56d18))
* harden error propagation, scheme checks, and range tracking ([0311388](https://github.com/andrewtryder/catholic-mass-readings/commit/0311388d508a4bdc1d2bf9ecfdcd9a11079ae07b))
* harden error propagation, scheme checks, and range tracking ([f5abe09](https://github.com/andrewtryder/catholic-mass-readings/commit/f5abe092ab15fc5501e96644cd943bfebeff7275))
* resolve remaining p1 architecture findings ([5f1984f](https://github.com/andrewtryder/catholic-mass-readings/commit/5f1984f068e0902b57d91bb3cfc63c327dba43ef))

## [0.4.1](https://github.com/andrewtryder/catholic-mass-readings/compare/v0.4.0...v0.4.1) (2026-07-20)


### Bug Fixes

* address range semantics, verse fallbacks, and probe resilience ([f01328b](https://github.com/andrewtryder/catholic-mass-readings/commit/f01328ba36a91d3446bcd59b2d1eeab9e65d2e11))

## [0.4.0](https://github.com/andrewtryder/catholic-mass-readings/compare/v0.3.5...v0.4.0) (2026-07-20)


### Features

* add typescript library and cli for usccb mass readings ([de1896d](https://github.com/andrewtryder/catholic-mass-readings/commit/de1896d611be6ddbb453f32f8d24724055d36589))
* prepare library for public npm release ([44f00fc](https://github.com/andrewtryder/catholic-mass-readings/commit/44f00fc7a93276a7f43d4782ceaeba7c104d8afc))


### Bug Fixes

* build dist on install for github dependencies ([caa0037](https://github.com/andrewtryder/catholic-mass-readings/commit/caa0037723bd942afa211c2994a01ffd4cb0e079))
* **ci:** remove invalid renovate major grouping rule ([340d452](https://github.com/andrewtryder/catholic-mass-readings/commit/340d452b695ee798f9a6d01fee823d6202f25e2e))
* **ci:** remove invalid renovate major grouping rule ([93e4bf1](https://github.com/andrewtryder/catholic-mass-readings/commit/93e4bf1cc766399bbbccce8a9f030e98016769e6)), closes [#2](https://github.com/andrewtryder/catholic-mass-readings/issues/2)
* **ci:** run npm publish and docs deploy from release-please ([41c2743](https://github.com/andrewtryder/catholic-mass-readings/commit/41c2743862349dfb8cbd789a1abbdc49e6c1c8ef))
* **cli:** parse obolus config with double-quoted html fixtures ([80bf581](https://github.com/andrewtryder/catholic-mass-readings/commit/80bf581914d758356be5affe10f083429ac9c0e6))
* **cli:** resolve recursive logger call and add process tests ([9a38b2a](https://github.com/andrewtryder/catholic-mass-readings/commit/9a38b2a1fd26bbb94520af024610e45af6da0dc5))
* **cli:** resolve recursive logger call and add process tests ([9202271](https://github.com/andrewtryder/catholic-mass-readings/commit/92022712f903852de1c0ca3729e32b9b1796d909))
* **cli:** solve usccb obolus proof-of-work bot check ([50b722b](https://github.com/andrewtryder/catholic-mass-readings/commit/50b722bb96b9b51fb73e9cba1d4f527abfc10fd7))
* **cli:** solve usccb obolus proof-of-work bot check ([59bafec](https://github.com/andrewtryder/catholic-mass-readings/commit/59bafec4520660f596af6a41fe2f3f8db48e65ef))
* commit dist for github dependency installs ([371749a](https://github.com/andrewtryder/catholic-mass-readings/commit/371749afef488dd4b9f0f6680c8fb43c06d72b09))
* **deps:** update major dependency updates ([#14](https://github.com/andrewtryder/catholic-mass-readings/issues/14)) ([346ff2b](https://github.com/andrewtryder/catholic-mass-readings/commit/346ff2bae31b4fa5f60f18b8b34f6ef78a2324b0))
* enforce http resource limits and proof-of-work boundaries ([d4bb3ba](https://github.com/andrewtryder/catholic-mass-readings/commit/d4bb3ba5179de9c2e8a97ae313bd8b300ec097aa))
* **fetch:** improve live request reliability and sanitize docs ([#13](https://github.com/andrewtryder/catholic-mass-readings/issues/13)) ([9f05c89](https://github.com/andrewtryder/catholic-mass-readings/commit/9f05c894bf656c05d3dd38b65a9c81e0c7f56c25))
* **http:** enforce request limits, timeouts, and challenge bounds ([110b3fa](https://github.com/andrewtryder/catholic-mass-readings/commit/110b3fa27fd38deb1c0b39ca862625d259b1fc01))
* improve robustness and error handling ([ccebafd](https://github.com/andrewtryder/catholic-mass-readings/commit/ccebafdde14721b5c1759583a54b5936e8ca70e8))
* improve robustness and error handling ([80bc4f9](https://github.com/andrewtryder/catholic-mass-readings/commit/80bc4f96531c6fa3130277a79281bbf22e96629b))
* **parser:** add contract validation for parsed mass pages ([7b814b4](https://github.com/andrewtryder/catholic-mass-readings/commit/7b814b4dad7153fbbadaae405f2ab632a3105f91))
* **parser:** add contract validation for parsed mass pages ([508487e](https://github.com/andrewtryder/catholic-mass-readings/commit/508487e90ef10031c86f778d820cded60dd28733))
* scope obolus state and validate usccb urls ([f5e3e52](https://github.com/andrewtryder/catholic-mass-readings/commit/f5e3e52b9166f1659801b7f8443bd7702ee96161))
* scope obolus state and validate usccb urls ([9817c09](https://github.com/andrewtryder/catholic-mass-readings/commit/9817c09154022113adfa3be854a49945e9553d42))
* **usccb:** validate date boundaries and range step parameter ([1ad0bff](https://github.com/andrewtryder/catholic-mass-readings/commit/1ad0bff6df5e376097bf7e78f683e837ae4cb181))
* **usccb:** validate date boundaries and range step parameter ([1149730](https://github.com/andrewtryder/catholic-mass-readings/commit/114973091e5ca4e6c1c96b55a616a68bfd33ef46))


### Performance Improvements

* **cli:** optimize mass type enum lookup inside for-loop ([a458c73](https://github.com/andrewtryder/catholic-mass-readings/commit/a458c73e1aa0ca45795dfb0687909c0f1f67cc2e))
* **cli:** precompute reverse MassType lookup map ([71101eb](https://github.com/andrewtryder/catholic-mass-readings/commit/71101eb391c8fb968500e1fab396919004f6d51c))
* **models:** optimize readingTitle verse traversal ([2fe83bb](https://github.com/andrewtryder/catholic-mass-readings/commit/2fe83bb1fbe9794fb72ab45babc75135bbb87fd8))
* **models:** precompute parseMassType lookup map ([2c2a37b](https://github.com/andrewtryder/catholic-mass-readings/commit/2c2a37b8186ec50c91269423a6580d9b55f60eed))
* optimize parsemasstype using a lookup map ([6ac6a04](https://github.com/andrewtryder/catholic-mass-readings/commit/6ac6a04cbbb98be0f4a42fe3f131c0776e1856e0))
* optimize parsemasstype using a lookup map ([090f907](https://github.com/andrewtryder/catholic-mass-readings/commit/090f9074443a03005462c2b3b4dd5bf2068b3d62))
* optimize parsemasstype using a lookup map ([839ce03](https://github.com/andrewtryder/catholic-mass-readings/commit/839ce0347098b2ead02f910b1f0b111aacff4c3d))
* optimize parseMassType using a lookup map ([39cb59d](https://github.com/andrewtryder/catholic-mass-readings/commit/39cb59d9fd7e0c0e0d272e9acde42d0938b3ee7f))
* optimize reading title verse traversal ([7ba8202](https://github.com/andrewtryder/catholic-mass-readings/commit/7ba8202e9f00d5bc38ad0d491da23fd9b9bfc41d))
* optimize reading title verse traversal ([55d536b](https://github.com/andrewtryder/catholic-mass-readings/commit/55d536be3a501a3eb3cc11b5319ade942931c2ba))
* optimize reading title verse traversal ([26fa706](https://github.com/andrewtryder/catholic-mass-readings/commit/26fa70655c843672f201f00b7e6fbc553a2bdf11))
* optimize reading title verse traversal ([845233f](https://github.com/andrewtryder/catholic-mass-readings/commit/845233f565c3a270f59d0db575b122850bcff660))

## [0.3.5](https://github.com/andrewtryder/catholic-mass-readings/compare/catholic-mass-readings-v0.3.4...catholic-mass-readings-v0.3.5) (2026-06-19)


### Bug Fixes

* improve robustness and error handling ([ccebafd](https://github.com/andrewtryder/catholic-mass-readings/commit/ccebafdde14721b5c1759583a54b5936e8ca70e8))
* improve robustness and error handling ([80bc4f9](https://github.com/andrewtryder/catholic-mass-readings/commit/80bc4f96531c6fa3130277a79281bbf22e96629b))

## [0.3.4](https://github.com/andrewtryder/catholic-mass-readings/compare/catholic-mass-readings-v0.3.3...catholic-mass-readings-v0.3.4) (2026-06-12)


### Bug Fixes

* **deps:** update major dependency updates ([#14](https://github.com/andrewtryder/catholic-mass-readings/issues/14)) ([346ff2b](https://github.com/andrewtryder/catholic-mass-readings/commit/346ff2bae31b4fa5f60f18b8b34f6ef78a2324b0))

## [0.3.3](https://github.com/andrewtryder/catholic-mass-readings/compare/catholic-mass-readings-v0.3.2...catholic-mass-readings-v0.3.3) (2026-06-12)


### Bug Fixes

* **ci:** remove invalid renovate major grouping rule ([340d452](https://github.com/andrewtryder/catholic-mass-readings/commit/340d452b695ee798f9a6d01fee823d6202f25e2e))
* **fetch:** improve live request reliability and sanitize docs ([#13](https://github.com/andrewtryder/catholic-mass-readings/issues/13)) ([9f05c89](https://github.com/andrewtryder/catholic-mass-readings/commit/9f05c894bf656c05d3dd38b65a9c81e0c7f56c25))

## [0.3.2](https://github.com/andrewtryder/catholic-mass-readings/compare/catholic-mass-readings-v0.3.1...catholic-mass-readings-v0.3.2) (2026-06-11)


### Bug Fixes

* **cli:** parse obolus config with double-quoted html fixtures ([80bf581](https://github.com/andrewtryder/catholic-mass-readings/commit/80bf581914d758356be5affe10f083429ac9c0e6))
* **cli:** solve usccb obolus proof-of-work bot check ([50b722b](https://github.com/andrewtryder/catholic-mass-readings/commit/50b722bb96b9b51fb73e9cba1d4f527abfc10fd7))
* **cli:** solve usccb obolus proof-of-work bot check ([59bafec](https://github.com/andrewtryder/catholic-mass-readings/commit/59bafec4520660f596af6a41fe2f3f8db48e65ef))

## [0.3.1](https://github.com/andrewtryder/catholic-mass-readings/compare/catholic-mass-readings-v0.3.0...catholic-mass-readings-v0.3.1) (2026-06-11)


### Bug Fixes

* **ci:** run npm publish and docs deploy from release-please ([41c2743](https://github.com/andrewtryder/catholic-mass-readings/commit/41c2743862349dfb8cbd789a1abbdc49e6c1c8ef))

## [0.3.0](https://github.com/andrewtryder/catholic-mass-readings/compare/catholic-mass-readings-v0.2.0...catholic-mass-readings-v0.3.0) (2026-06-11)


### Features

* add typescript library and cli for usccb mass readings ([de1896d](https://github.com/andrewtryder/catholic-mass-readings/commit/de1896d611be6ddbb453f32f8d24724055d36589))
* prepare library for public npm release ([44f00fc](https://github.com/andrewtryder/catholic-mass-readings/commit/44f00fc7a93276a7f43d4782ceaeba7c104d8afc))


### Bug Fixes

* build dist on install for github dependencies ([caa0037](https://github.com/andrewtryder/catholic-mass-readings/commit/caa0037723bd942afa211c2994a01ffd4cb0e079))
* commit dist for github dependency installs ([371749a](https://github.com/andrewtryder/catholic-mass-readings/commit/371749afef488dd4b9f0f6680c8fb43c06d72b09))

## [0.2.0](https://github.com/andrewtryder/catholic-mass-readings/compare/catholic-mass-readings-v0.1.0...catholic-mass-readings-v0.2.0) (2026-06-11)


### Features

* add typescript library and cli for usccb mass readings ([de1896d](https://github.com/andrewtryder/catholic-mass-readings/commit/de1896d611be6ddbb453f32f8d24724055d36589))
* prepare library for public npm release ([44f00fc](https://github.com/andrewtryder/catholic-mass-readings/commit/44f00fc7a93276a7f43d4782ceaeba7c104d8afc))


### Bug Fixes

* build dist on install for github dependencies ([caa0037](https://github.com/andrewtryder/catholic-mass-readings/commit/caa0037723bd942afa211c2994a01ffd4cb0e079))
* commit dist for github dependency installs ([371749a](https://github.com/andrewtryder/catholic-mass-readings/commit/371749afef488dd4b9f0f6680c8fb43c06d72b09))

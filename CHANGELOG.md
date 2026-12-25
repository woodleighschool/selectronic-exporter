# Changelog

## [0.1.10](https://github.com/woodleighschool/selectronic-exporter/compare/v0.1.9...v0.1.10) (2026-12-25)


### Bug Fixes

* **go:** update prometheus group ([#124](https://github.com/woodleighschool/selectronic-exporter/issues/124)) ([834fa27](https://github.com/woodleighschool/selectronic-exporter/commit/834fa272ffa575dcc23f351b770d6eebb4517622))

## [0.1.9](https://github.com/woodleighschool/selectronic-exporter/compare/v0.1.8...v0.1.9) (2026-12-17)


### Bug Fixes

* **go:** update golang.org/x/net to v0.65.0 for GO-2026-7051 ([daef235](https://github.com/woodleighschool/selectronic-exporter/commit/daef23534101f6c2c2eda3f6acd16526964ccdfb))
* **go:** update prometheus group ([#94](https://github.com/woodleighschool/selectronic-exporter/issues/94)) ([a85c887](https://github.com/woodleighschool/selectronic-exporter/commit/a85c887148f1e4e426403b74d096d09d26a5f8bc))
* **metrics:** use the exporter-toolkit 0.21 bootstrap registry ([3d188b7](https://github.com/woodleighschool/selectronic-exporter/commit/3d188b7c7480e101f20b5b2bc445892057ea37a3))

## [0.1.8](https://github.com/woodleighschool/selectronic-exporter/compare/v0.1.7...v0.1.8) (2026-11-11)


### Features

* **config:** reject unknown config keys ([42cdffc](https://github.com/woodleighschool/selectronic-exporter/commit/42cdffc769884b358ac884aa57688f360cf5b1c7))


### Bug Fixes

* **go:** update module go.yaml.in/yaml/v3 (v3.0.5 → v3.0.6) ([#86](https://github.com/woodleighschool/selectronic-exporter/issues/86)) ([ab5108d](https://github.com/woodleighschool/selectronic-exporter/commit/ab5108d47d3a8c8d059ad659c82d6d0976b91cc5))
* **go:** update module go.yaml.in/yaml/v3 (v3.0.6 → v4.0.0) ([#90](https://github.com/woodleighschool/selectronic-exporter/issues/90)) ([c7071e4](https://github.com/woodleighschool/selectronic-exporter/commit/c7071e46c51703f0639258ebbe6b5e7fe79e7bf6))
* **go:** update prometheus group ([#81](https://github.com/woodleighschool/selectronic-exporter/issues/81)) ([54d4cad](https://github.com/woodleighschool/selectronic-exporter/commit/54d4cadc683579063206591e7e1a43e3dc81ac84))
* **go:** update prometheus group ([#87](https://github.com/woodleighschool/selectronic-exporter/issues/87)) ([47c9f90](https://github.com/woodleighschool/selectronic-exporter/commit/47c9f909a135b873d1b8132741a10bbd3d1b6e06))

## [0.1.7](https://github.com/woodleighschool/selectronic-exporter/compare/v0.1.6...v0.1.7) (2026-10-22)


### Features

* **go:** update prometheus group ([#32](https://github.com/woodleighschool/selectronic-exporter/issues/32)) ([817b5e2](https://github.com/woodleighschool/selectronic-exporter/commit/817b5e2467aef157016616328527f22e5c3fc6a9))
* **go:** update prometheus group ([#44](https://github.com/woodleighschool/selectronic-exporter/issues/44)) ([1b69ed1](https://github.com/woodleighschool/selectronic-exporter/commit/1b69ed1d8fa515b6c060e5a6e67b1532f33916fd))
* **go:** update prometheus group ([#47](https://github.com/woodleighschool/selectronic-exporter/issues/47)) ([9d536f5](https://github.com/woodleighschool/selectronic-exporter/commit/9d536f55309ffec21f4dde29f34d5913dd971352))


### Bug Fixes

* **build:** unify Go toolchain and license tool versions ([8b33b64](https://github.com/woodleighschool/selectronic-exporter/commit/8b33b64ca6da6396dce99254573f35a7191f0e42))
* **container:** update image golang (1.27.0 → 1.27.1) ([#34](https://github.com/woodleighschool/selectronic-exporter/issues/34)) ([db25355](https://github.com/woodleighschool/selectronic-exporter/commit/db2535568704baf0db746d9250d9678a2a0ba557))
* **go:** update prometheus group ([#60](https://github.com/woodleighschool/selectronic-exporter/issues/60)) ([cdef3ba](https://github.com/woodleighschool/selectronic-exporter/commit/cdef3ba33c3805d886194a2f2be8063c27c422bf))
* **go:** update prometheus group ([#64](https://github.com/woodleighschool/selectronic-exporter/issues/64)) ([3176602](https://github.com/woodleighschool/selectronic-exporter/commit/3176602e1eded4f600c3757886add443f4d0b7b4))

## [0.1.6](https://github.com/woodleighschool/selectronic-exporter/compare/v0.1.5...v0.1.6) (2026-08-27)


### Features

* **go:** update prometheus group ([#28](https://github.com/woodleighschool/selectronic-exporter/issues/28)) ([15bb733](https://github.com/woodleighschool/selectronic-exporter/commit/15bb7338cc7acb0bbae384060ad8c3f8dd0f4dd1))


### Code Refactoring

* adopt exporter toolkit bootstrap ([2d52c58](https://github.com/woodleighschool/selectronic-exporter/commit/2d52c583e09fdff38ff0f24086ecb594f463c76b))


### Documentation

* align repository agent guidance ([7764391](https://github.com/woodleighschool/selectronic-exporter/commit/7764391c26ad18c7257d209231b26facd47cfbf8))
* clarify usage and releases ([c0a42a2](https://github.com/woodleighschool/selectronic-exporter/commit/c0a42a26017506dcbf447b468c2ca433f6c9a761))


### Continuous Integration

* **github-action:** update action docker/github-builder (v1.16.0 → v1.17.0) ([#26](https://github.com/woodleighschool/selectronic-exporter/issues/26)) ([61ae618](https://github.com/woodleighschool/selectronic-exporter/commit/61ae618ba283dcb06cce93d1bdec3b2ade06f347))


### Miscellaneous Chores

* align ignore rules ([6b7e790](https://github.com/woodleighschool/selectronic-exporter/commit/6b7e790a775fde1daa198f51140c1070616119d1))
* align repository conventions ([53ad6bd](https://github.com/woodleighschool/selectronic-exporter/commit/53ad6bdec58b952933ce30fd2f3723e0ab11a69a))
* **mise:** update tool oxfmt (0.64.0 → 0.65.0) ([#27](https://github.com/woodleighschool/selectronic-exporter/issues/27)) ([8cca30d](https://github.com/woodleighschool/selectronic-exporter/commit/8cca30d0150d755b112d8983ed33ca94424e078f))
* **release-please:** sync configuration ([73f843b](https://github.com/woodleighschool/selectronic-exporter/commit/73f843b345d48a6add3a2a9cd07e92a508ba8cbc))

## [0.1.5](https://github.com/woodleighschool/selectronic-exporter/compare/v0.1.4...v0.1.5) (2026-08-21)


### Features

* **container:** update image golang (1.26.6 → 1.27.0) ([#19](https://github.com/woodleighschool/selectronic-exporter/issues/19)) ([a4e8baa](https://github.com/woodleighschool/selectronic-exporter/commit/a4e8baabb94dcbd9573c93fc422f60d8267a4a21))


### Bug Fixes

* **deps:** update indirect dependencies ([b6d37a7](https://github.com/woodleighschool/selectronic-exporter/commit/b6d37a7321e82b3a32dda31df6a8254dedc2b05e))
* **renovate:** wait for complete toolchain groups ([0d01ff9](https://github.com/woodleighschool/selectronic-exporter/commit/0d01ff95ed5b5ef4f26faebe92b4725af63fcd74))
* **tooling:** group toolchain updates ([197ab70](https://github.com/woodleighschool/selectronic-exporter/commit/197ab709b64c44b5f682f6f90fdfbfd4154287fe))

## [0.1.4](https://github.com/woodleighschool/selectronic-exporter/compare/v0.1.3...v0.1.4) (2026-08-04)


### Features

* **deps:** update prometheus group ([#15](https://github.com/woodleighschool/selectronic-exporter/issues/15)) ([134912c](https://github.com/woodleighschool/selectronic-exporter/commit/134912c57a0a9bb424a2fa8ad863969a7c282996))


### Bug Fixes

* **ci:** disable automatic mise installs ([9b3d7f7](https://github.com/woodleighschool/selectronic-exporter/commit/9b3d7f7d0826ff1a9f134d43b27d5e814e967017))
* **deps:** update module github.com/prometheus/common (v0.70.0 → v0.70.1) ([#8](https://github.com/woodleighschool/selectronic-exporter/issues/8)) ([c0e38fc](https://github.com/woodleighschool/selectronic-exporter/commit/c0e38fc88e74a1e3fdbda267bcb39ee92a79af45))
* **deps:** update module go.yaml.in/yaml/v3 (v3.0.4 → v3.0.5) ([#9](https://github.com/woodleighschool/selectronic-exporter/issues/9)) ([626dab5](https://github.com/woodleighschool/selectronic-exporter/commit/626dab5fdd47c864b45d267bdbe8152d088cd01e))
* resolve Go lint findings ([30a34df](https://github.com/woodleighschool/selectronic-exporter/commit/30a34df59f0128def1bf16d04859dedba411fb3a))


### Code Refactoring

* apply Go lint fixes ([3c55f3e](https://github.com/woodleighschool/selectronic-exporter/commit/3c55f3eaa5a419f7e873b5437f84773863cd3c4f))

## [0.1.3](https://github.com/woodleighschool/selectronic-exporter/compare/v0.1.2...v0.1.3) (2026-07-28)


### Features

* **deps:** update module github.com/prometheus/common (v0.69.0 → v0.70.0) ([#2](https://github.com/woodleighschool/selectronic-exporter/issues/2)) ([26360d4](https://github.com/woodleighschool/selectronic-exporter/commit/26360d45507c86209476800bf5969b62a6fed3c9))
* **deps:** update module github.com/prometheus/exporter-toolkit (v0.16.0 → v0.17.1) ([#3](https://github.com/woodleighschool/selectronic-exporter/issues/3)) ([a4e4f7c](https://github.com/woodleighschool/selectronic-exporter/commit/a4e4f7c978297a8af989b84791b137d4e0d94e2a))


### Bug Fixes

* **ci:** align repository tooling ([0745bf2](https://github.com/woodleighschool/selectronic-exporter/commit/0745bf270026321de574f57ef56ddeb93a230f7f))

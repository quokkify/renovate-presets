# Changelog

## [0.8.0](https://github.com/quokkify/renovate-presets/compare/v0.7.0...v0.8.0) (2026-12-15)

<!-- project-toolkit:release-notes v2 source=2555c659715c50164875b7ebcf76d58886610eae -->
**At a glance:** 1 new · 6 internal

### ✨ New

- **grouping:** offer Spring Boot patches next to a pending minor — With `grouping/coupled-stacks`, a Spring Boot patch release (for example 4.1.3) now opens in its own `patch-spring-boot` branch next to a pending minor. Before, only the newest minor was offered, so the patch and the Jackson and Netty fixes its BOM carries were held back. ([#85](https://github.com/quokkify/renovate-presets/pull/85))

<details><summary>Internal changes (6 PRs)</summary>

**Maintenance**

- **release:** switch to the dev → main release flow ([#92](https://github.com/quokkify/renovate-presets/pull/92))
- **template:** update shared project template ([#87](https://github.com/quokkify/renovate-presets/pull/87), [#89](https://github.com/quokkify/renovate-presets/pull/89)–[#91](https://github.com/quokkify/renovate-presets/pull/91))
- **workflows:** run the CI workflow on pushes to dev as well as main ([#88](https://github.com/quokkify/renovate-presets/pull/88))

</details>

## [0.7.0](https://github.com/quokkify/renovate-presets/compare/v0.6.0...v0.7.0) (2026-12-08)

<!-- project-toolkit:release-notes v2 -->
**At a glance:** ⚠️ 1 breaking · 1 internal

### ⚠️ Breaking changes

> [!WARNING]
> **presets:** merge dependency updates automatically after a wait — Non-major dependency updates now merge by themselves: after 3 days, or after 7 days under `hardening/supply-chain` for updates that run in CI or the build. Own packages merge with no wait. Major updates still need approval on the Dependency Dashboard. ([#83](https://github.com/quokkify/renovate-presets/pull/83))
>
> 1. To keep the previous behaviour in a repository, pin the presets to `#v0.6.0` in `extends`, or set `"automerge": false` in that repository's own Renovate config.
> 2. In every repository that should merge updates by itself, require at least one status check on the default branch and allow auto-merge in the repository settings; without a required check an update merges as soon as it is opened.

<details><summary>Internal changes (1 PR)</summary>

**Maintenance**

- **template:** update shared project template ([#82](https://github.com/quokkify/renovate-presets/pull/82))

</details>

## [0.6.0](https://github.com/quokkify/renovate-presets/compare/v0.5.0...v0.6.0) (2026-11-21)

<!-- project-toolkit:release-notes v2 -->
**At a glance:** 1 new · 2 internal

### ✨ New

- **presets:** add opt-in supply-chain hardening and stack grouping — New opt-in presets: `hardening/supply-chain` stops automerge for CI, image, build-plugin, tool-pin and lock-file updates and opens security fixes at once; `grouping/coupled-stacks` moves ReportPortal images and the Django stack in one branch. Add them last in `extends`. ([#79](https://github.com/quokkify/renovate-presets/pull/79))
  ```json
  {
    "extends": [
      "github>quokkify/renovate-presets//presets/python/default",
      "github>quokkify/renovate-presets//presets/docker/default",
      "github>quokkify/renovate-presets//presets/hardening/supply-chain",
      "github>quokkify/renovate-presets//presets/grouping/coupled-stacks"
    ]
  }
  ```

<details><summary>Internal changes (2 PRs)</summary>

**Maintenance**

- **template:** update shared project template ([#77](https://github.com/quokkify/renovate-presets/pull/77), [#78](https://github.com/quokkify/renovate-presets/pull/78))

</details>

## [0.5.0](https://github.com/quokkify/renovate-presets/compare/v0.4.0...v0.5.0) (2026-11-07)

<!-- project-toolkit:release-notes v2 -->
**At a glance:** 3 new · 19 internal

### ✨ New

- add opt-in q4j grouping preset ([#74](https://github.com/quokkify/renovate-presets/pull/74))
- **base:** cover the ci-kit labels workflow ([#63](https://github.com/quokkify/renovate-presets/pull/63))
- **base:** stop Renovate from updating the ci-kit PR contract workflow — Renovate no longer opens update PRs for `.github/workflows/pr-contract.yml`. It is a new ci-kit core workflow, and copier keeps its action pins current, as with the other template-owned workflows. ([#75](https://github.com/quokkify/renovate-presets/pull/75))

<details><summary>Internal changes (19 PRs)</summary>

**Maintenance**

- **ci-kit:** hand off base, security, release, allure, renovate to modules ([#68](https://github.com/quokkify/renovate-presets/pull/68))
- **ci-kit:** hand off validate to core module ([#57](https://github.com/quokkify/renovate-presets/pull/57))
- **template:** update shared project template (17 PRs, [#53](https://github.com/quokkify/renovate-presets/pull/53)–[#73](https://github.com/quokkify/renovate-presets/pull/73))

</details>

## [0.4.0](https://github.com/quokkify/renovate-presets/compare/v0.3.0...v0.4.0) (2026-10-08)


### ✨ Features

* **base:** scope custom regex deps commits by dependency name ([#51](https://github.com/quokkify/renovate-presets/issues/51)) ([89f579e](https://github.com/quokkify/renovate-presets/commit/89f579ec80da3d2c07d50721b04e1b111e3486c3))

## [0.3.0](https://github.com/quokkify/renovate-presets/compare/v0.2.1...v0.3.0) (2026-10-08)


### ✨ Features

* **base:** use deps(&lt;ecosystem&gt;) semantic commit titles ([#48](https://github.com/quokkify/renovate-presets/issues/48)) ([341a655](https://github.com/quokkify/renovate-presets/commit/341a65505517eacb1bea9578eab3c0fa02ca9ad5))


### 🐛 Bug Fixes

* **base:** scope deps commits by manager only ([#50](https://github.com/quokkify/renovate-presets/issues/50)) ([6a97d22](https://github.com/quokkify/renovate-presets/commit/6a97d22c563be8e3c48d4a19446ef85bd93643ec))

## [0.2.1](https://github.com/quokkify/renovate-presets/compare/v0.2.0...v0.2.1) (2026-10-03)


### 🐛 Bug Fixes

* **renovate:** preserve manual major update policy ([#40](https://github.com/quokkify/renovate-presets/issues/40)) ([f6cafa6](https://github.com/quokkify/renovate-presets/commit/f6cafa6e64e3db0af492c61ea49a0b6df694fd1a))

## [0.2.0](https://github.com/quokkify/renovate-presets/compare/v0.1.0...v0.2.0) (2026-09-29)


### ✨ Features

* **base:** own project-toolkit template workflow versions ([#18](https://github.com/quokkify/renovate-presets/issues/18)) ([c04d637](https://github.com/quokkify/renovate-presets/commit/c04d6377f4ffa8a6b59c6b19f25a61b1f6528243))
* bootstrap shared Renovate preset repository ([17eaada](https://github.com/quokkify/renovate-presets/commit/17eaadaa56e14de950526096d0eb3e760e314d2b))
* **presets:** add python and npm composable presets ([f5c3044](https://github.com/quokkify/renovate-presets/commit/f5c304452c4cd909df141501c74f0f35f4b89e81))


### 🐛 Bug Fixes

* **base:** apply Traefik changelog workaround ([eb95942](https://github.com/quokkify/renovate-presets/commit/eb95942fb7a58fbb2a2b9b079f98eb17d281718b))
* **base:** disable Renovate Copier updates ([#7](https://github.com/quokkify/renovate-presets/issues/7)) ([0f7470b](https://github.com/quokkify/renovate-presets/commit/0f7470b22d96b3877e48b8a273d233acbd9ced90))
* **ci:** align Copier template baseline ([#5](https://github.com/quokkify/renovate-presets/issues/5)) ([37d0374](https://github.com/quokkify/renovate-presets/commit/37d03749fa5b7b7ad83600575f5ea0462c2eb6e4))
* **docker:** disable Traefik changelog fetch ([8e9e880](https://github.com/quokkify/renovate-presets/commit/8e9e880107d7a9ceb1fd62cbd7f1eaa5df40eff6))
* **github-actions:** update actions individually ([#13](https://github.com/quokkify/renovate-presets/issues/13)) ([fde5471](https://github.com/quokkify/renovate-presets/commit/fde547156a4363a05f9f07d8d7e367182001df4e))
* **presets:** make */default presets composable ([2595c15](https://github.com/quokkify/renovate-presets/commit/2595c152a77447eb9078b575939cde90473ec3db))
* **renovate:** migrate internal preset references ([#33](https://github.com/quokkify/renovate-presets/issues/33)) ([bea3e08](https://github.com/quokkify/renovate-presets/commit/bea3e087e9f0d0ea58b81780d9a4a63db8114408))
* **template:** resolve Copier release workflow conflict ([#9](https://github.com/quokkify/renovate-presets/issues/9)) ([75cec8d](https://github.com/quokkify/renovate-presets/commit/75cec8d7b743554735fd377e7ec91e09903d8a8d))
* **template:** update project-toolkit to v2.12.1 ([#11](https://github.com/quokkify/renovate-presets/issues/11)) ([bcd506e](https://github.com/quokkify/renovate-presets/commit/bcd506e0a81ebd1e4515744b5b42ba861e77a097))


### 📚 Documentation

* update repository references ([1342057](https://github.com/quokkify/renovate-presets/commit/1342057b8e37f13654c6b02bc7fd5a56ee9f42e8))

## [1.1.1](https://github.com/quokkify/renovate-presets/compare/v1.1.0...v1.1.1) (2026-09-24)


### Bug Fixes

* **renovate:** migrate internal preset references ([#33](https://github.com/quokkify/renovate-presets/issues/33)) ([bea3e08](https://github.com/quokkify/renovate-presets/commit/bea3e087e9f0d0ea58b81780d9a4a63db8114408))

## [1.1.0](https://github.com/quokkify/renovate-presets/compare/v1.0.3...v1.1.0) (2026-09-10)


### Features

* **base:** own project-toolkit template workflow versions ([#18](https://github.com/quokkify/renovate-presets/issues/18)) ([c04d637](https://github.com/quokkify/renovate-presets/commit/c04d6377f4ffa8a6b59c6b19f25a61b1f6528243))

## [1.0.3](https://github.com/quokkify/renovate-presets/compare/v1.0.2...v1.0.3) (2026-08-14)


### Bug Fixes

* **github-actions:** update actions individually ([#13](https://github.com/quokkify/renovate-presets/issues/13)) ([fde5471](https://github.com/quokkify/renovate-presets/commit/fde547156a4363a05f9f07d8d7e367182001df4e))
* **template:** update project-toolkit to v2.12.1 ([#11](https://github.com/quokkify/renovate-presets/issues/11)) ([bcd506e](https://github.com/quokkify/renovate-presets/commit/bcd506e0a81ebd1e4515744b5b42ba861e77a097))

## [1.0.2](https://github.com/quokkify/renovate-presets/compare/v1.0.1...v1.0.2) (2026-08-13)


### Bug Fixes

* **template:** resolve Copier release workflow conflict ([#9](https://github.com/quokkify/renovate-presets/issues/9)) ([75cec8d](https://github.com/quokkify/renovate-presets/commit/75cec8d7b743554735fd377e7ec91e09903d8a8d))

## [1.0.1](https://github.com/quokkify/renovate-presets/compare/v1.0.0...v1.0.1) (2026-08-06)


### Bug Fixes

* **base:** disable Renovate Copier updates ([#7](https://github.com/quokkify/renovate-presets/issues/7)) ([0f7470b](https://github.com/quokkify/renovate-presets/commit/0f7470b22d96b3877e48b8a273d233acbd9ced90))
* **ci:** align Copier template baseline ([#5](https://github.com/quokkify/renovate-presets/issues/5)) ([37d0374](https://github.com/quokkify/renovate-presets/commit/37d03749fa5b7b7ad83600575f5ea0462c2eb6e4))

## 1.0.0 (2026-08-01)


### Features

* bootstrap shared Renovate preset repository ([17eaada](https://github.com/quokkify/renovate-presets/commit/17eaadaa56e14de950526096d0eb3e760e314d2b))
* **presets:** add python and npm composable presets ([f5c3044](https://github.com/quokkify/renovate-presets/commit/f5c304452c4cd909df141501c74f0f35f4b89e81))


### Bug Fixes

* **base:** apply Traefik changelog workaround ([eb95942](https://github.com/quokkify/renovate-presets/commit/eb95942fb7a58fbb2a2b9b079f98eb17d281718b))
* **docker:** disable Traefik changelog fetch ([8e9e880](https://github.com/quokkify/renovate-presets/commit/8e9e880107d7a9ceb1fd62cbd7f1eaa5df40eff6))
* **presets:** make */default presets composable ([2595c15](https://github.com/quokkify/renovate-presets/commit/2595c152a77447eb9078b575939cde90473ec3db))

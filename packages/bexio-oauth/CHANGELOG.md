# Changelog

## [0.4.4](https://github.com/SoulcodeAgency/bexio-oauth/compare/v0.4.3...v0.4.4) (2026-12-21)


### Bug Fixes

* **deps:** bump the production-dependencies group across 1 directory with 4 updates ([#53](https://github.com/SoulcodeAgency/bexio-oauth/issues/53)) ([d6e8f04](https://github.com/SoulcodeAgency/bexio-oauth/commit/d6e8f0469cff051b24e9692a525cc139ede1a51e))

## [0.4.3](https://github.com/SoulcodeAgency/bexio-oauth/compare/v0.4.2...v0.4.3) (2026-12-07)


### Bug Fixes

* **deps:** bump the production-dependencies group across 1 directory with 4 updates ([#43](https://github.com/SoulcodeAgency/bexio-oauth/issues/43)) ([265976a](https://github.com/SoulcodeAgency/bexio-oauth/commit/265976a13937eaf89f7e2d56f99625ed741e74cf))

## [0.4.2](https://github.com/SoulcodeAgency/bexio-oauth/compare/v0.4.1...v0.4.2) (2026-11-30)


### Bug Fixes

* **deps:** bump the production-dependencies group across 1 directory with 2 updates ([#38](https://github.com/SoulcodeAgency/bexio-oauth/issues/38)) ([dd10efa](https://github.com/SoulcodeAgency/bexio-oauth/commit/dd10efa49c45a43a4d6ad6b8d393735d8146b5f0))

## [0.4.1](https://github.com/SoulcodeAgency/bexio-oauth/compare/v0.4.0...v0.4.1) (2026-11-23)


### Bug Fixes

* **deps:** bump the production-dependencies group with 4 updates ([#34](https://github.com/SoulcodeAgency/bexio-oauth/issues/34)) ([976fa1e](https://github.com/SoulcodeAgency/bexio-oauth/commit/976fa1ed2299f0dc5952021f2f36c787b9a92eb8))

## [0.4.0](https://github.com/SoulcodeAgency/bexio-oauth/compare/v0.3.2...v0.4.0) (2026-11-17)


### ⚠ BREAKING CHANGES

* **store:** the tables move from `public` to `bexio_oauth`, and the SQL now creates roles. `migrations()` takes `{ schema, storeRole, tokenRole }`. Connect the store as `bexio_store`, after setting its password out of band.

### Features

* **store:** least-privilege Postgres schema and roles ([#26](https://github.com/SoulcodeAgency/bexio-oauth/issues/26)) ([a9265c4](https://github.com/SoulcodeAgency/bexio-oauth/commit/a9265c4d09e5af7753c14377db96770b769c3353)), closes [#21](https://github.com/SoulcodeAgency/bexio-oauth/issues/21)

## [0.3.2](https://github.com/SoulcodeAgency/bexio-oauth/compare/v0.3.1...v0.3.2) (2026-11-16)


### Bug Fixes

* **deps:** bump the production-dependencies group across 1 directory with 5 updates ([#28](https://github.com/SoulcodeAgency/bexio-oauth/issues/28)) ([6535f5e](https://github.com/SoulcodeAgency/bexio-oauth/commit/6535f5edc52a918e052c621f870b1a8aebb7e41e))

## [0.3.1](https://github.com/SoulcodeAgency/bexio-oauth/compare/v0.3.0...v0.3.1) (2026-11-02)


### Bug Fixes

* **deps:** bump the production-dependencies group with 2 updates ([#23](https://github.com/SoulcodeAgency/bexio-oauth/issues/23)) ([8bce755](https://github.com/SoulcodeAgency/bexio-oauth/commit/8bce755733167aa6a72a1be0a969fb762a5837a6))

## [0.3.0](https://github.com/SoulcodeAgency/bexio-oauth/compare/v0.2.0...v0.3.0) (2026-10-26)


### ⚠ BREAKING CHANGES

* schema replaced; recreate the table from `npx @soulcode/bexio-oauth sql`.

### Features

* share one Bexio token chain across owners ([#17](https://github.com/SoulcodeAgency/bexio-oauth/issues/17)) ([1e95d97](https://github.com/SoulcodeAgency/bexio-oauth/commit/1e95d9768f4a7f7fb437e5b669ec793c2ab761c0))

## [0.2.0](https://github.com/SoulcodeAgency/bexio-oauth/compare/v0.1.0...v0.2.0) (2026-10-25)


### ⚠ BREAKING CHANGES

* start() no longer takes a Request: start({ ownerId, returnTo }). refreshIdle() gains timeBudget and reports remaining; its default limit drops from 500 to 100. Both example apps and docs follow.

### Features

* harden the OAuth client and split it into modules (code audit) ([#14](https://github.com/SoulcodeAgency/bexio-oauth/issues/14)) ([41e7595](https://github.com/SoulcodeAgency/bexio-oauth/commit/41e7595c0b5cd80dc7652b1e953aee5d9ef1298b))

## 0.1.0 (2026-10-25)


### Features

* add bexio-oauth token custody library v0.1 ([#4](https://github.com/SoulcodeAgency/bexio-oauth/issues/4)) ([02e615c](https://github.com/SoulcodeAgency/bexio-oauth/commit/02e615c25666be9238c7535d2ad844dd0000be87)), closes [#3](https://github.com/SoulcodeAgency/bexio-oauth/issues/3)

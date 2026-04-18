# dynamodb-toolkit (v3)

[![NPM version][npm-img]][npm-url]

[npm-img]: https://img.shields.io/npm/v/dynamodb-toolkit.svg
[npm-url]: https://npmjs.org/package/dynamodb-toolkit

Opinionated zero-runtime-dependency micro-library for AWS DynamoDB. Built on the AWS JS SDK v3 (`@aws-sdk/client-dynamodb` + `@aws-sdk/lib-dynamodb`). ESM-only, hand-written `.d.ts` sidecars, no build step.

> **v2 documentation lives at the [`v2.3-docs` git tag](https://github.com/uhop/dynamodb-toolkit/tree/v2.3-docs) of this wiki repo.** v2 source remains available on npm as `dynamodb-toolkit@2.3.0`.

## Start here

- [Getting started](Getting-started)
- [Concepts](Concepts) — vocabulary + the additive-params-mutation model every builder uses
- [Migration: v2 to v3](Migration%3A-v2-to-v3)
- [SDK v2 to v3 cheat sheet](SDK-v2-to-v3-cheat-sheet)

## Adapter

- [Adapter](Adapter) — overview
- [Adapter: Constructor options](Adapter%3A-Constructor-options)
- [Adapter: CRUD methods](Adapter%3A-CRUD-methods)
- [Adapter: Mass methods](Adapter%3A-Mass-methods)
- [Adapter: Batch builders](Adapter%3A-Batch-builders)
- [Adapter: Hooks](Adapter%3A-Hooks)
- [Adapter: Raw marker](Adapter%3A-Raw-marker)
- [Adapter: Indirect indices](Adapter%3A-Indirect-indices)
- [Adapter: Transaction auto-upgrade](Adapter%3A-Transaction-auto-upgrade)

## Expression builders (`dynamodb-toolkit/expressions`)

- [Expressions: Update builder](Expressions%3A-Update-builder) — `buildUpdate`, patch + array ops
- [Expressions: Filter builder](Expressions%3A-Filter-builder) — `buildFilter`, `buildFilterByExample`
- [Expressions: Condition builder](Expressions%3A-Condition-builder) — `buildCondition`
- [Expressions: Projection builder](Expressions%3A-Projection-builder) — `addProjection`

## Batch / transactions / mass / paths

- [Batch and transactions](Batch-and-transactions) — `applyBatch`, `applyTransaction`, `getBatch`, `getTransaction`
- [Mass operations](Mass-operations) — `paginateList`, `iterateList`, `read*`, `write*`, `delete*`, `copy*`, `move*`
- [Paths](Paths) — `getPath`, `setPath`, `applyPatch`, `subsetObject`, `normalizeFields`

## REST surface

- [REST core](REST-core) — parsers, builders, policy (framework-agnostic)
- [HTTP handler](HTTP-handler) — `node:http` (req, res) handler with the standard route pack

# dynamodb-toolkit

[![CI][ci-img]][ci-url] [![NPM version][npm-img]][npm-url]

[ci-img]: https://github.com/uhop/dynamodb-toolkit/actions/workflows/tests.yml/badge.svg
[ci-url]: https://github.com/uhop/dynamodb-toolkit/actions/workflows/tests.yml
[npm-img]: https://img.shields.io/npm/v/dynamodb-toolkit.svg
[npm-url]: https://npmjs.org/package/dynamodb-toolkit

Opinionated zero-runtime-dependency micro-library for AWS DynamoDB. Built on the AWS JS SDK v3 (`@aws-sdk/client-dynamodb` + `@aws-sdk/lib-dynamodb`). ESM-only, hand-written `.d.ts` sidecars, no build step. Tested on Node, Deno, and Bun — usable from TypeScript and CommonJS consumers alike.

> **v2 documentation lives at the [`v2.3-docs` git tag](https://github.com/uhop/dynamodb-toolkit/tree/v2.3-docs) of this wiki repo.** v2 source remains available on npm as `dynamodb-toolkit@2.3.0`.

## "Toolkit", not "framework"

The pieces are independent. You don't need to adopt the `Adapter` to use the expression builders, and you don't need the builders to use the batch chunkers. Every layer has a public surface and is consumable on its own:

- Use `buildUpdate` / `buildCondition` to prep a `params` object, then send it with the raw SDK `UpdateCommand` — no Adapter in sight.
- Hand-build your own `params` and pass them to `applyBatch` / `applyTransaction` for chunking, `UnprocessedItems` retry, and exponential backoff.
- Use the `Adapter` for CRUD + hooks but swap in your own `@aws-sdk/lib-dynamodb` Command invocation anywhere you want raw control.
- Take the REST handler or leave it — the Adapter works standalone.

Two concrete payoffs: **migration** (adopt one piece at a time starting from raw-SDK code) and **debugging** (peel layers back one at a time when something looks off). The boundary between caller code and toolkit machinery stays explicit.

# Search

&#128269; **[Search this wiki](https://uhop.github.io/wiki-search/app/?wiki=uhop/dynamodb-toolkit)** &mdash; ranked, deep-linked search via [wiki-search](https://github.com/uhop/wiki-search); [install the bookmarklet](https://uhop.github.io/wiki-search/) to search in place. Fallback: [GitHub wiki search](https://github.com/search?q=repo%3Auhop%2Fdynamodb-toolkit&type=wikis).

# Documentation

**Start here**

- [Getting started](Getting-started)
- [Concepts](Concepts) — vocabulary + the additive-params-mutation model every builder uses
- [Key and field design](Key-and-field-design) — how to choose partition / sort keys, when to reach for LSI vs GSI, and which technical fields actually earn their bytes
- [Compatibility](Compatibility) — TypeScript, CommonJS, and Node / Deno / Bun runtime support
- [Migration: v2 to v3](Migration：-v2-to-v3)
- [SDK v2 to v3 cheat sheet](SDK-v2-to-v3-cheat-sheet)

**Guides**

Design-level pages — longer-form than a recipe, broader than a reference. Read them when you're deciding _how to shape_ the table, the keys, or the API, not looking up a method.

- [Hierarchical data walkthrough](Hierarchical-data-walkthrough) — a three-table SQL schema packed into one DynamoDB table with structured keys, start to finish: declaration, writes, subtree reads, tier listing, cascades, and the REST mirror.
- [Key expression patterns](Key-expression-patterns) — a catalogue of key shapes that turn filter problems into index seeks: sparse-by-absence, status+timestamp compounds, multi-tenant prefixes, adjacency lists, write-sharded time series.
- [Multi-type tables](Multi-type-tables) — several entity types in one table: key-presence (depth) vs discriminator vs auto-stamped `typeField`, the `typeOf` priority chain, and when _not_ to share a table.
- [Pagination](Pagination) — offset/limit vs cursor, what each costs in RCUs, filtered-page semantics, and both modes on the wire (`?offset`, `?cursor`, `?format=jsonl`).
- [Mass operation semantics](Mass-operation-semantics) — the contract behind bulk writes: per-item atomicity, the result buckets, idempotent-phase resume, and the queue-worker loop (in process and over HTTP).
- [URL schema design](URL-schema-design) — three canonical URL schemes over the same Adapter: the shipped flat route pack, delimiter-in-key, and hierarchical paths with meta-markers.

**Adapter**

- [Adapter](Adapter) — overview
- [Adapter: Constructor options](Adapter：-Constructor-options)
- [Adapter: CRUD methods](Adapter：-CRUD-methods)
- [Adapter: Mass methods](Adapter：-Mass-methods)
- [Adapter: Batch builders](Adapter：-Batch-builders)
- [Adapter: Hooks](Adapter：-Hooks)
- [Adapter: Raw marker](Adapter：-Raw-marker)
- [Adapter: Indirect indices](Adapter：-Indirect-indices)
- [Adapter: Transaction auto-upgrade](Adapter：-Transaction-auto-upgrade)

**Expression builders** (`dynamodb-toolkit/expressions`)

- [Expressions: Update builder](Expressions：-Update-builder) — `buildUpdate`, patch + array ops
- [Expressions: Filter builder](Expressions：-Filter-builder) — `buildSearch`, `buildFilterByExample`
- [Expressions: Condition builder](Expressions：-Condition-builder) — `buildCondition`
- [Expressions: Projection builder](Expressions：-Projection-builder) — `addProjection`

**Batch / transactions / mass / paths**

- [Batch and transactions](Batch-and-transactions) — `applyBatch`, `applyTransaction`, `getBatch`, `getTransaction`
- [Mass operations](Mass-operations) — `paginateList`, `iterateList`, `read*`, `write*`, `delete*`, `copy*`, `move*`
- [Paths](Paths) — `getPath`, `setPath`, `applyPatch`, `subsetObject`, `normalizeFields`

**REST surface**

- [REST core](REST-core) — parsers, builders, policy (framework-agnostic)
- [HTTP handler](HTTP-handler) — `node:http` (req, res) handler with the standard route pack

**Framework adapters**

Framework-specific bindings ship in the box as subpath exports &mdash; thin ports over one shared engine, with the same wire contract as the bundled [HTTP handler](HTTP-handler). The former standalone `dynamodb-toolkit-{koa,express,fetch,lambda}` packages are superseded by these subpaths.

- [Framework adapters](Framework-adapters) &mdash; the shared surface: routes, options, composite keys from the URL, per-tenant filtering.
- [Express adapter](Express-adapter) &mdash; `dynamodb-toolkit/express`: Express 4.x / 5.x middleware / Router.
- [Koa adapter](Koa-adapter) &mdash; `dynamodb-toolkit/koa`: Koa 2.x / 3.x middleware.
- [Fetch adapter](Fetch-adapter) &mdash; `dynamodb-toolkit/fetch`: `(Request) => Promise<Response>` for Cloudflare Workers, Deno Deploy, Bun.serve, Hono, and Node's native fetch server.
- [Lambda adapter](Lambda-adapter) &mdash; `dynamodb-toolkit/lambda`: API Gateway REST + HTTP, Function URL, and ALB; `dynamodb-toolkit/lambda/local.js` ships local-debug bridges for running the handler on real HTTP.
- [Plain Express routes](Plain-Express-routes) &mdash; skip the adapters entirely: three hand-written routes calling the toolkit directly.

**Recipes**

Pattern-first pages for common DynamoDB problems that feel trivial in SQL but need non-obvious index shapes here. See [Recipes](Recipes) for the full grouped index (by problem domain).

- [Recipe: List records of a tier](Recipe：-List-records-of-a-tier) — "all states globally" via a single sparse GSI on the auto-populated `typeField`. Simplest cross-partition tier listing.
- [Recipe: Per-tier sparse GSI markers](Recipe：-Per-tier-sparse-GSI-markers) — one GSI per tier with per-tier marker attributes. Finer control over projection + writes; sharded-marker variant for leaf-tier scale.
- [Recipe: List a tier by an attribute only it carries](Recipe：-List-a-tier-by-an-attribute-only-it-carries) — a GSI keyed on an attribute one tier alone carries. No marker, no hook, no backfill.
- [Recipe: List records of a tier within a partition](Recipe：-List-records-of-a-tier-within-a-partition) — sparse LSI. Cheaper than a GSI when the listing is always within a known partition.
- [Recipe: Reservation with auto-release](Recipe：-Reservation-with-auto-release) — short-lived holds (rental car, meeting room, flash-sale item) that release automatically if the caller goes silent. Composes `versionField` (optimistic concurrency) + `createdAtField` + `asOf` (scope-freeze) + `deleteListByParams` (resumable sweep).
- [Recipe: Find a row by an alternate key](Recipe：-Find-a-row-by-an-alternate-key) — a user by email on a table keyed by `id`: a GSI read with `getByIndex`, or a uniqueness record written in the same transaction when the field must be unique.
- [Recipe: Keys-only GSI with runtime projection](Recipe：-Keys-only-GSI-with-runtime-projection) — declare a GSI with `projection: 'keys-only'` + `indirect: true`; reads Query the GSI for keys, then `BatchGetItem` the base table with the caller's per-call `fields`. Cheap GSI storage, rich runtime projections.
- [Recipe: Cascade subtree operations](Recipe：-Cascade-subtree-operations) — `deleteAllUnder` / `cloneAllUnder[By]` / `moveAllUnder[By]` against composite `keyFields` with `relationships: {structural: true}`. Resumable leaf-first / root-first pagination, constructive-before-destructive moves, `MassOpResult` partial-failure surfacing.
- [Recipe: Querying subtrees with `buildKey`](Recipe：-Querying-subtrees-with-buildKey) — hierarchical subtree queries via `adapter.buildKey(values, options)`. Three shapes: descendants (default, the row itself excluded), self + descendants (`{self: true}`), narrow-prefix (`{partial: 'Dal'}`). Plus the `getListUnder` sugar and composition with mass ops.
- [Recipe: Filter URL grammar](Recipe：-Filter-URL-grammar) &mdash; the `?<op>-<field>=<value>` query grammar: op table, multi-value forms, `filterable` allowlist, key-condition auto-promotion.
- [Recipe: Text search](Recipe：-Text-search) &mdash; case-insensitive substring search via `searchable` + `-search-`; when to graduate to an external index.
- [Recipe: Provisioning workflow](Recipe：-Provisioning-workflow) &mdash; `planTable` / `ensureTable` / `verifyTable` and the bundled CLI: plan-preview, apply, drift check.
- [Recipe: Resumable mass operations](Recipe：-Resumable-mass-operations) &mdash; `{maxItems, resumeToken}` cursors across mass ops; `MassOpResult` buckets and partial-failure handling.

**History**

- [Release notes](Release-notes) — what shipped in each version

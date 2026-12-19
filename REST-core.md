# REST core

`dynamodb-toolkit/rest-core` is the framework-agnostic REST layer. Pure parsers, pure builders, a default policy with overrides. No `node:http`, no `koa`, no `express` — those live in the [HTTP handler](HTTP-handler) sub-export and external framework adapter packages.

> **See also (AWS JS SDK v3):** [Common error shapes](https://docs.aws.amazon.com/AWSJavaScriptSDK/v3/latest/util-aws-sdk/) · [`$metadata` on SDK errors](https://docs.aws.amazon.com/AWSJavaScriptSDK/v3/latest/feature-general-errors/). Vocabulary: [Concepts](Concepts).

```js
import {
  parseFields, parseSort, parseFilter, parseSearch, parsePatch, parseNames, parsePaging, parseFlag,
  parseCursor, parseMassOptions,
  buildEnvelope, buildMassResult, buildErrorBody, paginationLinks,
  defaultPolicy, mapErrorStatus, mergePolicy
} from 'dynamodb-toolkit/rest-core';
```

## Parsers

| Parser                         | Input                                                  | Output                                                              |
| ------------------------------ | ------------------------------------------------------ | ------------------------------------------------------------------- |
| `parseFields(input, options?)` | `'name,climate'` or `['name','climate']`               | `string[] \| null`                                                  |
| `parseSort(input)`             | `'-name'` or `'name,-other'`                           | `{field, direction, chain} \| null`                                 |
| `parseFilter(query)`           | whole query map — picks keys matching `^(op)-(field)$` | `FilterClause[]`                                                    |
| `parseSearch(input, options?)` | `'tooine'`                                             | `{query, mode?, caseSensitive?} \| null`                            |
| `parsePatch(body, options?)`   | `{name, _delete, _separator}`                          | `{patch, options}`                                                  |
| `parseNames(input, options?)`  | `'A,B,C'` or `['A','B','C']`                           | `string[]`                                                          |
| `parsePaging(input, options?)` | `{offset, limit}`                                      | `{offset, limit}` (clamped)                                         |
| `parseFlag(input)`             | `'yes'`, `true`, `'1'`, `'on'`                         | `boolean`                                                           |
| `parseCursor(input, name?)`    | opaque cursor / resume token                           | validated `string \| undefined`; malformed → throws `400 BadCursor` |
| `parseMassOptions(query?)`     | whole query map — reads `max-items` / `resume`         | `{maxItems?, resumeToken?}`                                         |

All parsers handle missing/empty input gracefully (return `null`, `[]`, or an empty clause list as appropriate). `parseCursor` is the exception by design: wire cursors are untrusted, so a token that doesn't decode throws a 400-shaped error at the boundary instead of surfacing as a 500 deep in a mass op.

### `parseFilter` — structured clauses from `?<op>-<field>=<value>`

`parseFilter` scans the whole query map (not a single value) and extracts every key that starts with a registered op token followed by `-`. Returns a polymorphic clause list:

- no-value ops (`ex`, `nx`) → `{field, op}` (no `value`)
- multi-value ops (`in`, `btw`) → `{field, op, value: string[]}` — split per the first-character-delimiter rule (first non-alphanumeric ASCII char; fallback `,`)
- single-value ops → `{field, op, value: string}`

Left-anchored split after the op prefix lets field names contain dashes (`eq-rental-name=Dallas` → `{field: 'rental-name', op: 'eq', value: 'Dallas'}`). Hand to `adapter.applyFilter(params, clauses)` for allowlist validation, type coercion, and FilterExpression / KeyConditionExpression emission.

### DoS-mitigation caps

Every parser that returns collected values ships a hard ceiling to bound resource usage on hostile input:

| Parser        | Option      | Default   | What it caps                  |
| ------------- | ----------- | --------- | ----------------------------- |
| `parseFields` | `maxItems`  | `1000`    | Output array length           |
| `parseNames`  | `maxItems`  | `1000`    | Output array length           |
| `parseSearch` | `maxLength` | `1024`    | Query-string character length |
| `parsePaging` | `maxOffset` | `100_000` | Accepted `offset` ceiling     |
| `parsePaging` | `maxLimit`  | `100`     | Accepted `limit` ceiling      |

Caps truncate silently — they exist to prevent CPU / memory DoS, not to enforce business rules. Callers that legitimately need more can raise the individual option; callers that want to reject rather than truncate should check the output length themselves.

### `parsePatch` meta keys

```ts
parsePatch({name: 'X', _delete: ['old'], _separator: '/'}, {metaPrefix: '_'});
// → {patch: {name: 'X'}, options: {delete: ['old'], separator: '/'}}
```

`metaPrefix` defaults to `'_'`. Recognized meta keys (after the prefix): `delete`, `separator`, `arrayOps`. Unknown meta keys are silently dropped.

An entry of `delete` must be a non-empty string, and an entry of `arrayOps` must have the fields that its `op` needs. Otherwise `parsePatch` throws an error with `status: 400` and `code: 'BadPatch'`.

## Builders

### `buildEnvelope(result, options?)`

Wrap a paginated result in a configurable-key envelope.

```js
buildEnvelope({data: [...], offset: 0, limit: 10, total: 42});
// → {data: [...], offset: 0, limit: 10, total: 42}

buildEnvelope({data: [...], offset: 0, limit: 10, total: 42}, {keys: {items: 'rows', total: 'count'}});
// → {rows: [...], offset: 0, limit: 10, count: 42}
```

When the result has no `total` (e.g., `needTotal: false`), the `total` key is omitted. With `links` supplied, the envelope includes a `links: {prev, next}` block. Cursor pages (`{data, limit, cursor?}` from `adapter.getPage`) work too: `offset` is omitted when absent and `cursor` appears under the policy's `cursor` key.

### `buildMassResult(r)`

Wire body for a mass-operation response: `{processed, skipped?, failed?, conflicts?, cursor?}`. Optional keys appear only when non-empty, so a clean run keeps the historical `{processed: N}` shape.

The `sdkError` of an entry in `failed` or `conflicts` is left out, because it carries request IDs and other internals of the AWS SDK. Code that calls the Adapter still gets it.

### `buildErrorBody(err, options?)`

Default error envelope: `{code, message}`. With `{includeDebug: true}` adds `stack`. With `{errorId}` echoes the supplied ID.

### `paginationLinks(offset, limit, total, urlBuilder?)`

Compute prev/next URLs. Returns `{prev: string | null, next: string | null}`. `null` at the edges (offset=0 → no prev; offset+limit ≥ total → no next).

```js
const links = paginationLinks(10, 10, 30, ({offset, limit}) => `?offset=${offset}&limit=${limit}`);
// → {prev: '?offset=0&limit=10', next: '?offset=20&limit=10'}
```

`urlBuilder` is required to produce non-null links — without one, the function returns `{prev: null, next: null}`.

## Policy

```ts
interface RestPolicy {
  metaPrefix: string;          // default '_'  — patch meta keys
  dbPrefix: string;            // default '-'  — internal field marker (informational)
  methodPrefix: string;        // default '-'  — URL prefix for method routes
  envelope: {                  // envelope key names
    items: string;             // default 'data'
    total: string;             // default 'total'
    offset: string;            // default 'offset'
    limit: string;             // default 'limit'
    cursor: string;            // default 'cursor'
    links: string;             // default 'links'
  };
  statusCodes: {               // HTTP status mapping
    miss: number;              // default 404
    validation: number;        // default 422
    consistency: number;       // default 409
    throttle: number;          // default 429
    transient: number;         // default 503
    internal: number;          // default 500
  };
  errorBody: (err, options?) => unknown;
  needTotal: boolean;          // default true
  defaultLimit: number;        // default 10
  maxLimit: number;            // default 100
  maxOffset: number;           // default 100_000 (DoS guard on ?offset=)
  confirmMassDelete: boolean;  // default true — unscoped DELETE / needs ?confirm=true
}
```

Overrides passed to `mergePolicy` (or an adapter's `options.policy`) use the `RestPolicyOverrides` shape — `envelope` and `statusCodes` overrides are themselves partial and merge key-by-key.

### The default policy

The shipped `defaultPolicy` (exported from `rest-core`) has every field populated:

```js
{
  metaPrefix: '_',
  dbPrefix: '-',
  methodPrefix: '-',
  envelope: {items: 'data', total: 'total', offset: 'offset', limit: 'limit', cursor: 'cursor', links: 'links'},
  statusCodes: {miss: 404, validation: 422, consistency: 409, throttle: 429, transient: 503, internal: 500},
  errorBody: buildErrorBody,
  needTotal: true,
  defaultLimit: 10,
  maxLimit: 100,
  maxOffset: 100_000,
  confirmMassDelete: true
}
```

`mergePolicy` and `mapErrorStatus` both fall back to this object when their optional arguments are omitted.

### `mapErrorStatus(err, statusCodes?)`

Map an error to an HTTP status. `statusCodes` is the mapping table — shape: `Record<string, number>` with one entry per error category the toolkit recognises. When omitted, the function uses `defaultPolicy.statusCodes`.

**Accepted `statusCodes` keys + the error names that route to each:**

| Key           | Default | Error names routed to this bucket                                                                                                                         |
| ------------- | ------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `consistency` | 409     | `ConditionalCheckFailedException`, `TransactionCanceledException`, `TransactionConflictException`                                                         |
| `validation`  | 422     | `ValidationException`, `ValidationError`, `BadFilterField`, `BadFilterOp`, `NoIndexForSortField`, `ConsistentReadOnGSIRejected`                           |
| `throttle`    | 429     | `ProvisionedThroughputExceededException`, `RequestLimitExceeded`, `ItemCollectionSizeLimitExceededException`, `LimitExceededException`                    |
| `transient`   | 503     | `InternalServerError`, `ServiceUnavailable`, **plus** any unknown error with `$metadata.httpStatusCode >= 500` (network hiccups, load balancer 5xx, etc.) |
| `internal`    | 500     | Everything else — unknown non-5xx errors fall through here                                                                                                |
| `miss`        | 404     | Not consumed by `mapErrorStatus` itself — used by `buildEnvelope` / route handlers when a read returns `undefined`                                        |

**Pass `statusCodes` only to override specific buckets.** Unknown keys are ignored; missing keys fall through to the category's default. Full example:

```js
import {mapErrorStatus, defaultPolicy} from 'dynamodb-toolkit/rest-core';

// Default mapping — most callers use this:
const status = mapErrorStatus(err);
// e.g. ConditionalCheckFailedException → 409

// Override one bucket (the rest come from the default):
const status2 = mapErrorStatus(err, {...defaultPolicy.statusCodes, consistency: 412});
// e.g. ConditionalCheckFailedException → 412 (Precondition Failed)
```

When you already have a merged `policy` object (from `mergePolicy`), pass `policy.statusCodes`:

```js
mapErrorStatus(err, policy.statusCodes);
```

### `mergePolicy(overrides)`

**The "other side" of the merge is always `defaultPolicy`.** `mergePolicy` is not a staged / chainable API — it does exactly one shallow+deep merge and returns a new policy object:

```js
mergePolicy(overrides) ===
  {
    ...defaultPolicy,
    ...overrides,
    envelope:    {...defaultPolicy.envelope,    ...(overrides.envelope    || {})},
    statusCodes: {...defaultPolicy.statusCodes, ...(overrides.statusCodes || {})}
  }
```

- **Top-level keys** (`metaPrefix`, `dbPrefix`, `needTotal`, `defaultLimit`, `maxLimit`, `errorBody`, …) are shallow-merged: any key present in `overrides` replaces the default.
- **`envelope` and `statusCodes`** are deep-merged one level: only the specific sub-keys you set are overridden; everything else stays at its default.

**Call `mergePolicy` once per policy shape you need** — at handler setup, app startup, etc. If you need to layer overrides (e.g., per-route adjustments on top of an app-wide customization), merge the layered overrides into a plain object yourself and pass the result as a single argument:

```js
// Layered overrides — merge them yourself, then hand the result to mergePolicy:
const appOverrides    = {envelope: {items: 'rows'}};
const routeOverrides  = {statusCodes: {miss: 410}};

const policy = mergePolicy({
  ...appOverrides,
  ...routeOverrides,
  envelope: {...appOverrides.envelope, ...routeOverrides.envelope},
  statusCodes: {...appOverrides.statusCodes, ...routeOverrides.statusCodes}
});
// envelope.items: 'rows'; envelope.total: 'total'; statusCodes.miss: 410; statusCodes.consistency: 409
```

If staged merging (`mergePolicy(override).then(...)`) sounds useful to your app, build a two-line wrapper on top of `mergePolicy` and pass the final result in — that's a composition detail the toolkit intentionally leaves to the caller.

## Why split this from the handler

Consumers using a different HTTP framework (Hono, Express, Fastify, Koa, etc.) can build their own routing layer on top of `rest-core` parsers/builders without dragging in `node:http` semantics. The [HTTP handler](HTTP-handler) is a reference implementation showing how the pieces wire together.

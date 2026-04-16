# REST core

`dynamodb-toolkit/rest-core` is the framework-agnostic REST layer. Pure parsers, pure builders, a default policy with overrides. No `node:http`, no `koa`, no `express` — those live in the [[HTTP-handler]] sub-export and external framework adapter packages.

```js
import {
  parseFields, parseSort, parseFilter, parsePatch, parseNames, parsePaging, parseFlag,
  buildEnvelope, buildErrorBody, paginationLinks,
  defaultPolicy, mapErrorStatus, mergePolicy
} from 'dynamodb-toolkit/rest-core';
```

## Parsers

| Parser | Input | Output |
| --- | --- | --- |
| `parseFields(input)` | `'name,climate'` or `['name','climate']` | `string[] \| null` |
| `parseSort(input)` | `'-name'` or `'name,-other'` | `{field, direction, chain} \| null` |
| `parseFilter(input, options?)` | `'tooine'` | `{query, mode?, caseSensitive?} \| null` |
| `parsePatch(body, options?)` | `{name, _delete, _separator}` | `{patch, options}` |
| `parseNames(input)` | `'A,B,C'` or `['A','B','C']` | `string[]` |
| `parsePaging(input, options?)` | `{offset, limit}` | `{offset, limit}` (clamped) |
| `parseFlag(input)` | `'yes'`, `true`, `'1'`, `'on'` | `boolean` |

All parsers handle missing/empty input gracefully (return `null` or `[]` as appropriate).

### `parsePatch` meta keys

```ts
parsePatch({name: 'X', _delete: ['old'], _separator: '/'}, {metaPrefix: '_'});
// → {patch: {name: 'X'}, options: {delete: ['old'], separator: '/'}}
```

`metaPrefix` defaults to `'_'`. Recognized meta keys (after the prefix): `delete`, `separator`, `arrayOps`. Unknown meta keys are silently dropped.

## Builders

### `buildEnvelope(result, options?)`

Wrap a paginated result in a configurable-key envelope.

```js
buildEnvelope({data: [...], offset: 0, limit: 10, total: 42});
// → {data: [...], offset: 0, limit: 10, total: 42}

buildEnvelope({data: [...], offset: 0, limit: 10, total: 42}, {keys: {items: 'rows', total: 'count'}});
// → {rows: [...], offset: 0, limit: 10, count: 42}
```

When the result has no `total` (e.g., `needTotal: false`), the `total` key is omitted. With `links` supplied, the envelope includes a `links: {prev, next}` block.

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
}
```

### `mapErrorStatus(err, statusCodes?)`

Maps SDK errors to HTTP status. Recognized AWS errors:

- `ConditionalCheckFailedException` / `TransactionCanceledException` / `TransactionConflictException` → `consistency` (409)
- `ValidationException` / `ValidationError` → `validation` (422)
- `ProvisionedThroughputExceededException` / `RequestLimitExceeded` / `ItemCollectionSizeLimitExceededException` / `LimitExceededException` → `throttle` (429)
- `InternalServerError` / `ServiceUnavailable` → `transient` (503)
- Unknown error with `$metadata.httpStatusCode >= 500` → `transient` (503)
- Anything else → `internal` (500)

### `mergePolicy(overrides)`

Deep-merges `envelope` and `statusCodes`; shallow-merges everything else.

```js
const policy = mergePolicy({envelope: {items: 'rows'}, statusCodes: {miss: 410}});
// envelope.total still 'total'; statusCodes.consistency still 409
```

## Why split this from the handler

Consumers using a different HTTP framework (Hono, Express, Fastify, Koa, etc.) can build their own routing layer on top of `rest-core` parsers/builders without dragging in `node:http` semantics. The [[HTTP-handler]] is a reference implementation showing how the pieces wire together.

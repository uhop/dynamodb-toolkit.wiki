# HTTP handler

> **See also (AWS JS SDK v3):** any of the SDK Command pages this handler wraps (see linked sub-pages). Vocabulary: [Concepts](Concepts).

> **Using a framework?** For Koa, Express, Fetch-API runtimes (Cloudflare Workers / Deno / Bun / Hono), or AWS Lambda, use the matching adapter package instead of this `node:http` handler. The wire contract (routes, query params, envelope, errors) is identical. See the [Framework adapters](Home#framework-adapters) list on the home page.

`dynamodb-toolkit/handler` ships a `(req, res) =>` function that wires the [REST core](REST-core) parsers/builders to a `node:http` server. Drop it into `createServer` and you have a working REST API in front of an Adapter. Design-level companions: [URL schema design](URL-schema-design) (this route pack and two alternatives), [Pagination](Pagination) (offset vs cursor on the wire), [Mass operation semantics](Mass-operation-semantics) (the mass-route contract).

```js
import {createServer} from 'node:http';
import {createHandler} from 'dynamodb-toolkit/handler';

const handler = createHandler(adapter, {
  sortableIndices: {name: '-t-name-index'}
});
createServer(handler).listen(3000);
```

## Standard route pack

| Method   | URL                                                | Adapter call                                              | Response                                                                                                    |
| -------- | -------------------------------------------------- | --------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `GET`    | `/`                                                | `getList` + envelope                                      | 200 with `{data, offset, limit, total?, links?}`                                                            |
| `GET`    | `/?cursor[=token]`                                 | `getPage` + envelope                                      | 200 with `{data, limit, cursor?}` — cursor paging; bare `?cursor` = first page                              |
| `GET`    | `/?format=jsonl`                                   | `getList` / `getPage`                                     | 200 NDJSON — one item per line, no envelope; in cursor mode the next-page token rides the `x-cursor` header |
| `POST`   | `/`                                                | `post`                                                    | 204; 409 if key exists                                                                                      |
| `PATCH`  | `/?<op>-<field>=…` / `/?search=…`                  | `patchListByParams` (body as for `PATCH /:key`)           | 200 with `{processed, skipped?, failed?, conflicts?, cursor?}`                                              |
| `DELETE` | `/?<op>-<field>=…` / `/?search=…`                  | `deleteListByParams`                                      | 200 with `{processed, skipped?, failed?, conflicts?, cursor?}`                                              |
| `GET`    | `/-by-keys?keys=…&fields=…`                        | `getByKeys`                                               | 200 with plain array (missing dropped)                                                                      |
| `DELETE` | `/-by-keys?keys=…`                                 | `deleteByKeys`                                            | 200 with `{processed}`                                                                                      |
| `PUT`    | `/-load`                                           | `putItems` (body: array)                                  | 200 with `{processed}`                                                                                      |
| `PUT`    | `/-clone` / `/-move`                               | `cloneListByParams` / `moveListByParams` (body: overlay)  | 200 with `{processed, skipped?, failed?, conflicts?, cursor?}`                                              |
| `PUT`    | `/-clone-by-keys?keys=…` / `/-move-by-keys?keys=…` | `cloneByKeys` / `moveByKeys`                              | 200 with `{processed}` (a move with `versionField`: `skipped?`, `failed?`, `conflicts?` too)                |
| `GET`    | `/:key`                                            | `getByKey`                                                | 200 with item; 404 on miss                                                                                  |
| `PUT`    | `/:key?force=true`                                 | `put`                                                     | 204; 409 without force on missing                                                                           |
| `PATCH`  | `/:key`                                            | `patch` (body: `{field, _delete, _separator, _arrayOps}`) | 204                                                                                                         |
| `DELETE` | `/:key`                                            | `delete`                                                  | 204 (idempotent)                                                                                            |
| `PUT`    | `/:key/-clone` / `/:key/-move`                     | single-item `clone` / `move`                              | 204; 404 on miss                                                                                            |

When no item has the key, the 404 carries the [error envelope](REST-core) with `code: 'NotFound'`, so a client can tell it from a 404 that a proxy or a missing deployment sends. If you set `policy.statusCodes.miss` to a status under 400, the response has no body.

`OPTIONS` on a route answers 204 and names the route's methods in the `Allow` header. An unsupported method answers 405 with the same header. The handler sends no CORS headers: add them in your app.

`/:key` URL-decodes the segment. The default `keyFromPath` maps it to `{[adapter.keyFields[0]]: rawKey}` — pass a custom `keyFromPath` for composite keys. The `-by-names` route spellings and the `names` query param remain as legacy aliases of `-by-keys` / `keys`.

**Unscoped-delete guard.** `DELETE /` with no scoping — no filter, no search, and an empty `exampleFromContext` — is rejected with `400 UnscopedMassDelete` unless the request carries `?confirm=true`. Disable via `policy.confirmMassDelete: false`. An unscoped `PATCH /` is refused the same way, with `400 UnscopedMassPatch`, and no policy turns that off.

**Bulk patch.** `PATCH /` sends each matching row the update that `PATCH /:key` sends, `_delete` and `_arrayOps` included, so a counter stays atomic. A body that `PATCH /:key` refuses is refused before anything is read, and so is one that changes nothing, such as `{}` or a body with the key fields alone. `append`, `prepend`, and `add` aren't idempotent: if a run stops with a `cursor`, resume from it instead of starting again.

**Scope of the mass routes.** A filter or a search on `PATCH /`, `DELETE /`, `PUT /-clone`, or `PUT /-move` limits the operation to the rows that `GET /` lists with the same parameters. A request that can't be scoped is refused before anything is read: a filter outside `filterable` with `BadFilterField` or `BadFilterOp`, and a search that is blank or covers no searchable field with `400 BadSearch`.

**Resumable mass ops on the wire.** The mass routes (`PATCH /`, `DELETE /`, `PUT /-clone`, `PUT /-move`) accept `?max-items=N` (soft per-request cap, page-boundary enforced) and `?resume=<token>` (the `cursor` from a prior response). The optional mass-result keys (`skipped` / `failed` / `conflicts` / `cursor`) appear only when non-empty — a clean run still answers `{processed: N}`. An entry of `failed` or `conflicts` has the `key`, the `reason`, and any `details`; the AWS SDK's error stays on the server.

## Conditional requests

With [`versionField`](Concepts#optimistic-concurrency--versionfield) declared, the version of an item is its `ETag`, and clients get optimistic concurrency from standard headers:

| Request                                                          | Holds when                             | Otherwise                      |
| ---------------------------------------------------------------- | -------------------------------------- | ------------------------------ |
| `GET /:key` with `If-None-Match: "3"`                            | the item is at another version         | 304, with no body              |
| `PUT`, `PATCH`, or `DELETE /:key` with `If-Match: "3"`           | the item exists and is at version 3    | 412, with `PreconditionFailed` |
| `PUT`, `PATCH`, or `DELETE /:key` with `If-Match: *`             | the item exists                        | 412, with `PreconditionFailed` |
| `PUT /:key` with `If-None-Match: *`, also with no `versionField` | no item has the key: the write creates | 412, with `PreconditionFailed` |

```js
const res = await fetch('/planets/Hoth');
const planet = await res.json();

const saved = await fetch('/planets/Hoth', {
  method: 'PATCH',
  headers: {'content-type': 'application/json', 'if-match': res.headers.get('etag')},
  body: JSON.stringify({climate: 'frozen'})
});
if (saved.status === 412) {
  // Someone changed or deleted the planet: read it again, reapply, and retry.
}
```

- The tag is the version in quotes, so a client that has an item from a list can build the tag from its `versionField`.
- A projection such as `?fields=climate` has the same tag as the whole item.
- `If-Match` overrides the version in a `PUT` body, and it overrides `?force=true`. With `If-Match: *`, a `PUT` body still needs the current version.
- `If-Match` takes one tag. A list, a weak tag (`W/"3"`), or a tag that this API didn't send gets a 412. A proxy that compresses responses can weaken the tag: if yours does, turn that off for these routes.
- A successful write sends no new tag. Read the item again before the next conditional write.
- A browser hides `ETag` from a cross-origin script unless your CORS setup lists it in `Access-Control-Expose-Headers`.
- Without `versionField`, the handler ignores `If-Match`. A version conflict in a request with no precondition is still a 409.

## Query parameters

- `?fields=name,climate` — projection (passed to `addProjection`)
- `?<op>-<field>=<value>` — structured filter clause. Op prefixes: `eq`, `ne`, `lt`, `le`, `gt`, `ge`, `in`, `btw`, `beg`, `ct`, `ex`, `nx`. Multiple clauses AND together. Field + op must be in the adapter's `filterable` allowlist; unlisted rejections produce `BadFilterField` / `BadFilterOp`. Multi-value ops (`in`, `btw`) use first-character delimiter with `,` fallback: `?in-status=available,rented` or `?btw-year=|2020|2024`.
- `?search=tooine` — free-form substring search over `searchable` mirror columns (case-insensitive).
- `?sort=name` / `?sort=-name` — ascending / descending; resolved to an index by `sortableIndices`. The request must fix the partition key of the index, with an `eq` filter or in `prepareListInput`, because DynamoDB orders the rows of one partition.
- `?offset=N&limit=N` — offset pagination
- `?cursor[=token]` — cursor pagination on `GET /`: constant cost per page, no `total`, no links; keep paging while the response carries `cursor`. Malformed tokens → `400 BadCursor`
- `?format=jsonl` — NDJSON list output on `GET /` (`json` is the default; anything else → `400 BadFormat`)
- `?keys=A,B,C` — for the `/-by-keys` routes (`names` is the legacy alias)
- `?max-items=N` / `?resume=<token>` — resumable mass ops on the mass routes
- `?confirm=yes|true|1|on` — explicit opt-in for an unscoped `PATCH /` or `DELETE /`
- `?consistent=yes|true|1|on` — strong consistency
- `?force=yes|true|1|on` — overwrite without existence check on `put` / `clone` / `move`

Wire casing: multi-word query params are kebab-case (`max-items`); envelope keys are camelCase.

## Body shapes

- `POST /` — JSON object: the new item.
- `PUT /:key` — JSON object: replacement fields (URL key merged in automatically).
- `PATCH /:key` — JSON object: partial update; meta keys (`_delete`, `_separator`, `_arrayOps`) are extracted as patch options.
- `PUT /-load` — JSON array: items to bulk-load.
- `PUT /-clone` / `/-move` / `/:key/-clone` / `/:key/-move` — JSON object: overlay merged into each cloned/moved item.
- `PUT /-clone-by-keys` / `/-move-by-keys` — JSON object overlay; keys come from `?keys=…` query.
- `DELETE /-by-keys` — keys from `?keys=…`; if absent, accepts a JSON array body.

## Options

```ts
interface HandlerOptions {
  policy?: RestPolicyOverrides; // partial policy; envelope / statusCodes merge key-by-key
  sortableIndices?: Record<string, string>;
  keyFromPath?: (rawKey: string, adapter: Adapter) => Record<string, unknown>;
  exampleFromContext?: (query: Record<string, string>, body: unknown) => Record<string, unknown>;
  maxBodyBytes?: number;
}
```

- `policy` — overrides the [REST core](REST-core) defaults (envelope keys, status codes, prefixes, paging defaults). See [REST core](REST-core) for the full shape.
- `sortableIndices` — `{<sort field name>: <GSI index name>}`. Resolves `?sort=name` to `{index: '-t-name-index', descending: false}`. By default, a client can sort by the sort key of every index declared in `indices`, and when several sort by the field, the request takes the one whose partition key an `eq` filter fixes. A sort field with no entry is refused with `422 NoIndexForSortField`. (`'-t-name-index'` here is author convention for the indexed GSI name; the toolkit only uses the name as a literal.)
- `keyFromPath(rawKey, adapter)` — convert the URL `:key` segment into a key object. `rawKey` is the URL-decoded segment string; `adapter` gives access to `adapter.keyFields` so composite-key implementations know which fields to populate. Return a full key object — every entry in `adapter.keyFields` must be a property. Default: `(raw, adapter) => ({[adapter.keyFields[0]]: raw})`. Override for composite keys (e.g. split `"tenant:user"` on `:`), or to coerce types (numeric partition keys, UUID validation).
- `exampleFromContext(query, body)` — build the `example` argument passed to the Adapter's `prepareListInput(example, index)` hook. `query` is the parsed URL query object (`Record<string, string>`), `body` is the parsed request body (`unknown` — typically a JSON object). Return a partial item that the hook will use to seed a `KeyConditionExpression` (e.g. `{tenant: query.tenant}` for a per-tenant list). Default returns `{}` — useful when `prepareListInput` derives everything from `index` alone.
- `maxBodyBytes` — maximum request-body size in bytes. Bodies exceeding this are rejected with HTTP **413 `PayloadTooLarge`**. Defaults to **1 MB** (`1048576`). Defends against memory-exhaustion DoS from unbounded streaming bodies. Raise for consumers that legitimately send larger payloads (bulk `/-load` routes are a common reason); lower for tighter REST endpoints.

## Error mapping

Unhandled errors flow through the policy's `mapErrorStatus` and `errorBody`. Default response shape: `{code, message}`. See [REST core](REST-core) for the error name → HTTP status table.

A request that the client got wrong is answered with a 4xx status and one of these codes:

| Code                          | Status | Cause                                                                                                       |
| ----------------------------- | ------ | ----------------------------------------------------------------------------------------------------------- |
| `BadBody`                     | 400    | The body of `POST /`, `PUT /:key`, or `PATCH /:key` isn't a JSON object.                                    |
| `BadJsonBody`                 | 400    | The body isn't valid JSON.                                                                                  |
| `BadLoadBody`                 | 400    | The body of `PUT /-load` isn't an array.                                                                    |
| `BadPatch`                    | 400    | An entry of `_delete` isn't a path, an entry of `_arrayOps` is incomplete, or a bulk patch changes nothing. |
| `BadKey`                      | 400    | The key in the path has a malformed percent-encoding.                                                       |
| `BadFields`                   | 400    | `?fields=` has a wildcard other than `*keys`.                                                               |
| `BadCursor`                   | 400    | `?cursor=` or `?resume=` isn't a token from this API.                                                       |
| `BadFormat`                   | 400    | `?format=` is neither `json` nor `jsonl`.                                                                   |
| `BadSearch`                   | 400    | A mass route has a search that is blank or covers no searchable field.                                      |
| `UnscopedMassDelete`          | 400    | `DELETE /` has no scope and no `?confirm=true`.                                                             |
| `UnscopedMassPatch`           | 400    | `PATCH /` has no scope and no `?confirm=true`.                                                              |
| `BadFilterField`              | 422    | A filter names a field outside `filterable`.                                                                |
| `BadFilterOp`                 | 422    | The filter's operation isn't allowed for the field.                                                         |
| `BadFilterValue`              | 422    | The filter's value doesn't fit the operation or the field's type.                                           |
| `BadFilterCombination`        | 422    | A Query can't take the filters on a key attribute, such as `gt` with `lt`.                                  |
| `NoIndexForSortField`         | 422    | No index sorts by the field.                                                                                |
| `SortWithoutPartitionKey`     | 422    | `?sort=` is used, and nothing fixes the partition key of its index.                                         |
| `ConsistentReadOnGSIRejected` | 422    | `?consistent=` is combined with a sort that uses a global secondary index.                                  |
| `ReservedField`               | 422    | The body, `_delete`, or `_arrayOps` names a field that starts with `technicalPrefix`.                       |
| `BadVersion`                  | 422    | The body's `versionField` isn't a number.                                                                   |

Four more codes have statuses of their own: `NotFound` (404), `MethodNotAllowed` (405), `PreconditionFailed` (412), and `PayloadTooLarge` (413).

To change the 422 statuses, set `policy.statusCodes.validation`.

If a handler throws an `Error` with a numeric `.status` between 400 and 599, that status is honored verbatim instead of being mapped (useful for the body parser's `400 BadJsonBody`, the `405 MethodNotAllowed` for unsupported routes, etc.).

## Pagination links

When the result has `total`, the envelope includes `links.prev` / `links.next` (relative URLs against the current request). At edges, the corresponding link is `null`.

To customize URL construction (e.g., absolute URLs with a base path), set a custom `policy.envelope.links` key or build the response manually using `paginationLinks` + `buildEnvelope` from [REST core](REST-core).

## Example: full server

```js
import {createServer} from 'node:http';
import {DynamoDBClient} from '@aws-sdk/client-dynamodb';
import {DynamoDBDocumentClient} from '@aws-sdk/lib-dynamodb';
import {Adapter} from 'dynamodb-toolkit';
import {createHandler} from 'dynamodb-toolkit/handler';

const client = new DynamoDBClient({region: 'us-east-1'});
const docClient = DynamoDBDocumentClient.from(client, {marshallOptions: {removeUndefinedValues: true}});

const adapter = new Adapter({
  client: docClient,
  table: 'planets',
  keyFields: ['name'],
  searchable: {name: 1, climate: 1, terrain: 1},
  hooks: {
    prepare(item, isPatch) {
      const out = {...item};
      for (const k of Object.keys(this.searchable)) {
        if (k in item) out['-search-' + k] = String(item[k]).toLowerCase();
      }
      if (!isPatch) out['-t'] = 1;
      return out;
    },
    revive(item) {
      const out = {};
      for (const k of Object.keys(item)) if (!k.startsWith('-')) out[k] = item[k];
      return out;
    },
    prepareListInput(_, index) {
      const idx = index || '-t-name-index';
      return {
        IndexName: idx,
        KeyConditionExpression: '#t = :t',
        ExpressionAttributeNames: {'#t': '-t'},
        ExpressionAttributeValues: {':t': 1}
      };
    }
  }
});

const handler = createHandler(adapter, {sortableIndices: {name: '-t-name-index'}});
createServer(handler).listen(3000);
```

## Other frameworks

Ready-made bindings for Express, Koa, Fetch runtimes (Cloudflare Workers, Deno Deploy, Bun.serve, Hono), and AWS Lambda ship as subpath exports with the same wire contract &mdash; see [Framework adapters](Framework-adapters). You can also skip the route pack entirely and call `Adapter` methods from hand-written routes &mdash; see [Plain Express routes](Plain-Express-routes). For anything else, wire your framework's request to the same `rest-core` parsers and builders; the handler implementation in `src/handler/handler.js` serves as a reference.

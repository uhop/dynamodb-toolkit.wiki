# Framework adapters

The toolkit ships its REST route pack for four HTTP surfaces as subpath exports. Every adapter is a thin port over the same internal engine &mdash; identical routes, envelopes, status codes, and error mapping &mdash; translated to its framework's request/response shape. Frameworks are duck-typed at runtime, so the core keeps zero runtime dependencies.

| Sub-export                 | Factory                | Serves                                                                                          | Details                            |
| -------------------------- | ---------------------- | ----------------------------------------------------------------------------------------------- | ---------------------------------- |
| `dynamodb-toolkit/express` | `createExpressAdapter` | Express 4.x / 5.x middleware                                                                    | [Express adapter](Express-adapter) |
| `dynamodb-toolkit/koa`     | `createKoaAdapter`     | Koa 2.x / 3.x middleware                                                                        | [Koa adapter](Koa-adapter)         |
| `dynamodb-toolkit/fetch`   | `createFetchAdapter`   | `(Request) => Promise<Response>` &mdash; Cloudflare Workers, Deno Deploy, Bun.serve, Hono, Node | [Fetch adapter](Fetch-adapter)     |
| `dynamodb-toolkit/lambda`  | `createLambdaAdapter`  | AWS Lambda &mdash; API Gateway REST / HTTP, Function URL, ALB                                   | [Lambda adapter](Lambda-adapter)   |

All four take the same two arguments: the `Adapter` instance doing the DynamoDB work, and an options bag documented below. The bundled `node:http` handler ([HTTP handler](HTTP-handler)) speaks the same wire contract; the former standalone `dynamodb-toolkit-{koa,express,fetch,lambda}` packages are superseded by these subpaths.

# Routes

Routes are rooted at the adapter's mount point. All requests and responses use JSON; the envelope keys, status codes, and the `-` method-prefix are configurable via `options.policy` (see [REST core](REST-core)).

| Method | Path              | Adapter call                           | Response                                                                            |
| ------ | ----------------- | -------------------------------------- | ----------------------------------------------------------------------------------- |
| GET    | `/`               | `getList(opts, example, index)`        | `200` &mdash; list envelope                                                         |
| GET    | `/?cursor`        | `getPage(opts, example, index)`        | `200 {data, limit, cursor?}` — cursor paging                                        |
| POST   | `/`               | `post(body)`                           | `204` &mdash; no body                                                               |
| PATCH  | `/`               | `patchListByParams(params, patch, mo)` | `200 {processed, skipped?, failed?, …}`                                             |
| DELETE | `/`               | `deleteListByParams(params, massOpts)` | `200 {processed, skipped?, failed?, …}`                                             |
| GET    | `/-by-keys`       | `getByKeys(keys, fields, opts)`        | `200` &mdash; array of items                                                        |
| DELETE | `/-by-keys`       | `deleteByKeys(keys)`                   | `200 {processed: N}`                                                                |
| PUT    | `/-load`          | `putItems(items)`                      | `200 {processed: N}`                                                                |
| PUT    | `/-clone`         | `cloneListByParams(params, mapFn, mo)` | `200 {processed, skipped?, failed?, …}`                                             |
| PUT    | `/-move`          | `moveListByParams(params, mapFn, mo)`  | `200 {processed, skipped?, failed?, …}`                                             |
| PUT    | `/-clone-by-keys` | `cloneByKeys(keys, mapFn)`             | `200 {processed: N}`                                                                |
| PUT    | `/-move-by-keys`  | `moveByKeys(keys, mapFn)`              | `200 {processed: N}` (with `versionField`: `skipped?`, `failed?`, `conflicts?` too) |
| GET    | `/:key`           | `getByKey(key, fields, opts)`          | `200` item, or `404` on miss                                                        |
| PUT    | `/:key`           | `put({...body, ...key}, {force})`      | `204` &mdash; no body                                                               |
| PATCH  | `/:key`           | `patch(key, patch, patchOptions)`      | `204` &mdash; no body                                                               |
| DELETE | `/:key`           | `delete(key)`                          | `204` &mdash; no body                                                               |
| PUT    | `/:key/-clone`    | `clone(key, mapFn, {force})`           | `204` / `404`                                                                       |
| PUT    | `/:key/-move`     | `move(key, mapFn, {force})`            | `204` / `404`                                                                       |

Notes shared by all four adapters:

- `HEAD /:key` auto-promotes to `GET /:key` via `matchRoute`.
- A known route shape with an unsupported method returns `405 Method Not Allowed` with a JSON error body, and names the route's methods in `Allow`. `OPTIONS` returns `204` with the same header, and no CORS headers.
- An item route with no item under the key returns `404` with `{code: 'NotFound', message}`.
- With `versionField` declared, an item's version is its `ETag`, and `If-Match` and `If-None-Match` work on the item routes. See [Conditional requests](HTTP-handler#conditional-requests).
- **Miss handling differs by adapter**: Express and Koa hand unknown route shapes back to the middleware chain (`next()`); the Fetch adapter answers an empty `404` or runs its `onMiss` hook; the Lambda adapter answers an empty `404`.
- The `-by-names` route spellings and the `names` query param remain as legacy aliases of `-by-keys` / `keys`.
- `DELETE /-by-keys`, `PUT /-clone-by-keys`, and `PUT /-move-by-keys` accept the key list either as `?keys=a,b,c` or as a JSON array body when the query is absent. The `-clone` / `-move` variants also accept an object body as an **overlay** merged into every processed item; sending both requires `?keys=…` in the query plus the overlay object in the body.
- **Unscoped-delete guard**: `DELETE /` with no filter / search / example scope is `400 UnscopedMassDelete` unless `?confirm=true` (disable via `policy.confirmMassDelete: false`). An unscoped `PATCH /` is `400 UnscopedMassPatch` under the same condition, with no way to disable it.
- The mass routes accept `?max-items=N` / `?resume=<token>` and answer with the full mass-result body — optional keys (`skipped` / `failed` / `conflicts` / `cursor`) appear only when non-empty.
- `GET /` also accepts `?cursor[=token]` (cursor paging — no offset/total/links; keep paging while `cursor` is present) and `?format=jsonl` (NDJSON, one item per line; the next-page token rides the `x-cursor` header in cursor mode).
- Write routes (`POST /`, `PUT /:key`, `PATCH /:key`) reject non-object bodies with `400 BadBody`; malformed JSON is `400 BadJsonBody`; over-cap bodies are `413 PayloadTooLarge`. For the other codes, see [Error mapping](HTTP-handler#error-mapping).
- Query parameters for list routes (paging, projection, filtering, sorting) are parsed by [REST core](REST-core) &mdash; see that page for the accepted grammar and DoS caps.

# Shared options

Every factory accepts `(adapter, options?)` with these options (each adapter's `.d.ts` carries the full JSDoc):

- **`policy`** &mdash; partial overrides for the REST policy (envelope keys, status codes, limits, `metaPrefix`, `methodPrefix`), merged with the default. Reference: [REST core](REST-core).
- **`sortableIndices`** &mdash; map from public sort-field name to the index that provides that ordering; `?sort=name` resolves to `{index: sortableIndices.name, descending: false}` and is passed to the Adapter's list call. By default, a client can sort by the sort key of every index declared in `indices`, and when several sort by the field, the request takes the one whose partition key an `eq` filter fixes. To choose the fields, set the map; `{}` allows none. The request must fix the partition key of the index, with an `eq` filter or in `prepareListInput`, because DynamoDB orders the rows of one partition. Otherwise the answer is `422 SortWithoutPartitionKey`.
- **`keyFromPath(rawKey, adapter)`** &mdash; convert the URL `:key` segment into a key object. Runs on every keyed route. Default: `(raw, adp) => ({[adp.keyFields[0].name]: raw})`. See [Composite keys from the URL](#composite-keys-from-the-url) below.
- **`exampleFromContext(context)`** &mdash; build the `example` object passed to `Adapter.prepareListInput`. Runs on `GET /`, `PATCH /`, `DELETE /`, `PUT /-clone`, and `PUT /-move`. The context is an options bag `{query, body, adapter, framework, ...}` where `framework` is the discriminator (`'express' | 'koa' | 'fetch' | 'lambda'`) and the remaining fields are framework-specific (`req` on Express, `ctx` on Koa, `request` on Fetch, `event` + `context` on Lambda) &mdash; one tenant-scoping callback can serve all four adapters by branching on `framework`. See [Per-tenant filtering](#per-tenant-filtering) below.
- **`maxBodyBytes`** &mdash; byte cap for request bodies, default `1048576` (1&nbsp;MiB). Enforcement details differ per adapter (pre-parsed bodies on Express/Koa bypass it; Fetch enforces pre-stream and mid-stream; Lambda enforces on decoded bytes) &mdash; see the per-adapter pages.

Adapter-specific options: `mountPath` (Fetch, Lambda) strips a path prefix before route matching; `onMiss` (Fetch only) composes the adapter into a parent router. Documented on [Fetch adapter](Fetch-adapter) and [Lambda adapter](Lambda-adapter).

# Composite keys from the URL

The default `keyFromPath` covers single-field keys. For composite keys, parse the `:key` segment yourself &mdash; the callback is framework-independent, so these patterns work with every adapter:

```js
// Two-part keys with a URL-safe delimiter
keyFromPath: raw => {
  const [customerId, orderId] = raw.split(':');
  if (!customerId || !orderId) {
    throw Object.assign(new Error('Key must be "customerId:orderId"'), {status: 400, code: 'BadKey'});
  }
  return {customerId, orderId};
}
```

```js
// Numeric partition keys with validation
keyFromPath: (raw, a) => {
  const id = Number(raw);
  if (!Number.isFinite(id) || !Number.isInteger(id) || id < 0) {
    throw Object.assign(new Error('Numeric positive integer key expected'), {status: 400});
  }
  return {[a.keyFields[0].name]: id};
}
```

Thrown errors with a `status` field map straight onto the wire, so key-format validation lives naturally inside the callback. Pick a delimiter that won't appear in key values: `:` and `|` are URL-safe without encoding; `/` interferes with path segments; `,` interferes with `?names=` parsing.

`PUT /:key` merges the URL key into the body, so `keyFromPath` must return **all** key fields. `/-by-names?names=…` runs each comma-separated entry through the same callback.

# Per-tenant filtering

Constraining list operations to the current tenant is what `exampleFromContext` is for: it feeds the `example` argument of `Adapter.prepareListInput(example, index)`, which the Adapter's consumer-supplied hook turns into a key condition.

```
GET /?status=active
     -> exampleFromContext({query, body: null, adapter, framework: 'express', req})
     -> returns {tenantId: 'acme', status: 'active'}
     -> Adapter.getList(opts, example, index)
     -> Adapter.prepareListInput(example, index)   <- consumer-supplied hook
     -> {IndexName: 'by-tenant', KeyConditionExpression: ..., ExpressionAttributeValues: {':t': 'acme'}}
     -> DynamoDB Query
```

Auth-derived tenant on Express (the other adapters differ only in the context fields):

```js
app.use(auth); // sets req.user.tenantId

app.use(
  '/items',
  createExpressAdapter(items, {
    exampleFromContext: ({query, framework, req}) => ({
      tenantId: req.user.tenantId,
      status: query.status || 'active'
    })
  })
);
```

The same callback shared across adapters branches on the discriminator:

```js
const exampleFromContext = ctx => {
  switch (ctx.framework) {
    case 'express':
      return {tenantId: ctx.req.user.tenantId};
    case 'koa':
      return {tenantId: ctx.ctx.state.user.tenantId};
    case 'lambda':
      return {tenantId: ctx.event.requestContext.authorizer?.lambda?.tenantId};
    case 'fetch':
      return {tenantId: ctx.request.headers.get('x-tenant-id')};
  }
};
```

`body` is the parsed request body on `PATCH /` / `PUT /-clone` / `PUT /-move` and `null` on `GET /` / `DELETE /`. Use `exampleFromContext` for **key-condition scoping** (which GSI, which partition); post-query field predicates belong to the filter grammar parsed by [REST core](REST-core) &mdash; the two compose.

# See also

- [Express adapter](Express-adapter) &middot; [Koa adapter](Koa-adapter) &middot; [Fetch adapter](Fetch-adapter) &middot; [Lambda adapter](Lambda-adapter) &mdash; per-adapter setup, body handling, error handling, and quirks.
- [Plain Express routes](Plain-Express-routes) &mdash; the no-adapter path: hand-written routes calling `Adapter` methods directly.
- [HTTP handler](HTTP-handler) &mdash; the bundled `node:http` flavor of the same route pack.
- [REST core](REST-core) &mdash; parsers, envelope builders, and the policy every adapter shares.

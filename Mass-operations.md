# Mass operations

`dynamodb-toolkit/mass` exports primitives the Adapter composes for its mass methods (see [Adapter: Mass methods](Adapter：-Mass-methods)). Use them directly when you need finer control or when you don't have an Adapter. Two guides cover the semantics these primitives implement: [Pagination](Pagination) (offset vs cursor reads, RCU costs) and [Mass operation semantics](Mass-operation-semantics) (atomicity, failure buckets, resume).

> **See also (AWS JS SDK v3):** [`QueryCommand`](https://docs.aws.amazon.com/AWSJavaScriptSDK/v3/latest/Package/-aws-sdk-lib-dynamodb/Class/QueryCommand/) / [`ScanCommand`](https://docs.aws.amazon.com/AWSJavaScriptSDK/v3/latest/Package/-aws-sdk-lib-dynamodb/Class/ScanCommand/) · [`BatchWriteCommand`](https://docs.aws.amazon.com/AWSJavaScriptSDK/v3/latest/Package/-aws-sdk-lib-dynamodb/Class/BatchWriteCommand/) · [`BatchGetCommand`](https://docs.aws.amazon.com/AWSJavaScriptSDK/v3/latest/Package/-aws-sdk-lib-dynamodb/Class/BatchGetCommand/) · [Paginating Query results](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Query.Pagination.html). Vocabulary: [Concepts](Concepts).

```js
import {
  paginateList, iterateList, iterateItems,
  readList, readListGetItems, readListByKeys, readOrderedListByKeys,
  writeList, deleteList, deleteListByKeys,
  copyList, moveList, getTotal
} from 'dynamodb-toolkit/mass';
```

## Pagination

### `paginateList(client, params, options?, needTotal?, minLimit?, maxLimit?)`

Offset/limit pagination over a `Query` or `Scan`. Returns `{data, offset, limit, total?}`.

When `params.FilterExpression` is set, `paginateList` accumulates matches across pages — DynamoDB's `Limit` is pre-filter, so naive use returns short pages and false-empty results. `paginateList` paginates until enough matches are accumulated.

```js
const r = await paginateList(client, {TableName: 'planets'}, {offset: 0, limit: 10});
```

`options.offset` is floored but not capped here — the REST boundary clamps (`parsePaging` → `policy.maxOffset`); programmatic callers bound their own offsets.

### `cursorList(client, params, options?, maxLimit?)`

Cursor (`LastEvaluatedKey`) pagination — DynamoDB's native paging model. Constant cost per page regardless of depth, and never computes a `total`. Returns `{data, limit, cursor?}`; pass the opaque `cursor` back via `options.cursor` for the next page. The per-request `Limit` is the remaining page capacity, so whole DynamoDB pages are consumed and the emitted cursor sits on a page boundary — resume neither skips nor duplicates items. With a `FilterExpression`, a page may come back short (even empty) and still carry a cursor: keep paging while `cursor` is present. Backs `adapter.getPage` / `getPageByParams` and the wire's `?cursor` mode.

```js
import {cursorList} from 'dynamodb-toolkit/mass';

let page = await cursorList(client, {TableName: 'planets'}, {limit: 10});
while (page.cursor) {
  page = await cursorList(client, {TableName: 'planets'}, {limit: 10, cursor: page.cursor});
}
// → {data: [...10 items...], offset: 0, limit: 10, total: 61}
```

`needTotal: false` skips the `Select: 'COUNT'` round trips for the rest of the dataset — much cheaper for endless-scroll feeds.

## Iteration

### `iterateList(client, params)` and `iterateItems(client, params)`

Async generators. `iterateList` yields raw page objects (`{Items, Count, LastEvaluatedKey, …}`); `iterateItems` yields individual items.

```js
for await (const item of iterateItems(client, {TableName: 'planets'})) {
  console.log(item.name);
}
```

## Single-page reads

### `readList(client, params, fn)`

Reads **one page** from `Query` / `Scan`, hands the raw SDK response to `fn`, and returns either the next `params` (with `ExclusiveStartKey` already set) or `null` when there are no more pages.

```ts
readList(
  client: DynamoDBDocumentClient,
  params: QueryCommandInput | ScanCommandInput,
  fn: (data: {Items?: unknown[]; Count?: number; LastEvaluatedKey?: unknown; /* full SDK response */}) => void | Promise<void>
): Promise<typeof params | null>;
```

The callback receives the **full SDK response** for the page — `.Items`, `.Count`, `.LastEvaluatedKey`, `.ScannedCount`, etc. It returns nothing; use it to push items into an accumulator, send them downstream, etc. **`readList` does not loop** — it reads one page, calls the callback once, returns the next params so the caller can drive the loop.

The `nextParams` return value carries `ExclusiveStartKey = LastEvaluatedKey` plus everything else the caller passed in. Re-enter `readList` with it to read the next page.

**Drain loop example:**

```js
let p = {TableName: 'planets', FilterExpression: '#c = :c',
         ExpressionAttributeNames: {'#c': 'climate'}, ExpressionAttributeValues: {':c': 'frozen'}};
const all = [];
while (p) {
  p = await readList(client, p, data => {
    if (data.Items) all.push(...data.Items);
    // could also: break early, flush a buffer, send to a stream, etc.
  });
}
// all now holds every matching item
```

### `readListGetItems(client, params)`

Same shape, but returns `{nextParams, items}` directly — no callback. Equivalent to `readList` with a push-to-array callback, inlined.

```js
const {nextParams, items} = await readListGetItems(client, params);
// items is always an array (possibly empty); nextParams is null on the last page
```

## Batch reads by key

### `readListByKeys(client, table, keys, params?)`

Wrapper over `getBatch` that returns just the items as a plain array.

```js
const items = await readListByKeys(client, 'planets', [{name: 'Hoth'}, {name: 'Bespin'}]);
```

### `readOrderedListByKeys(client, table, keys, params?)`

Same but preserves caller key order, with `undefined` for missing keys. The SDK's `BatchGetItem` returns items in arbitrary order — this helper rebuilds the original order.

```js
const items = await readOrderedListByKeys(client, 'planets', [{name: 'A'}, {name: 'B'}, {name: 'C'}]);
// items[0] is A, items[1] is B, items[2] is C — or undefined for misses
```

## Mass writes

### `writeList(client, table, items, mapFn?)`

`BatchWriteItem` puts. **`mapFn` is optional and defaults to identity** (`x => x`) — use it to transform each item in flight, typically to add technical fields or to normalize the wire shape. Returns the count of items processed.

```ts
writeList(
  client: DynamoDBDocumentClient,
  tableName: string,
  items: unknown[],
  mapFn?: (item: unknown) => unknown
): Promise<number>;
```

**Example — same job the Adapter's `prepare` hook does**, but for a standalone write:

```js
// Item shape on the wire: {name, climate}
// DB shape: adds a sentinel '-t' field the caller uses to distinguish "v3 items"
await writeList(client, 'planets', planets, item => ({...item, '-t': 1}));
```

The `-t` here is **author convention for a technical field** (see [Concepts → `technicalPrefix` and managed fields](Concepts#technicalprefix-and-managed-fields) for the declarative version that validates + strips this prefix for you). The toolkit does not require or reserve the `-` prefix unless `technicalPrefix` is declared.

### `deleteList(client, params, keyFn?)`

Read items matching a `Query` / `Scan`, extract a key object from each, and batch-delete. **`keyFn` is optional and defaults to identity** — which is correct when `ProjectionExpression` on `params` already limits the read to just key attributes; otherwise you pass a `keyFn` that extracts the key.

```ts
deleteList(
  client: DynamoDBDocumentClient,
  params: QueryCommandInput | ScanCommandInput,
  keyFn?: (item: unknown) => object
): Promise<number>;
```

**Example — delete all planets with `climate = 'frozen'`, extracting just the `name` key:**

```js
const n = await deleteList(
  client,
  {
    TableName: 'planets',
    FilterExpression: '#c = :c',
    ExpressionAttributeNames: {'#c': 'climate'},
    ExpressionAttributeValues: {':c': 'frozen'}
  },
  item => ({name: item.name})
);
// → number of deletes DynamoDB accepted
```

### `deleteListByKeys(client, tableName, keys)`

Batch-delete a list of keys directly — no read phase. Use when you already have the key list in memory.

### `copyList(client, params, mapFn?)`

Read items via scan/query, optionally transform via `mapFn`, batch-write back to the **same table** (pulled from `params.TableName`). Default `mapFn` is identity, which effectively re-writes every matching item unchanged — rarely useful; almost every call supplies a `mapFn` that rewrites the key.

```ts
copyList(
  client: DynamoDBDocumentClient,
  params: QueryCommandInput | ScanCommandInput,
  mapFn?: (item: unknown) => unknown
): Promise<number>;
```

### `moveList(client, params, mapFn?, keyFn?)`

Read via scan/query, paired puts + deletes per chunk (12 puts + 12 deletes per `BatchWrite` to stay under the 25-action `BatchWriteItem` limit — see [src/mass/move-list.js](https://github.com/uhop/dynamodb-toolkit/blob/master/src/mass/move-list.js)).

```ts
moveList(
  client: DynamoDBDocumentClient,
  params: QueryCommandInput | ScanCommandInput,
  mapFn?: (item: unknown) => unknown,
  keyFn?: (item: unknown) => object
): Promise<number>;
```

Both callbacks default to identity. Same caveat as `copyList`: without a `mapFn` that changes the item, the "move" puts the same item back with the same key (no-op) — typical use supplies a `mapFn` that rewrites the key. The `keyFn` extracts what to delete from the source row; defaults to identity, which is correct when `params` projects only key attributes.

**`mapFn` returning a falsy value skips both legs for that item** — the put is not queued and the paired delete is not queued either. This prevents the "source deleted but copy never written" silent data-loss that an asymmetric filter would produce. If you want to drop an item selectively, make your `mapFn` return `null` / `undefined` / `false` and the source remains untouched.

Returns the total batch-actions count (puts + deletes ≈ 2× the moved-item count on success).

## Counting

### `getTotal(client, params)`

`Select: 'COUNT'` pagination — counts items matching the query/scan without returning them. Useful for the `total` in pagination envelopes when `needTotal: true`.

# Adapter: Mass methods

Bulk operations over many items. The `*ByKeys` methods and `putItems` return `{processed: number}` (`moveByKeys` with `versionField` adds `skipped`, `failed`, and `conflicts`); the `*ListByParams` methods return a `MassOpResult` (see [Mass-operation semantics](Mass-operation-semantics)).

> **See also (AWS JS SDK v3):** [`BatchWriteCommand`](https://docs.aws.amazon.com/AWSJavaScriptSDK/v3/latest/Package/-aws-sdk-lib-dynamodb/Class/BatchWriteCommand/) · [`BatchGetCommand`](https://docs.aws.amazon.com/AWSJavaScriptSDK/v3/latest/Package/-aws-sdk-lib-dynamodb/Class/BatchGetCommand/) · [BatchWriteItem API](https://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_BatchWriteItem.html) · [BatchGetItem API](https://docs.aws.amazon.com/amazondynamodb/latest/APIReference/API_BatchGetItem.html). Vocabulary: [Concepts](Concepts).

| Method                                        | Strategy                                                                                                                                                                   |
| --------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `putItems(items, options?)`                   | `'native'` (default) → `BatchWriteItem`. `'sequential'` → individual `Put` per item.                                                                                       |
| `deleteByKeys(keys, options?)`                | Same dual strategy.                                                                                                                                                        |
| `deleteListByParams(params, options?)`        | Read keys via scan/query, delete in batches.                                                                                                                               |
| `cloneByKeys(keys, mapFn?, options?)`         | `BatchGet` + `BatchWrite`.                                                                                                                                                 |
| `cloneListByParams(params, mapFn?, options?)` | Read items via scan/query, write transformed copies.                                                                                                                       |
| `moveByKeys(keys, mapFn?, options?)`          | `BatchGet` + paired put/delete chunks (12 puts + 12 deletes per `BatchWrite`). With `versionField`, item by item with `rename`'s checks (`BatchWrite` takes no condition). |
| `moveListByParams(params, mapFn?, options?)`  | Read via scan/query, paired put/delete chunks. With `versionField`, item by item with `rename`'s checks.                                                                   |
| `editListByParams(params, mapFn, options?)`   | Read items via scan/query, one `UpdateItem` per item with what `mapFn` changed.                                                                                            |
| `patchListByParams(params, patch, options?)`  | Read items via scan/query, the same `UpdateItem` for each.                                                                                                                 |

```ts
interface MassOptions {
  strategy?: 'native' | 'sequential';
  params?: object;
}
```

The `*ListByParams` methods also take `filter`, `search`, `fields`, and `caseSensitive`, which limit the operation to the items that `getListByParams` lists with the same options. Here `fields` only narrows `search` to those fields. A `search` that covers no searchable field throws an error with `status: 400` and `code: 'BadSearch'`, because the operation would otherwise run on every item.

Through an index that holds only part of each item, the clone, move, edit, and patch methods read the whole items from the base table. For more information, see [Mass writes through an index](Adapter：-Indirect-indices#mass-writes-through-an-index).

### `mapFn` defaults to identity

`cloneByKeys`, `cloneListByParams`, `moveByKeys`, `moveListByParams` all accept an optional `mapFn`. **When omitted, the item is copied/moved as-is** (the default is the identity function, `x => x`). Without a `mapFn`, clone-to-same-key throws `ConditionalCheckFailedException` (the Adapter's default write path adds an existence condition); the common case is to supply a `mapFn` that rewrites the key or some attribute so the destination is distinct. See [Adapter: CRUD methods](Adapter：-CRUD-methods) `clone` / `move` for the single-item version of the same pattern.

## Examples

```js
// Bulk load
const r = await adapter.putItems(planets);
// → {processed: 61}

// Delete by keys
await adapter.deleteByKeys([{name: 'Hoth'}, {name: 'Bespin'}]);

// Delete via filter
await adapter.deleteListByParams({
  TableName: 'planets',
  FilterExpression: 'climate = :c',
  ExpressionAttributeValues: {':c': 'frozen'}
});

// Patch every match: the counter is added to on the server
await adapter.patchListByParams(
  {TableName: 'planets'},
  {surveyed: true},
  {filter: [{field: 'climate', op: 'eq', value: 'frozen'}], arrayOps: [{op: 'add', path: 'visits', value: 1}]}
);

// Clone with overlay — mapFn rewrites the key + transforms an attribute
await adapter.cloneByKeys(
  [{name: 'Tatooine'}, {name: 'Hoth'}],
  item => ({...item, name: item.name + '-copy', diameter: item.diameter * 2})
);

// Move (rename) under a transform — atomic put + delete within each chunk
await adapter.moveByKeys(
  [{name: 'old-name'}],
  item => ({...item, name: 'new-name'})
);
```

## Underlying primitives

The mass methods compose on top of `dynamodb-toolkit/mass` helpers (`writeList`, `deleteList`, `copyList`, `moveList`, …) plus the `dynamodb-toolkit/batch` chunkers. See [Mass operations](Mass-operations) and [Batch and transactions](Batch-and-transactions) for the standalone API.

## Strategy choice

- **`native`** — default. Maximizes throughput by batching and lets `lib-dynamodb`'s `UnprocessedItems` retry handle backpressure. Loses per-item conditions (`BatchWriteItem` doesn't support them).
- **`sequential`** — slower; one Command per item. Each item flows through the full single-op path including `checkConsistency`, so per-item transactions and conditions work as expected. Use when you need per-item validation or can't tolerate partial-batch failures.

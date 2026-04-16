# Adapter: Mass methods

Bulk operations over many items. All return `{processed: number}`.

| Method | Strategy |
| --- | --- |
| `putAll(items, options?)` | `'native'` (default) → `BatchWriteItem`. `'sequential'` → individual `Put` per item. |
| `deleteByKeys(keys, options?)` | Same dual strategy. |
| `deleteAllByParams(params, options?)` | Read keys via scan/query, delete in batches. |
| `cloneByKeys(keys, mapFn?, options?)` | `BatchGet` + `BatchWrite`. |
| `cloneAllByParams(params, mapFn?, options?)` | Read items via scan/query, write transformed copies. |
| `moveByKeys(keys, mapFn?, options?)` | `BatchGet` + paired put/delete chunks (12 puts + 12 deletes per `BatchWrite`). |
| `moveAllByParams(params, mapFn?, options?)` | Read via scan/query, paired put/delete chunks. |

```ts
interface MassOptions {
  strategy?: 'native' | 'sequential';
  params?: object;
}
```

## Examples

```js
// Bulk load
const r = await adapter.putAll(planets);
// → {processed: 61}

// Delete by keys
await adapter.deleteByKeys([{name: 'Hoth'}, {name: 'Bespin'}]);

// Delete via filter
await adapter.deleteAllByParams({
  TableName: 'planets',
  FilterExpression: 'climate = :c',
  ExpressionAttributeValues: {':c': 'frozen'}
});

// Clone with overlay
await adapter.cloneByKeys(
  [{name: 'Tatooine'}, {name: 'Hoth'}],
  item => ({...item, name: item.name + '-copy', diameter: item.diameter * 2})
);

// Move (rename) under a transform
await adapter.moveByKeys(
  [{name: 'old-name'}],
  item => ({...item, name: 'new-name'})
);
```

## Underlying primitives

The mass methods compose on top of `dynamodb-toolkit/mass` helpers (`writeList`, `deleteList`, `copyList`, `moveList`, …) plus the `dynamodb-toolkit/batch` chunkers. See [[Mass-operations]] and [[Batch-and-transactions]] for the standalone API.

## Strategy choice

- **`native`** — default. Maximizes throughput by batching and lets `lib-dynamodb`'s `UnprocessedItems` retry handle backpressure. Loses per-item conditions (BatchWriteItem doesn't support them).
- **`sequential`** — slower; one Command per item. Each item flows through the full single-op path including `checkConsistency`, so per-item transactions and conditions work as expected. Use when you need per-item validation or can't tolerate partial-batch failures.

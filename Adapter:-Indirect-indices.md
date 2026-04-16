# Adapter: Indirect indices

Sparse GSIs that project keys only — the toolkit transparently performs a second-hop `BatchGetItem` against the base table to fetch full records.

## Setup

```js
const adapter = new Adapter({
  client: docClient,
  table: 'planets',
  keyFields: ['name'],
  indirectIndices: {'climate-index': 1}
});
```

## How it works

When a read method receives `params.IndexName` matching an entry in `indirectIndices`, the Adapter:

1. Issues the read against the GSI, requesting **only** the base-table key fields.
2. Wraps each returned key in `Raw<TKey>` (so `prepareKey` is skipped on the second hop).
3. Issues a second-hop `BatchGetItem` against the base table for the full records.
4. Reorders results to match the GSI order via `readOrderedListByKeys`.
5. Reapplies projection + revive on the full records.

For `getByKey`, this is two `GetItem` calls. For `getByKeys` / `getAllByParams` / `getAll`, this is a `Query`/`Scan` followed by a chunked `BatchGetItem`.

## Why use it

A sparse GSI with `Projection: KEYS_ONLY` is much cheaper to maintain than one with `Projection: ALL` — DynamoDB only stores the partition + sort + GSI keys, not the full item. For sparse access patterns (e.g., "find all planets where `climate = 'frozen'`"), this can save substantial write capacity and storage.

The indirection is transparent to the caller — same API, behind the scenes the toolkit does the extra hop.

## Skipping the indirection

Pass `{ignoreIndirection: true}` to read the GSI projection as-is:

```js
const partial = await adapter.getByKey(
  {climate: 'frozen'},
  undefined,
  {params: {IndexName: 'climate-index'}, ignoreIndirection: true}
);
// → {name: 'Hoth'} (just the base table key)
```

This is useful when you only need to know which items match (not their full content) — single hop, much faster.

## Example

```js
// Schema:
//   Base table 'planets' — partition key 'name'
//   GSI 'climate-index' — partition key 'climate', sort key 'name', Projection KEYS_ONLY

const adapter = new Adapter({
  client: docClient,
  table: 'planets',
  keyFields: ['name'],
  indirectIndices: {'climate-index': 1}
});

// One call — toolkit does two hops behind the scenes
const allFrozen = await adapter.getAllByParams(
  {
    IndexName: 'climate-index',
    KeyConditionExpression: '#c = :c',
    ExpressionAttributeNames: {'#c': 'climate'},
    ExpressionAttributeValues: {':c': 'frozen'}
  },
  {limit: 50}
);
// → {data: [{name: 'Hoth', diameter: 7200, ...}, ...], offset, limit, total?}
```

## Caveats

- Each indirect read is two round-trips. For dense access patterns where the GSI would be hit constantly, projecting `ALL` (no indirection) is usually faster overall.
- `BatchGetItem` has a per-call limit of 100 items. The toolkit chunks automatically.
- Order preservation across the second hop relies on `readOrderedListByKeys` — the GSI ordering (sort key direction) is honored.

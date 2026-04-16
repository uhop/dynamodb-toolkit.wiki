# Adapter: Raw<T> bypass marker

`Raw<T>` is the v3 bypass marker for items already shaped for DynamoDB. It replaces the v2 `Raw` / `DbRaw` pair — there's just one marker now, since v3 always speaks `DynamoDBDocumentClient`.

```js
import {Raw, raw} from 'dynamodb-toolkit';

const wrapped = raw({name: 'X', '-internal': 'kept'});
wrapped instanceof Raw;  // true
wrapped.item;            // {name: 'X', '-internal': 'kept'}
```

## Effects on writes

When the Adapter sees a `Raw<T>` on `post` / `put` / `patch`:

- **`prepare` is skipped** — your item flows verbatim into `Item` / `UpdateExpression`.
- **`validateItem` is skipped** — caller asserts the item is already valid.
- **Marshalling still runs** — `lib-dynamodb`'s middleware encodes `Set` / `Buffer` / `Number` etc. unconditionally.

```js
await adapter.put(raw({name: 'X', '-search-name': 'x', '-t': 1}), {force: true});
// Written as-is; prepare/validateItem not called
```

## Effects on reads

Pass `{reviveItems: false}` on a read method to receive `Raw<TItem>` instances:

```js
const item = await adapter.getByKey({name: 'X'}, undefined, {reviveItems: false});
// item instanceof Raw === true; item.item is the raw record (technical fields visible)

const items = await adapter.getByKeys([{name: 'X'}, {name: 'Y'}], undefined, {reviveItems: false});
// items.forEach(i => i instanceof Raw)
```

This is useful when piping data between adapters — the source adapter strips technical fields with its `revive`, then the destination adapter would have to re-add them via `prepare`. With `Raw`, you skip both round-trips.

## Migrating from v2

| v2 | v3 |
| --- | --- |
| `new Adapter.Raw(item)` | `raw(item)` |
| `new Adapter.DbRaw(item)` | `raw(item)` (collapsed) |
| `Adapter.markAsRaw(item)` | `raw(item)` |
| `returnRaw: 'raw'` / `'db-raw'` | `{reviveItems: false}` |

## Notes

- `Raw` is a regular ES class; the brand is the class identity. `x instanceof Raw` is the check.
- The `item` field holds the verbatim wrapped value. Mutate it and the next write picks up the change.
- `Raw` works for keys too — `getByKey(raw({name: 'X'}))` skips `prepareKey`.

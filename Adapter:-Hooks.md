# Adapter: Hooks

Hooks are the primary extension point. The Adapter ships sane defaults and lets you override them via `options.hooks` or by subclassing.

## The hooks bag

```ts
interface AdapterHooks<TItem> {
  prepare?: (item: TItem, isPatch?: boolean) => TItem;
  prepareKey?: (key: Partial<TItem>, index?: string) => Partial<TItem>;
  prepareListInput?: (example: Partial<TItem>, index?: string) => Record<string, unknown>;
  updateInput?: (input: Record<string, unknown>, op: {name: 'post'|'put'|'patch'|'delete'; force?: boolean}) => Record<string, unknown>;
  revive?: (rawItem: TItem, fields?: string[]) => TItem;
  validateItem?: (item: TItem, isPatch?: boolean) => Promise<void>;
  checkConsistency?: (batch: BatchDescriptor) => Promise<BatchDescriptor[] | null>;
}
```

User overrides merge over the defaults. The merged result lives at `adapter.hooks`.

## Defaults

| Hook | Default behavior |
| --- | --- |
| `prepare` | identity |
| `prepareKey` | identity, then restricted to `keyFields` |
| `prepareListInput` | `() => ({})` |
| `updateInput` | identity |
| `revive` | `subsetObject(rawItem, fields)` if `fields` is set, else identity |
| `validateItem` | `async () => {}` |
| `checkConsistency` | `async () => null` |

## Roles

### `prepare(item, isPatch?)`

Pre-write transform. Add technical fields (search mirrors, GSI partitions, derived columns), strip transient fields. `isPatch` is `true` when called from `patch` / `makePatch` so you can avoid clobbering immutable fields on partial updates.

```js
hooks: {
  prepare(item, isPatch) {
    const out = {...item};
    if (this.searchable) {
      for (const k of Object.keys(this.searchable)) {
        if (k in item) out['-search-' + k] = String(item[k]).toLowerCase();
      }
    }
    if (!isPatch) out['-t'] = 1;
    return out;
  }
}
```

Note: hook functions are bound to the Adapter instance via `this`, so you can read `this.searchable`, `this.keyFields`, etc.

### `prepareKey(key, index?)`

Shape the key for a single-item operation. Default: `restrictKey(prepare(key), index)` — only keeps fields listed in `keyFields`. Override when key construction depends on the index (e.g., the partition key is derived).

### `prepareListInput(example, index?)`

Provides extra DynamoDB params for `getAll`. Typically returns the index-specific `KeyCondition` so a scan becomes a query.

```js
hooks: {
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
```

### `updateInput(input, op)`

Last-chance hook to mutate a Command's input before it leaves the toolkit. `op.name` is the CRUD operation (`'post'|'put'|'patch'|'delete'`); `op.force` is set for forced puts. Use it to add cross-cutting conditions, instrumentation hooks, or runtime debugging.

### `revive(rawItem, fields?)`

Post-read transform. Inverse of `prepare`. Strips technical fields, applies field subsetting. Default keeps everything when `fields` is null, applies `subsetObject` otherwise.

```js
hooks: {
  revive(item, fields) {
    const cleaned = {};
    for (const k of Object.keys(item)) if (!k.startsWith('-')) cleaned[k] = item[k];
    return fields ? subsetObject(cleaned, fields) : cleaned;
  }
}
```

### `validateItem(item, isPatch?)`

Async validator. Throw to abort the write. Skipped for `Raw<T>` items (see [[Adapter:-Raw-marker]]).

```js
hooks: {
  async validateItem(item) {
    if (!item.name || item.name.length > 100) throw new Error('Invalid name');
  }
}
```

### `checkConsistency(batch)`

Returns `BatchDescriptor[] | null`. If non-null, the write auto-upgrades to `TransactWriteItems` covering the main op + the returned checks. Returning an empty array still triggers the upgrade. See [[Adapter:-Transaction-auto-upgrade]].

```js
hooks: {
  async checkConsistency(batch) {
    if (batch.action === 'put' && batch.params.Item.parent) {
      // Require the parent to exist for any child write
      return [{
        action: 'check',
        params: {
          TableName: this.table,
          Key: {name: batch.params.Item.parent},
          ConditionExpression: 'attribute_exists(#k0)',
          ExpressionAttributeNames: {'#k0': 'name'}
        }
      }];
    }
    return null;
  }
}
```

## Subclassing alternative

```js
class PlanetAdapter extends Adapter {
  async checkConsistency(batch) {
    // ...
  }
}
```

When subclassing, override the corresponding instance method on `this.hooks`. Both `options.hooks` and subclass overrides are supported; `options.hooks` takes precedence.

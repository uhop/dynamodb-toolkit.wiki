# Adapter: Hooks

Hooks are the primary extension point. The Adapter ships sane defaults and lets you override them via `options.hooks` or by subclassing.

> **See also (AWS JS SDK v3):** [DocumentClient marshalling](https://docs.aws.amazon.com/AWSJavaScriptSDK/v3/latest/Package/-aws-sdk-lib-dynamodb/) · any of the CRUD / batch pages this hook layer wraps. Vocabulary: [Concepts](Concepts).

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

Pre-write transform — run on every non-`Raw` write. Typical uses: add searchable mirror columns, add "technical fields" your app treats as internal, strip transient fields. `isPatch` is `true` when called from `patch` / `makePatch`, so you can skip fields that aren't allowed to move on a partial update.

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

Note: hook functions are bound to the Adapter instance via `this`, so you can read `this.searchable`, `this.keyFields`, `this.searchablePrefix`, etc.

**About the `-` prefix in this example — convention at the toolkit layer, but load-bearing in your own code.** `'-search-…'` uses the Adapter's `searchablePrefix` (default `'-search-'`, [configurable](Concepts#searchableprefix-and-searchable-mirror-columns)) — that one prefix the toolkit does reserve. `'-t'` is **author convention** for "mark this item as a v3 row" — the toolkit does not reserve or enforce the `-` prefix for anything else.

That said, once your `prepare` adds `-`-prefixed fields, your `revive` is expected to strip them (see the example two subsections down: `for (const k of Object.keys(item)) if (!k.startsWith('-')) cleaned[k] = item[k]`). The prefix becomes the **machine-readable marker the two hooks coordinate on**: write-side adds, read-side strips, application layer never sees them. Change the convention (to `_t`, `$t`, a nested `meta: {}` bag, …) and both hooks have to change together. Any write path that bypasses `prepare` (`raw(item)`, `writeList` without a `mapFn`, direct SDK calls) has to add the technical fields by hand — see [Adapter: Raw marker](Adapter%3A-Raw-marker).

### `prepareKey(key, index?)`

Shape the key for a single-item operation. Default: identity, then restricted to `keyFields` — only the declared key fields survive. Override when key construction depends on the index (e.g., the partition key is derived from other fields).

### `prepareListInput(example, index?)`

Provides extra DynamoDB params for `getAll`. Typically returns an index-specific `KeyConditionExpression` so a scan becomes a query. The `example` is the partial item `getAll` was called with; `index` is the GSI name argument.

```js
hooks: {
  prepareListInput(_example, index) {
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

The `KeyConditionExpression` is hand-written here — the toolkit does not ship a helper for `KeyConditionExpression` (see [Concepts → `KeyConditionExpression`](Concepts#keyconditionexpression)). `'-t-name-index'` and `'-t'` are again author convention (a "all v3 items sorted by name" pattern), not toolkit conventions.

### `updateInput(input, op)`

Last-chance hook to mutate a Command's input before the toolkit hands it to the SDK. Called on every write:

| `op.name` | Called from | Typical use |
| --- | --- | --- |
| `'post'` | `post` / `makePost` | Add cross-cutting `ConditionExpression`s (e.g., tenant isolation). |
| `'put'` | `put` / `makePut` | Same; `op.force` tells you whether the existence check is on. |
| `'patch'` | `patch` / `makePatch` | Post-`buildUpdate` adjustments — e.g. add an audit `UpdateExpression` SET. |
| `'delete'` | `delete` / `makeDelete` | Add a final guard condition, emit telemetry. |

The hook receives `input` — the fully-built `params` object about to be sent — and **must return an input object** (typically the same `input`, mutated in place, or a rebuilt copy).

```js
hooks: {
  updateInput(input, op) {
    // Add a tenant guard to every write
    const names = input.ExpressionAttributeNames || {};
    const values = input.ExpressionAttributeValues || {};
    names['#tenant'] = 'tenant_id';
    values[':tenant'] = this.tenantId;
    const guard = '#tenant = :tenant';
    input.ConditionExpression = input.ConditionExpression ? `(${input.ConditionExpression}) AND ${guard}` : guard;
    input.ExpressionAttributeNames = names;
    input.ExpressionAttributeValues = values;
    return input;
  }
}
```

`updateInput` runs **after** `buildUpdate` / `buildCondition` and **before** `cleanParams`, so any name/value aliases you add are validated. If you only need a simple condition, consider using the `options.conditions` parameter on `put` / `patch` / `delete` instead — it reaches the same code path via [buildCondition](Expressions%3A-Condition-builder) with less ceremony.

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

Async validator. Throw to abort the write. Skipped for `Raw<T>` items (see [Adapter: Raw marker](Adapter%3A-Raw-marker)).

```js
hooks: {
  async validateItem(item) {
    if (!item.name || item.name.length > 100) throw new Error('Invalid name');
  }
}
```

### `checkConsistency(batch)`

Returns `BatchDescriptor[] | null`. If non-null, the write auto-upgrades to `TransactWriteItems` covering the main op + the returned checks. Returning an empty array still triggers the upgrade. See [Adapter: Transaction auto-upgrade](Adapter%3A-Transaction-auto-upgrade).

**Why this is the right place for invariant enforcement.** When a partial write (typically a `patch`) only touches a subset of the item's fields, the natural worry is: "did I just break an invariant this item was supposed to hold — referential integrity, a quota, an optimistic-lock revision?" The tempting approach is to read the full item back to the client, check the invariant in JavaScript, then write if it passes. That's two round-trips and a race window.

`checkConsistency` avoids both: each descriptor you return is a `ConditionExpression` DynamoDB evaluates **server-side, atomically with the write**. All checks pass → the write commits. Any check fails → `TransactionCanceledException`, database unchanged, caller sees one clear error. **No invariant data is ever transferred to the client and back.** This is the canonical place to enforce "parent must exist", version / revision locks, tenant scoping, quota limits, and anything else whose answer depends on rows other than the one being written.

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

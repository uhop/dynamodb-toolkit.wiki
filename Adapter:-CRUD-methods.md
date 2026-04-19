# Adapter: CRUD methods

All methods are async. Single-write paths can auto-upgrade to `TransactWriteItems` — see [Adapter: Transaction auto-upgrade](Adapter%3A-Transaction-auto-upgrade).

> **See also (AWS JS SDK v3):** [`GetCommand`](https://docs.aws.amazon.com/AWSJavaScriptSDK/v3/latest/Package/-aws-sdk-lib-dynamodb/Class/GetCommand/) · [`PutCommand`](https://docs.aws.amazon.com/AWSJavaScriptSDK/v3/latest/Package/-aws-sdk-lib-dynamodb/Class/PutCommand/) · [`UpdateCommand`](https://docs.aws.amazon.com/AWSJavaScriptSDK/v3/latest/Package/-aws-sdk-lib-dynamodb/Class/UpdateCommand/) · [`DeleteCommand`](https://docs.aws.amazon.com/AWSJavaScriptSDK/v3/latest/Package/-aws-sdk-lib-dynamodb/Class/DeleteCommand/) · [`QueryCommand`](https://docs.aws.amazon.com/AWSJavaScriptSDK/v3/latest/Package/-aws-sdk-lib-dynamodb/Class/QueryCommand/) / [`ScanCommand`](https://docs.aws.amazon.com/AWSJavaScriptSDK/v3/latest/Package/-aws-sdk-lib-dynamodb/Class/ScanCommand/). Vocabulary: [Concepts](Concepts).

## Reads

### `getByKey(key, fields?, options?)`

```ts
getByKey(
  key: TKey | Raw<TKey>,
  fields?: string | string[] | null,
  options?: {consistent?: boolean; reviveItems?: boolean; ignoreIndirection?: boolean; params?: object}
): Promise<TItem | undefined>;
```

Returns `undefined` on miss. With `{reviveItems: false}` returns a `Raw<TItem>` (see [Adapter: Raw marker](Adapter%3A-Raw-marker)). With an indirect index in `params.IndexName`, automatically does a second-hop `BatchGet` against the base table — see [Adapter: Indirect indices](Adapter%3A-Indirect-indices).

```js
const item = await adapter.getByKey({name: 'Hoth'}, ['name', 'climate']);
```

### `getByKeys(keys, fields?, options?)`

```ts
getByKeys(keys: (TKey | Raw<TKey>)[], fields?, options?): Promise<TItem[]>;
```

Uses `BatchGetItem` with `UnprocessedKeys` retry. Missing keys are silently dropped; order is not preserved.

### `getAll(options?, example?, index?)`

```ts
getAll(options?: ListOptions, example?: Partial<TItem>, index?: string): Promise<PaginatedResult<TItem>>;
```

Delegates list-input construction to the `prepareListInput(example, index)` hook, then forwards to `getAllByParams`. The default hook returns `{}` (you'll typically override it to set `IndexName`/`KeyConditionExpression` for a sortable GSI — see [KeyConditionExpression](Concepts#keyconditionexpression) and [Adapter: Hooks](Adapter%3A-Hooks)).

### `getAllByParams(params, options?)`

```ts
getAllByParams(params: object, options?: ListOptions): Promise<PaginatedResult<TItem>>;
```

`params` is the prepared input (`KeyConditionExpression`, `IndexName`, etc.). `options` drives offset/limit/fields/filter/needTotal/reviveItems/ignoreIndirection.

```ts
interface ListOptions {
  offset?: number;
  limit?: number;
  descending?: boolean;
  consistent?: boolean;
  fields?: string | string[];
  filter?: string;            // searchable substring
  caseSensitive?: boolean;
  needTotal?: boolean;        // designer-time; default true
  reviveItems?: boolean;
  ignoreIndirection?: boolean;
}
```

Returns `{data: TItem[], offset, limit, total?}`. With `{needTotal: false}`, `total` is omitted (no count round-trip).

## Writes — single

### `post(item, options?)` — create-only

```ts
post(item: TItem | Raw<TItem>, options?: {returnFailedItem?: boolean}): Promise<unknown>;
```

Adds an `attribute_not_exists(<partition_key>)` condition. Throws `ConditionalCheckFailedException` if the key already exists.

### `put(item, options?)`

```ts
put(item: TItem | Raw<TItem>, options?: {force?: boolean; conditions?: ConditionClause[]; params?: object; returnFailedItem?: boolean}): Promise<unknown>;
```

Default adds an `attribute_exists` condition (write fails if missing). `{force: true}` skips the existence check (create-or-replace). Extra `options.conditions` are composed on top via [buildCondition](Expressions%3A-Condition-builder).

### `patch(key, patch, options?)`

```ts
patch(
  key: TKey | Raw<TKey>,
  patch: Partial<TItem> | Raw<Partial<TItem>>,
  options?: {delete?: string[]; separator?: string; arrayOps?: ArrayOp[]; conditions?: ConditionClause[]; params?: object; returnFailedItem?: boolean}
): Promise<unknown>;
```

Builds an `UpdateExpression`. Key fields are stripped from `patch` automatically. `options.delete` lists paths to `REMOVE`. `options.arrayOps` adds atomic array operations — see [Expressions: Update builder](Expressions%3A-Update-builder).

```js
await adapter.patch(
  {name: 'Hoth'},
  {gravity: '1.5g'},
  {delete: ['old_field'], arrayOps: [{op: 'append', path: 'tags', values: ['frozen']}]}
);
```

### `delete(key, options?)`

```ts
delete(key: TKey | Raw<TKey>, options?: {conditions?: ConditionClause[]; params?: object; returnFailedItem?: boolean}): Promise<unknown>;
```

DynamoDB's Delete is idempotent — it succeeds whether or not the item exists. Supply `options.conditions` to gate the delete on a predicate; the toolkit composes them into `ConditionExpression` via [buildCondition](Expressions%3A-Condition-builder).

**Guarded delete example** — refuse to delete unless a matching state flag is still set:

```js
await adapter.delete(
  {name: 'Hoth'},
  {
    conditions: [
      {path: 'status', op: '=', value: 'archived'}
    ]
  }
);
// Throws ConditionalCheckFailedException if `status !== 'archived'`
```

`options.params` is merged in unchanged (e.g., set `ReturnValues: 'ALL_OLD'` to get the deleted item back as `.Attributes`).

## `returnFailedItem` — introspect the item that lost the check

`post`, `put`, `patch`, and `delete` all accept `{returnFailedItem: true}`. When set, the toolkit adds `ReturnValuesOnConditionCheckFailure: 'ALL_OLD'` to the request — so when the existence check (or any `options.conditions`) fails, the thrown `ConditionalCheckFailedException` carries the *current state of the item* on its `Item` field. Useful for "tell me what I collided with" messages.

```js
try {
  await adapter.post({name: 'Hoth', climate: 'frozen'}, {returnFailedItem: true});
} catch (err) {
  if (err.name === 'ConditionalCheckFailedException') {
    console.error('Collided with existing item:', err.Item);
    // → {name: 'Hoth', climate: 'temperate', diameter: 7200, ...}
  }
}
```

The same flag also works inside transaction descriptors (`makePost` / `makePut` / `makePatch` / `makeDelete`) — when the transaction aborts, the failing `CancellationReason` on the thrown `TransactionCanceledException` carries the item.

**`options.params` escape hatch:** setting `ReturnValuesOnConditionCheckFailure: 'ALL_OLD'` by hand through `options.params` is equivalent; the typed option just saves the import and is easier to discover.

### `clone(key, mapFn?, options?)` and `move(key, mapFn?, options?)`

```ts
clone(key, mapFn?: (item: TItem) => TItem, options?: {force?: boolean; params?: object}): Promise<TItem | undefined>;
move(key, mapFn?, options?): Promise<TItem | undefined>;
```

`clone` reads the source, applies `mapFn`, writes the result (`post` if `force` is unset, `put({force: true})` otherwise). `move` does the same plus deletes the original — bundled into a single `TransactWriteItems` call for atomicity.

**`mapFn` is optional; the default is identity** — the item is cloned/moved as-is. You almost always want to pass one, because cloning a key-addressable item back to the same key with `post` (the default) throws `ConditionalCheckFailedException`. The common patterns are:

- Rewrite the key (e.g. `item => ({...item, name: item.name + '-copy'})`).
- Pass `{force: true}` if you actually want to overwrite the destination.

Returns the cloned/moved item (post-`mapFn`), or `undefined` when the source is missing.

```js
// Rename + duplicate:
const copy = await adapter.clone(
  {name: 'Tatooine'},
  item => ({...item, name: 'Tatooine-copy'})
);

// Move with key rewrite — atomic put + delete:
await adapter.move(
  {name: 'Tatooine'},
  item => ({...item, name: 'Jakku'})
);

// Overwrite destination (use with care — `force` bypasses the existence check):
await adapter.clone({name: 'Hoth'}, item => ({...item, name: 'Hoth-mirror'}), {force: true});
```

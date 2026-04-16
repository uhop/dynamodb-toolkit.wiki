# Adapter: CRUD methods

All methods are async. Single-write paths can auto-upgrade to `TransactWriteItems` — see [[Adapter:-Transaction-auto-upgrade]].

## Reads

### `getByKey(key, fields?, options?)`

```ts
getByKey(
  key: TKey | Raw<TKey>,
  fields?: string | string[] | null,
  options?: {consistent?: boolean; reviveItems?: boolean; ignoreIndirection?: boolean; params?: object}
): Promise<TItem | undefined>;
```

Returns `undefined` on miss. With `{reviveItems: false}` returns a `Raw<TItem>` (see [[Adapter:-Raw-marker]]). With an indirect index in `params.IndexName`, automatically does a second-hop `BatchGet` against the base table — see [[Adapter:-Indirect-indices]].

```js
const item = await adapter.getByKey({name: 'Hoth'}, ['name', 'climate']);
```

### `getByKeys(keys, fields?, options?)`

```ts
getByKeys(keys: (TKey | Raw<TKey>)[], fields?, options?): Promise<TItem[]>;
```

Uses `BatchGetItem` with `UnprocessedKeys` retry. Missing keys are silently dropped.

### `getAll(options?, example?, index?)`

```ts
getAll(options?: ListOptions, example?: Partial<TItem>, index?: string): Promise<PaginatedResult<TItem>>;
```

Delegates list-input construction to the `prepareListInput(example, index)` hook, then forwards to `getAllByParams`. The default hook returns `{}` (you'll typically override it to set `IndexName`/`KeyConditionExpression` for a sortable GSI).

### `getAllByParams(params, options?)`

```ts
getAllByParams(params: object, options?: ListOptions): Promise<PaginatedResult<TItem>>;
```

`params` is the prepared input (KeyCondition, IndexName, etc.). `options` drives offset/limit/fields/filter/needTotal/reviveItems/ignoreIndirection.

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

### `post(item)` — create-only

```ts
post(item: TItem | Raw<TItem>): Promise<unknown>;
```

Adds an `attribute_not_exists(<partition_key>)` condition. Throws `ConditionalCheckFailedException` if the key already exists.

### `put(item, options?)`

```ts
put(item: TItem | Raw<TItem>, options?: {force?: boolean; conditions?: ConditionClause[]; params?: object}): Promise<unknown>;
```

Default adds an `attribute_exists` condition (write fails if missing). `{force: true}` skips the existence check (create-or-replace).

### `patch(key, patch, options?)`

```ts
patch(
  key: TKey | Raw<TKey>,
  patch: Partial<TItem> | Raw<Partial<TItem>>,
  options?: {delete?: string[]; separator?: string; arrayOps?: ArrayOp[]; conditions?: ConditionClause[]; params?: object}
): Promise<unknown>;
```

Builds an `UpdateExpression`. Key fields are stripped from `patch` automatically. `options.delete` lists paths to `REMOVE`. `options.arrayOps` adds atomic array operations — see [[Expressions:-Update-builder]].

```js
await adapter.patch(
  {name: 'Hoth'},
  {gravity: '1.5g'},
  {delete: ['old_field'], arrayOps: [{op: 'append', path: 'tags', values: ['frozen']}]}
);
```

### `delete(key, options?)`

```ts
delete(key: TKey | Raw<TKey>, options?: {conditions?: ConditionClause[]; params?: object}): Promise<unknown>;
```

DynamoDB's Delete is idempotent — succeeds whether or not the item exists (unless you supply `conditions`).

### `clone(key, mapFn?, options?)` and `move(key, mapFn?, options?)`

```ts
clone(key, mapFn?: (item: TItem) => TItem, options?: {force?: boolean; params?: object}): Promise<TItem | undefined>;
move(key, mapFn?, options?): Promise<TItem | undefined>;
```

`clone` reads the source, applies `mapFn`, writes the result (`post` if `force` is unset, `put({force: true})` otherwise). `move` does the same plus deletes the original — bundled into a single `TransactWriteItems` call.

Returns the cloned/moved item, or `undefined` when the source is missing.

```js
await adapter.clone({name: 'Tatooine'}, item => ({...item, name: 'Tatooine-copy'}));
```

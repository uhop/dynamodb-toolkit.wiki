# Adapter: CRUD methods

All methods are async. Single-write paths can auto-upgrade to `TransactWriteItems` — see [Adapter: Transaction auto-upgrade](Adapter：-Transaction-auto-upgrade).

> **See also (AWS JS SDK v3):** [`GetCommand`](https://docs.aws.amazon.com/AWSJavaScriptSDK/v3/latest/Package/-aws-sdk-lib-dynamodb/Class/GetCommand/) · [`PutCommand`](https://docs.aws.amazon.com/AWSJavaScriptSDK/v3/latest/Package/-aws-sdk-lib-dynamodb/Class/PutCommand/) · [`UpdateCommand`](https://docs.aws.amazon.com/AWSJavaScriptSDK/v3/latest/Package/-aws-sdk-lib-dynamodb/Class/UpdateCommand/) · [`DeleteCommand`](https://docs.aws.amazon.com/AWSJavaScriptSDK/v3/latest/Package/-aws-sdk-lib-dynamodb/Class/DeleteCommand/) · [`QueryCommand`](https://docs.aws.amazon.com/AWSJavaScriptSDK/v3/latest/Package/-aws-sdk-lib-dynamodb/Class/QueryCommand/) / [`ScanCommand`](https://docs.aws.amazon.com/AWSJavaScriptSDK/v3/latest/Package/-aws-sdk-lib-dynamodb/Class/ScanCommand/). Vocabulary: [Concepts](Concepts).

## Reads

### `getByKey(key, fields?, options?)`

```ts
getByKey(
  key: TKey | Raw<TKey>,
  fields?: string | string[] | null,
  options?: {consistent?: boolean; reviveItems?: boolean; params?: object}
): Promise<TItem | undefined>;
```

Returns `undefined` on miss. With `{reviveItems: false}` returns a `Raw<TItem>` (see [Adapter: Raw marker](Adapter：-Raw-marker)). Primary key only: DynamoDB's `GetItem` can't read an index. To find a row by an index key, use [`getByIndex`](#getbyindexindexname-key-fields-options).

```js
const item = await adapter.getByKey({name: 'Hoth'}, ['name', 'climate']);
```

### `getByKeys(keys, fields?, options?)`

```ts
getByKeys(keys: (TKey | Raw<TKey>)[], fields?, options?): Promise<(TItem | undefined)[]>;
```

Uses `BatchGetItem` with `UnprocessedKeys` retry. The result follows `keys`: `result[i]` is the item for `keys[i]`, or `undefined` when that key had none. Primary keys only.

### `getByIndex(indexName, key, fields?, options?)`

```ts
getByIndex(
  indexName: string,
  key: Record<string, unknown>,
  fields?: string | string[] | null,
  options?: {consistent?: boolean; reviveItems?: boolean; ignoreIndirection?: boolean; params?: object}
): Promise<TItem | undefined>;
```

Finds the one row whose index key matches, the `findOne` of an index: a `Query` on the index with `Limit: 2`, keyed on the index's partition key (and its sort key when `key` carries it), then, for an [indirect index](Adapter：-Indirect-indices), a `GetItem` on the base table with `fields`. Returns `undefined` when no row matches. `options.params` merges into the `Query`.

Two DynamoDB facts show through, and the toolkit doesn't hide them:

- **An index key isn't unique.** Two rows can share an email in a `by-email` GSI. Two matches throw `IndexKeyNotUnique` (`err.indexName`, `err.key`); read them all with `getListByParams`. To enforce uniqueness, see [Find a row by an alternate key](Recipe：-Find-a-row-by-an-alternate-key).
- **A GSI read is eventually consistent.** A row written a moment ago can be missing from the index. `consistent` applies to the read that returns the row: the base-table `GetItem` of an indirect index, or an LSI's `Query`; on a fully projected GSI it throws `ConsistentReadOnGSIRejected`.

```js
const user = await users.getByIndex('by-email', {email: 'ann@example.com'});
```

The index needs its key declared in `options.indices`; an entry of the legacy `indirectIndices` map has none, and `getByIndex` throws a `TypeError`.

### `getList(options?, example?, index?)`

```ts
getList(options?: ListOptions, example?: Partial<TItem>, index?: string): Promise<PaginatedResult<TItem>>;
```

Delegates list-input construction to the `prepareListInput(example, index)` hook, then forwards to `getListByParams`. The default hook returns `{}` (you'll typically override it to set `IndexName`/`KeyConditionExpression` for a sortable GSI — see [KeyConditionExpression](Concepts#keyconditionexpression) and [Adapter: Hooks](Adapter：-Hooks)).

### `getListByParams(params, options?)`

```ts
getListByParams(params: object, options?: ListByParamsOptions): Promise<PaginatedResult<TItem>>;
```

`params` is the prepared input (`KeyConditionExpression`, `IndexName`, etc.). `ListByParamsOptions` is `ListOptions` without `sort` and `useIndex`. The key condition in `params` names the keys of one index, so the index is chosen there: to read by another one, set `params.IndexName` with a condition on its keys.

```ts
interface ListOptions {
  offset?: number;                        // offset paging only — ignored by getPage*
  limit?: number;
  cursor?: string;                        // getPage* only — opaque token from the prior page
  descending?: boolean;                   // last item first; a Scan has no order to reverse
  keysOnly?: boolean;                     // project the `keyFields` alone; wins over `fields`
  sort?: string;                          // field → auto-picked index; needs its partition key fixed
  useIndex?: string;                      // the index by name, with no order; both only where the Adapter builds the query
  consistent?: boolean;
  fields?: string | string[];
  search?: string;                        // free-form text search over `searchable` mirrors
  filter?: Array<                         // structured clauses (Option D shape)
    | {field: string; op: 'eq'|'ne'|'lt'|'le'|'gt'|'ge'|'beg'|'ct'; value: string}
    | {field: string; op: 'in'|'btw'; value: string[]}
    | {field: string; op: 'ex'|'nx'}
  >;
  asOf?: Date | string | number;          // scope-freeze upper bound (requires createdAtField)
  includeDescriptor?: boolean;            // show the reserved descriptor row (otherwise hidden)
  caseSensitive?: boolean;                // search match
  needTotal?: boolean;                    // default true
  reviveItems?: boolean;
  ignoreIndirection?: boolean;
  retry?: RetryOptions;                   // indirect-hop BatchGetItem retry; defaults to adapter.retry
}
```

Returns `{data: TItem[], offset, limit, total?}`. With `{needTotal: false}`, `total` is omitted (no count round-trip).

### `getListUnder(partialKey, options?)`

```ts
getListUnder(partialKey: Partial<TItem>, options?: ListByParamsOptions): Promise<PaginatedResult<TItem>>;
```

Shorthand for `getListByParams(buildKey(partialKey), options)` — the common "list descendants under a key" pattern. Equivalent to `buildKey`'s default: every descendant, the row at `partialKey` excluded. For `{self: true}` / `{partial}` shapes, compose `buildKey` + `getListByParams` directly.

```js
const txVehicles = await adapter.getListUnder({state: 'TX'}, {limit: 50});
```

### `getPage(options?, example?, index?)` / `getPageByParams(params, options?)`

```ts
getPage(options?: ListOptions, example?: Partial<TItem>, index?: string): Promise<CursorPage<TItem>>;
getPageByParams(params: object, options?: ListByParamsOptions): Promise<CursorPage<TItem>>;
```

Cursor-paged siblings of `getList` / `getListByParams` — DynamoDB's native `LastEvaluatedKey` paging. Constant cost per page regardless of depth (offset paging walks COUNT pages toward the offset) and never computes a `total`. Returns `{data, limit, cursor?}`; pass the opaque `cursor` back via `options.cursor` for the next page. With a filter, a page may come back short (even empty) and still carry a cursor — keep paging while `cursor` is present. Shares the whole list pipeline (filter / search / asOf / descriptor hiding / indirect second hop / revive).

```js
let page = await adapter.getPage({limit: 50});
while (page.cursor) {
  page = await adapter.getPage({limit: 50, cursor: page.cursor});
}
```

### `iterateList(options?, example?, index?)` / `iterateListUnder(partialKey, options?)` / `iterateListByParams(params, options?)`

```ts
iterateList(options?: IterateOptions, example?: Partial<TItem>, index?: string): AsyncGenerator<TItem>;
iterateListUnder(partialKey: Partial<TItem>, options?: IterateByParamsOptions): AsyncGenerator<TItem>;
iterateListByParams(params: object, options?: IterateByParamsOptions): AsyncGenerator<TItem>;
```

Async generators of every item of a list, one at a time. They match `getList`, `getListUnder`, and `getListByParams`, and run the same pipeline, revive included. DynamoDB's pages are read as the loop consumes them, so memory holds one page, and leaving the loop early stops the reads.

```js
for await (const vehicle of adapter.iterateListUnder({state: 'TX'})) {
  if (await isDone(vehicle)) break;
}
```

`IterateOptions` is `ListOptions` without `offset`, `limit`, `cursor`, and `needTotal`, and `IterateByParamsOptions` leaves out `sort` and `useIndex` too. To make DynamoDB's pages smaller, set `params.Limit`: it sizes each page and doesn't cap the items. Rows behind an [indirect index](Adapter：-Indirect-indices) are read 100 at a time. An error in the options is thrown by the first read, not by the call.

### `buildKey(values, options?, params?)` — compose a KeyConditionExpression

```ts
buildKey(
  values: Partial<TItem>,
  options?: {self?: boolean; partial?: string; indexName?: string},
  params?: object
): object;
```

Composes the `KeyConditionExpression` / `ExpressionAttributeNames` / `ExpressionAttributeValues` for a Query against the base table using the adapter's declared `keyFields` + `structuralKey`. Always list-oriented — defaults to descendants.

- **Default** — `begins_with(structuralKey, "TX|Dallas|")` (every descendant, not only the next tier; the trailing separator excludes the row at the supplied key).
- **`{partial: 'Bui'}`** — `begins_with(structuralKey, "TX|Dallas|Bui")`; narrows to items whose next-tier value starts with `Bui`.
- **`{self: true}`** — `begins_with(structuralKey, "TX|Dallas")` (no trailing separator); includes the row at the supplied key plus descendants. Requires that sibling values at the last supplied tier not be prefixes of each other (true by construction for zero-padded numeric keyFields; caller's responsibility for string values).
- `{partial}` takes precedence over `{self}` when both are set.

Single-field `keyFields` (no structural key) emits pk equality; `{self}` / `{partial}` throw — there's no sort key to narrow against. Use `getByKey` for single-record reads instead.

## Writes — single

### `post(item, options?)` — create-only

```ts
post(item: TItem | Raw<TItem>, options?: {params?: object; returnFailedItem?: boolean}): Promise<unknown>;
```

Adds an `attribute_not_exists(<partition_key>)` condition. Throws `ConditionalCheckFailedException` if the key already exists.

### `put(item, options?)`

```ts
put(item: TItem | Raw<TItem>, options?: {force?: boolean; conditions?: ConditionClause[]; params?: object; returnFailedItem?: boolean}): Promise<unknown>;
```

Default adds an `attribute_exists` condition (write fails if missing). `{force: true}` skips the existence check (create-or-replace). Extra `options.conditions` are composed on top via [buildCondition](Expressions：-Condition-builder).

### `patch(key, patch, options?)`

```ts
patch(
  key: TKey | Raw<TKey>,
  patch: Partial<TItem> | Raw<Partial<TItem>>,
  options?: {delete?: string[]; separator?: string; arrayOps?: ArrayOp[]; conditions?: ConditionClause[]; params?: object; returnFailedItem?: boolean}
): Promise<unknown>;
```

Builds an `UpdateExpression`. Key fields are stripped from `patch` automatically. `options.delete` lists paths to `REMOVE`. `options.arrayOps` adds atomic array operations — see [Expressions: Update builder](Expressions：-Update-builder).

With `technicalPrefix` declared, a path in `options.delete` or `options.arrayOps` that starts with the prefix throws an error with `code: 'ReservedField'`, because the Adapter manages that field. The exception is the search mirror of a field that the same patch removes, which `patch` removes by itself. To change such a field yourself, pass the patch as [`raw()`](Adapter：-Raw-marker).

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

DynamoDB's Delete is idempotent — it succeeds whether or not the item exists. Supply `options.conditions` to gate the delete on a predicate; the toolkit composes them into `ConditionExpression` via [buildCondition](Expressions：-Condition-builder).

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

`post`, `put`, `patch`, and `delete` all accept `{returnFailedItem: true}`. When set, the toolkit adds `ReturnValuesOnConditionCheckFailure: 'ALL_OLD'` to the request — so when the existence check (or any `options.conditions`) fails, the thrown `ConditionalCheckFailedException` carries the _current state of the item_ on its `Item` field. Useful for "tell me what I collided with" messages.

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

Returns the cloned/moved item (post-`mapFn`), or `undefined` when the source is missing. In `clone`, `params` merge into the read and the write, and a `ConditionExpression` guards the destination.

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

### `edit(key, mapFn, options?)` — read-modify-update

```ts
edit(
  key: TKey | Raw<TKey>,
  mapFn: (item: TItem) => TItem | undefined,
  options?: {readFields?: string[]; conditions?: ConditionClause[]; allowKeyChange?: boolean; params?: object; returnFailedItem?: boolean}
): Promise<TItem | undefined>;
```

Reads the item, runs `mapFn`, diffs the result against the original, and dispatches an `UpdateCommand` with the computed `SET` / `REMOVE` ops. Returns the revived post-edit item. `mapFn` returning `undefined` short-circuits with no write. If `mapFn` returns an unchanged shape (identity / no diff), the write is skipped entirely — no WCU charged.

- **Key-field mutations** — by default throw `KeyFieldChanged`. Pass `{allowKeyChange: true}` to auto-promote the edit into a `move` (atomic put-to-new-key + delete-from-old-key). The move reads the whole item again and runs `mapFn` on it, so `mapFn` runs twice and nothing that `readFields` left out is lost.
- **`conditions`** — extra [condition clauses](Expressions：-Condition-builder) on the item. When they fail, the edit throws `ConditionalCheckFailedException`, and an edit that became a move throws `TransactionCanceledException`. In `editListByParams`, such an item counts as `skipped`, or lands in `conflicts` with `versionField` declared; a refused move lands in `failed`.
- **`versionField` interaction** — the OC condition is auto-applied using the version observed on the read; stale state rejects with a CCF.
- **`readFields`** — optional projection for the initial read (saves RCU when the mapFn only touches a few fields).

Good for "update only the fields that actually changed" flows where computing the diff beats rewriting the whole item.

### `editListByParams(params, mapFn, options?)`

```ts
editListByParams(
  params: object,
  mapFn: (item: TItem) => TItem | undefined,
  options?: MassOptions
): Promise<MassOpResult>;
```

Resumable batch edit across every item matching `params` (Query or Scan). Same per-item semantics as `edit`. Honors `options.asOf` / `options.filter` / `options.maxItems` / `options.resumeToken` for scope-freeze and incremental runs. See [Adapter: Mass methods](Adapter：-Mass-methods) for the mass-op envelope.

### `patchListByParams(params, patch, options?)`

```ts
patchListByParams(
  params: object,
  patch: Partial<TItem> | Raw<Partial<TItem>>,
  options?: MassListOptions & {delete?: string[]; separator?: string; arrayOps?: ArrayOp[]}
): Promise<MassOpResult>;
```

Resumable `patch` of every item matching `params`. Each item gets the same `UpdateItem`, so `arrayOps` stay atomic. Use `editListByParams` when the change depends on the item.

- A patch that `patch` would refuse throws before anything is read. So does a patch that changes nothing, with `code: 'BadPatch'`.
- An item deleted after the read counts as `skipped`. With `versionField` declared, an item changed or deleted after the read lands in `conflicts`.
- `append`, `prepend`, and `add` aren't idempotent. If a run stops with a `cursor`, continue from it instead of starting again.

## Type tag methods

### `typeOf(item)`

```ts
typeOf(item: Partial<TItem> | undefined | null): string | number | undefined;
```

Classifies an item. Priority:

1. `typeDiscriminator.name` value when present on the item — returned as-is (coerced to string).
2. `typeLabels[depth - 1]` where `depth` is the count of contiguous-from-start defined `keyFields` on the item, when `typeLabels` is declared.
3. Raw `depth` number when no `typeLabels` is declared.
4. `undefined` when the item carries no recognised type-signalling fields.

With `typeField` also declared, the built-in `prepare` step stamps this label on write — so `typeOf` reads back what it wrote. Combined pattern: `typeField: 'kind', typeDiscriminator: 'kind'`.

### `applyFilter(params, clauses)`

```ts
applyFilter(params: object, clauses: FilterClause[]): object;
```

Compiles parsed `?<op>-<field>=<value>` clauses (from the REST layer's `parseFilter`) into FilterExpression / KeyConditionExpression on `params`. Validates against the adapter's `filterable` allowlist; coerces values to the declared type; auto-promotes the clauses on the pk/sk of the target (base table or `params.IndexName`) into KeyConditionExpression when the request is a Query. For the rules, see [The auto-promotion rules](Recipe：-Filter-URL-grammar#the-auto-promotion-rules).

Throws `BadFilterField` / `BadFilterOp` when a clause names an unlisted field or uses an unallowed op, and an error with `code: 'BadFilterCombination'` when a Query can't take the clauses on a key attribute. Typically called internally by `getListByParams` (via `options.filter`); call it directly only when building custom list paths outside the adapter's standard list flow.

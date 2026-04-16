# Expressions: Update builder

`buildUpdate` constructs a DynamoDB `UpdateExpression` with attribute-name aliasing, attribute-value placeholders, and atomic array operations.

```js
import {buildUpdate} from 'dynamodb-toolkit/expressions';

const params = buildUpdate(
  {climate: 'cold', diameter: 7200},
  {delete: ['old_field'], separator: '.', arrayOps: [{op: 'append', path: 'tags', values: ['frozen']}]}
);
// params.UpdateExpression: "SET #upk0 = :upv0, #upk1 = :upv1, #upk2 = list_append(if_not_exists(#upk2, :upv3), :upv4) REMOVE #upk5"
// params.ExpressionAttributeNames / ExpressionAttributeValues populated
```

## Signature

```ts
function buildUpdate<T extends object>(
  patch: Record<string, unknown>,
  options?: UpdateOptions,
  params?: T
): T & {UpdateExpression: string};

interface UpdateOptions {
  delete?: string[];        // paths to REMOVE
  separator?: string;       // path separator, default '.'
  arrayOps?: ArrayOp[];     // atomic array operations
}
```

`buildUpdate` mutates and returns `params` (or builds a new object). Existing `ExpressionAttributeNames` / `ExpressionAttributeValues` are preserved — new aliases get unique counters (`#upk0`, `#upk1`, …, `:upv0`, `:upv1`, …).

## Dotted paths

Pure-digit segments become array indices:

```js
buildUpdate({'config.thresholds.0': 100, 'tags.2': 'archived'});
// SET #upk0.#upk1[0] = :upv0, #upk2[2] = :upv1
```

Use a non-default separator if your keys contain `.`:

```js
buildUpdate({'a.b.c': 'flat'}, {separator: '/'});
// SET #upk0 = :upv0  (treats the whole string as one segment)
```

## Array operations

| `op` | DDB expression | Notes |
| --- | --- | --- |
| `append` | `SET path = list_append(if_not_exists(path, :empty), :values)` | Add to tail; `values` is an array |
| `prepend` | `SET path = list_append(:values, if_not_exists(path, :empty))` | Add to head |
| `setAtIndex` | `SET path[i] = :value` | Absolute-index write |
| `removeAtIndex` | `REMOVE path[i]` | DDB leaves a hole — no shift |
| `add` | `ADD path :value` | Atomic numeric increment, or Set add |

```js
buildUpdate({}, {arrayOps: [
  {op: 'append', path: 'moons', values: ['A', 'B']},
  {op: 'setAtIndex', path: 'moons', index: 5, value: 'F'},
  {op: 'removeAtIndex', path: 'tags', index: 2},
  {op: 'add', path: 'visit_count', value: 1}
]});
```

## Not shipped (deferred)

- `splice` (remove + shift), `reorder` (swap), `insertAtIndex` (shift up). DynamoDB has no atomic primitive for these; they would require a read-modify-write loop (concurrency-unsafe) or a `TransactWriteItems` read+write pair with preconditions. Build it in your own consistency hook if you need it.

## Combining with `cleanParams`

`buildUpdate` may leave unused `ExpressionAttributeNames` if you reuse a params object across builders. Run `cleanParams` afterward to drop unused entries:

```js
import {buildUpdate, cleanParams} from 'dynamodb-toolkit/expressions';

const params = cleanParams(buildUpdate({...}, {...}));
```

The Adapter does this automatically inside `makePatch`.

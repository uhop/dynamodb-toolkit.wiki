# Expressions: Projection builder

`addProjection(params, fields, projectionFieldMap?, skipSelect?, separator?)` builds DynamoDB's `ProjectionExpression` from a list of fields, with attribute-name aliasing and de-duplication.

```js
import {addProjection} from 'dynamodb-toolkit/expressions';

const params = addProjection(
  {/* existing params */},
  ['name', 'climate', 'terrain']
);
// ProjectionExpression: "#pj0,#pj1,#pj2"
// EAN: {#pj0: 'name', #pj1: 'climate', #pj2: 'terrain'}
// Select: 'SPECIFIC_ATTRIBUTES'
```

## Signature

```ts
function addProjection<T extends object>(
  params: T,
  fields?: string | string[] | Record<string, unknown> | null,
  projectionFieldMap?: Record<string, string>,
  skipSelect?: boolean,
  separator?: string
): T;
```

`fields` accepts:

- `'name,climate,terrain'` (comma string)
- `['name', 'climate', 'terrain']`
- `{name: 1, climate: 1}` (object — keys become fields)
- `null` / `undefined` / `''` — no-op, returns params unchanged

Pass `skipSelect: true` when you don't want `Select: 'SPECIFIC_ATTRIBUTES'` set (e.g., `Select: 'COUNT'` paths).

## Field-name aliasing

`projectionFieldMap` rewrites the first segment of each path:

```js
addProjection({}, ['desc'], {desc: 'description'});
// EAN: {#pj0: 'description'}; ProjectionExpression: "#pj0"
```

Use this when the wire-side name differs from the storage column name. The Adapter forwards its `projectionFieldMap` constructor option here.

## De-duplication

If you call `addProjection` multiple times against the same `params`, duplicates are detected and the projection is collapsed:

```js
let p = addProjection({}, ['name', 'climate']);
p = addProjection(p, ['climate', 'terrain']);
// ProjectionExpression: "#pj0,#pj1,#pj2" — climate not repeated
```

## Dotted paths

Same convention as the other builders — pure-digit segments become array indices:

```js
addProjection({}, ['config.thresholds.0', 'tags.2']);
// ProjectionExpression: "#pj0.#pj1[0],#pj2[2]"
```

## When to use it standalone

The Adapter applies projection automatically in `getByKey` / `getByKeys` / `getAll` / `getAllByParams` when `fields` is supplied. Use `addProjection` directly when you're building params for `applyTransaction` / `getBatch` / a custom `Query`/`Scan` pipeline outside the Adapter.

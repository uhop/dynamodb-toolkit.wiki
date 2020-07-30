KoaAdapter-specific utilities are used in its implementation and can help the user to create their own algorithms.

* [`makeOptions(ctx)`](#makeoptionsctx)
* [`makeParams(ctx, project, params)`](#makeparamsctx-project-params)

### `makeOptions(ctx)`

This method creates an [options](./Adapter:-general-ideas#options) object from a Koa context object, which is consumed by Adapter's methods.

The following query parameters are used:

* `filter` &mdash; an optional string for filtering, which is implemented as a substring search. See [Adapter.searchable](./Adapter:-settings#searchable).
* `fields` &mdash; an optional comma-separated list of names. Names can be compound separating sub-object names with a dot.
* `offset` &mdash; an optional number from 0, where to start listing items.
* `limit` &mdash; an optional number from 1 to 100 indicating how many items to retrieve.
* `consistent` &mdash; an optional boolean. If truthy, it forces the read to be consistent.

### `makeParams(ctx, project, params)`

This method creates a `params` object using its arguments. It wraps [Adapter.makeParams()](./Adapter:-utilities#makeparamsoptions--project--params--skipselect):

```js
makeParams(ctx, project, params) {
  return this.adapter.makeParams(this.makeOptions(ctx), project, params);
}
```

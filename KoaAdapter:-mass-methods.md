Mass methods deal with multiple items at once.

* Main methods (all of them take one parameter: [ctx](https://koajs.com/#context)):
  * [`async getAll(ctx)`](#)
  * [`async getByNames(ctx)`](#)
  * [`async deleteAll(ctx)`](#)
  * [`async deleteByNames(ctx)`](#)
* Advanced methods:
  * [`async cloneAll(ctx)`](#)
  * [`async cloneByNames(ctx)`](#)
  * [`async moveAll(ctx)`](#)
  * [`async moveByNames(ctx)`](#)
* Internal helpers:
  * [`async doCloneAll(ctx, mapFn)`](#)
  * [`async doCloneByNames(ctx, mapFn)`](#)
  * [`async doMoveAll(ctx, mapFn)`](#)
  * [`async doMoveByNames(ctx, mapFn)`](#)

### `async getAll(ctx)`

This method lists all objects using [Adapter.getAll()](./Adapter:-mass-methods#async-getalloptions-item--index--returnraw) building options and parameters from the context object with `makeOptions()` and [augmentItemFromContext()](./KoaAdapter:-settings#augmentitemfromcontextitem-ctx) respectively. It is meant to be used with the GET verb.

The following query parameters are supported:

* `filter` &mdash; an optional string for filtering, which is implemented as a substring search. See [Adapter.searchable](./Adapter:-settings#searchable).
* `fields` &mdash; an optional comma-separated list of names. Names can be compound separating sub-object names with a dot.
* `offset` &mdash; an optional number from 0, where to start listing items.
* `limit` &mdash; an optional number from 1 to 100 indicating how many items to retrieve.
* `consistent` &mdash; an optional boolean. If truthy, it forces the read to be consistent.

### `async getByNames(ctx)`

This method returns an array of objects read by names. Names are extracted by [extractKeys()](./KoaAdapter:-settings#extractkeysctx--forcequery). It is meant to be used with the GET or PUT verbs.

The following query parameters are supported:

* `fields` &mdash; an optional comma-separated list of names. Names can be compound separating sub-object names with a dot.
* `consistent` &mdash; an optional boolean. If truthy, it forces the read to be consistent.

### `async deleteAll(ctx)`

This method is set up exactly like `getAll()` but instead of listing items, it deletes them according to criteria. It is meant to be used with the DELETE verb.

The following query parameters are supported:

* `filter` &mdash; an optional string for filtering, which is implemented as a substring search. See [Adapter.searchable](./Adapter:-settings#searchable).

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

This method lists all objects using [Adapter.getAll()](./Adapter:-mass-methods#async-getalloptions-item--index--returnraw) building options and parameters from the context object with `makeOptions()` and [augmentItemFromContext()](./KoaAdapter:-settings#augmentitemfromcontextitem-ctx) respectively.

The following query parameters are supported:

* `filter` &mdash; an optional comma-separated list of names. Names can be compound separating sub-object names with a dot.
* `fields` &mdash; an optional comma-separated list of names. Names can be compound separating sub-object names with a dot.
* `consistent` &mdash; an optional boolean. If truthy, it forces the read to be consistent.
Mass methods deal with multiple items at once.

* Main methods (all of them take one parameter: [ctx](https://koajs.com/#context)):
  * [`async getAll(ctx)`](#async-getallctx)
  * [`async getByNames(ctx)`](#async-getbynamesctx)
  * [`async deleteAll(ctx)`](#async-deleteallctx)
  * [`async deleteByNames(ctx)`](#async-deletebynamesctx)
* Advanced methods:
  * [`async cloneAll(ctx)`](#async-cloneallctx)
  * [`async cloneByNames(ctx)`](#async-clonebynamesctx)
  * [`async moveAll(ctx)`](#async-moveallctx)
  * [`async moveByNames(ctx)`](#async-movebynamesctx)
* Internal helpers:
  * [`async doCloneAll(ctx, mapFn)`](#async-docloneallctx-mapfn)
  * [`async doCloneByNames(ctx, mapFn)`](#async-doclonebynamesctx-mapfn)
  * [`async doMoveAll(ctx, mapFn)`](#async-domoveallctx-mapfn)
  * [`async doMoveByNames(ctx, mapFn)`](#async-domoveallctx-mapfn)

### `async getAll(ctx)`

This method lists all objects using [Adapter.getAll()](./Adapter:-mass-methods#async-getalloptions-item--index--returnraw) building options and parameters from the context object with `makeOptions()` and [augmentItemFromContext()](./KoaAdapter:-settings#augmentitemfromcontextitem-ctx) respectively. It is meant to be used with the GET verb.

The following query parameters are supported:

* `filter` &mdash; an optional string for filtering, which is implemented as a substring search. See [Adapter.searchable](./Adapter:-settings#searchable).
* `fields` &mdash; an optional comma-separated list of names. Names can be compound separating sub-object names with a dot.
* `offset` &mdash; an optional number from 0, where to start listing items.
* `limit` &mdash; an optional number from 1 to 100 indicating how many items to retrieve.
* `consistent` &mdash; an optional boolean. If truthy, it forces the read to be consistent.

### `async getByNames(ctx)`

This method returns an array of objects read by names using [Adapter.getByKeys()](./Adapter:-mass-methods#async-getbykeyskeys--fields--params--returnraw). Names are extracted by [extractKeys()](./KoaAdapter:-settings#extractkeysctx--forcequery). It is meant to be used with the GET or PUT verbs.

The following query parameters are supported:

* `fields` &mdash; an optional comma-separated list of names. Names can be compound separating sub-object names with a dot.
* `consistent` &mdash; an optional boolean. If truthy, it forces the read to be consistent.

### `async deleteAll(ctx)`

This method is set up like `getAll()` but instead of listing items, it deletes them according to the specified criteria using [Adapter.deleteAll()](./Adapter:-mass-methods#async-deletealloptions-item--index). It is meant to be used with the DELETE verb.

The following query parameters are supported:

* `filter` &mdash; an optional string for filtering, which is implemented as a substring search. See [Adapter.searchable](./Adapter:-settings#searchable).

### `async deleteByNames(ctx)`

This method is set up like `getByNames()` but instead of listing items, it deletes them using [Adapter.deleteByKeys](./Adapter:-mass-methods#async-deletebykeyskeys). It is meant to be used with the DELETE or PUT verb.

### `async cloneAll(ctx)`

This method is set up like `getAll()` but instead of listing items, it clones them according to the specified criteria using `doCloneAll()` described below. See [clone()](./KoaAdapter:-CRUD-methods#async-clonectx). It is meant to be used with the PUT verb.

### `async cloneByNames(ctx)`

This method is set up like `getByNames()` but instead of listing items, it clones them using `doCloneByNames()` described below. It is meant to be used with the PUT verb.

### `async moveAll(ctx)`

This method is set up like `getAll()` but instead of listing items, it moves them according to the specified criteria using `doMoveAll()` described below. See [move()](./KoaAdapter:-CRUD-methods#async-movectx). It is meant to be used with the PUT verb.

### `async moveByNames(ctx)`

This method is set up like `getByNames()` but instead of listing items, it moves them using `doMoveByNames()` described below. It is meant to be used with the PUT verb.

### `async doCloneAll(ctx, mapFn)`

This is a helper method to do custom clones with different cloning functions. See [doClone()](/KoaAdapter:-CRUD-methods#async-doclonectx-mapfn).

The following parameters are supported:

* `ctx` &mdash; a **required** [Koa context](https://koajs.com/#context) object.
* `mapFn` &mdash; a **required** function. It takes an item, transforms it, and returns a new object ready to be stored in a database.

The following query parameters are supported:

* `filter` &mdash; an optional string for filtering, which is implemented as a substring search. See [Adapter.searchable](./Adapter:-settings#searchable).

The body should be an object that will be mixed into every selected object to be cloned.

The reasons why `cloneAll()` and `doCloneAll()` are separated:

* They can be overridden separately to augment their functionality.
* Multiple facades for clone operations can be created. Usually, they use the same `doCloneAll()` as a back-end providing different cloning functions.

### `async doCloneByNames(ctx, mapFn)`

This is a helper method to do custom clones by names with different cloning functions.

The following parameters are supported:

* `ctx` &mdash; a **required** [Koa context](https://koajs.com/#context) object.
* `mapFn` &mdash; a **required** function. It takes an item, transforms it, and returns a new object ready to be stored in a database.

The body should be an object that will be mixed into every selected object to be cloned.

The reasons why `cloneByNames()` and `doCloneByNames()` are separated:

* They can be overridden separately to augment their functionality.
* Multiple facades for clone operations can be created. Usually, they use the same `doCloneByNames()` as a back-end providing different cloning functions.

### `async doMoveAll(ctx, mapFn)`

This method is a twin of `doCloneAll()` described above. The only difference is it removes the original item after a copy operation.

### `async doMoveByNames(ctx, mapFn)`

This method is a twin of `doCloneByNames()` described above. The only difference is it removes the original item after a copy operation.

[CRUD](https://en.wikipedia.org/wiki/Create,_read,_update_and_delete) methods deal with individual items. 

* Main methods (all of them take one parameter: [ctx](https://koajs.com/#context)):
  * [`async get(ctx)`](#async-getctx)
  * [`async post(ctx)`](#async-postctx)
  * [`async put(ctx)`](#async-putctx)
  * [`async patch(ctx)`](#async-patchctx)
  * [`async delete(ctx)`](#async-deletectx)
* Advanced methods:
  * [`async clone(ctx)`](#async-clonectx)
  * [`async move(ctx)`](#async-movectx)
* Internal helpers:
  * [`async doClone(ctx, mapFn)`](#async-doclonectx-mapfn)
  * [`async doMove(ctx, mapFn)`](#async-domovectx-mapfn)

### `async get(ctx)`

This method retrieves an item by its key. It is meant to be used with the GET verb.

The key is extracted from `ctx` with [augmentItemFromContext()](./KoaAdapter:-settings#augmentitemfromcontextitem-ctx). If an item is not found, this method returns 404 as a status code. Otherwise, the item is returned as JSON with 200.

The following query parameters are supported:

* `filter` &mdash; an optional comma-separated list of names. Names can be compound separating sub-object names with a dot.
* `consistent` &mdash; an optional boolean. If truthy, it forces the read to be consistent.

### `async post(ctx)`

This method creates an item using a payload object. It is meant to be used with the POST verb.

The object is extracted from `ctx.request.body` and augmented with [augmentItemFromContext()](./KoaAdapter:-settings#augmentitemfromcontextitem-ctx).

It returns 204 with no body.

### `async put(ctx)`

This method updates/creates an item using a payload object. It is meant to be used with the PUT verb.

The object is extracted from `ctx.request.body` and augmented with [augmentItemFromContext()](./KoaAdapter:-settings#augmentitemfromcontextitem-ctx).

It returns 204 with no body.

The following query parameters are supported:

* `force` &mdash; an optional boolean. If truthy, it forces saving an object no matter what. Otherwise, it will replace an object only if it exists already.

### `async patch(ctx)`

This method creates an item using a payload object. It is meant to be used with the PATCH verb.

The object is extracted from `ctx.request.body` and augmented with [augmentItemFromContext()](./KoaAdapter:-settings#augmentitemfromcontextitem-ctx).

The object is assumed to be in the [patch format](/Patching#patch-format).

It returns 204 with no body.

### `async delete(ctx)`

This method deletes an item by its key. It is meant to be used with the DELETE verb.

The key is extracted from `ctx` with [augmentItemFromContext()](./KoaAdapter:-settings#augmentitemfromcontextitem-ctx).

It returns 204 with no body regardless if an object has existed before or not.

### `async clone(ctx)`

This method clones/copies an item using [augmentCloneFromContext()](./KoaAdapter:-settings#augmentclonefromcontextctx). It uses `doClone()` (see below) to do an actual work. It is meant to be used with the PUT verb.

It returns the result of `doClone()`.

### `async move(ctx)`

This method moves/renames an item using [augmentCloneFromContext()](./KoaAdapter:-settings#augmentclonefromcontextctx). It uses `doMove()` (see below) to do an actual work. It is meant to be used with the PUT verb.

It returns the result of `doMove()`.

### `async doClone(ctx, mapFn)`

This is a helper method to do custom clones with different cloning functions.

The following parameters are supported:

* `ctx` &mdash; a **required** [Koa context](https://koajs.com/#context) object.
* `mapFn` &mdash; a **required** function. It takes an item, transforms it, and returns a new object ready to be stored in a database.

If an item specified by `ctx` (extracted with [augmentItemFromContext()](./KoaAdapter:-settings#augmentitemfromcontextitem-ctx)) is not found, the method returns 404. Otherwise, 204 with no body.

The reasons why `clone()` and `doClone()` are separated:

* `clone()` and `doClone()` can be overridden separately to augment their functionality.
* Multiple facades for clone operations can be created. Usually, they use the same `doClone()` as a back-end providing different cloning functions.

### `async doMove(ctx, mapFn)`

This method is a twin of `doClone()` described above. The only difference is it removes the original item after a copy operation.

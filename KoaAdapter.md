This is a simple [Koa](https://koajs.com/) adapter for [Adapter](./Adapter).

# Constructor

The constructor takes the following parameters:

* `adapter` &mdash; a **required** instance of [Adapter](./Adapter) or an argument to create such adapter. See [Adapter's constructor](./Adapter#constructor) for details.
* `overlay` &mdash; an optional object. It is a plain object which is overlayed on top of a created `KoaAdapter` instance. It can include any properties. Usually, it defines the adapter's settings, override existing methods, and add new custom ones. See [settings](./KoaAdapter:-settings) what methods are provided to be overridden by the users.

# Methods

All these methods are provided for you. They are described in their respective sections but listed here for convenience:

* [Individual (CRUD) methods](./KoaAdapter:-CRUD-methods):
  * [`async get(ctx)`](./KoaAdapter:-CRUD-methods#async-getctx)
  * [`async post(ctx)`](./KoaAdapter:-CRUD-methods#async-postctx)
  * [`async put(ctx)`](./KoaAdapter:-CRUD-methods#async-putctx)
  * [`async patch(ctx)`](./KoaAdapter:-CRUD-methods#async-patchctx)
  * [`async delete(ctx)`](./KoaAdapter:-CRUD-methods#async-deletectx)
  * [`async clone(ctx)`](./KoaAdapter:-CRUD-methods#async-clonectx)
  * [`async move(ctx)`](./KoaAdapter:-CRUD-methods#async-movectx)
  * [`async doClone(ctx, mapFn)`](./KoaAdapter:-CRUD-methods#async-doclonectx-mapfn)
  * [`async doMove(ctx, mapFn)`](./KoaAdapter:-CRUD-methods#async-domovectx-mapfn)
* [Mass methods](./KoaAdapter:-mass-methods):
  * [`async getAll(ctx)`](./KoaAdapter:-mass-methods#async-getallctx)
  * [`async getByNames(ctx)`](./KoaAdapter:-mass-methods#async-getbynamesctx)
  * [`async deleteAll(ctx)`](./KoaAdapter:-mass-methods#async-deleteallctx)
  * [`async deleteByNames(ctx)`](./KoaAdapter:-mass-methods#async-deletebynamesctx)
  * [`async cloneAll(ctx)`](./KoaAdapter:-mass-methods#async-cloneallctx)
  * [`async cloneByNames(ctx)`](./KoaAdapter:-mass-methods#async-clonebynamesctx)
  * [`async moveAll(ctx)`](./KoaAdapter:-mass-methods#async-moveallctx)
  * [`async moveByNames(ctx)`](./KoaAdapter:-mass-methods#async-movebynamesctx)
  * [`async doCloneAll(ctx, mapFn)`](./KoaAdapter:-mass-methods#async-docloneallctx-mapfn)
  * [`async doCloneByNames(ctx, mapFn)`](./KoaAdapter:-mass-methods#async-doclonebynamesctx-mapfn)
  * [`async doMoveAll(ctx, mapFn)`](./KoaAdapter:-mass-methods#async-domoveallctx-mapfn)
  * [`async doMoveByNames(ctx, mapFn)`](./KoaAdapter:-mass-methods#async-domoveallctx-mapfn)
* [KoaAdapter-specific utilities](./KoaAdapter:-utilities):
  * [`makeOptions(ctx)`](./KoaAdapter:-utilities#makeoptionsctx)
  * [`makeParams(ctx, project, params)`](./KoaAdapter:-utilities#makeparamsctx-project-params)

# Static methods

## `make(adapter [, overlay])`

A factory function which creates an `KoaAdapter` instance:

```js
static make(adapter, overlay) {
  return new KoaAdapter(adapter, overlay);
}
```

## `adapt(adapter [, overlay])`

An alias to `make(adapter [, overlay])`.

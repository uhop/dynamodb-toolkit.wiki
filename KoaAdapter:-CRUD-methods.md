[CRUD](https://en.wikipedia.org/wiki/Create,_read,_update_and_delete) methods deal with individual items. 

* Main methods (all of them take one parameter: [ctx](https://koajs.com/#context)):
  * [`async get(ctx)`](#)
  * [`async post(ctx)`](#)
  * [`async put(ctx)`](#)
  * [`async patch(ctx)`](#)
  * [`async delete(ctx)`](#)
  * [`async clone(ctx)`](#)
  * [`async move(ctx)`](#)
* Internal helpers:
  * [`async doClone(ctx, mapFn)`](#)
  * [`async doMove(ctx, mapFn)`](#)

### `async get(ctx)`

This method retrieves an item by its key. The key is extracted from `ctx` with 

### `async post(ctx)`
### `async put(ctx)`
### `async patch(ctx)`
### `async delete(ctx)`
### `async clone(ctx)`
### `async move(ctx)`
### `async doClone(ctx, mapFn)`
### `async doMove(ctx, mapFn)`

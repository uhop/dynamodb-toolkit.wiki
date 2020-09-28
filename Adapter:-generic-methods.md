Generic methods are implemented in terms of other methods. For example, most mass methods can be implemented with loops and [CRUD](https://en.wikipedia.org/wiki/Create,_read,_update_and_delete) methods. Such implementations could be slow, but it will have the same consistency guarantees as CRUD methods. In some cases, the user can prefer to use them instead of performance-optimized methods.

The naming conventions and practically all arguments are described in [Adapter: general ideas](./Adapter:-general-ideas).

* Exisiting CRUD methods:
  * [`async get(key [, fields [, params [, returnRaw [, ignoreIndirection]]]])`](./Adapter:-CRUD-methods#async-getkey--fields--params--returnraw--ignoreindirection)
  * [`async delete(key [, params])`](./Adapter:-CRUD-methods#async-deletekey--params)
  * [`async patch(item [, params])`](./Adapter:-CRUD-methods#async-patchitem--params)
  * [`async cloneByKey(key, mapFn [, force [, params [, returnRaw]]])`](./Adapter:-CRUD-methods#async-clonebykeykey-mapfn--force--params--returnraw)
  * [`async clone(item, mapFn [, force [, params [, returnRaw]]])`](./Adapter:-CRUD-methods#async-cloneitem-mapfn--force--params--returnraw)
  * [`async moveByKey(key, mapFn [, force [, params [, returnRaw]]])`](./Adapter:-CRUD-methods#async-movebykeykey-mapfn--force--params--returnraw)
  * [`async move(item, mapFn [, force [, params [, returnRaw]]])`](./Adapter:-CRUD-methods#async-moveitem-mapfn--force--params--returnraw)
* Existing mass methods:
  * [`async getAll(options, item [, index [, returnRaw [, ignoreIndirection]]])`](./Adapter:-mass-methods#async-getalloptions-item--index--returnraw--ignoreindirection)
  * [`async deleteAll(options, item [, index])`](./Adapter:-mass-methods#async-deletealloptions-item--index)
  * [`async cloneAll(options, mapFn, item [, index [, returnRaw]])`](./Adapter:-mass-methods#async-clonealloptions-mapfn-item--index--returnraw)
  * [`async moveAll(options, mapFn, item [, index [, returnRaw]])`](./Adapter:-mass-methods#async-movealloptions-mapfn-item--index--returnraw)
* Alternative implementations described in this document:
  * [`async genericGetByKeys(keys [, fields [, params [, returnRaw [, ignoreIndirection]]]])`](#async-genericgetbykeyskeys--fields--params--returnraw--ignoreindirection)
  * [`async genericPutAll(items)`](#async-genericputallitems)
  * [`async genericDeleteAllByParams(params)`](#async-genericdeleteallbyparamsparams)
  * [`async genericDeleteByKeys(keys)`](#async-genericdeletebykeyskeys)
  * [`async genericCloneAllByParams(params, mapFn [, returnRaw])`](#async-genericcloneallbyparamsparams-mapfn--returnraw)
  * [`async genericCloneByKeys(keys, mapFn [, returnRaw])`](#async-genericclonebykeyskeys-mapfn--returnraw)
  * [`async genericMoveAllByParams(params, mapFn [, returnRaw])`](#async-genericmoveallbyparamsparams-mapfn--returnraw)
  * [`async genericMoveByKeys(keys, mapFn [, returnRaw])`](#async-genericmovebykeyskeys-mapfn--returnraw)

### `async genericGetByKeys(keys [, fields [, params [, returnRaw [, ignoreIndirection]]]])`

This method is a functional equivalent of [getByKeys()](./Adapter:-mass-methods#async-getbykeyskeys--fields--params--returnraw--ignoreindirection). Its implementation:

```js
async genericGetByKeys(keys, fields, params, returnRaw, ignoreIndirection) {
  params = this.cloneParams(params);
  fields && addProjection(params, fields, this.projectionFieldMap, true);
  const results = [];
  for (let i = 0; i < keys.length; ++i) {
    const key = keys[i],
      result = await this.getByKey(key, null, params, returnRaw, ignoreIndirection);
    typeof result != 'undefined' && results.push(result);
  }
  return results;
}
```

### `async genericPutAll(items)`

This method is a functional equivalent of [putAll()](./Adapter:-mass-methods#async-putallitems). Its implementation:

```js
async genericPutAll(items) {
  for (let i = 0; i < items.length; ++i) {
    const item = items[i];
    await this.put(item, true);
  }
}
```

### `async genericDeleteAllByParams(params)`

This method is a functional equivalent of [deleteAllByParams()](./Adapter:-mass-methods#async-deleteallbyparamsparams). Its implementation:

```js
async genericDeleteAllByParams(params) {
  params = this.cloneParams(params);
  params = this.addKeyFields(params, true);
  let processed = 0;
  while (params) {
    const result = await readList.getItems(this.client, params),
      items = result.items.map(item => this.fromDynamo(item, null));
    processed += await this.deleteByKeys(items);
    params = result.nextParams;
  }
  return processed;
}
```

### `async genericDeleteByKeys(keys)`

This method is a functional equivalent of [deleteByKeys()](./Adapter:-mass-methods#async-deletebykeyskeys). Its implementation:

```js
async genericDeleteByKeys(keys) {
  let processed = 0;
  for (let i = 0; i < keys.length; ++i) {
    const key = keys[i];
    const result = await this.deleteByKey(key);
    processed += typeof result == 'number' ? result : result ? 1 : 0;
  }
  return processed;
}
```

### `async genericCloneAllByParams(params, mapFn [, returnRaw])`

This method is a functional equivalent of [cloneAllByParams()](./Adapter:-mass-methods#async-cloneallbyparamsparams-mapfn--returnraw). Its implementation:

```js
async genericCloneAllByParams(params, mapFn, returnRaw) {
  params = this.cloneParams(params);
  params = this.addKeyFields(params, true);
  let processed = 0;
  while (params) {
    const result = await readList.getItems(this.client, params),
      items = result.items.map(item => this.fromDynamo(item, null, this.isDocClient ? 'raw' : 'db-raw'));
    processed += await this.cloneByKeys(items, mapFn, returnRaw);
    params = result.nextParams;
  }
  return processed;
}
```

### `async genericCloneByKeys(keys, mapFn [, returnRaw])`

This method is a functional equivalent of [cloneByKeys()](./Adapter:-mass-methods#async-clonebykeyskeys-mapfn--returnraw). Its implementation:

```js
async genericCloneByKeys(keys, mapFn, returnRaw) {
  let processed = 0;
  for (let i = 0; i < keys.length; ++i) {
    const key = keys[i];
    const result = await this.cloneByKey(key, mapFn, true, null, returnRaw);
    processed += typeof result == 'number' ? result : result ? 1 : 0;
  }
  return processed;
}
```

### `async genericMoveAllByParams(params, mapFn [, returnRaw])`

This method is a functional equivalent of [moveAllByParams()](./Adapter:-mass-methods#async-moveallbyparamsparams-mapfn--returnraw). Its implementation:

```js
async genericMoveAllByParams(params, mapFn, returnRaw) {
  params = this.cloneParams(params);
  params = this.addKeyFields(params, true);
  let processed = 0;
  while (params) {
    const result = await readList.getItems(this.client, params),
      items = result.items.map(item => this.fromDynamo(item, null, this.isDocClient ? 'raw' : 'db-raw'));
    processed += await this.moveByKeys(items, mapFn, returnRaw);
    params = result.nextParams;
  }
  return processed;
}
```

### `async genericMoveByKeys(keys, mapFn [, returnRaw])`

This method is a functional equivalent of [moveByKeys()](./Adapter:-mass-methods#async-movebykeyskeys-mapfn--returnraw). Its implementation:

```js
async genericMoveByKeys(keys, mapFn, returnRaw) {
  let processed = 0;
  for (let i = 0; i < keys.length; ++i) {
    const key = keys[i];
    const result = await this.moveByKey(key, mapFn, true, null, returnRaw);
    processed += typeof result == 'number' ? result : result ? 1 : 0;
  }
  return processed;
}
```

# How to use generic methods

There are two ways to do it:

1. Call them as needed.
2. Replace the existing method with a generic method.

The second approach updates the behavior of existing methods that rely on the overridden method.

The example that demonstrates two styles of overriding:

```js
const adapter = new Adapter({
  client,
  table: 'test',
  keyFields: ['name'],

  // ...

  // now comes the override #1:
  putAll: Adapter.prototype.genericPutAll
});

// now comes the override #2
adapter.getByKeys = adapter.genericGetByKeys;
```

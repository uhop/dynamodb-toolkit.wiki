This is a simple [Koa](https://koajs.com/) adapter for [Adapter](./Adapter).

# Constructor

The constructor takes the following parameters:

* `adapter` &mdash; a **required** instance of [Adapter](./Adapter) or an argument to create such adapter. See [Adapter's constructor](./Adapter#constructor) for details.
* `options` &mdash; an optional object. It is a plain object which is overlayed on top of a created `KoaAdapter` instance. It can include any properties. Usually, it defines the adapter's settings, override existing methods, and add new custom ones. See [settings](./KoaAdapter:-settings) what methods are provided to be overridden by the users.

# Methods

All these methods are provided for you. They are described in their respective sections but listed here for convenience:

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

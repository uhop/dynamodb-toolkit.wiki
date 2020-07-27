This document describes what user settings can be supplied to customize a [Koa](https://koajs.com/) adapter instance.

* [`augmentItemFromContext(item, ctx)`](#augmentitemfromcontextitem-ctx)
* [`augmentCloneFromContext(ctx)`](#augmentclonefromcontextctx)
* [`extractKeys(ctx [, forceQuery])`](#extractkeysctx--forcequery)
* [`namesToKeys(ctx, names)`](#namestokeysctx-names)

### `augmentItemFromContext(item, ctx)`

This method solves a simple problem: what if our object has one set of keys, while our URL (if we follow the REST cannons) has another one?
It allows us to update an item using an information from a context object.

The following parameters are supported:

* `item` &mdash; a **required** object to verify/update.
* `ctx` &mdash; a **required** [Koa context](https://koajs.com/#context) object.

It returns an augmented item.

The default implementation takes a context object and overrides any item's properties with properties of [ctx.params](https://github.com/koajs/router/blob/master/API.md#url-parameters). So if we have an object `{planet: 'Mars', ...}`, yet we are storing it using the route `/planets/:planet` with URL `/planets/Earth`, "Earth" would override "Mars" in the object.

### `augmentCloneFromContext(ctx)`

This method takes a context object and returns a function. That function takes an item, transforms it, and returns a new object. Usually, such context-specific transformation is required for cloning/copying and moving/renaming.

The following parameters are supported:

* `ctx` &mdash; a **required** [Koa context](https://koajs.com/#context) object.

It returns a function with the following parameters:

* `item` &mdash; a **required** object to verify/update.

That function should return a transformed item.

The default implementation takes a request body from the context object (it is assumed that it is already converted from JSON to a JavaScript object) and overrides any item's properties with it. So if we want to copy all Mars-related objects to Venus, we just use `{planet: 'Venus'}` as a payload: the property `planet` will be replaced keeping other properties the same, while copying.

### `extractKeys(ctx [, forceQuery])`

This method takes a list of names and converts them to the item's keys.

The following parameters are supported:

* `ctx` &mdash; a **required** [Koa context](https://koajs.com/#context) object.
* `forceQuery` &mdash; an optional boolean. If truthy, the list of names should be extracted from [ctx.query](https://koajs.com/#request-query). Otherwise, for PUT and POST methods it will be extracted from a body, which should be an array of string names.

It returns an array of key objects.

The default implementation determines the source of names:

* If it is PUT or POST method and `forceQuery` is not `true`, it is a body.
  * The body should be an array of strings.
* Otherwise, it is the query parameter `names`.
  * `names` should be a comma-separated list of names, which will be transformed into an array of strings.

Then it calls `namesToKeys()` and returns its result.

### `namesToKeys(ctx, names)`

This method converts an array of names to an array of key objects.

The following parameters are supported:

* `ctx` &mdash; a **required** [Koa context](https://koajs.com/#context) object.
* `names` &mdash; a **required** array of strings.

It returns an array of key objects.

The default implementation just returns a list of objects as `{name}`.

As an example let's create a function for our [Fictional planets](./Adapter:-general-ideas#example-fictional-planets):

```js
namesToKeys(ctx, names) {
  const planet = ctx.params.planet || ctx.query.planet,
    country = ctx.params.country || ctx.query.country;
  if (planet && country) {
    // we want to list cities of a country
    return names.map(name => ({planet, country, city: name}));
  }
  if (planet) {
    // we want to list countries on a planet
    return names.map(name => ({planet, country: name}));
  }
  // otherwise we want to list planets
  return names.map(name => ({planet: name}));
}
```

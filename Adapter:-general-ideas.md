Make sure to read [General ideas](./General-ideas) first to understand what problems the toolkit wants to solve.

The toolkit comes with numerous low-level utilities, which will support the user all the way even with the existing code.
[Adapter](./Adapter) is a middle-level facility:

* It is built on low-level utilities.
* It provides a set of opinionated high-performant APIs.
* It serves as a foundation for REST APIs. See [KoaAdapter](./KoaAdapter).
* It is what is usually used for writing data-processing utilities.

This document describes accepted conventions and design decisions.

# Data format

Internally DynamoDB uses a specific data format, which is explained in the documentation. For example, see [getItem()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#getItem-property). There is a way to convert this "database format" into a regular JSON-like data structure and back. While it is possible to work with the native format, it is pretty cumbersome, and frequently we have to marshall our data back and forth. So we deal at least with two different data representations expressed as various JSON-like data structures.

Working with data the user discovers pretty quickly that the database data representation and the user-land data representation should be different. The former should frequently include "technical fields", which are constants or derived from other fields. You will see examples of it below and throughout the documentation.

## Example: fictional planets

Imagine that we have a set of planets, which can have multiple countries each, and each country can have multiple cities. We want to list all planets, countries, and cities alphabetically, and in the reverse order too. And we want to be very efficient at that.

We can easily achieve that creating a database table with the following keys:

* `planet` &mdash; our canonical planet name as a partition key.
* `key` &mdash; a compound sort key:
  * Every planet will have a record with planet-specific information as a payload and a key `'P'`.
  * Every country will have an entry with a key like that: `'C countryName'`.
    * Examples: `'C Spain'`, `'C Vietnam'`.
  * Every city will have an entry with a key like that: `'S countryName#cityName'`.
    * Examples: `'S France#Paris'`, `'S New Zealand#Auckland'`.
    * We assume here that `#` is not part of any country or city name. If it is, we should either use a different symbol or encode names to avoid our delimiter. Usually [encodeURIComponent](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/encodeURIComponent) does the trick.

Now if we want to list all countries on a planet, we can do a request like that (pseudo-code):

* `planet = 'Earth' AND begins_with(key, 'C ')`

Now we can use the efficient [query()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#query-property) to list countries alphabetically. If we want the reversed order, we can specify `ScanIndexForward: false` in our `params`.

How to list all cities of a country alphabetically? The same way. The example for Spain:

* `planet = 'Earth' AND begins_with(key, 'S Spain#')`

All country-city pairs ordered by countries first then by cities?

* `planet = 'Earth' AND begins_with(key, 'S ')`

How to list all planets? Now we have a problem. We can't. In order to do it we have to create an index like that:

* `-t` &mdash; a partition key. This is an artificial value, which is always set to, say, 1. We'll take care of that when creating objects.
* `planet` &mdash; a sort key, which is already existing property.

(It is a convention to use a distinctive prefix, like a dash `-`, for technical fields. `dynamodb-toolkit` does not force us to do so, it is just a good convention).

Now we can list all planets alphabetically (pseudo-code):

* `'-t' = 1`

We can add more indices to order/search our objects differently, but it will lead to more technical fields. For example, imagine that we want to introduce a simple substring search in certain fields. DynamoDB can do it with `FilterExpression` and `contains()` function. The problem is it is case-sensitive. What if we want the case-insensitive search? One way to do it is to duplicate a field and lower-case it and do the same with a search value. More technical fields.

Those technical fields make sense at the database level, but pollute our object at the user-land level.

Additionally, we have different representations for our objects (skipping the native representation for simplicity):

* Planets:
  * In DB (database) we have: `{planet: 'Earth', key: 'D', '-t': 1 /* more planet-specific data */}`
  * In UL (user-land) we want: `{planet: 'Earth', /* more planet-specific data */}`
* Countries:
  * DB: `{planet: 'Earth', key: 'C Ethiopia' /* more country-specific data */}`
  * UL: `{planet: 'Earth', country: 'Ethiopia' /* more country-specific data */}`
* Cities:
  * DB: `{planet: 'Earth', key: 'S Peru#Lima' /* more city-specific data */}`
  * UL: `{planet: 'Earth', country: 'Peru', city: 'Lima' /* more city-specific data */}`

(As you can see we have `-t` defined only for planets. It means that our `-t`/`planet` index will list only planet records ignoring the rest. If we want to create more indices for different types of records we should do it by creating technical keys with different names).

## Three data representations

Now we are ready: `Adapter` works with three types of objects:

* `db-raw` &mdash; the native DynamoDB data format.
* `raw` &mdash; a JSON-like representation of an object saved in a database. Essentially the same format [AWS.DynamoDB.DocumentClient](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB/DocumentClient.html) works with.
* `ul` &mdash; the user-land data format we want to work with.

By default `Adapter` works with the user-land representation receiving and returning data in that format. It is possible to request a different format. Methods that can do that usually accept an argument called `returnRaw`, which is an optional string. Its values can be:

* `"db-raw"` &mdash; we want an object in the native format, usually for efficiency.
* `"raw"` &mdash; we want a database object.
* Otherwise, we want a user-land object.

When `Adapter` is defined, the user can supply `prepare()`, `prepareKey()`, and `revive()` methods, which effectively convert to `raw` form the user-land and from `raw` to the user-land respectively.

Conversions:

| From | To | Item action | Key action |
|:-----|:---|:------------|:-----------|
| `db-raw` | `raw` | [`unmarshall()`](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB/Converter.html#unmarshall-property) | [`unmarshall()`](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB/Converter.html#unmarshall-property) |
| `raw` | user-land | [`revive()`](./Adapter:-settings#reviverawitem--fields) | [`revive()`](./Adapter:-settings#reviverawitem--fields) |
| user-land | `raw` | [`prepare()`](./Adapter:-settings#prepareitem--ispatch) | [`prepareKey()`](./Adapter:-settings#preparekeykey--index) |
| `raw` | `db-raw` | [`marshall()`](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB/Converter.html#marshall-property) | [`marshall()`](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB/Converter.html#marshall-property) |

As you can see `db-raw` to `raw` and back are purely technical transformations, while `raw` to the user-land and back may involve an arbitrary user-defined data restructuring.

_**Note**: `Adapter` can work with [AWS.DynamoDB](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#constructor-property) and [AWS.DynamoDB.DocumentClient](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB/DocumentClient.html) clients. The latter works "natively" with `raw` data converting it to/fro `db-raw` automatically. Requesting `db-raw` format from `DocumentClient` will require an additional conversion reducing the performance._

## Indicating representation

In order to signal what representation is used for an incoming object, `Adapter` provides two wrappers/base classes:

* [Adapter.DbRaw](./Adapter#dbraw) for data in `db-raw` format.
* [Adapter.Raw](./Adapter#raw) for data in `raw` format.
* Otherwise, an object is assumed to be in the user-land format.

# General behavior

Almost all methods are asynchronous and return promises. It allows the user to write efficient asynchronous code. Callbacks are effectively eliminated. Welcome to the 21st century!

In the normal course of actions, a method returns a documented value. In the case of a failure, it throws an error returning nothing.

# Common arguments

## `key`

An object that represents a key. Usually, it has one or two properties &mdash; a required partition key and an optional sort key. When `Adapter` is defined, the user can supply `keyFields` (an array of key names), `prepareKey()` (converts from the user-land to a `raw` key object), and `restrictKey()` (removes unwanted properties from a `raw` key).

Unless documented otherwise, a key object can be in `db-raw` or `raw` format. See how to [indicate its representation](#indicating-representation) above.

## `keys`

This is an array of keys (see `key` above). It is used by some mass methods.

## `fields`

An optional string, which is a comma-separated list of property names, or an array of property names we want to retrieve. Compound names are allowed, components are separated by `.` (dot). Example:

```js
// "raw" data
const data = {
  a: 1,
  b: {c: 2, d: 3}
  e: {}
};

const fields = 'a, b.c, e.f';

// it will retrieve:
const result = {
  a: 1,
  b: {c: 2}
};
```

If not specified or falsy, all fields will be returned (usually technical fields are removed).

## `params`

Most DynamoDB methods accept so-called `params` argument, which defines many generic parameters: a table name, the way to traverse data, a key for individual objects, various expressions (key, filter, projection), technical data (names and values used in those expressions), and so on. All those properties affect how the information is selected, retrieved, or stored. See the documentation on [CRUD methods](./Adapter:-CRUD-methods) to learn what properties can be specified.

`Adapter` consistently uses `params` as well in many methods. If you see that name, you know what it is.

If it is not specified, it is assumed an empty object. `Adapter` always forces a table name it is created with.

## `item`

This is an object to save to the database. Unless documented otherwise, it can be in `db-raw` or `raw` format. See how to [indicate its representation](#indicating-representation) above.

For PATCH-type operations, an object may have a special format described in [patching](./Patching).

## `items`

This is an array of items (see `item` above) to save to the database. It is used by some mass methods.

## `force`

This is a flag used for PUT-type operations. If it is present and truthy, an operation will force writing and can override existing objects or create new ones. If it is not present usually an operation will be performed only on existing objects.

## `returnRaw`

Described above in [Data representations](#three-data-representations).

## `ignoreIndirection`

This is a flag used for GET-type operations. If it is truthy, an operation will ignore that an index is indirect and return an item as is.

## `mapFn`

This is a function that takes an object, transforms it, and returns another object suitable for writing to the database. The function can inspect what type of object is received &mdash; see [`item`](#item) above. Usually, a method has another argument &mdash; [`returnRaw`](#returnraw) described above, which forces the input object to a specified format. The function can return the new object in any format.

## `options`

This optional object argument is used by some mass methods. It may have the following optional properties:

* `consistent` &mdash; a boolean property to indicate consistent reads. Default: `false`.
* `descending` &mdash; a boolean property to indicate a reversed traversal. Default: `false`.
* `filter` &mdash; a string for filtering, which is usually implemented as a substring search. Default: none.
* `fields` &mdash; a string of fields for subsetting. See [fields](#fields) above for details. Default: none.
* `offset` &mdash; a number from 0, where to start listing items. Default: 0.
* `limit` &mdash; a number from 1 to 100 indicating how many items to retrieve.

Not all methods use all properties.

## `index`

This is the name of an index as a string. It is used while iterating over objects by some mass methods.

# Batch methods

[Batch methods](./Adapter:-batch-methods) are used to generate objects, which can be consumed by batches and transactions. They all named like `makeXXX()`, e.g, `makeGet()` or `makeCheck()`.

# CRUD methods

[CRUD methods](./Adapter:-CRUD-methods) work on individual items. They organized using the REST paradigm, which is reflected in their names. Usually, they support the same semantics: `getXXX()` retrieves an object, `post()` creates a new object, `putXXX()` and `patchXXX()` update an existing object, and so on.

`Adapter` provides common implementations for more higher-level operations: clone/copy and move/rename.

# Mass methods

[Mass methods](./Adapter:-mass-methods) are patterned on CRUD methods but work with multiple items at once.

The idea of most mass methods is to select a group of items and perform the same operation on all of them. The selection is usually done using two techniques:

* a specially crafted `params` argument.
* a list of keys to be processed.

Example: a user listed a number of items using a table. Now she wants to narrow it down with a substring search &mdash; that can be done by updating a `params` argument. Or she decided to select a few items manually &mdash; that can be done by building a list of keys.

Methods that implement the first technique are usually called `xxxAllByParams()`. Methods that implement the same technique but build `params` out of other arguments, like `options`, are usually called `xxxAll()`. Methods that implement the second technique are usually called `xxxByKeys()`.

Mass methods are usually about efficiency and may cut some corners for speed. They rarely use transactions, or do consistency checks, relying on batch operations.

# Generic methods

[Generic methods](./Adapter:-generic-methods) are implemented in terms of other methods. For example, most mass methods can be implemented with loops and individual (CRUD) methods. Such implementations could be slow, but it will have the same consistency guarantees as CRUD methods. In some cases, the user can prefer to use them instead of performance-optimized methods.

# Utilities

Adapter-specific [utilities](./Adapter:-utilities) are used in its implementation and can help the user to create their own algorithms. Most of them are data-conversion helpers.

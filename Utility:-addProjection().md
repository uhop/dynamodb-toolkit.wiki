This utility is used to update a `params` object with `ProjectionExpression` built from parameters.

# How to use

The utility takes the following properties:

```js
// signature
const addProjection = (params, fields, projectionFieldMap, skipSelect, separator = '.') => { /*...*/ };
```

It can be included like that:

```js
const addProjection = require('dynamodb-toolkit/utils/addProjection');
```

Example:

```js
const addProjection = require('dynamodb-toolkit/utils/addProjection');

// ...

params = addProjection(params,
  'planet, country, data.population, data.capital',
  {country: 'key', city: 'key'}
);
// now params contains the correct projection
```

# Arguments

The following parameters are supported:

* `params` &mdash; a **required** `params` object, which will be modified.
* `fields` &mdash; an optional string or an array of strings. It should be a comma-separated list of [paths](./Path) or an array of paths.
  * Only these fields will be transferred from the database taking into account potential renamings.
  * If this parameter is falsy, `params` will be returned unchanged.
* `projectionFieldMap` &mdash; an optional object. Its keys correspond to top-level user-land property names (no paths are allowed), while the corresponding values are set to a field name in the database, which will have the requested property. See [Adapter.projectionFieldMap](./Adapter:-settings#projectionfieldmap) for more details.
  * If falsy, no translation is performed.
* `skipSelect` &mdash; an optional boolean. If it is falsy (e.g., not present) the utility sets `params.Select` to `SPECIFIC_ATTRIBUTES`.
  * While [DynamoDB.scan()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#scan-property) and [DynamoDB.query()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#query-property) require this property, methods of an individual retrieval (like [DynamoDB.getItem()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#getItem-property)) fail, when it is present.
* `separator` &mdash; an optional string. This is a separator to split paths. The default: `'.'` &mdash; the dot.

# Behavior and the returned value

The utility adds projections to `params` and returns the same `params` object. In doing so, it will update `ProjectionExpression`, `ExpressionAttributeNames`, and `Select` property (if `skipSelect` is not set). If those properties do not exist, they will be created.

It doesn't inspect existing settings, so it is possible that the same names will be listed in `ProjectionExpression` and `ExpressionAttributeNames` more than once. It is up to the user to avoid it.

When generating new names in the properties, the utility uses `pj` as a prefix and a unique number as a suffix. A number starts with the total number of names in `ExpressionAttributeNames` and incremented after that. This simple algorithm ensures that subsequent applications of `addProjection()` do not override each other.

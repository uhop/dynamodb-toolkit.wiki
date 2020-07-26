Adapter-specific utilities are used in its implementation and can help the user to create their own algorithms. Most of them are data-conversion helpers.

The naming conventions and practically all arguments are described in [Adapter: general ideas](./Adapter:-general-ideas).

* [`makeParams(options [, project [, params [, skipSelect]]])`]()
* [`cloneParams(params)`]()
* [`cleanGetParams(params)`]()
* [`checkExistence(params [, invert])`]()
* [`makeListParams(options, project, item [, index])`]()
* [`addKeyFields(params [, skipSelect])`]()
* [`convertTo(item [, ignoreSpecialTypes])`]()
* [`convertFrom(item [, ignoreSpecialTypes])`]()
* [`fromDynamo(item [, fields [, returnRaw]])`]()
* [`toDynamo(item)`]()
* [`toDynamoKey(key [, index])`]()
* [`fromDynamoRaw(item)`]()
* [`toDynamoRaw(item)`]()
* [`async validateItems(items [, isPatch])`]()

### `makeParams(options [, project [, params [, skipSelect]]])`

This method builds a new `params` object based on `options` using the optional argument `params`. The following parameters are supported:

* `options` &mdash; a **required** object. The method may use all possible properties of [options](./Adapter:-general-ideas#options).
* `project` &mdash; an optional boolean. If truthy, a `ProjectionExpression` will be added.
* `params` &mdash; an optional `params` object, which serves as a foundation. See [params](./Adapter:-general-ideas#params) for more details.
* `skipSelect` &mdash; an optional boolean. If truthy, no `Select` property is set. It is required for certain DynamoDB methods.

It returns a new `params` object.

### `cloneParams(params)`

This method creates a copy of its argument and sets a table name. The following parameters are supported:

* `params` &mdash; a **required** `params` object, which will be cloned. See [params](./Adapter:-general-ideas#params) for more details.

It returns a new `params` object.

### `cleanGetParams(params)`

This method cleans its argument from properties that make no sense for GET operations. Specifically, it removes `ConditionExpression`.

The method is used in methods, which perform GET and PUT operations sharing the same `params` object, like `cloneXXX()` or `moveXXX()`.

The following parameters are supported:

* `params` &mdash; a **required** `params` object, which will be processed. See [params](./Adapter:-general-ideas#params) for more details.

It returns a new `params` object.

### `checkExistence(params [, invert])`

This method generates a new `params` object by adding an existence check to an existing `params`. This way an operation can ensure that it doesn't override an existing item, or works with an existing object.

The following parameters are supported:

* `params` &mdash; a **required** `params` object, which will be processed. See [params](./Adapter:-general-ideas#params) for more details.
* `invert` &mdash; an optional boolean. If truthy, a check for non-existence will be generated. Otherwise, a check for existence.

It returns a new `params` object.

### `makeListParams(options, project, item [, index])`

This method generates a `param` object suitable for mass operations. The following parameters are supported:

* `options` &mdash; a **required** object. The method may use all possible properties of [options](./Adapter:-general-ideas#options).
* `params` &mdash; an optional `params` object, which serves as a foundation. See [params](./Adapter:-general-ideas#params) for more details.
* `item` &mdash; an object used by user-specified `Adapter.prepareListParams()` to build `params` that properly list objects. It can be anything accepted by the said method.

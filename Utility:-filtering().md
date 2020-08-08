This utility creates a `params` object set to filter objects for a substring.

# How to use

The utility takes the following properties:

```js
// signature
const filtering = (filter, searchable, options = {}) => { /*...*/ };
```

It can be included like that:

```js
const filtering = require('dynamodb-toolkit/utils/filtering');
```

Example:

```js
const filtering = require('dynamodb-toolkit/utils/filtering');

// ...

const params = filtering('son', {firstName: 1, lastName: 1});
```

# Arguments

The following parameters are supported:

* `filter` &mdash; a **required** string. The function will set up `params` to search for it as a substring in the given fields.
* `searchable` &mdash; a **required** object. See [Adapter's searchable](./Adapter:-settings#searchable) for more details.
* `options` &mdash; an optional object. The default: `{}`. The following optional properties are supported:
  * `fields` &mdash; a string or an array of fields to return. It restricts what fields will be searched. See [fields](./Adapter:-general-ideas#fields) for more details.
  * `prefix` &mdash; a string, which serves as a prefix for technical searchable fields. The default: `'-search-'`. See [Adapter's searchablePrefix](./Adapter:-settings#searchableprefix) for more details.
  * `params` &mdash; a DynamoDB's `params` object to be modified. The default: `{}`.
  * `isDocClient` &mdash; a boolean flag. It is used to form an expression attribute value in a proper format. If it is truthy a [DocumentClient](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB/DocumentClient.html)'s format is assumed. Otherwise, the native DynamoDB data format will be used. The default: `false`.
  * `preserveCase` &mdash; a boolean flag. If truthy `filter` is not lower-cased for a substring search. The default: `false`.

# Behavior and the returned value

The utility returns a `params` object with `FilterExpression` set to filter items according to the parameters. It will update `ExpressionAttributeNames` (using `sr` prefix) and `ExpressionAttributeValues` (using `flt` prefix) accordingly.
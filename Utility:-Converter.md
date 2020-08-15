This module is an alternative implementation of [DynamoDB's Converter](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB/Converter.html).

# How to use

See [DynamoDB's Converter](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB/Converter.html) for details on API.

It can be included like that:

```js
const Converter = require('dynamodb-toolkit/utils/converter');
```

Example:

```js
const {marshall, unmarshall} = require('dynamodb-toolkit/utils/converter');

// ...

const original = {a: 1, b: true, c: null, d: 'abc', e: [{f: 0}]};
const dbRaw = marshall(original);
const roundTrip = unmarshall(dbRaw);
```

# Arguments

See [DynamoDB's Converter](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB/Converter.html) for details on arguments.

# Behavior and the returned value

See [DynamoDB's Converter](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB/Converter.html) for more details.

The differences with the reference implementation:

* `options`:
  * `wrapNumbers` is not supported.
  * `output()` (and `unmarshall()` by transition) recognizes `useArraysForSets`. If it is truthy, database sets (NS, BS, SS) will be returned as a simple array. Otherwise it will be a [set](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set) instance.
* [JavaScript's sets](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set) will be converted to database sets (NS, BS, SS) depending on the type of the first items.
  * Empty sets will be coded as `null` because we cannot automatically determine their type.

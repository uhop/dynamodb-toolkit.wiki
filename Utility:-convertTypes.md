This module defines two helper functions to convert values from `raw` to `db-raw` and back (see [data representations](./Adapter:-general-ideas#three-data-representations)).

The functions provide an additional layer on top of `marshall()` and `unmarshall()` of [converter](./Utility:-Converter) and [DynamoDB's Converter](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB/Converter.html).

# How to use

The following interface is provided:

```js
const defaultOptions = {convertEmptyValues: false, wrapNumbers: false};

// signatures
const convertFrom = (converter, item, useType, options = defaultOptions) => { /*...*/ };
const convertTo = (converter, item, useType, options = defaultOptions) => { /*...*/ };
```

It can be included like that:

```js
const convertTypes = require('dynamodb-toolkit/utils/convertTypes');
```

Example:

```js
const {convertFrom, convertTo} = require('dynamodb-toolkit/utils/convertTypes');
const converter = require('dynamodb-toolkit/utils/converter');
// const converter = AWS.DynamoDB.Converter;

// ...

const original = {a: 1, b: true, c: null, d: 'abc', e: [{f: 0}]};
const dbRaw = convertTo(converter, original);
const roundTrip = convertFrom(converter, dbRaw);
```

# Arguments

The following parameters are supported:

* `converter` &mdash; a **required** object that implements the interface of [DynamoDB's Converter](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB/Converter.html), e.g., [converter](./Utility:-Converter).
  * `convertTo()` uses `marshall()`.
  * `convertFrom()` uses `unmarshall()`.
* `item` &mdash; a **required** data object to be converted.
  * `convertTo()` converts TO the native database representation (`db-raw`) from `raw`.
  * `convertFrom()` converts FROM the native database representation (`db-raw`) to `raw`.
* `useTypes` &mdash; an optional dictionary, where keys are paths, and the corresponding values are one of three strings: `'NS'`, `'BS'` or `'SS'`. It is assumed that data values will be arrays, which should be converted to/from database sets. The default: none.
* `options` &mdash; an optional object for `converter`'s methods. See [converter](./Utility:-Converter) for more details. The default is defined above.

# Behavior and the returned value

These functions exist mostly to automate the conversion of arrays (numbers, strings, or buffers) to and from database sets. The latter provides a more compact data format and allows set-specific operations.

It is worth noting that they are used only with [AWS.DynamoDB](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html) clients and not used with [AWS.DynamoDB.DocumentClient](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB/DocumentClient.html).
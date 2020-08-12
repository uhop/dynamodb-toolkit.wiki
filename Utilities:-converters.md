The following utilities dealing with conversions to/from the [native DynamoDB format](./General-ideas#database-layer):

* [Converter](./Utility:-Converter) &mdash; an alternative implementation of [DynamoDB's Converter](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB/Converter.html).
* [convertTypes](./Utility:-convertTypes) &mdash; a module to convert between `raw` and `db-raw` formats (see [three data representations](./Adapter:-general-ideas#three-data-representations)).

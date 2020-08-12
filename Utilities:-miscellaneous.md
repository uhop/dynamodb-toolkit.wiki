The following miscellaneous utilities are available:

* Conversions to/from the [native DynamoDB format](./General-ideas#database-layer):
  * [Converter](./Utility:-Converter) &mdash; an alternative implementation of [DynamoDB's Converter](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB/Converter.html).
  * [convertTypes](./Utility:-convertTypes) &mdash; a module to convert between `raw` and `db-raw` formats (see [three data representations](./Adapter:-general-ideas#three-data-representations)).
* Time:
  * [backoff()](./Utility:-backoff()) &mdash; implements the [exponential backoff and jitter algorithm](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/).
  * [sleep()](./Utility:-sleep()) &mdash; sleeps for a given number of milliseconds.
* Math:
  * [random](./Utility:-random) &mdash; helpers to generate random numbers.
* Asynchronous processing:
  * [seq()](./Utility:-seq()) &mdash; calls an asynchronous function sequentially for an array with an optional delay between them.
* Fields:
  * [normalizeFields()](./Utility:-normalizeFields()) &mdash; converts a string of paths to an array, updates paths using a projection map.

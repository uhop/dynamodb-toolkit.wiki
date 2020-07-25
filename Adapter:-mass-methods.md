Individual methods are building blocks or a REST-like API, which manipulate individual objects. Internally they use [batch methods](./Adapter:-batch-methods) to generate transactions or call corresponding DynamoDB methods directly.

* [`async getByKey(key [, fields [, params [, returnRaw]]])`](#async-getbykeykey--fields--params--returnraw)
* [`async get(key [, fields [, params [, returnRaw]]])`](#async-getkey--fields--params--returnraw)
* [`async post(item)`](#async-postitem)
* [`async put(item [, force [, params]])`](#async-putitem--force--params)
* [`async deleteByKey(key [, params])`](#async-deletebykeykey--params)
* [`async delete(key [, params])`](#async-deletekey--params)
* [`async patchByKey(key, item [, params])`](#async-patchbykeykey-item--params)
* [`async patch(item [, params])`](#async-patchitem--params)
* [`async cloneByKey(key, mapFn [, force [, params [, returnRaw]]])`](#async-clonebykeykey-mapfn--force--params--returnraw)
* [`async clone(item, mapFn [, force [, params [, returnRaw]]])`](#async-cloneitem-mapfn--force--params--returnraw)
* [`async moveByKey(key, mapFn [, force [, params [, returnRaw]]])`](#async-movebykeykey-mapfn--force--params--returnraw)
* [`async move(item, mapFn [, force [, params [, returnRaw]]])`](#async-moveitem-mapfn--force--params--returnraw)

### `async getByKey(key [, fields [, params [, returnRaw]]])`

This method retrieves an object by its key. The following parameters are supported:

* `key` &mdash; a required object, which contains necessary keys as properties.
* `fields` &mdash; an optional string or object that defines a list of fields to be retrieved from a database. If it is falsy, all non-technical fields will be retrieved. Otherwise, it can be one of two:
  * String with comma-separated field names.
  * Array of field names as strings.
* `params` &mdash; an optional `params` object as it is defined by [getItem()](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html#getItem-property). It can be used to specify additional conditions, indices, and other pertinent technical or logical parameters.
* `returnRaw` &mdash; an optional string as defined in [Adapter: general ideas](./Adapter:-general-ideas).
  * If it is `"db-raw"`, an object will be returned in the so-called [database format](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Programming.LowLevelAPI.html). In most cases, data in this format is used, when you want to write it right back without many modifications and want to save on conversions.
  * If it is `"raw"`, an object will be converted from the database format, but not "revived" (see: [Adapter: settings](./Adapter:-settings)). Again, usually, it is used when data is going to updated only slightly and written back to a database.
  * Otherwise, it is will be converted to the user-space object.

The method returns a requested object or `undefined` if it was not found.


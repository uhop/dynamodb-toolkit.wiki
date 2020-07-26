Generic methods are implemented in terms of other methods. For example, most mass methods can be implemented with loops and individual methods. Such implementations could be slow, but it will have the same consistency guarantees as individual methods. In some cases, the user can prefer to use them instead of performance-optimized methods.

The naming conventions and practically all arguments are described in [Adapter: general ideas](./Adapter:-general-ideas).

* Exisiting individual methods:
  * [`async get(key [, fields [, params [, returnRaw]]])`](./Adapter:-individual-methods#async-getkey--fields--params--returnraw)
  * [`async delete(key [, params])`](./Adapter:-individual-methods#async-deletekey--params)
  * [`async patch(item [, params])`](./Adapter:-individual-methods#async-patchitem--params)
  * [`async cloneByKey(key, mapFn [, force [, params [, returnRaw]]])`](./Adapter:-individual-methods#async-clonebykeykey-mapfn--force--params--returnraw)
  * [`async clone(item, mapFn [, force [, params [, returnRaw]]])`](./Adapter:-individual-methods#async-cloneitem-mapfn--force--params--returnraw)
  * [`async moveByKey(key, mapFn [, force [, params [, returnRaw]]])`](./Adapter:-individual-methods#async-movebykeykey-mapfn--force--params--returnraw)
  * [`async move(item, mapFn [, force [, params [, returnRaw]]])`](./Adapter:-individual-methods#async-moveitem-mapfn--force--params--returnraw)
* Existing mass methods:
  * [`async getAll(options, item [, index [, returnRaw]])`](./Adapter:-mass-methods#async-getalloptions-item--index--returnraw)
  * [`async deleteAll(options, item [, index])`](./Adapter:-mass-methods#async-deletealloptions-item--index)
  * [`async cloneAll(options, mapFn, item [, index [, returnRaw]])`](./Adapter:-mass-methods#async-clonealloptions-mapfn-item--index--returnraw)
  * [`async moveAll(options, mapFn, item [, index [, returnRaw]])`](./Adapter:-mass-methods#async-movealloptions-mapfn-item--index--returnraw)
* Alternative implementations described in this document:
  * [``](#)
  * [``](#)
  * [``](#)
  * [``](#)
  * [``](#)
  * [``](#)

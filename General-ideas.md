[DynamoDB](https://docs.aws.amazon.com/AWSJavaScriptSDK/latest/AWS/DynamoDB.html) has a relatively steep learning curve: individual operations, batches, transactions, mass operations, a specific encoding of data objects, no obvious way to do many "normal" database operations like joins, sorting, paging, and so on. Over time certain "patterns" emerge, which are usually manifest themselves in a seemingly the same repeated code and the "dreaded" cut-and-paste. These "patterns" can outweigh and obscure a business logic, which is generally unacceptable.

The toolkit is meant to simplify creating data processing utilities and REST APIs using the best practices. It doesn't shield a developer from learning DynamoDB but provides numerous light-weight helpers with reasonable defaults.

# Data format

DynamoDB is a NoSQL key/value database without a fixed schema. Keys can be a singular hashable value or a combination of a hashable value and a sortable/orderable value. The latter provides the only way to retrieve objects in an ordered fashion. A related data can be an arbitrary JSON-like object.

While programmers like to use JSON-like data objects, DynamoDB requires them to be specially encoded in a proprietary way. This way a simple structure like that:

```json
{
  "a": 1.2,
  "b": "abc",
  "c": [
    {
      "d": false,
      "e": null
    }
  ]
}
```

should be represented like that:

```json
{
  "a": {"N": "1.2"},
  "b": {"S": "abc"},
  "c": {
    "L": [
      {
        "M": {
          "d": {"BOOL": false},
          "e": {"NULL": true}
        }
      }
    ]
  }
}
```

The toolkit transcode values automatically when writing them to a database and back when they are retrieved. Most methods and functions deal with a straight JSON unless it is noted explicitly.

# Special data types

DynamoDB provides several extensions of JSON data types:

* `B` &mdash; a buffer of binary data (currently not supported by the toolkit directly).
* Sets:
  * `BS` &mdash; a set of buffers (see above).
  * `NS` &mdash; a set of numbers.
  * `SS` &mdash; a set of strings.

A set is a collection of unique objects of the same type. It has three advantages over an array of objects, which can be used to represent a set:

* The uniqueness of items is enforced.
* The representation is more compact because there is no need to specify a type for each item.
* There is a logical operation to check if a set has a certain value in it. There is no search operation for an array.

The toolkit allows to specify an internal type to use instead of an array on a property basis.

# Technical properties

In some cases data objects when in a database may have additional dependent properties which are purely technical and do not have much value to be retrieved. One example would be searchable fields which are copies of some other fields but lowercased or uppercased &mdash; this way we can search them simulating a case-insensitive search. Another example would be technical fields which are used to build an index on &mdash; this way only objects with such field present will be indexed and that is the only way to retrieve the same objects in a different order, e.g., sorted by a different set of fields.

The toolkit has provisions for create such technical fields which exist only at a database level and do not exposed outside.

# Subsetting

A subsetting is a common performance optimization techniques when a developer can specify what properties to retrieve instead of retrieving the whole object. For big objects or when retrieving a number of objects at once the performance improvement can be substantial.

The toolkit allows to specify what fields to retrieve for all "get"-like operations. Usually it is an argument called "fields" which is a string of comma-separated property names. If it is empty, not specified, or otherwise falsy, all fields are going to be retrieved.

# Mass operations

Significant speed ups can be achieved when processing data en mass: reading, writing, deleting multiple objects at once by their keys or scanning/querying a database to retrieve a number of desired objects satisfying a certain criteria.

The toolkit provides a full set of such operations. At a low-level end of the spectrum it supports batches and transactions.

# Patching

Frequently we need to update a small number of properties rather than the whole object. Patching operates only on changed fields significantly reducing the network overhead.

The toolkit provides patching out of the box. A developer can update even embedded fields deep inside of a JSON-like data object.

# Paging

When reading in multiple objects for security and performance reasons we should restrict how many objects can be retrieved at once. Frequently on a user side of a web application it is implemented as a paged table or list.

The toolkit provides paging out of the box and can implement it with an arbitrary `params` object.

# Low-level bridge

The toolkit can consume and produce DynamoDB-specific structures. There are utilities that intentionally low-level so a developer can implement what is required in the most efficient way still using a convenience of various helpers provided by the toolkit.
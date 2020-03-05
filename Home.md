This toolkit is a no-dependency micro-library for [AWS DynamoDB](https://aws.amazon.com/dynamodb/) to build compact efficient RESTful APIs and high-performance command-line utilities.

The main object is [Adapter](./Adapter). That's all you need to write a command-line utility.

If you writing a RESTful HTML server, you can benefit from framework-specific adapters:

* [Koa](https://koajs.com/) &mdash; [KoaAdapter](./KoaAdapter).
* *More to come. Pull requests for your favorite web frameworks are welcome!*

At any point, you can go low-level and use supplied utilities directly:

* *TBD*

If you want to learn how some things are done do not hesitate to inspect the source code, especially the tests and utilities.

Some people wonder why I didn't provide a classic ORM. *TBD*
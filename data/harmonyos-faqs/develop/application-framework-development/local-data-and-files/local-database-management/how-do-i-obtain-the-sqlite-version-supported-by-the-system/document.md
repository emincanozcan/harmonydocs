# How do I obtain the SQLite version supported by the system?

The current SQLite version is 3.40.1. The SQLite version is built in HarmonyOS, with RDB APIs encapsulated. Currently, you cannot reference the latest SQLite version.

Instead of using SQLite, you are advised to use a higher level API [@ohos.data.relationalStore](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-data-relationalstore), which provides APIs for adding, deleting, modifying, and querying data and directly runs SQL statements passed in to handle complex data operations based on the SQLite component.

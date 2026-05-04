# Regarding relationalStore.RdbStore, how do I query a database? Do I need to create a child thread to query the database?

You can use [query](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-data-relationalstore-rdbstore#query10) provided by the [@ohos.data.relationalStore](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-data-relationalstore) module to query the database. This API is asynchronous, and you do not need to start a child thread for querying the database.

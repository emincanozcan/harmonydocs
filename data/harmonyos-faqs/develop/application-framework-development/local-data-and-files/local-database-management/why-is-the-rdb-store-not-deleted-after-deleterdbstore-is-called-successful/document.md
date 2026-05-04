# Why is the RDB store not deleted after deleteRdbStore() is called successful?

If a custom path is set in **StoreConfig** when an RDB store is created, the RDB store can be deleted only by [deleteRdbStore10+](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-data-relationalstore-f#relationalstoredeleterdbstore10). After the database is deleted, you are advised to set the RDB store object to **null** to avoid memory leakage.

**Reference**

[@ohos.data.relationalStore (RDB Store)](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-data-relationalstore)

# How do I listen for file or folder changes?

Use **fs.createWatcher** to listen for file or folder changes and handle the changes asynchronously through the callback function. The notification processing policies need to be controlled by the application based on its services. File or folder changes can be stored in a message queue and periodically updated.

**Reference**

[fs.createWatcher](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-file-fs#fscreatewatcher10)

# How do I convert resources to the string format?

Resources are in the string format. You can either use **this.context.resourceManager.getStringSync($r('app.string.test').id)** for synchronous conversion into strings or use **$r('app.string.test', 2)** for formatting.

**Reference**

[getStringSync](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-resource-manager#getstringsync10)

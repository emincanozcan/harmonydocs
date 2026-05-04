# How does the return value of **onLoadIntercept** affect **onInterceptRequest** in the **Web** component?

The operation that follows **onLoadIntercept** is subject to its return result.

-   If **true** is returned, the URL request is intercepted.
-   If **false** is returned, the **onInterceptRequest** callback is performed.

**Reference**

[onloadIntercept](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-basic-components-web-events#onloadintercept10)

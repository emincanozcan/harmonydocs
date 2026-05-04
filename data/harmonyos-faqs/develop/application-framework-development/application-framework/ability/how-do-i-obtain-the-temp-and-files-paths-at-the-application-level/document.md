# How do I obtain the temp and files paths at the application level?

Obtain them from the context. For example:

-   Use **this.context.getApplicationContext().tempDir** to obtain the **temp** path.
-   Use **this.context.getApplicationContext().filesDir** to obtain the file path.

**Reference**

[Obtaining Application File Paths](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/application-context-stage#obtaining-application-file-paths)

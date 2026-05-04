# What should I do if Picker does not have the permission during the cold startup of an application?

During the cold startup, the Picker does not have the permission to read the file URI. To solve this problem, you can copy the file to the sandbox directory and obtain the file during cold startup.

**Reference**

[fs.copyFile](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-file-fs#fscopyfile)

[Application Sandbox Directory](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/app-sandbox-directory)

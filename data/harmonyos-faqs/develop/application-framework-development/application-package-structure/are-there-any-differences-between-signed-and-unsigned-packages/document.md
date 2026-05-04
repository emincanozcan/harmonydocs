# Are there any differences between signed and unsigned packages?

There are no content differences between signed and unsigned packages. Both are in ZIP format, and when unpacked, the contents are identical. You can compare the contents of signed and unsigned HAP files using a text editor by searching for **distribution-certificate**. The signed package contains the certificate information.

There are differences in installation between signed and unsigned packages.

-   Unsigned packages require explicit signing information during installation.
-   If the package is signed online, it will be bound to a device ID, which means it can only be installed on the device for which it was signed.
    
    Packages signed with the auto-signing feature can be installed on multiple devices without restrictions.
    

**Reference**

[Configuring a Debug Signature](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/ide-signing)

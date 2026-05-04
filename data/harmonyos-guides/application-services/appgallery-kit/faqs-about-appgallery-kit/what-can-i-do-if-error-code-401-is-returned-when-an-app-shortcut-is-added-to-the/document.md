# What Can I Do If Error Code 401 Is Returned When an App Shortcut Is Added to the Home Screen?

**Problem**

When the API for adding an app shortcut to the home screen is called, error code 401 is returned, indicating invalid parameters.

**Possible causes**

1.  One or more of the following issues exist when you call the [checkPinShortcutPermitted](https://developer.huawei.com/consumer/en/doc/harmonyos-references/store-productviewmanager#section5665513519) API for checking whether a shortcut can be added to the home screen:
    -   The context is empty.
    -   The value of **shortcutId** contains more than 63 bytes.
    -   In the target **Want** of the shortcut, the values of **parameters** are not of the basic string type, and the key length exceeds 1024 characters.
    -   The name resource index specified by **labelResName** of the static shortcut is empty, or the corresponding resource does not exist.
    -   The icon resource index specified by **iconResName** of the static shortcut is empty, or the corresponding resource does not exist.
    -   The custom shortcut name specified by **label** is empty or contains more than 255 characters.
    -   You do not have permission to access the custom shortcut icon path specified by **foregroundIcon** or the file does not exist.
    -   The custom shortcut icon is not in PNG or WebP format.
    -   The custom shortcut icon exceeds 100 KB.
    -   You cannot add shortcuts for other apps.
2.  One or more of the following issues exist when you call the [requestNewPinShortcut](https://developer.huawei.com/consumer/en/doc/harmonyos-references/store-productviewmanager#section2891132652315) API for adding a shortcut to the home screen:
    -   The context is empty.
    -   The value of **tid** that indicates the shortcut verification result is empty.

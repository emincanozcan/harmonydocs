# How can I use Navigation to transfer NavPathStack instances between custom components?

-   Method 1: Use the **@Provide** and **@Consume** decorators to transfer the **NavPathStack** instance to the subpage.
-   Method 2: Use the [OnReady](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-navdestination#onready11) callback.
-   Method 3: Call the global **AppStorage** API.
-   Method 4: Call the custom component query API. For details, see [queryNavigationInfo](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-custom-component-api#querynavigationinfo12).

# In which lifecycle is it recommended to receive parameters on the Navigation page?

-   When a page is newly created, it is advised to process parameters in the [onReady](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-navdestination#onready11) lifecycle of **NavDestination**.
-   In API version 18 or earlier, you need to manage parameters manually in the single-instance redirection scenario.
-   If both **onReady** and **onNewParam** are implemented, the [onNewParam](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-navdestination#onnewparam19) callback is preferentially triggered in API version 9 or later.

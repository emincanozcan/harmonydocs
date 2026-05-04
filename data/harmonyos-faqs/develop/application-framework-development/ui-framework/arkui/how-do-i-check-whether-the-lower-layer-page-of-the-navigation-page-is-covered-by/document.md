# How do I check whether the lower-layer page of the Navigation page is covered by Dialog?

You can listen for the lifecycle of the [NavDestination](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-navdestination) component through [Class (UIObserver)](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-uiobserver). For details about the lifecycle, see the following document. Since API version 17, the **onActive** and **onInActive** lifecycles are added. The **onInActive** and **onActive** lifecycles of the lower-layer page are triggered when dialog is displayed or destructed, respectively.

**Reference**

[Page Lifecycle](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/arkts-navigation-navigation#page-lifecycle)

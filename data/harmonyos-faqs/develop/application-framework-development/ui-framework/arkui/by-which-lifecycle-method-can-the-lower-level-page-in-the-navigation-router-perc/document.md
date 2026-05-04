# By which lifecycle method can the lower-level page in the Navigation Router perceive the pop-up and destruction of the upper-level NavDestinationMode.DIALOG?

You can use **observer** to manage the lifecycle of **navDestination** in a unified manner. For details, see [on('navDestinationUpdate')](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-uiobserver#onnavdestinationupdate11).

Since API version 17, the [onActive](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-navdestination#onactive17) and [onInactive](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-navdestination#oninactive17) lifecycles are added. The **onActive** and **onInactive** lifecycles of the lower-layer page are triggered when dialog is destructed or displayed, respectively.

# What are the page lifecycles managed by Navigation, and through which callback can I listen for the page lifecycles?

**Navigation**, as a router container, hosts its lifecycle within the [NavDestination](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-navdestination) component and exposes lifecycle events as component events. **Navigation** manages the page lifecycle, including **onAppear** (a universal lifecycle event), **onShown** (executed after the **NavDestination** component layout is displayed), and **onActive** (triggered when the **NavDestination** component becomes active). For details, please refer to the following document. You can listen for the lifecycle of the **NavDestination** component through [Class (UIObserver)](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-uiobserver).

**Reference**

[Component Navigation (Navigation) (Recommended)](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/arkts-navigation-navigation)

[Page Lifecycle](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/arkts-navigation-navigation#page-lifecycle)

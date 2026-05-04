# Application State Management Overview

The decorators described in the previous topics are used to share state variables within a page, that is, within a component tree. If you want to share state data at the application level or across multiple pages, you would need to apply application-level state management. ArkTS provides a wide variety of application state management capabilities:

-   [LocalStorage](../localstorage-storing-page-level-ui-state/document.md): API for storing the UI state, usually used for state sharing within a [UIAbility](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiability) or between pages.
    
-   [AppStorage](../appstorage-storing-application-wide-ui-state/document.md): special, singleton LocalStorage object within the application, which is created by the UI framework at application startup and provides the central storage for application UI state attributes.
    
-   [PersistentStorage](../persistentstorage-persisting-ui-state/document.md): API for persisting application attributes. It is usually used together with AppStorage to persist selected AppStorage attributes to the disk so that their values are the same upon application re-start as they were when the application was closed.
    
-   [Environment](../environment-querying-the-device-environment/document.md): a range of environment parameters regarding the device where the application runs. The environment parameters are synchronized to AppStorage and can be used together with AppStorage.

# State Management Overview

In previous examples, most of the pages built are static pages, which are delivered to the end user without having to be processed. If you are building dynamic, interactive pages, you need to master state management.

**Figure 1** State managed UI

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/6eV5viqGSyOVbV9EWb1GXA/en-us_image_0000002568764125.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061928Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=70C3A7D8DB4812C78457A7B814C1A81D669A261C805838EFF12971F7CAF6CDC7)

In the preceding example, the interaction between the user and the application triggers an update in the text state, which in turn triggers re-rendering of the UI. As a result, the **Hello World** text changes to **Hello ArkUI**.

In the declarative UI framework, the UI is the execution result of the application state. You build a UI model in which the application runtime state is a parameter. When the parameter is changed, the UI as the return result is updated accordingly. This state-driven UI re-rendering process is called the state management mechanism in ArkUI.

Custom components have variables. A variable must be decorated by a decorator whenever the re-rendering of the UI depends on this variable. Otherwise, the UI is rendered only at initialization and will not be updated. The following figure shows the relationship between the state and view (UI).

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/u_EcZNMQRo2f652aFwTlbg/en-us_image_0000002537924374.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061928Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=C6E722A4D9D1478D78BF549E84B2B8ED0219C74F9B9E0BE2417D37379581EB03)

-   View (UI): UI rendering, which is visual representation of the UI description in the **build** method and @Builder decorated method.
    
-   State: data that drives UI re-rendering. State data is changed through component event methods, which in turn causes the UI to re-render.
    

Before implementing state management, you need to understand the basic syntax of the UI paradigm. You are advised to read [Basic Syntax Overview](../../basic-syntax-of-ui-paradigms/basic-syntax-overview/document.md), [Declarative UI Description](../../basic-syntax-of-ui-paradigms/declarative-ui-description/document.md), [State Management Terms](../state-management-terms/document.md), and [Creating a Custom Component](../../basic-syntax-of-ui-paradigms/custom-components/creating-a-custom-component/document.md) in advance.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/09/v3/J3sYQA4-RZSPGWWbiWwU2w/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061928Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=0C6E58878B01CCEDDED209C213D7F04C5A3318CD72B55247ACE8C183B014CE1D)

Currently, the state management can be used only in the UI main thread and cannot be used in child threads, Worker, or TaskPool.

#### State Management Versions

ArkUI provides two versions of state management: V1 and V2.

1.  V2 represents an enhanced iteration of V1, offering expanded functionality and increased flexibility through ongoing optimization.
2.  For new applications, you are advised to adopt the V2 version directly.
3.  For applications already using V1, there is no need to switch to V2 immediately if the features and performance of V1 already meet requirements.

#### State Management V1

State management V1 provides a diverse range of decorators for application development.

## State Management V1 Decorators

ArkUI state management V1 provides a diverse array of decorators. You can use these decorators to observe state variables changes within a component or globally and pass the changes between different component levels (for example, between parent and child components or grandparent and grandchild components). According to the scope of the state variable, decorators can be roughly classified into the following types:

-   Component-level decorators: manage state within a component tree (single page), observing variable changes inside individual components or across different component levels.
    
-   Application-level decorators: manage global application state across different pages or even different UIAbilities.
    

By data flow patterns and synchronization types, decorators can be categorized into read-only (one-way data flow) and mutable (two-way synchronization).

The following figure illustrates the decorators. For details, see [@State Decorator: State Owned by Component](../state-management-v1/component-state-management/state-decorator-state-owned-by-component/document.md) and [Application State Management Overview](../state-management-v1/application-state-management/application-state-management-overview/document.md). You can use these decorators to implement linkage between data and the UI.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/5kgReMqYSEmv9CqMTvsu-g/en-us_image_0000002568684151.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061928Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=AF8675F700D4DB8D4E0F9B20EA214EB8C082421FD50450C2CFB781EC81364BED)

In the preceding figure, the decorators in the **Components** area are used for component-level state management, while others are used for application-level state management. Specifically, you can use [@StorageLink](../state-management-v1/application-state-management/appstorage-storing-application-wide-ui-state/document.md#storagelink) or [@LocalStorageLink](../state-management-v1/application-state-management/localstorage-storing-page-level-ui-state/document.md#localstoragelink) to implement two-way synchronization for the application and component state, and [@StorageProp](../state-management-v1/application-state-management/appstorage-storing-application-wide-ui-state/document.md#storageprop) or [@LocalStorageProp](../state-management-v1/application-state-management/localstorage-storing-page-level-ui-state/document.md#localstorageprop) to implement one-way synchronization.

-   [@State](../state-management-v1/component-state-management/state-decorator-state-owned-by-component/document.md): An @State decorated variable holds the state of the owning component. It can be the source of one- or two-way synchronization with child components. When the variable changes, the dependent component will be updated.
    
-   [@Prop](../state-management-v1/component-state-management/prop-implementing-one-way-synchronization-from-parent-to-child-components/document.md): An @Prop decorated variable can create one-way synchronization with a variable of its parent component. @Prop decorated variables are mutable, but changes are not synchronized to the parent component.
    
-   [@Link](../state-management-v1/component-state-management/link-decorator-two-way-synchronization-between-parent-and-child-components/document.md): An @Link decorated variable creates two-way synchronization with a variable of its parent component. When the @Link decorated variable has its value changed, its source is updated as well; when the source updates, the @Link decorated variable will do as well.
    
-   [@Provide/@Consume](../state-management-v1/component-state-management/provide-and-consume-decorators-two-way-synchronization-with-descendant-component/document.md): Variables decorated by @Provide/@Consume are used for data synchronization across component levels. The components can be bound to the variables through aliases or property names. Data does not need to be passed through the named parameter mechanism.
    
-   [@Observed](../state-management-v1/component-state-management/observed-and-objectlink-decorators-observing-property-changes-in-nested-class-ob/document.md): @Observed is a class decorator. You can use it to decorate the class that has multiple levels of nested objects or arrays to be observed. Note that @Observed must be used with @ObjectLink for two-way synchronization or with @Prop for one-way synchronization.
    
-   [@ObjectLink](../state-management-v1/component-state-management/observed-and-objectlink-decorators-observing-property-changes-in-nested-class-ob/document.md): An @ObjectLink decorated variable is used with an @Observed decorated class of the parent component for two-way data synchronization. It is applicable in scenarios involving multiple levels of nested objects or arrays in the class.
    

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/QHxMJo6KQx-KcEf0JtPQug/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061928Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=8C652D7F4C5ABBFC3001D0CB7E9B4C53D10D6D70AB95D118D5AF725F7B15E683)

Only [@Observed/@ObjectLink](../state-management-v1/component-state-management/observed-and-objectlink-decorators-observing-property-changes-in-nested-class-ob/document.md) can be used to observe changes of nested properties. Other decorators can be used to observe top-level property changes. For details, see the "Observed Changes and Behavior" part in each decorator section.

-   [AppStorage](../state-management-v1/application-state-management/appstorage-storing-application-wide-ui-state/document.md): a special [LocalStorage](../state-management-v1/application-state-management/localstorage-storing-page-level-ui-state/document.md) singleton instance. It is an application-wide database bound to the application process and can be linked to components through the [@StorageProp](../state-management-v1/application-state-management/appstorage-storing-application-wide-ui-state/document.md#storageprop) and [@StorageLink](../state-management-v1/application-state-management/appstorage-storing-application-wide-ui-state/document.md#storagelink) decorators.
    
-   AppStorage is the hub for application state. Data that needs to interact with components (UI) is stored in AppStorage, including [PersistentStorage](../state-management-v1/application-state-management/persistentstorage-persisting-ui-state/document.md) and [environment](../state-management-v1/application-state-management/environment-querying-the-device-environment/document.md) variables. The UI accesses the data through the decorators or APIs provided by AppStorage.
    
-   LocalStorage: an in-memory "database" for the application state declared by the application and typically used to share state across pages. It can be linked to the UI through the [@LocalStorageProp](../state-management-v1/application-state-management/localstorage-storing-page-level-ui-state/document.md#localstorageprop) and [@LocalStorageLink](../state-management-v1/application-state-management/localstorage-storing-page-level-ui-state/document.md#localstoragelink) decorators.
    

## Other Features in State Management V1

[@Watch decorator](../state-management-v1/component-state-management/watch-decorator-getting-notified-of-state-variable-changes/document.md): listens for the changes of state variables.

[$$ operator](../syntax-sugar/syntax-implementing-two-way-synchronization-for-built-in-components/document.md): creates two-way binding between TypeScript variables and built-in component states.

#### State Management V2

State management V2 builds on V1 by introducing new features, such as deep observation and property-level update.

## State Management V1 Limitations and V2 Enhancements

State management V1 uses a proxy-based observation mechanism, where a proxy wrapper is created for each state variable. This approach has inherent constraints:

-   State variables cannot exist independently of the UI. Changes in one view are not automatically synchronized to other views sharing the same data.
-   Only changes to top-level object properties can be detected; deep observation and listening are unsupported.
-   Redundant re-renders exist in scenarios where nested object properties or array elements are changed.
-   Decorator usage is restrictive. The input and output of state variables are not specified in components, complicating componentization design.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/UuJjbQFoRlaAKmTcSi3g8Q/en-us_image_0000002568764161.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061928Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=6BE0D4AB316EF9A11C1C46D3BEB5E33956006F4614E367795AEFA137BCC9060B)

State management V2 adopts direct data observation, making the data itself observable. Changes to data automatically trigger view re-renders. Compared with state management V1, state management V2 offers the following advantages:

-   State variables are independent of the UI. Data changes automatically trigger updates to associated views.
    
-   Deep observation and listening of objects are supported, with no performance impact.
    
-   Objects support property-level updates, and arrays support element-level updates.
    
-   Decorators are more user-friendly and scalable. Input and output are specified in components, which facilitates componentization.
    

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/ETo66lt7S5Gt8hQus4zRpQ/en-us_image_0000002537764436.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061928Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=C31C5594413561A98554B3E095A5AB725AE23216D3A5AC17C4417D9D4F161C38)

## State Management V2 Decorators

State management of V2 provides a new set of decorators.

-   [@ObservedV2](../state-management-v2/data-object-state-management/observedv2-and-trace-decorators-observing-class-property-changes/document.md): @ObservedV2 allows for deep observation on the decorated classes. @ObservedV2 and @Trace are used in pairs to enable deep observation of properties in a class.
    
-   [@Trace](../state-management-v2/data-object-state-management/observedv2-and-trace-decorators-observing-class-property-changes/document.md): @Trace is used to decorate a property in an @ObservedV2 class, enabling the property to be observed.
    
-   [@ComponentV2](../../basic-syntax-of-ui-paradigms/custom-components/creating-a-custom-component/document.md#componentv2): @ComponentV2 decorated structs can use new decorators. @Local, @Param, @Event, @Once, @Monitor, @Provider and @Consumer.
    
-   [@Local](../state-management-v2/component-state-management/local-decorator-representing-the-internal-state-of-components/document.md): An @Local decorated variable is internal state of the component and cannot be initialized externally.
    
-   [@Param](../state-management-v2/component-state-management/param-decorator-inputting-external-parameters-to-components/document.md): An @Param decorated variable is used as the input of the component and can be initialized and synchronized externally.
    
-   [@Once](../state-management-v2/component-state-management/once-implementing-initialization-once/document.md): An @Once decorated variable is synchronized only once during initialization and must be used together with @Param.
    
-   [@Event](../state-management-v2/component-state-management/event-decorator-standardizing-component-output/document.md): An @Event decorated method, as component output, can be used to affect variables in the parent component.
    
-   [@Monitor](../state-management-v2/data-object-state-management/monitor-decorator-listening-for-value-changes-of-the-state-variables/document.md): @Monitor is used in custom components decorated with @ComponentV2 or classes decorated with @ObservedV2 to implement deep observation on state variables.
    
-   [@Provider and @Consumer](../state-management-v2/component-state-management/provider-and-consumer-decorators-synchronizing-across-component-levels-in-a-two-/document.md): used for two-way synchronization across component levels.
    
-   [@Computed](../state-management-v2/data-object-state-management/computed-decorator-declaring-computed-properties/document.md): An @Computed decorated method is a computed property, for which computation is performed only once when the value changes. It is mainly used to solve the performance problem caused by repeated computation when the UI reuses the property multiple times.
    
-   [!! Syntax](../syntax-sugar/syntax-enabling-two-way-binding/document.md): The **!!** syntax is syntax sugar used for two-way binding.
    

## Capability Comparison Between State Management V1 and V2

| V1 Capability | V2 Capability | Description |
| :-- | :-- | :-- |
| @Observed | @ObservedV2 | 
Both mark an object as observable, but with key differences:

@Observed is used to observe the top-level properties and requires @ObjectLink to take effect.

@ObservedV2 does not have the observation capability. It only marks a class as observable. To observe the class properties, use it together with @Trace.

 |
| @Track | @Trace | 

@Track enables precise observation and can be used independently of @Observed. Without it, precise observation of class properties is unavailable.

@Trace in V2 similarly enables precise tracking of decorated properties.

 |
| @Component | @ComponentV2 | 

@Component is the decorator for custom components in V1.

@ComponentV2 is the decorator for custom components in V2.

 |
| @State | 

@Local (no external initialization)

@Param and @Once (one-time external initialization)

 | Both @State and @Local can work as data sources. The difference is that @State can be initialized through external input, but @Local cannot. |
| @Prop | @Param | @Prop and @Param both represent parameters for custom components. For complex input types, @Prop uses deep copying, while @Param uses references. |
| @Link | @Param@Event | @Link is a framework-encapsulated implementation of two-way synchronization. In V2, you can implement two-way synchronization manually using @Param and @Event. |
| @ObjectLink | @Param | Compatible. @ObjectLink requires initialization with an instance of the @Observed decorated class, while @Param has no such constraint. |
| @Provide | @Provider | Compatible. |
| @Consume | @Consumer | Compatible. |
| @Watch | @Monitor | 

@Watch is used to listen for the changes of state variables and their top-level properties in V1. Observable changes trigger @Watch events.

@Monitor is used to listen for the changes of state variables in V2. Used together with @Trace, it enables deep listening. If a state variable changes multiple times in one event, the final result is used to determine whether to trigger the @Monitor event.

 |
| LocalStorage | Global @ObservedV2 and @Trace | Compatible. |
| AppStorage | AppStorageV2 | Compatible. |
| Environment | Direct ability API calls | **Environment** for obtaining environment variables is coupled with AppStorage. V2 removes AppStorage dependency, enabling direct ability API calls for obtaining environment variables. |
| PersistentStorage | PersistenceV2 | PersistentStorage's persistence capability is coupled with AppStorage, while PersistenceV2 can be used independently. |
| Custom component lifecycle | Custom component lifecycle | Both are supported. Example: [aboutToAppear](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-custom-component-lifecycle#abouttoappear), [onDidBuild](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-custom-component-lifecycle#ondidbuild12), and [aboutToDisappear](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-custom-component-lifecycle#abouttodisappear) |
| Page lifecycle | Page lifecycle | Both are supported. Example: [onPageShow](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-custom-component-lifecycle#onpageshow), [onPageHide](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-custom-component-lifecycle#onpagehide), and [onBackPress](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-custom-component-lifecycle#onbackpress) |
| @Reusable | @ReusableV2 | Component reuse, including [aboutToReuse](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-custom-component-lifecycle#abouttoreuse10) and [aboutToRecycle](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-custom-component-lifecycle#abouttorecycle10) |
| $$ | !! | Two-way binding. For V2, you are advised to use **!!** to implement a two-way binding. |
| @CustomDialog | [openCustomDialog](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-promptaction#opencustomdialog12) | Custom dialog box. For V2, you are advised to use **openCustomDialog** to implement a custom dialog box. |
| WithTheme | WithTheme | 

Theme, used to set custom theme styles for partial application pages, including [onWillApplyTheme](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-custom-component-lifecycle#onwillapplytheme12).

Since API version 18, this API is supported in V2 components.

 |
| Built-in UI component library | Built-in UI component library | 

Built-in UI component libraries for their respective state management versions. Built-in UI components that work with V1 include the following: [Dialog](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ohos-arkui-advanced-dialog), [ProgressButton](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ohos-arkui-advanced-progressbutton), and [SegmentButton](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ohos-arkui-advanced-segmentbutton).

New V2-optimized components are available since API version 18, including [DialogV2](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ohos-arkui-advanced-dialogv2), [ProgressButtonV2](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ohos-arkui-advanced-progressbuttonv2), and [SegmentButtonV2](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ohos-arkui-advanced-segmentbuttonv2).

 |
| animateTo | Partial support | When **animateTo** is used in V2, exceptions may occur under certain scenarios. For details, see [Using animateTo Failed in State Management V2](../state-management-v2/component-state-management/local-decorator-representing-the-internal-state-of-components/document.md#using-animateto-failed-in-state-management-v2). |

For details about how to migrate applications from V1 to V2, see [V1 to V2 Migration Overview](../state-management-v1-to-v2-migration-guide/v1-to-v2-migration-overview/document.md). For details about how to use decorators of V1 and V2 together, see [Mixed Use of State Management V1 and V2](../state-management-v1-to-v2-migration-guide/mixed-use-of-state-management-v1-and-v2/mixed-use-of-state-management-v1-and-v2-before-api-version-19/document.md)).

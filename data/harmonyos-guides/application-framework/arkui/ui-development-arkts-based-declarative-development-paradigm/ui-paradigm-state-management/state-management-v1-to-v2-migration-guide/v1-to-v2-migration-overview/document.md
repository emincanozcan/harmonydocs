# V1 to V2 Migration Overview

#### Overview

In the iterative evolution of the state management framework, [State Management V1](../../state-management-v1/component-state-management/state-decorator-state-owned-by-component/document.md) (V1 for short) and [State Management V2](../../state-management-v2/component-state-management/local-decorator-representing-the-internal-state-of-components/document.md) (V2 for short) are launched. V1 focuses on state management at the component level. For example, it requires developers to unwrap nested classes layer by layer via [@ObjectLink](../../state-management-v1/component-state-management/observed-and-objectlink-decorators-observing-property-changes-in-nested-class-ob/document.md) to enable observation capabilities for deep-level data. V2 achieves a capability upgrade and enhances the capabilities of deep observation and management for data objects. For example, [@Monitor](../../state-management-v2/data-object-state-management/monitor-decorator-listening-for-value-changes-of-the-state-variables/document.md) in V2 cannot only perceive the data after changes, but also obtain the data before changes. With V2, you can manipulate data and states more flexibly, achieve more efficient UI refresh, and improve development experience as well as application performance.

To help developers smoothly migrate applications developed based on V1 to V2, this document provides [Migration for Component State Variables](../state-management-v1-to-v2-migration/migration-for-component-state-variables/document.md), covering common scenarios during the migration. Developers can adapt the migration guide based on their services. In addition, for the [mixed use of state management V1 and V2](../mixed-use-of-state-management-v1-and-v2/mixed-use-of-state-management-v1-and-v2-before-api-version-19/document.md) that may occur during the migration transition phase, this document elaborates on the rules and practical methods for using V2 components in V1. Based on the differences before and after API version 19, it also provides targeted solutions respectively to help developers implement gradual reconstruction.

#### How to Use

You are advised to select V1 or V2 based on application requirements. V2 is an enhanced version of V1 and is continuously iterated and optimized. Therefore, V2 is recommended for new development. The reference policies are as follows:

1.  For new applications, you are advised to use V2 for development.
    
2.  For applications that have used V1, if the features and performance of V1 meet the requirements, you do not need to switch to V2 immediately.
    
3.  For scenarios where mixed usage of V1 and V2 is required at the current stage, please refer to [Mixed Use of State Management V1 and V2](../mixed-use-of-state-management-v1-and-v2/mixed-use-of-state-management-v1-and-v2-before-api-version-19/document.md). The compiler, toolchain, and DevEco Studio perform checks on certain misuse and mixed-use scenarios. You are advised to follow this document to avoid uncertainties in applications caused by issues such as dual proxying (data being proxied and monitored by both V1 and V2 simultaneously).
    

#### V1 and V2 Differences

For details about the differences between V1 and V2, see [State Management Overview](../../state-management-overview/document.md) and [Differences Between State Management V1 and V2 Update Mechanisms](../../differences-between-state-management-v1-and-v2-update-mechanisms/document.md). This section helps you understand the differences between V1 and V2 and improve the adaptation efficiency.

#### V1 and V2 Capability Comparison and Migration Table

| V1 Decorator/Scenario | V2 Decorator/API | Description |
| :-- | :-- | :-- |
| [@Component](../../../basic-syntax-of-ui-paradigms/custom-components/creating-a-custom-component/document.md#component) | [@ComponentV2](../../../basic-syntax-of-ui-paradigms/custom-components/creating-a-custom-component/document.md#componentv2) | 
@Component is the decorator for custom components in V1.

@ComponentV2 is the decorator for custom components in V2.

 |
| [@State](../../state-management-v1/component-state-management/state-decorator-state-owned-by-component/document.md) | 

No external initialization: [@Local](../../state-management-v2/component-state-management/local-decorator-representing-the-internal-state-of-components/document.md)

One-time external initialization: [@Param](../../state-management-v2/component-state-management/param-decorator-inputting-external-parameters-to-components/document.md) or [@Once](../../state-management-v2/component-state-management/once-implementing-initialization-once/document.md)

 | Similar to @Local, @State decorated variables can work as the data source which can be directly migrated without external initialization. If the initialization needs to be transferred from an external system, it can be migrated to @Param @Once. For details, see [@State->@Local](../state-management-v1-to-v2-migration/migration-for-component-state-variables/document.md#state---local). If using [WaterFlowSections](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-waterflow#waterflowsections12)/[ChildrenMainSize](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-scrollable-common#childrenmainsize12) associated with the scroll component, you need to use [makeObserved](../../auxiliary-apis/makeobserved-api-changing-unobservable-data-to-observable-data/document.md). For details, see Scrollable Component. |
| [@Prop](../../state-management-v1/component-state-management/prop-implementing-one-way-synchronization-from-parent-to-child-components/document.md) | [@Param](../../state-management-v2/component-state-management/param-decorator-inputting-external-parameters-to-components/document.md) | @Prop and @Param both represent parameters for custom components. For complex input types, @Prop uses deep copying, while @Param uses references. For details, see [@Prop -> @Param](../state-management-v1-to-v2-migration/migration-for-component-state-variables/document.md#prop---param). |
| [@Link](../../state-management-v1/component-state-management/link-decorator-two-way-synchronization-between-parent-and-child-components/document.md) | [@Param](../../state-management-v2/component-state-management/param-decorator-inputting-external-parameters-to-components/document.md), [@Event](../../state-management-v2/component-state-management/event-decorator-standardizing-component-output/document.md) | @Link is a framework-encapsulated implementation of two-way synchronization. In V2, you can implement two-way synchronization manually using @Param and @Event. For details, see [@Link -> @Param/@Event](../state-management-v1-to-v2-migration/migration-for-component-state-variables/document.md#link---paramevent) |
| [@Observed](../../state-management-v1/component-state-management/observed-and-objectlink-decorators-observing-property-changes-in-nested-class-ob/document.md) | [@ObservedV2](../../state-management-v2/data-object-state-management/observedv2-and-trace-decorators-observing-class-property-changes/document.md) | 

Both mark an object as observable, but with key differences:

@Observed is used to observe the top-level properties and requires [@ObjectLink](../../state-management-v1/component-state-management/observed-and-objectlink-decorators-observing-property-changes-in-nested-class-ob/document.md) to take effect.

@ObservedV2 does not have the observation capability. It only marks a class as observable. To observe the class properties, use it together with @Trace. For details, see [@ObjectLink/@Observed/@Track -> @ObservedV2/@Trace](../state-management-v1-to-v2-migration/migration-for-data-object-state-variables/document.md#objectlinkobservedtrack---observedv2trace).

 |
| [@ObjectLink](../../state-management-v1/component-state-management/observed-and-objectlink-decorators-observing-property-changes-in-nested-class-ob/document.md) | [@ObservedV2](../../state-management-v2/data-object-state-management/observedv2-and-trace-decorators-observing-class-property-changes/document.md), [@Trace](../../state-management-v2/data-object-state-management/observedv2-and-trace-decorators-observing-class-property-changes/document.md) | Direct compatibility. @ObjectLink needs to be initialized by the instance of the class decorated by @Observed. It is mainly used to observe nested classes. @ObservedV2@Trace can be used in state management V2. For details, see [@ObjectLink/@Observed/@Track -> @ObservedV2/@Trace](../state-management-v1-to-v2-migration/migration-for-data-object-state-variables/document.md#objectlinkobservedtrack---observedv2trace). |
| [@Track](../../state-management-v1/data-object-state-management/track-decorator-implementing-class-object-property-level-updates/document.md) | [@Trace](../../state-management-v2/data-object-state-management/observedv2-and-trace-decorators-observing-class-property-changes/document.md) | 

@Track is used for accurate observation. If it is not used, class properties cannot be accurately observed.

@Trace decorated properties can be accurately traced and observed. For details, see [@ObjectLink/@Observed/@Track -> @ObservedV2/@Trace](../state-management-v1-to-v2-migration/migration-for-data-object-state-variables/document.md#objectlinkobservedtrack---observedv2trace).

 |
| [@Provide](../../state-management-v1/component-state-management/provide-and-consume-decorators-two-way-synchronization-with-descendant-component/document.md), [@Consume](../../state-management-v1/component-state-management/provide-and-consume-decorators-two-way-synchronization-with-descendant-component/document.md) | [@Provider](../../state-management-v2/component-state-management/provider-and-consumer-decorators-synchronizing-across-component-levels-in-a-two-/document.md), [@Consumer](../../state-management-v2/component-state-management/provider-and-consumer-decorators-synchronizing-across-component-levels-in-a-two-/document.md) | Compatible For details, see [@Provide/@Consume -> @Provider/@Consumer](../state-management-v1-to-v2-migration/migration-for-component-state-variables/document.md#provideconsume---providerconsumer). |
| [@Watch](../../state-management-v1/component-state-management/watch-decorator-getting-notified-of-state-variable-changes/document.md) | [@Monitor](../../state-management-v2/data-object-state-management/monitor-decorator-listening-for-value-changes-of-the-state-variables/document.md) | 

@Watch is used to listen for the changes of state variables and their top-level properties in V1. Observable changes to state variables trigger their @Watch listening events. For details, see [@Watch -> @Monitor](../state-management-v1-to-v2-migration/migration-for-component-state-variables/document.md#watch---monitor).

@Monitor is used to listen for the changes of state variables in V2. When used in conjunction with @Observed and @Trace, it enables deep listening capabilities. If a state variable changes multiple times in one event, the final result is used to determine whether to trigger the @Monitor event.

 |
| No computing capability | [@Computed](../../state-management-v2/data-object-state-management/computed-decorator-declaring-computed-properties/document.md) | State management V1 does not have the capability of calculating attributes. State management V2 can use @Computed to avoid repeated calculation. For details, see [Repeated Calculation -> @Computed Property](../state-management-v1-to-v2-migration/migration-for-component-state-variables/document.md#repeated-calculation---computed-property). |
| [LocalStorage](../../state-management-v1/application-state-management/localstorage-storing-page-level-ui-state/document.md) | [@ObservedV2](../../state-management-v2/data-object-state-management/observedv2-and-trace-decorators-observing-class-property-changes/document.md), [@Trace](../../state-management-v2/data-object-state-management/observedv2-and-trace-decorators-observing-class-property-changes/document.md) | Compatible For details, see [LocalStorage->@ObservedV2/@Trace](../state-management-v1-to-v2-migration/migration-for-in-application-state-variables/document.md#localstorage-observedv2trace). |
| [AppStorage](../../state-management-v1/application-state-management/appstorage-storing-application-wide-ui-state/document.md) | [AppStorageV2](../../state-management-v2/application-state-management/appstoragev2-storing-application-wide-ui-state/document.md) | Compatible For details, see [AppStorage->AppStorageV2](../state-management-v1-to-v2-migration/migration-for-in-application-state-variables/document.md#appstorage-appstoragev2). |
| [Environment](../../state-management-v1/application-state-management/environment-querying-the-device-environment/document.md) | Direct ability API calls to obtain system environment variables | **Environment** for obtaining environment variables is coupled with AppStorage. V2 removes AppStorage dependency, enabling direct ability API calls for obtaining environment variables. For details, see Environment->Direct API Calls to Obtain System Environment Variables. |
| [PersistentStorage](../../state-management-v1/application-state-management/persistentstorage-persisting-ui-state/document.md) | [PersistenceV2](../../state-management-v2/application-state-management/persistencev2-persisting-ui-states/document.md) | PersistentStorage's persistence capability is coupled with AppStorage, while PersistenceV2 can be used independently. For details, see [PersistentStorage->PersistenceV2](../state-management-v1-to-v2-migration/migration-for-in-application-state-variables/document.md#persistentstorage-persistencev2). |

#### Gradual Migration from State Management V1 to V2

For large-scale applications already developed with V1, it is generally difficult to migrate from V1 to V2 all at once. Instead, a gradual migration in batches and by components is required. First, migrate V1 components to V2 components. For details, see [State Management V1 to V2 Migration](../state-management-v1-to-v2-migration/migration-for-component-state-variables/document.md).

During the migration, V1 and V2 coexist, which inevitably leads to the mixed use of V1 and V2. For the mixed use scenario, see [Mixed Use of State Management V1 and V2](../mixed-use-of-state-management-v1-and-v2/mixed-use-of-state-management-v1-and-v2-before-api-version-19/document.md), and finally complete the full migration from V1 to V2.

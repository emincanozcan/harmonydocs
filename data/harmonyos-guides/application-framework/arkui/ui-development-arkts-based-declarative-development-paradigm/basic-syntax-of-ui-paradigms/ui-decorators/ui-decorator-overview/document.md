# UI Decorator Overview

The following table lists the V2 state management decorators in ArkUI.

| V2 State Management Decorator | Description |
| :-- | :-- |
| [@ComponentV2](../../custom-components/creating-a-custom-component/document.md#componentv2) | Create a custom component. |
| [@Local](../../../ui-paradigm-state-management/state-management-v2/component-state-management/local-decorator-representing-the-internal-state-of-components/document.md) | Internal status of a component. |
| [@Param](../../../ui-paradigm-state-management/state-management-v2/component-state-management/param-decorator-inputting-external-parameters-to-components/document.md) | External input of the component. |
| [@Once](../../../ui-paradigm-state-management/state-management-v2/component-state-management/once-implementing-initialization-once/document.md) | Synchronizes initialization once. |
| [@Event](../../../ui-paradigm-state-management/state-management-v2/component-state-management/event-decorator-standardizing-component-output/document.md) | Standardizes the component output. |
| [@Provider](../../../ui-paradigm-state-management/state-management-v2/component-state-management/provider-and-consumer-decorators-synchronizing-across-component-levels-in-a-two-/document.md) | Establishes two-way synchronization with the child states. |
| [@Consumer](../../../ui-paradigm-state-management/state-management-v2/component-state-management/provider-and-consumer-decorators-synchronizing-across-component-levels-in-a-two-/document.md) | Establishes two-way synchronization with the ancestor states. |
| [@Monitor](../../../ui-paradigm-state-management/state-management-v2/data-object-state-management/monitor-decorator-listening-for-value-changes-of-the-state-variables/document.md) | Observes state variable changes. |
| [@Computed](../../../ui-paradigm-state-management/state-management-v2/data-object-state-management/computed-decorator-declaring-computed-properties/document.md) | Computed attributes. |
| [@ObservedV2](../../../ui-paradigm-state-management/state-management-v2/data-object-state-management/observedv2-and-trace-decorators-observing-class-property-changes/document.md) | Marks the class observable. |
| [@Trace](../../../ui-paradigm-state-management/state-management-v2/data-object-state-management/observedv2-and-trace-decorators-observing-class-property-changes/document.md) | Marks the class attribute observable. |
| [@Type](../../../ui-paradigm-state-management/state-management-v2/data-object-state-management/type-decorator-marking-the-types-of-the-class-property/document.md) | Marks the types of the class attributes. |
| [@ReusableV2](../../custom-components/custom-component-reuse/reusable-v2-decorator-reusing-v2-components/document.md) | Marks the component reusable. |

The following table lists the V1 state management decorators in ArkUI.

| V1 State Management Decorator | Description |
| :-- | :-- |
| [@Component](../../custom-components/creating-a-custom-component/document.md#component) | Create a custom component. |
| [@State](../../../ui-paradigm-state-management/state-management-v1/component-state-management/state-decorator-state-owned-by-component/document.md) | Basic state variable. |
| [@Prop](../../../ui-paradigm-state-management/state-management-v1/component-state-management/prop-implementing-one-way-synchronization-from-parent-to-child-components/document.md) | Establishes one-way synchronization between the parent and child states. |
| [@Link](../../../ui-paradigm-state-management/state-management-v1/component-state-management/link-decorator-two-way-synchronization-between-parent-and-child-components/document.md) | Establishes two-way synchronization between the parent and child states. |
| [@ObjectLink](../../../ui-paradigm-state-management/state-management-v1/component-state-management/observed-and-objectlink-decorators-observing-property-changes-in-nested-class-ob/document.md) | Observes the changes of nested class object attributes. |
| [@Provide](../../../ui-paradigm-state-management/state-management-v1/component-state-management/provide-and-consume-decorators-two-way-synchronization-with-descendant-component/document.md) | Establishes two-way synchronization with the child states. |
| [@Consume](../../../ui-paradigm-state-management/state-management-v1/component-state-management/provide-and-consume-decorators-two-way-synchronization-with-descendant-component/document.md) | Establishes two-way synchronization with the ancestor state. |
| [@Watch](../../../ui-paradigm-state-management/state-management-v1/component-state-management/watch-decorator-getting-notified-of-state-variable-changes/document.md) | Observes state variable changes. |
| [@StorageLink](../../../ui-paradigm-state-management/state-management-v1/application-state-management/appstorage-storing-application-wide-ui-state/document.md#storagelink) | Establishes two-way data synchronization with the corresponding attribute in the AppStorage. |
| [@StorageProp](../../../ui-paradigm-state-management/state-management-v1/application-state-management/appstorage-storing-application-wide-ui-state/document.md#storageprop) | Establishes two-way data synchronization with the corresponding attribute in the AppStorage. |
| [@LocalStorageLink](../../../ui-paradigm-state-management/state-management-v1/application-state-management/localstorage-storing-page-level-ui-state/document.md#localstoragelink) | Establishes two-way data synchronization with the corresponding attribute in the LocalStorage. |
| [@LocalStorageProp](../../../ui-paradigm-state-management/state-management-v1/application-state-management/localstorage-storing-page-level-ui-state/document.md#localstorageprop) | Establishes one-way data synchronization with the corresponding attribute in the LocalStorage. |
| [@Observed](../../../ui-paradigm-state-management/state-management-v1/component-state-management/observed-and-objectlink-decorators-observing-property-changes-in-nested-class-ob/document.md) | Marks the class observable. |
| [@Track](../../../ui-paradigm-state-management/state-management-v1/data-object-state-management/track-decorator-implementing-class-object-property-level-updates/document.md) | Class object attribute update. |
| [@Reusable](../../custom-components/custom-component-reuse/reusable-decorator-reusing-v1-components/document.md) | Marks the component reusable. |

The following table lists the common UI decorators contained in ArkUI.

| Common Decorator | Description |
| :-- | :-- |
| [@Builder](../../component-extension/builder-decorator-custom-builder-function/document.md) | Customizes builder function. |
| [@LocalBuilder](../../component-extension/localbuilder-decorator-maintaining-component-relationships/document.md) | Maintains the component relationship. |
| [@BuilderParam](../../component-extension/builderparam-decorator-referencing-the-builder-function/document.md) | References the @Builder function. |
| [@Styles](../../component-extension/styles-decorator-defining-reusable-component-styles/document.md) | Defines the component reuse style. |
| [@Extend](../../component-extension/extend-decorator-defining-extended-component-styles/document.md) | Defines the extension component style. |
| [@AnimatableExtend](../../component-extension/animatableextend-decorator-defining-animatable-properties/document.md) | Defines animatable attributes. |
| [@Require](../../require-decorator-validating-constructor-input-parameters/document.md) | Validates constructor input parameters. |
| [@Env](../../../learning-responsive-environment-variables/env-environment-variable/document.md) | Environment variables. |

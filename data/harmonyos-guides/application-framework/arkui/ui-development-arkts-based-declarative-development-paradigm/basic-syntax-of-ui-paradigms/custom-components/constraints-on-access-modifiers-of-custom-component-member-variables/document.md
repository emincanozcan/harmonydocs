# Constraints on Access Modifiers of Custom Component Member Variables

In state management V1, after encapsulating a custom component, callers often struggle to clearly identify which variables need to be passed as the component's input parameters. To address this, if you want to prevent a state variable from being initialized externally, you can use the **private** modifier to restrict external initialization of that variable. External initialization must also comply with the decorator's own rules. For details, see [Constraints](#constraints).

ArkTS validates use of the access modifiers – **private**, **public**, and **protected** – for custom component member variables. Build errors will be reported for any incompliance.

Before reading this topic, you are advised to read [State Management Overview](../../../ui-paradigm-state-management/state-management-overview/document.md).

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/9pRL5JudSbOQAEOs8_ujuw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061927Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=94735B4E594BC3918AB0933EBA4FBFAF6C8D07B8E3587FCA88136DB9AB1C02B6)

The constraints on access modifiers of custom component member variables are supported since API version 12.

#### Constraints

-   The regular variables (which do not involve re-rendering) and variables decorated with [@State](../../../ui-paradigm-state-management/state-management-v1/component-state-management/state-decorator-state-owned-by-component/document.md), [@Prop](../../../ui-paradigm-state-management/state-management-v1/component-state-management/prop-implementing-one-way-synchronization-from-parent-to-child-components/document.md), [@Provide](../../../ui-paradigm-state-management/state-management-v1/component-state-management/provide-and-consume-decorators-two-way-synchronization-with-descendant-component/document.md), or [@BuilderParam](../../component-extension/builderparam-decorator-referencing-the-builder-function/document.md) can be initialized externally or using local values. If you do not want a variable to be initialized externally, you can modify it with **private**. In this case, any incorrect external initialization attempt will trigger a compilation warning log.
    
-   Variables decorated with [@StorageLink](../../../ui-paradigm-state-management/state-management-v1/application-state-management/appstorage-storing-application-wide-ui-state/document.md#storagelink), [@StorageProp](../../../ui-paradigm-state-management/state-management-v1/application-state-management/appstorage-storing-application-wide-ui-state/document.md#storageprop), [@LocalStorageLink](../../../ui-paradigm-state-management/state-management-v1/application-state-management/localstorage-storing-page-level-ui-state/document.md#localstoragelink), [@LocalStorageProp](../../../ui-paradigm-state-management/state-management-v1/application-state-management/localstorage-storing-page-level-ui-state/document.md#localstorageprop), or [@Consume](../../../ui-paradigm-state-management/state-management-v1/component-state-management/provide-and-consume-decorators-two-way-synchronization-with-descendant-component/document.md) cannot be initialized externally. Using **public** to modify these variables conflicts with the decorators' inherent initialization rules and triggers a compilation warning log.
    
-   Variables decorated with [@Link](../../../ui-paradigm-state-management/state-management-v1/component-state-management/link-decorator-two-way-synchronization-between-parent-and-child-components/document.md) or [@ObjectLink](../../../ui-paradigm-state-management/state-management-v1/component-state-management/observed-and-objectlink-decorators-observing-property-changes-in-nested-class-ob/document.md) must be initialized externally, and local initialization is prohibited. Using **private** to modify these variables conflicts with the decorators' inherent initialization rules and triggers a compilation warning log.
    
-   Because structs do not support inheritance, none of the preceding variables can be declared as **protected**.
    
-   Variables decorated with [@Require](../../require-decorator-validating-constructor-input-parameters/document.md) must be initialized externally. Therefore, using @Require and **private** together to decorate regular variables (which do not involve re-rendering) and variables decorated by [@State](../../../ui-paradigm-state-management/state-management-v1/component-state-management/state-decorator-state-owned-by-component/document.md), [@Prop](../../../ui-paradigm-state-management/state-management-v1/component-state-management/prop-implementing-one-way-synchronization-from-parent-to-child-components/document.md), [@Provide](../../../ui-paradigm-state-management/state-management-v1/component-state-management/provide-and-consume-decorators-two-way-synchronization-with-descendant-component/document.md), or [@BuilderParam](../../component-extension/builderparam-decorator-referencing-the-builder-function/document.md) is not allowed.
    

#### Use Scenarios

1.  If a member variable is decorated with both the **private** access modifier and the @State, @Prop, @Provide, or @BuilderParam decorator, initializing it through the parent component will trigger a warning log.
    
    **Incorrect Usage**
    
    @Entry
    @Component
    struct LinkErrorAccessRestrictions {
      @Builder
      buildTest() {
        Text('Parent builder')
      }
    
      build() {
        Column() {
          LinkErrorComponentChild({
            stateValue: 'Hello',
            propValue: 'Hello',
            provideValue: 'Hello',
            builderValue: this.buildTest,
            regularValue: 'Hello'
          })
        }
        .width('100%')
      }
    }
    
    @Component
    struct LinkErrorComponentChild {
      // Using the private modifier here will trigger a warning log.
      @State private stateValue: string = 'Hello';
      // Using the private modifier here will trigger a warning log.
      @Prop private propValue: string = 'Hello';
      // Using the private modifier here will trigger a warning log.
      @Provide private provideValue: string = 'Hello';
      // Using the private modifier here will trigger a warning log.
      @BuilderParam private builderValue: () => void = this.buildTest;
      // Using the private modifier here will trigger a warning log.
      private regularValue: string = 'Hello';
    
      @Builder
      buildTest() {
        Text('Child builder')
      }
    
      build() {
        Column() {
          Text('Hello')
            .fontSize(50)
            .fontWeight(FontWeight.Bold)
        }
      }
    }
    
    The following are some warning log examples:
    
    Property 'stateValue' is private and can not be initialized through the component constructor.
    Property 'propValue' is private and can not be initialized through the component constructor.
    Property 'provideValue' is private and can not be initialized through the component constructor.
    Property 'builderValue' is private and can not be initialized through the component constructor.
    Property 'regularValue' is private and can not be initialized through the component constructor.
    
    **Correct Usage**
    
    @Entry
    @Component
    struct LinkAccessRestrictions {
      @Builder
      buildTest() {
        Text('Parent builder')
      }
    
      build() {
        Column() {
          LinkComponentChild({
            stateValue: 'Hello',
            propValue: 'Hello',
            provideValue: 'Hello',
            builderValue: this.buildTest,
            regularValue: 'Hello'
          })
        }
        .width('100%')
      }
    }
    
    @Component
    struct LinkComponentChild {
      @State stateValue: string = 'Hello';
      @Prop propValue: string = 'Hello';
      @Provide provideValue: string = 'Hello';
      @BuilderParam builderValue: () => void = this.buildTest;
      regularValue: string = 'Hello';
    
      @Builder
      buildTest() {
        Text('Child builder')
      }
    
      build() {
        Column() {
          Text('Hello')
            .fontSize(50)
            .fontWeight(FontWeight.Bold)
        }
      }
    }
    
2.  If a member variable is decorated with both the **public** access modifier and the @StorageLink, @StorageProp, @LocalStorageLink, @LocalStorageProp, or @Consume decorator, initializing it through the parent component will trigger a warning log.
    
    **Incorrect Usage**
    
    @Entry
    @Component
    struct PublicErrorAccessRestrictions {
      @Provide consumeValue: string = 'Hello';
    
      build() {
        Column() {
          PublicErrorComponentChild()
        }
        .width('100%')
      }
    }
    
    @Component
    struct PublicErrorComponentChild {
      // Using the public modifier here will trigger a warning log.
      @LocalStorageProp('sessionLocalProp') public localPropValue: string = 'Hello';
      // Using the public modifier here will trigger a warning log.
      @LocalStorageLink('sessionLocalLink') public localLinkValue: string = 'Hello';
      // Using the public modifier here will trigger a warning log.
      @StorageProp('sessionProp') public storagePropValue: string = 'Hello';
      // Using the public modifier here will trigger a warning log.
      @StorageLink('sessionLink') public storageLinkValue: string = 'Hello';
      // Using the public modifier here will trigger a warning log.
      @Consume public consumeValue: string;
    
      build() {
        Column() {
          Text('Hello')
            .fontSize(50)
            .fontWeight(FontWeight.Bold)
        }
      }
    }
    
    The following are some warning log examples:
    
    Property 'localPropValue' can not be decorated with both '@LocalStorageProp' and public.
    Property 'localLinkValue' can not be decorated with both '@LocalStorageLink' and public.
    Property 'storagePropValue' can not be decorated with both '@StorageProp' and public.
    Property 'storageLinkValue' can not be decorated with both '@StorageLink' and public.
    Property 'consumeValue' can not be decorated with both '@Consume' and public.
    
    **Correct Usage**
    
    @Entry
    @Component
    struct PublicCorrectAccessRestrictions {
      @Provide consumeValue: string = 'Hello';
    
      build() {
        Column() {
          PublicCorrectComponentChild()
        }
        .width('100%')
      }
    }
    
    @Component
    struct PublicCorrectComponentChild {
      @LocalStorageProp('sessionLocalProp') localPropValue: string = 'Hello';
      @LocalStorageLink('sessionLocalLink') localLinkValue: string = 'Hello';
      @StorageProp('sessionProp') storagePropValue: string = 'Hello';
      @StorageLink('sessionLink') storageLinkValue: string = 'Hello';
      @Consume consumeValue: string;
    
      build() {
        Column() {
          Text('Hello')
            .fontSize(50)
            .fontWeight(FontWeight.Bold)
        }
      }
    }
    
3.  If a member variable is decorated by both the **private** access modifier and the @Link or @ObjectLink decorator, initializing it through the parent component will trigger a warning log.
    
    **Incorrect Usage**
    
    @Entry
    @Component
    struct PrivateWithLinkErrorAccessRestrictions {
      @State linkValue: string = 'Hello';
      @State objectLinkValue: PrivateErrorComponentObj = new PrivateErrorComponentObj();
    
      build() {
        Column() {
          PrivateWithLinkErrorComponentChild({ linkValue: this.linkValue, objectLinkValue: this.objectLinkValue })
        }
        .width('100%')
      }
    }
    
    @Observed
    class PrivateErrorComponentObj {
      public count: number = 0;
    }
    
    @Component
    struct PrivateWithLinkErrorComponentChild {
      // Using the private modifier here will trigger a warning log.
      @Link private linkValue: string;
      // Using the private modifier here will trigger a warning log.
      @ObjectLink private objectLinkValue: PrivateErrorComponentObj;
    
      build() {
        Column() {
          Text('Hello')
            .fontSize(50)
            .fontWeight(FontWeight.Bold)
        }
      }
    }
    
    The following are some warning log examples:
    
    Property 'linkValue' can not be decorated with both '@Link' and private.
    Property 'objectLinkValue' can not be decorated with both '@ObjectLink' and private.
    
    **Correct Usage**
    
    @Entry
    @Component
    struct PrivateWithLinkAccessRestrictions {
      @State linkValue: string = 'Hello';
      @State objectLinkValue: PrivateComponentObj = new PrivateComponentObj();
    
      build() {
        Column() {
          PrivateWithLinkComponentChild({ linkValue: this.linkValue, objectLinkValue: this.objectLinkValue })
        }
        .width('100%')
      }
    }
    
    @Observed
    class PrivateComponentObj {
      public count: number = 0;
    }
    
    @Component
    struct PrivateWithLinkComponentChild {
      @Link linkValue: string;
      @ObjectLink objectLinkValue: PrivateComponentObj;
    
      build() {
        Column() {
          Text('Hello')
            .fontSize(50)
            .fontWeight(FontWeight.Bold)
        }
      }
    }
    
4.  If a member variable is decorated with the **protected** access modifier, initializing it through the parent component will trigger a warning log.
    
    **Incorrect Usage**
    
    @Entry
    @Component
    struct ProtectedErrorAccessRestrictions {
      build() {
        Column() {
          ProtectedErrorComponentChild({ regularValue: 'Hello' })
        }
        .width('100%')
      }
    }
    
    @Component
    struct ProtectedErrorComponentChild {
      // The protected access is not allowed and an alarm is reported.
      protected regularValue: string = 'Hello';
    
      build() {
        Column() {
          Text('Hello')
            .fontSize(50)
            .fontWeight(FontWeight.Bold)
        }
      }
    }
    
    The following are some warning log examples:
    
    The member attributes of a struct can not be protected.
    
    **Correct Usage**
    
    @Entry
    @Component
    struct ProtectedCorrectAccessRestrictions {
      build() {
        Column() {
          ProtectedCorrectComponentChild({ regularValue: 'Hello' })
        }
        .width('100%')
      }
    }
    
    @Component
    struct ProtectedCorrectComponentChild {
      regularValue: string = 'Hello';
    
      build() {
        Column() {
          Text('Hello')
            .fontSize(50)
            .fontWeight(FontWeight.Bold)
        }
      }
    }
    
5.  If a member variable is decorated with the **private** access modifier, the @Require decorator, and any of the @State, @Prop, @Provide, and @BuilderParam decorators, initializing it through the parent component will trigger a warning log.
    
    **Incorrect Usage**
    
    @Entry
    @Component
    struct PrivateErrorAccessRestrictions {
      build() {
        Column() {
          PrivateErrorComponentChild({ propValue: 'Hello' })
        }
        .width('100%')
      }
    }
    
    @Component
    struct PrivateErrorComponentChild {
      // Using the private modifier here will trigger a warning log.
      @Require @Prop private propValue: string = 'Hello';
    
      build() {
        Column() {
          Text('Hello')
            .fontSize(50)
            .fontWeight(FontWeight.Bold)
        }
      }
    }
    
    The following are some warning log examples:
    
    Property 'propValue' can not be decorated with both '@Require' and private.
    Property 'propValue' is private and can not be initialized through the component constructor.
    
    **Correct Usage**
    
    @Entry
    @Component
    struct PrivateCorrectAccessRestrictions {
      build() {
        Column() {
          PrivateCorrectComponentChild({ propValue: 'Hello' })
        }
        .width('100%')
      }
    }
    
    @Component
    struct PrivateCorrectComponentChild {
      @Require @Prop propValue: string = 'Hello';
    
      build() {
        Column() {
          Text('Hello')
            .fontSize(50)
            .fontWeight(FontWeight.Bold)
        }
      }
    }

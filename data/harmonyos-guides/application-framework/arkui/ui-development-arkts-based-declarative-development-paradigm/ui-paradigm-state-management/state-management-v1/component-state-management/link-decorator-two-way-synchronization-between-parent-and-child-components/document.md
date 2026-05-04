# @Link Decorator: Two-Way Synchronization Between Parent and Child Components

An @Link decorated variable creates two-way synchronization with its corresponding data source in parent component.

Before reading this topic, you are advised to understand the basic usage of [@State](../state-decorator-state-owned-by-component/document.md). For best practices, see [State Management](https://developer.huawei.com/consumer/en/doc/best-practices/bpta-status-management). For FAQs, see [State Management Development](../../../state-management-development/document.md).

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/ajOqsTb2Q06tvI_0BKMjAA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061928Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=E5F38113EB4D266EB3B3D349057702411F4DD8CE0755FEA3F808A01162099238)

This decorator can be used in ArkTS widgets since API version 9.

This decorator can be used in atomic services since API version 11.

#### Overview

An @Link decorated variable in a child component shares the same value with a variable in its parent component.

#### Rules of Use

| @Link Decorator | Description |
| :-- | :-- |
| Parameters | None |
| Synchronization type | 
Two-way:

The state variable in the parent component can be synchronized with the child component @Link in a two-way manner. Changes to either will be synchronized to the other.

 |
| Allowed variable types | 

Object, class, string, number, Boolean, enum, and array of these types.

API version 10 and later: [Date type](#decorating-variables-of-the-date-type).

API version 11 and later: [Map](#decorating-variables-of-the-map-type), [Set](#decorating-variables-of-the-set-type), undefined, null, union types defined by the ArkUI framework, for example, [Length](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-types#length), [ResourceStr](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-types#resourcestr), and [ResourceColor](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-types#resourcecolor). For details, see [Using Union Types](#using-union-types).

For details about the scenarios of supported types, see [Observed Changes](#observed-changes).

 |
| Disallowed variable types | Function. |
| Initial value for the decorated variable | Disable local initialization. |

#### Variable Transfer/Access Rules

| Transfer/Access | Description |
| :-- | :-- |
| Initialization and update from the parent component | 
Mandatory.

An @Link decorated variable can be initialized from an [@State](../state-decorator-state-owned-by-component/document.md), @Link, [@Prop](../prop-implementing-one-way-synchronization-from-parent-to-child-components/document.md), [@Provide](../provide-and-consume-decorators-two-way-synchronization-with-descendant-component/document.md), [@Consume](../provide-and-consume-decorators-two-way-synchronization-with-descendant-component/document.md), [@ObjectLink](../observed-and-objectlink-decorators-observing-property-changes-in-nested-class-ob/document.md), [@StorageLink](../../application-state-management/appstorage-storing-application-wide-ui-state/document.md#storagelink), [@StorageProp](../../application-state-management/appstorage-storing-application-wide-ui-state/document.md#storageprop), [@LocalStorageLink](../../application-state-management/localstorage-storing-page-level-ui-state/document.md#localstoragelink), or [@LocalStorageProp](../../application-state-management/localstorage-storing-page-level-ui-state/document.md#localstorageprop) decorated variable in the parent component, thereby establishing two-way binding.

\- Since API version 9, the syntax for initializing the child component @Link from the parent component @State is **Comp({ aLink: this.aState })**, and **Comp({aLink: $aState})** is also supported.

 |
| Child component initialization | Supported; can be used to initialize a regular variable or @State, @Link, @Prop, or @Provide decorated variable in the child component. |
| Access from outside the component | Private, accessible only within the component. |

Figure 1 Initialization rules

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/1cknLpl_TaiUXV0bQ2526Q/en-us_image_0000002537764448.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061928Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=77242CB15344E4CB47000D76745DC6014A84275BB2DD12E68BF9CEEFDEB1B96F)

#### Observed Changes and Behavior

## Observed Changes

-   When the decorated variable is of the Boolean, string, or number type, its value change can be observed. For details, see [Using @Link with Primitive and Class Types](#using-link-with-primitive-and-class-types).
-   When the decorated variable is of the class or Object type, its value change and value changes of all its attributes, that is, the attributes that **Object.keys(observedObject)** returns, can be observed. For details, see [Using @Link with Primitive and Class Types](#using-link-with-primitive-and-class-types). @Link can only observe the changes of objects and their layer-1 attributes, but cannot observe the changes of inner data in nested scenarios (such as nested objects and object arrays). For details, see [Use Scenarios](../observed-and-objectlink-decorators-observing-property-changes-in-nested-class-ob/document.md#when-to-use).
-   When the decorated variable is of the array type, the addition, deletion, and updates of array items can be observed. For details, see [Using @Link with Array Types](#using-link-with-array-types).
-   When the decorated object is of the Date type, the following changes can be observed: (1) complete **Date** object reassignment; (2) property changes caused by calling **setFullYear**, **setMonth**, **setDate**, **setHours**, **setMinutes**, **setSeconds**, **setMilliseconds**, **setTime**, **setUTCFullYear**, **setUTCMonth**, **setUTCDate**, **setUTCHours**, **setUTCMinutes**, **setUTCSeconds**, or **setUTCMilliseconds**. For details, see [Decorating Variables of the Date Type](#decorating-variables-of-the-date-type).
-   When the decorated object is of the Map type, the following changes can be observed: (1) complete Map object reassignment; (2) changes caused by calling **set**, **clear**, or **delete**. For details, see [Decorating Variables of the Map Type](#decorating-variables-of-the-map-type).
-   When the decorated object is of the Set type, the following changes can be observed: (1) complete Set object reassignment; (2) changes caused by calling **add**, **clear**, or **delete**. For details, see [Decorating Variables of the Set Type](#decorating-variables-of-the-set-type).

## Framework Behavior

An @Link decorated variable shares the lifecycle of its owning component.

To understand the value initialization and update mechanism of the @Link decorated variable, it is necessary to consider the parent component and the initial render and update process of the child component that owns the @Link decorated variable (in this example, the @State decorated variable in the parent component is used).

1.  Initial render: The execution of the parent component's **build()** creates an instance of the child component. The initialization process is as follows:
    
    1.  An @State decorated variable of the parent component is specified to initialize the child component's @Link decorated variable. The child component's @Link decorated variable value remains synchronized with its source variable, enabling two-way data synchronization.
    2.  The parent component's @State wrapper variable instance is passed to the child component through the child's constructor. When the child component's @Link wrapper instance receives a reference to the parent's @State variable, it registers itself with that parent @State variable.
2.  Update of the @Link source: When the state variable in the parent component is updated, the @Link decorated variable in the related child component is updated. Procedure:
    
    1.  As indicated in the initial rendering step, the child component's @Link wrapper class registers the current **this** pointer with the parent component. When the parent component's @State variable is changed, all built-in components and state variables (such as the @Link wrapper instance) that depend on it are traversed and updated.
    2.  After the @Link wrapper instance is updated, all built-in components that depend on the @Link decorated variable in the child component are notified of the update. In this way, the parent component has the state data of the child components synchronized.
3.  Update of @Link: After the @Link decorated variable in the child component is updated, the following steps are performed (the @State decorated variable in the parent component is used):
    
    1.  After the @Link decorated variable is updated, the **set** method of the parent component's @State wrapper instance is called to synchronize the new value back to the parent component.
    2.  The @Link in the child component and @State in the parent component each update their respective dependent UI components through independent dependency traversals, achieving synchronized state while maintaining proper UI consistency.

#### Constraints

1.  You are not advised to use the @Link decorator in a custom component decorated by [@Entry](../../../../basic-syntax-of-ui-paradigms/custom-components/creating-a-custom-component/document.md#entry). Otherwise, a warning will be reported during compilation. If the custom component is used as the root node of the page, a runtime error will be reported.
    
2.  Variables decorated with @Link do not support local initialization. Any attempt to perform local initialization on them will result in a compilation error.
    
    // Incorrect usage. An error is reported during compilation.
    @Link count: number = 10;
    
    // Correct usage.
    @Link count: number;
    
3.  The type of the variable decorated by @Link must be the same as the data source type. Otherwise, an error is reported during compilation. In addition, the data source must be a state variable. Otherwise, the framework throws a runtime error.
    
    **Incorrect Usage**
    
    class Info {
      value: string = 'Hello';
    }
    
    class Cousin {
      name: string = 'Hello';
    }
    
    @Component
    struct Child {
      // Incorrect format 1: The type of the variable decorated by @Link is different from that of the variable decorated by @State.
      @Link test: Cousin;
      // Incorrect format 2: The data source is not a state variable.
      @Link testStr: string;
    
      build() {
        Column() {
          Text(this.test.name)
          Text(this.testStr)
        }
      }
    }
    
    @Entry
    @Component
    struct LinkExample {
      @State info: Info = new Info();
    
      build() {
        Column() {
          Child({
            // Incorrect format 1: The type of the variable decorated by @Link is different from that of the variable decorated by @State.
            test: this.info,
            // Incorrect format 2: The data source is not a state variable.
            testStr: this.info.value
          })
        }
      }
    }
    
    **Correct Usage**
    
    class LinkInfo {
      public value: string = 'Hello';
    }
    
    @Component
    struct LinkChild {
      // In the subcomponent, use @Link to decorate the test variable of the LinkInfo type.
      @Link test: LinkInfo;
    
      build() {
        Text(this.test.value)
      }
    }
    
    @Entry
    @Component
    struct LinkExample {
      @State info: LinkInfo = new LinkInfo();
    
      build() {
        Column() {
          // In the parent component, use the info variable decorated by @State to initialize the test variable of the LinkChild component.
          LinkChild({test: this.info})
        }
      }
    }
    
4.  Variables decorated with @Link can be initialized only by state variables. Using regular variables for initialization causes compilation warnings and runtime crashes.
    
    **Incorrect Usage**
    
    class Info {
      info: string = 'Hello';
    }
    
    @Component
    struct Child {
      @Link msg: string;
      @Link info: string;
    
      build() {
        Text(this.msg + this.info)
      }
    }
    
    @Entry
    @Component
    struct LinkExample {
      @State message: string = 'Hello';
      @State info: Info = new Info();
    
      build() {
        Column() {
          // Incorrect usage. Regular variables cannot initialize @Link decorated variables.
          Child({msg: 'World', info: this.info.info})
        }
      }
    }
    
    **Correct Usage**
    
    class LinkInfo2 {
      public info: string = 'Hello';
    }
    
    @Component
    struct LinkChild2 {
      @Link msg: string;
      @Link info: LinkInfo2;
    
      build() {
        Text(this.msg + this.info.info)
      }
    }
    
    @Entry
    @Component
    struct LinkExample2 {
      @State message: string = 'Hello';
      @State info: LinkInfo2 = new LinkInfo2();
    
      build() {
        Column() {
          // Correct usage.
          LinkChild2({msg: this.message, info: this.info})
        }
      }
    }
    
5.  Variables decorated with @Link cannot be of the function type. If a function-type variable is decorated with @Link, the framework throws a runtime error.
    

#### Use Scenarios

## Using @Link with Primitive and Class Types

In the following example, after **Parent View: Set yellowButton** and **Parent View: Set GreenButton** of the parent component **ShufflingContainer** are clicked, the change in the parent component is synchronized to the child components.

1.  After buttons of the child components **GreenButton** and **YellowButton** are clicked, the child components (@Link decorated variables) change accordingly. Due to the two-way synchronization relationship between @Link and @State, the changes are synchronized to the parent component.
    
2.  When a button in the parent component **ShufflingContainer** is clicked, the parent component's @State decorated variable changes, and the changes are synchronized to the child components, which are then updated accordingly.
    

class GreenButtonState {
  public width: number = 0;

  constructor(width: number) {
    this.width = width;
  }
}

@Component
struct GreenButton {
  @Link greenButtonState: GreenButtonState;

  build() {
    Button('Green Button')
      .width(this.greenButtonState.width)
      .height(40)
      .backgroundColor('#64bb5c')
      .fontColor('#FFFFFF')
      .onClick(() => {
        if (this.greenButtonState.width < 700) {
          // Update the attribute of the class. The change can be observed and synchronized back to the parent component.
          this.greenButtonState.width += 60;
        } else {
          // Update the class. The change can be observed and synchronized back to the parent component.
          this.greenButtonState = new GreenButtonState(180);
        }
      })
  }
}

@Component
struct YellowButton {
  @Link yellowButtonState: number;

  build() {
    Button('Yellow Button')
      .width(this.yellowButtonState)
      .height(40)
      .backgroundColor('#f7ce00')
      .fontColor('#FFFFFF')
      .onClick(() => {
        // The change of the decorated variable of a primitive type in the child component can be synchronized back to the parent component.
        this.yellowButtonState += 40.0;
      })
  }
}

@Entry
@Component
struct ShufflingContainer {
  @State greenButtonState: GreenButtonState = new GreenButtonState(180);
  @State yellowButtonProp: number = 180;

  build() {
    Column() {
      Flex({ direction: FlexDirection.Column, alignItems: ItemAlign.Center }) {
        // Primitive type @Link in the child component synchronized from @State in the parent component.
        Button('Parent View: Set yellowButton')
          .width(this.yellowButtonProp)
          .height(40)
          .margin(12)
          .fontColor('#FFFFFF')
          .onClick(() => {
            this.yellowButtonProp = (this.yellowButtonProp < 700) ? this.yellowButtonProp + 40 : 100;
          })
        // Class type @Link in the child component synchronized from @State in the parent component.
        Button('Parent View: Set GreenButton')
          .width(this.greenButtonState.width)
          .height(40)
          .margin(12)
          .fontColor('#FFFFFF')
          .onClick(() => {
            this.greenButtonState.width = (this.greenButtonState.width < 700) ? this.greenButtonState.width + 100 : 100;
          })
        // Initialize the class type @Link.
        GreenButton({ greenButtonState: this.greenButtonState }).margin(12)
        // Initialize the simple type @Link.
        YellowButton({ yellowButtonState: this.yellowButtonProp }).margin(12)
      }
    }
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/sR1KB5xpS9WN7O1RpAQN_Q/en-us_image_0000002537924388.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061928Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=739CB8A4137577C237FA7C5150C3D396058DBCF4F5883A33DF2C13F5585F1D79)

## Using @Link with Array Types

@Component
struct ArrayTypesChild {
  @Link items: number\[\];

  build() {
    Column() {
      Button(\`Button1: push\`)
        .margin(12)
        .width(312)
        .height(40)
        .fontColor('#FFFFFF')
        .onClick(() => {
          this.items.push(this.items.length + 1);
        })
      Button(\`Button2: replace whole item\`)
        .margin(12)
        .width(312)
        .height(40)
        .fontColor('#FFFFFF')
        .onClick(() => {
          this.items = \[100, 200, 300\];
        })
    }
  }
}

@Entry
@Component
struct ArrayTypes {
  @State arr: number\[\] = \[1, 2, 3\];

  build() {
    Column() {
      ArrayTypesChild({ items: $arr })
        .margin(12)
      ForEach(this.arr,
        (item: number) => {
          Button(\`${item}\`)
            .margin(12)
            .width(312)
            .height(40)
            .backgroundColor('#11a2a2a2')
            .fontColor('#e6000000')
        },
        (item: ForEachInterface) => item.toString()
      )
    }
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/LiS6wGtjR5q_Rd7lNSZLtw/en-us_image_0000002568684165.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061928Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=A620EAE3234AF599E5BD4EC112956D9A39B112D619FF35C703B0E17BE6A3A5D3)

The state management framework can observe the addition, deletion, and replacement of array elements. In the preceding example, both @State and @Link decorated variables are declared as the **number\[\]** type. It is important to note that defining @Link as a number type (for example, @Link item: number) is not supported. In addition, the framework does not support creating child components in the parent component by using individual data items from the @State decorated array. For scenarios requiring this type of implementation, use [@Prop](../prop-implementing-one-way-synchronization-from-parent-to-child-components/document.md) and [@Observed](../observed-and-objectlink-decorators-observing-property-changes-in-nested-class-ob/document.md).

## Decorating Variables of the Map Type

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/Z5dQo_HXSHGBt2kx8SvIkA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061928Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=ADE23094D590F5CA9686AF9FE4DAA6DA8DD034A42AEF8C8918939E3CFCB47366)

Since API version 11, @Link supports the Map type.

In this example, the **value** variable is of the Map<number, string> type. When the button is clicked, the value of **message** changes, and the UI is re-rendered.

@Component
struct MapSampleChild {
  @Link value: Map<number, string>;

  build() {
    Column() {
      ForEach(Array.from(this.value.entries()), (item: \[number, string\]) => {
        Text(\`${item\[0\]}\`).fontSize(30)
        Text(\`${item\[1\]}\`).fontSize(30)
        Divider()
      })
      Button('child init map').onClick(() => {
        this.value = new Map(\[\[0, 'a'\], \[1, 'b'\], \[3, 'c'\]\]);
      })
      Button('child set new one').onClick(() => {
        this.value.set(4, 'd');
      })
      Button('child clear').onClick(() => {
        this.value.clear();
      })
      Button('child replace the first one').onClick(() => {
        this.value.set(0, 'aa');
      })
      Button('child delete the first one').onClick(() => {
        this.value.delete(0);
      })
    }
  }
}

@Entry
@Component
struct MapSample {
  @State message: Map<number, string> = new Map(\[\[0, 'a'\], \[1, 'b'\], \[3, 'c'\]\]);

  build() {
    Row() {
      Column() {
        MapSampleChild({ value: this.message })
      }
      .width('100%')
    }
    .height('100%')
  }
}

## Decorating Variables of the Set Type

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/JHD_1oO3RtOEdII-Ybd90g/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061928Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=91E941377B8A1F6D2C61558FEB7C8E2AD33DA8A3889DFA8F0C3D5CB43409A68F)

Since API version 11, @Link supports the Set type.

In this example, the **message** variable is of the **Set<number>** type. When the button is clicked, the value of **message** changes, and the UI is re-rendered.

@Component
struct SetSampleChild {
  @Link message: Set<number>;

  build() {
    Column() {
      ForEach(Array.from(this.message.entries()), (item: \[number, number\]) => {
        Text(\`${item\[0\]}\`).fontSize(30)
        Divider()
      })
      Button('init set').onClick(() => {
        this.message = new Set(\[0, 1, 2, 3, 4\]);
      })
      Button('set new one').onClick(() => {
        this.message.add(5);
      })
      Button('clear').onClick(() => {
        this.message.clear();
      })
      Button('delete the first one').onClick(() => {
        this.message.delete(0);
      })
    }
    .width('100%')
  }
}

@Entry
@Component
struct SetSample {
  @State message: Set<number> = new Set(\[0, 1, 2, 3, 4\]);

  build() {
    Row() {
      Column() {
        SetSampleChild({ message: this.message })
      }
      .width('100%')
    }
    .height('100%')
  }
}

## Decorating Variables of the Date Type

In this example, the **selectedDate** variable is of the Date type. After the button is clicked, the value of **selectedDate** changes, and the UI is re-rendered.

@Component
struct DateComponent {
  @Link selectedDate: Date;

  build() {
    Column() {
      Button(\`child increase the year by 1\`)
        .onClick(() => {
          this.selectedDate.setFullYear(this.selectedDate.getFullYear() + 1);
        })
      Button('child update the new date')
        .margin(10)
        .onClick(() => {
          this.selectedDate = new Date('2023-09-09');
        })
      DatePicker({
        start: new Date('1970-1-1'),
        end: new Date('2100-1-1'),
        selected: this.selectedDate
      })
    }
  }
}

@Entry
@Component
struct ParentComponent {
  @State parentSelectedDate: Date = new Date('2021-08-08');

  build() {
    Column() {
      Button('parent increase the month by 1')
        .margin(10)
        .onClick(() => {
          this.parentSelectedDate.setMonth(this.parentSelectedDate.getMonth() + 1);
        })
      Button('parent update the new date')
        .margin(10)
        .onClick(() => {
          this.parentSelectedDate = new Date('2023-07-07');
        })
      DatePicker({
        start: new Date('1970-1-1'),
        end: new Date('2100-1-1'),
        selected: this.parentSelectedDate
      })

      DateComponent({ selectedDate:this.parentSelectedDate })
    }
  }
}

## Using the Two-Way Synchronization Mechanism to Change Local Variables

Use [@Watch](../watch-decorator-getting-notified-of-state-variable-changes/document.md) to change local variables during two-way synchronization.

In the following example, the @Watch callback on an @Link variable modifies the @State decorated **memberMessage** variable, achieving variable synchronization between parent and child components. However, local modifications to the @State decorated **memberMessage** variable will not propagate changes back to the parent component.

@Entry
@Component
struct ChangeVariables {
  @State sourceNumber: number = 0;

  build() {
    Column() {
      Text(\`sourceNumber of the parent component:\` + this.sourceNumber)
      ChangeVariablesChild({ sourceNumber: this.sourceNumber })
      Button('Change sourceNumber in Parent Component')
        .onClick(() => {
          this.sourceNumber++;
        })
    }
    .width('100%')
    .height('100%')
  }
}

@Component
struct ChangeVariablesChild {
  @State memberMessage: string = 'Hello World';
  @Link @Watch('onSourceChange') sourceNumber: number;

  onSourceChange() {
    this.memberMessage = this.sourceNumber.toString();
  }

  build() {
    Column() {
      Text(this.memberMessage)
      Text(\`sourceNumber of the child component:\` + this.sourceNumber.toString())
      Button('Change memberMessage in Child Component')
        .onClick(() => {
          this.memberMessage = 'Hello memberMessage';
        })
    }
  }
}

## Using Union Types

The @Link decorator supports union types, including **undefined** and **null**. In the following example, the **name** variable is declared with type **string | undefined**. After the button in the parent **UnionTypes** component is clicked to modify either the value or type of **name**, the **UnionChild** component will automatically update to reflect these changes.

@Component
struct UnionChild {
  @Link name: string | undefined;

  build() {
    Column() {

      Button('Child change name to Bob')
        .onClick(() => {
          this.name = 'Bob';
        })

      Button('Child change name to undefined')
        .onClick(() => {
          this.name = undefined;
        })

    }.width('100%')
  }
}

@Entry
@Component
struct UnionTypes {
  @State name: string | undefined = 'mary';

  build() {
    Column() {
      Text(\`The name is  ${this.name}\`).fontSize(30)

      UnionChild({ name: this.name })

      Button('Parents change name to Peter')
        .onClick(() => {
          this.name = 'Peter';
        })

      Button('Parents change name to undefined')
        .onClick(() => {
          this.name = undefined;
        })
    }
  }
}

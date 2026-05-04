# Creating a Custom Component

In ArkUI, components refer to the elements displayed on the UI. They fall into two categories: built-in components (provided by the ArkUI framework out of the box) and custom components (defined by developers). While it is technically possible to build an entire UI using only built-in components, this approach often results in a monolithic structure, leading to low code maintainability and suboptimal performance. A well-designed UI requires careful planning, balancing factors such as code reusability, the separation of service logic from UI layers, and adaptability to version evolution. Creating custom components, which encapsulate UI elements and service logic, serves as a critical step in achieving this goal.

Custom components offer the following features:

-   Combinability: You can combine built-in components and other components, as well as their attributes and methods.
    
-   Reusability: Custom components can be reused across different components, serving as distinct instances in various parent components or containers.
    
-   Data-driven update: Custom components can hold internal state variables. When these state variables change, UI re-rendering is triggered.
    

#### Basic Usage of Custom Components

The following example shows the basic usage of a custom component.

@Component
struct HelloComponent {
  @State message: string = 'Hello, World!';

  build() {
    // The HelloComponent custom component combines the Row and Text built-in components.
    Row() {
      Text(this.message)
        .onClick(() => {
          // The change of the state variable message drives the UI to be re-rendered. As a result, the text changes from "Hello, World!" to "Hello, ArkUI!".
          this.message = 'Hello, ArkUI!';
        })
    }
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/Je9OS5haRBmpkvYsHflItQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061927Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=05F49C9F10FBACBB2264D9E4B8305C10337BB0C12BE1BB096609099E67A358B3)

To reference a custom component in another file, use the keyword **export** to export the component and then use **import** to import it to the target file.

Multiple **HelloComponent** instances can be created in **build()** of other custom components. In this way, **HelloComponent** is reused across those components.

@Entry
@Component
struct ParentComponent {
  build() {
    Column() {
      Text('ArkUI message')
      HelloComponent({ message: 'Hello World!' })
      Divider()
      HelloComponent({ message: 'Hello ArkTS!' })
    }
  }
}

To fully understand the preceding example, a knowledge of the following concepts is essential:

-   [Basic Structure of a Custom Component](#basic-structure-of-a-custom-component)
    
-   [Member Functions/Variables](#member-functionsvariables)
    
-   [Rules for Custom Component Parameters](#rules-for-custom-component-parameters)
    
-   [build() Implementation Rules](#build-implementation-rules)
    
-   [Universal Style of a Custom Component](#universal-style-of-a-custom-component)
    

#### Basic Structure of a Custom Component

## struct

The definition of a custom component must start with the @Component struct followed by the component name, and then component body enclosed by curly brackets. No inheritance is allowed. You can omit the **new** operator when instantiating a struct.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/Ap-Z1_X-TxiDd-CTxPuKbw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061927Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=8963C1B634479A82FF58BDB9311D8BD650505952A052C457D1A47E2AF54D465F)

The name assigned to a class, function, or custom component must be different from the name of any built-in component.

## @Entry

A custom component decorated with @Entry serves as the entry to a [UI page](../../../setting-component-navigation-and-page-routing/transition-from-router-to-navigation/document.md#page-structure). A single page can only have one @Entry decorated custom component serving as its entry.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/slc6oTC9QxaYD8J1kdH7Qg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061927Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=1F598FA0EBCC968D35FADBC496461CDB5A2D3FC993BE5DAE5BCF9E02E9D3CABC)

This decorator can be used in ArkTS widgets since API version 9.

Since API version 10, the @Entry decorator accepts an optional [LocalStorage](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-state-management#localstorage9) parameter or an optional EntryOptions10+ parameter.

This decorator can be used in atomic services since API version 11.

@Entry
@Component
struct MyComponent {
  // ...
}

**EntryOptions10+**

Describes the named route options.

| Name | Type | Read-Only | Optional | Description |
| :-- | :-- | :-- | :-- | :-- |
| routeName | string | No | Yes | Name of the target named route. |
| storage | [LocalStorage](../../../ui-paradigm-state-management/state-management-v1/application-state-management/localstorage-storing-page-level-ui-state/document.md) | No | Yes | Storage of the page-level UI state. If no value is passed, the framework creates a new LocalStorage instance as the default value. |
| useSharedStorage12+ | boolean | No | Yes | Whether to use the LocalStorage instance passed by [loadContent](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-window-windowstage#loadcontent9). The default value is **false**. **true**: Use the shared [LocalStorage](../../../ui-paradigm-state-management/state-management-v1/application-state-management/localstorage-storing-page-level-ui-state/document.md) instance. **false**: Do not use the shared [LocalStorage](../../../ui-paradigm-state-management/state-management-v1/application-state-management/localstorage-storing-page-level-ui-state/document.md) instance. |

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/3rdgZHQuQYOz3kLYZnn3xQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061927Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=E01DE0E7CB5E00CE361CCC1D4B532856746656DD08E0A3E23E730C462B347A93)

When **useSharedStorage** is set to **true** and **storage** is assigned a value, the value of **useSharedStorage** has a higher priority.

@Entry({ routeName: 'myPage' })
@Component
struct MyComponent {
  // ...
}

## @Component

The @Component decorated struct is a V1 custom component, which can use the capabilities of [state management V1](../../../ui-paradigm-state-management/state-management-overview/document.md#state-management-v1) decorators.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/eDQ2nT--SkKiY16uGLU_Xg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061927Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=7182D931E15C45D8B2BA713B8D98638A9138BBFE3ED172F9E6294AA2CA8666A1)

This decorator can be used in ArkTS widgets since API version 9.

Since API version 11, @Component can accept a [ComponentOptions parameter](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-custom-component-parameter#componentoptions).

This decorator can be used in atomic services since API version 11.

@Component
struct MyComponent {
  // ...
}

## @ComponentV2

The @ComponentV2 decorated struct is a V2 custom component, which can use the capabilities of [state management V2](../../../ui-paradigm-state-management/state-management-overview/document.md#state-management-v2) decorators.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/YRC7NaMvSVWAJwn_fRDjkg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061927Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=2B0F04EE1310D75904D52704E950316BFCFC7E0F5B3BE69110061A5C6A523457)

The @ComponentV2 decorator is supported since API version 12.

This decorator can be used in atomic services since API version 12.

Similar to the [@Component decorator](#component), the @ComponentV2 decorator decorates custom components with the following specifications:

-   In custom components decorated with @ComponentV2, only new state variable decorators can be used, including [@Local](../../../ui-paradigm-state-management/state-management-v2/component-state-management/local-decorator-representing-the-internal-state-of-components/document.md), [@Param](../../../ui-paradigm-state-management/state-management-v2/component-state-management/param-decorator-inputting-external-parameters-to-components/document.md), [@Once](../../../ui-paradigm-state-management/state-management-v2/component-state-management/once-implementing-initialization-once/document.md), [@Event](../../../ui-paradigm-state-management/state-management-v2/component-state-management/event-decorator-standardizing-component-output/document.md), [@Provider](../../../ui-paradigm-state-management/state-management-v2/component-state-management/provider-and-consumer-decorators-synchronizing-across-component-levels-in-a-two-/document.md), and [@Consumer](../../../ui-paradigm-state-management/state-management-v2/component-state-management/provider-and-consumer-decorators-synchronizing-across-component-levels-in-a-two-/document.md).
    
-   Custom components decorated with @ComponentV2 do not support existing component capabilities such as [LocalStorage](../../../ui-paradigm-state-management/state-management-v1/application-state-management/localstorage-storing-page-level-ui-state/document.md).
    
-   @ComponentV2 and @Component cannot be used on the same struct.
    
-   @ComponentV2 supports an optional [ComponentOptions parameter](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-custom-component-parameter#componentoptions) to implement the [component freezing function](../custom-component-freezing/freezing-a-custom-component-v2/document.md).
    
-   A basic@ComponentV2 decorated custom component should contain the following parts:
    
    @Entry
    @ComponentV2 // Decorator
    struct ComponentV2Test { // Struct-declared data structure
      @Local message: string = 'Hello World';
      build() { // UI defined in build
        RelativeContainer() {
          Text(this.message)
            .id('HelloWorld')
            // Replace $r('app.float.page\_text\_font\_size') with the resource file you use.
            .fontSize($r('app.float.page\_text\_font\_size'))
            .fontWeight(FontWeight.Bold)
            .alignRules({
              center: { anchor: '\_\_container\_\_', align: VerticalAlign.Center },
              middle: { anchor: '\_\_container\_\_', align: HorizontalAlign.Center }
            })
            .onClick(() => {
              this.message = 'Welcome';
            })
        }
        .height('100%')
        .width('100%')
      }
    }
    

Unless otherwise specified, a custom component decorated with @ComponentV2 maintains the same behavior as a custom component decorated with @Component.

## build()

The **build()** function is used to define the declarative UI description of a custom component. Every custom component must define a **build()** function.

@Component
struct MyComponent {
  build() {
    // ...
  }
}

## @Reusable

Using @Reusable to decorate V1 custom components makes them reusable. For details, see [@Reusable Decorator: Reusing Components](../custom-component-reuse/reusable-decorator-reusing-v1-components/document.md#use-scenarios).

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e/v3/zyNxbqyeTQSVz7H5rXF_PQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061927Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=26F5DEC0C5DB6B6D56448735897371BAAB16033A6DD6919143BC9BFDC66A1130)

This decorator can be used in ArkTS widgets since API version 10.

@Reusable
@Component
struct MyComponent {
  // ...
}

## @ReusableV2

Using @ReusableV2 to decorate V2 custom components makes them reusable. For details, see [@Reusable V2 Decorator: Reusing V2 Components](../custom-component-reuse/reusable-v2-decorator-reusing-v2-components/document.md#use-cases).

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/1JYxf4kqT1a5hY4PId0qLA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061927Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=231870483A2CAB971C0BAB21B112E65793127CBF1D01ED58E425D288D67DFAE7)

This decorator can be used in atomic services since API version 18.

@ReusableV2
@ComponentV2
struct MyComponent {
  // ...
}

#### Member Functions/Variables

In addition to the mandatory **build()**, a custom component may implement other member functions with the following restrictions:

-   Member functions of a custom component can only be accessed from within the component. Avoid declaring them as static functions.

A custom component can also implement member variables with the following restrictions:

-   Member variables of a custom component can only be accessed from within the component. Avoid declaring them as static variables.
    
-   Local initialization is optional for some member variables and mandatory for others. For details about whether local initialization or initialization from the parent component is required, see [State Management](../../../ui-paradigm-state-management/state-management-overview/document.md).
    

#### Rules for Custom Component Parameters

The following example demonstrates how to create a custom component within the **build** method and initialize its parameters according to decorator rules.

@Component
struct MyComponent {
  private countDownFrom: number = 0;
  private color: Color = Color.Blue;

  build() {
    Column() {
      Text(\`${this.countDownFrom}\`)
        .backgroundColor(this.color)
    }
  }
}

@Entry
@Component
struct ParentComponent {
  private someColor: Color = Color.Pink;

  build() {
    Column() {
      // Create an instance of MyComponent and initialize its countDownFrom variable with the value 10 and its color variable with the value this.someColor.
      MyComponent({ countDownFrom: 10, color: this.someColor })
    }
  }
}

In the following example, a function in the parent component is passed to the child component and called therein.

@Entry
@Component
struct Parent {
  @State cnt: number = 0;
  submit: () => void = () => {
    this.cnt++;
  };

  build() {
    Column() {
      Text(\`${this.cnt}\`)
      Son({ submitArrow: this.submit })
    }
  }
}

@Component
struct Son {
  submitArrow?: () => void;

  build() {
    Row() {
      Button('add')
        .width(80)
        .onClick(() => {
          if (this.submitArrow) {
            this.submitArrow()
          }
        })
    }
    .height(56)
  }
}

#### build() Implementation Rules

Whatever declared in **build()** are called UI descriptions. UI descriptions must comply with the following rules:

-   For an @Entry decorated custom component, exactly one root component is required under **build()**. This root component must be a container component. **ForEach** is not allowed at the top level.
    
    For an @Component decorated custom component, exactly one root component is required under **build()**. This root component is not necessarily a container component. **ForEach** is not allowed at the top level.
    
    @Entry
    @Component
    struct MyComponent {
      build() {
        // Exactly one root component is required, and it must be a container component.
        Row() {
          ChildComponent()
        }
      }
    }
    
    @Component
    struct ChildComponent {
      build() {
        // Exactly one root component is required, and it is not necessarily a container component.
        // Replace $r('app.media.startIcon') with the actual resource file.
        Image($r('app.media.startIcon'))
      }
    }
    
-   Local variable declaration is not allowed. The following example should be avoided:
    
    build() {
      // Avoid: declaring a local variable.
      let num: number = 1;
    }
    
-   **console.info** can be used in the UI description only when it is in a method or function. The following example should be avoided:
    
    build() {
      // Avoid: using console.info directly in UI description.
      console.info('print debug log');
    }
    
-   Creation of a local scope is not allowed. The following example should be avoided:
    
    build() {
      // Avoid: creating a local scope.
      {
        // ...
      }
    }
    
-   Only methods decorated by @Builder can be called. The parameters of built-in components can be the return values of TS methods.
    
    @Component
    struct ParentComponent {
      doSomeCalculations() {
      }
      build() {
        Column() {
          // Avoid: calling a method not decorated by @Builder.
          this.doSomeCalculations();
        }
      }
    }
    
    @Component
    struct ParentComponent {
      calcTextValue(): string {
        return 'Hello World';
      }
    
      @Builder
      doSomeRender() {
        Text(\`Hello World\`)
      }
    
      build() {
        Column() {
          // Prefer: Call a @Builder decorated method.
          this.doSomeRender()
          // Prefer: Pass the return value of a TS method as the parameter.
          Text(this.calcTextValue())
        }
      }
    }
    
-   The **switch** syntax is not allowed. If conditional judgment is required, use the [if](../../../ui-paradigm-rendering-control/if-else-conditional-rendering/document.md) statement. Refer to the code snippet below.
    
    build() {
      Column() {
        // Avoid: using the switch syntax.
        switch (expression) {
          case 1:
            Text('...')
            break;
          case 2:
            Image('...')
            break;
          default:
            Text('...')
            break;
        }
      }
    }
    
    build() {
      Column() {
        // Correct usage: Use if.
        if (this.expression == 1) {
          Text('...')
        } else if (this.expression == 2) {
          Image('...')
        } else {
          Text('...')
        }
      }
    }
    
-   Expressions are not allowed except for the **if** component. Refer to the code snippet below.
    
    build() {
      Column() {
        // Avoid: expressions.
        (this.aVar > 10) ? Text('...') : Image('...')
      }
    }
    
    build() {
      Column() {
        // Positive example: Use if for judgment.
        if (this.aVar > 10) {
          Text('...')
        } else {
          Image('...')
        }
      }
    }
    
-   Directly changing a state variable is not allowed. The following example should be avoided.
    
    @Component
    struct MyComponent {
      @State textColor: Color = Color.Yellow;
      @State columnColor: Color = Color.Green;
      @State count: number = 1;
      build() {
        Column() {
          // Avoid directly changing the value of count in the Text component.
          Text(\`${this.count++}\`)
            .width(50)
            .height(50)
            .fontColor(this.textColor)
            .onClick(() => {
              this.columnColor = Color.Red;
            })
          Button("change textColor").onClick(() =>{
            this.textColor = Color.Pink;
          })
        }
        .backgroundColor(this.columnColor)
      }
    }
    
    In ArkUI state management, UI re-render is driven by state.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/M7WhSAqLSyauczGm1XkIMA/en-us_image_0000002537924340.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061927Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=1E9672E293D94B00B12ECC2B428BA5C0A4876E4948B5D1145FE5A2E7B9736FFA)
    
    Therefore, do not change any state variable in the **build()** or @Builder decorated method of a custom component. Otherwise, loop rendering may result. The impact of **Text('${this.count++}')** varies depending on the update mode:
    
    -   Full update (API version 8 and earlier): ArkUI may enter an infinite re-rendering loop because each render of the **Text** component modifies the application state, triggering another render cycle. When **this.columnColor** changes, the entire **build** function is executed. As a result, the text bound to Text(${this.count++}) also changes. Each time Text(${this.count++}) is re-rendered, the **this.count** state variable is updated, initiating another **build** execution and resulting in an infinite loop.
    -   Minimal update (API version 9 and later): Changing **this.columnColor** updates only the **Column** component, not the **Text** component. The entire **Text** component is updated only when **this.textColor** changes. During the update, all attribute functions of the component are executed, causing the value of Text(${this.count++}) to increment. Currently, UI updates occur at the component level. If any attribute of a component changes, the entire component is updated. Therefore, the update chain follows this pattern: **this.textColor** = **Color.Pink** -> **Text** re-render -> **this.count++** -> **Text** re-render. Note that this implementation causes the **Text** component to render twice during initial rendering, which negatively affects performance.
    
    The behavior of changing the application state in the **build** function may be more covert than that in the preceding example. The following are some examples:
    
    -   Changing the state variable within the @Builder, [@Extend](../../component-extension/extend-decorator-defining-extended-component-styles/document.md), or [@Styles](../../component-extension/styles-decorator-defining-reusable-component-styles/document.md) method.
        
    -   Changing the application state variable in the function called during parameter calculation, for example, **Text('${this.calcLabel()}')**
        
    -   Modifying the current array: In the following code snippet, **sort()** changes the array **this.arr**, and the subsequent **filter** method returns a new array.
        
        // Incorrect usage:
        @State arr : Array<...> = \[ ... \];
        ForEach(this.arr.sort().filter(...),
          item => {
          // ...
        })
        
        // Prefer: Call filter before sort() to return a new array. In this way, sort() does not change this.arr.
        ForEach(this.arr.filter((item, index) => index >= 2).sort(),
          (item: number) => {
            // ...
          });
        
    
    To address this issue, see FAQs [appfreeze Due to State Variable Changes in the build Function](../../../ui-paradigm-state-management/state-management-development/in-component-state-management-faqs/document.md#appfreeze-due-to-state-variable-changes-in-the-build-function)
    

#### Universal Style of a Custom Component

The universal style of a custom component is configured by the chain call.

@Component
struct ChildComponent {
  build() {
    Button(\`Hello World\`)
  }
}

@Entry
@Component
struct MyComponent {
  build() {
    Row() {
      ChildComponent()
        .width(200)
        .height(300)
        .backgroundColor(Color.Red)
    }
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/RpG5w5fTSaWXcsFhbNCXAg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061927Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=63B727DE67D331BD2733E1193CD1EF321717FF13D71F5F0A2677697BCE1AFD15)

When applying styles to a custom component (**ChildComponent** in this example), the ArkUI framework implicitly wraps **ChildComponent** with an invisible container component. These styles are actually applied to this container component instead of the **Button** component inside **ChildComponent**. This behavior can be observed in rendering results: The red background color is not applied directly to the **Button** component; instead, it is rendered on the invisible container component that wraps the **Button** component.

#### Constraints

## V1 Custom Components Do Not Support Static Code Blocks

Static code blocks are used to initialize static attributes.

-   When you write static code blocks in a custom component decorated with @Component or @CustomDialog, the code will not be executed. From API version 22, the verification of static code blocks is added, and a compilation warning is displayed, indicating that the static code block does not take effect.
    
    @Component
    struct MyComponent {
      static a: string = '';
      // The static block does not take effect, and the value of a is still an empty string.
      static {
        this.a = 'hello world';
      }
      // ...
    }
    
-   It is supported in the custom component decorated with @ComponentV2.
    
    @ComponentV2
    struct MyComponent {
      static a: string = '';
      // The static block takes effect, and the value of a changes to 'hello world'.
      static {
        this.a = 'hello world';
      }
      // ...
    }
    

## Mixing @Component and @ComponentV2

For details about how to mix @Component decorated custom components with @ComponentV2 decorated custom components, see [Mixed Use of State Management V1 and V2](../../../ui-paradigm-state-management/state-management-v1-to-v2-migration-guide/mixed-use-of-state-management-v1-and-v2/mixed-use-of-state-management-v1-and-v2-before-api-version-19/document.md).

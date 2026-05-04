# @Styles Decorator: Defining Reusable Component Styles

The @Styles decorator addresses repetitive style configuration in components, improving coding efficiency and maintainability by condensing style definitions into reusable methods.

@Styles eliminates repetitive style setup by allowing you to apply preconfigured styles with a single method invocation.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/bi_b9gGSQBW0YfV_0eG9dg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061928Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=7039A2D3DB624E6C5486E5C4D013D73CBF5EE394E5E52281B06F549B489DF672)

The APIs of this module are supported since API version 9.

This decorator can be used in ArkTS widgets since API version 9.

This decorator can be used in atomic services since API version 11.

#### How to Use

-   Currently, @Styles supports only [universal attributes](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-component-general-attributes) and [universal events](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-component-general-events).
    
-   @Styles can be defined either within a component or globally. When it is defined globally, the **function** keyword must precede the method name. For details, see [Using Component-Local and Global @Styles](#using-component-local-and-global-styles).
    
-   The priority of @Styles defined inside a component declaration is higher than that of @Styles defined outside a component declaration. The framework preferentially searches for @Styles within the current component.
    

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/OUjIIROySw6on7vy_lBhww/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061928Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=F7E491B2E1D11FE07350420A0A33CFF8945EE36B964D615E396C9745091D444D)

@Styles can be used only in the current file and cannot be exported for cross-file reuse.

For styles requiring cross-file reuse, you are advised to use [AttributeModifier](../../../using-customization-capabilities/modifier/attribute-modifier-attributemodifier/document.md).

@Styles defined within a component can access the component's constants and state variables through **this**, and can change the values of state variables through events in @Styles. The following is an example:

@Entry
@Component
struct FancyUse {
  @State heightValue: number = 50;

  @Styles
  fancy() {
    .height(this.heightValue)
    .backgroundColor(Color.Blue)
    .onClick(() => {
      this.heightValue = 100;
    })
  }

  build() {
    Column() {
      Button('change height')
        .fancy()
    }
    .height('100%')
    .width('100%')
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/JqP-0a-FR-qT-O_YtvBG9A/en-us_image_0000002568764155.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061928Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=3A8512148A007F50E166970B0B3C8C2A16D98A6681C2D1FBD78B3B740B4DD8F6)

#### Constraints

-   @Styles decorated methods cannot contain parameters. Otherwise, an error will be reported during compilation.

  // Incorrect: @Styles does not support parameters. A compilation error will be thrown.
  @Styles
  function globalFancy (value: number) {
    .width(value)
  }

// Correct usage.
  @Styles
  function globalFancy () {
    .width(100)
  }

-   Logical components are not supported inside @Styles methods. Properties within logic components do not take effect.

// Incorrect usage.
  @Styles
  function backgroundColorStyle() {
    if (true) {
      .backgroundColor(Color.Red)
    }
  }

// Correct usage.
  @Styles
  function backgroundColorStyle() {
    .backgroundColor(Color.Red)
  }

#### Use Scenarios

## Using Component-Local and Global @Styles

// Styles encapsulated by @Styles defined globally.
@Styles
function globalFancy1() {
  .width(150)
  .height(100)
  .backgroundColor(Color.Pink)
}

@Entry
@Component
struct GlobalFancy {
  @State heightValue: number = 100;

  // Styles encapsulated by @Styles defined within the component.
  @Styles
  fancy() {
    .width(200)
    .height(this.heightValue)
    .backgroundColor(Color.Gray)
    .onClick(() => {
      this.heightValue = 200;
    })
  }

  build() {
    Column({ space: 10 }) {
      // Use styles encapsulated by global @Styles.
      Text('FancyA')
        .globalFancy1()
        .fontSize(30)
      // Use styles encapsulated by @Styles within the component.
      Text('FancyB')
        .fancy()
        .fontSize(30)
    }
    .width('100%')
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/MnePH0t4R6iDjwtMi1mEsg/en-us_image_0000002537764430.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061928Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=80ECB70F0E2DFB9FC16951D0532CE9027B5EABF244966EAC5BFF823300013DF0)

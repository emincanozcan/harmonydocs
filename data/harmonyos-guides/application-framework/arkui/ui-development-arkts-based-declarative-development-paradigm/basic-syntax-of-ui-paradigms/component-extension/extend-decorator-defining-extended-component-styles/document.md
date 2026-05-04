# @Extend Decorator: Defining Extended Component Styles

Apart from [@Styles](../styles-decorator-defining-reusable-component-styles/document.md) used to reuse styles, ArkUI also provides @Extend for extending component styles.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/w2bi4PwySLyckv-Kw9Pd_Q/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061928Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=8336B7D69BC4FC1EE9953B5B5D574114E5F9476ABECA99385A03E890C2335FDE)

The APIs of this module are supported since API version 9.

This decorator can be used in ArkTS widgets since API version 9.

This decorator can be used in atomic services since API version 11.

#### How to Use

## Syntax

@Extend(UIComponentName) function functionName { ... }

## Usage Rules

-   Unlike @Styles, @Extend can encapsulate private attributes, private events, and globally defined methods of specific components.
    
    // @Extend(Text) supports the private attribute fontColor of the Text component.
    @Extend(Text)
    function fancy() {
      .fontColor(Color.Red)
    }
    
    // superFancyText can call the predefined method fancy.
    @Extend(Text)
    function superFancyText(size: number) {
      .fontSize(size)
      .fancy()
    }
    
-   When @Extend is used to encapsulate the private attributes, private events, and globally defined methods of a specified component, @Extend and @Styles cannot be used together.
    
    @Styles
    function fancy() {
      .backgroundColor(Color.Red)
    }
    
    // superFancyText cannot call the predefined method fancy.
    @Extend(Text)
    function superFancyText(size: number) {
      .fontSize(size)
      .fancy()
    }
    
-   Different from @Styles decorated methods, the @Extend decorated methods support passing parameters. The calling complies with the TS method calling convention.
    
    // xxx.ets
    @Extend(Text)
    function fancy(fontSize: number) {
      .fontColor(Color.Red)
      .fontSize(fontSize)
    }
    
    @Entry
    @Component
    struct FancyUse {
      build() {
        Row({ space: 10 }) {
          Text('Fancy')
            .fancy(16)
          Text('Fancy')
            .fancy(24)
        }
      }
    }
    
-   Parameters passed into @Extend decorated methods can be functions serving as event handlers.
    
    @Extend(Text)
    function makeMeClick(onClick: () => void) {
      .backgroundColor(Color.Blue)
      .onClick(onClick)
    }
    
    @Entry
    @Component
    struct FancyUse {
      @State label: string = 'Hello World';
    
      onClickHandler() {
        this.label = 'Hello ArkUI';
      }
    
      build() {
        Row({ space: 10 }) {
          Text(\`${this.label}\`)
            .makeMeClick(() => {
              this.onClickHandler();
            })
        }
      }
    }
    
-   Parameters passed into @Extend decorated methods can also be [state variables](../../../ui-paradigm-state-management/state-management-overview/document.md). Changes to these state variables cause the UI to re-render.
    
    @Extend(Text)
    function fancy(fontSize: number) {
      .fontColor(Color.Blue)
      .fontSize(fontSize)
    }
    
    @Entry
    @Component
    struct FancyUse {
      @State fontSizeValue: number = 20;
    
      build() {
        Column({ space: 10 }) {
          Text('Fancy')
            .fancy(this.fontSizeValue)
            .onClick(() => {
              this.fontSizeValue = 30;
            })
        }
        .width('100%')
      }
    }
    

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/V6dNiMo_RKOqWisboituGw/en-us_image_0000002537924370.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061928Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=31F5FC7EDDE3781BB33C7DAB0E0DCC809F79AF0B70FA83779FCEADDC74E5A091)

#### Constraints

-   Unlike @Styles, @Extend must be defined globally, outside of any component declaration.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/_watnAZAS9W5K8_jxWNUcw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061928Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=F918DAC4FE78AF590F781BE1F96012DB6EEDF46A691F246E4C3382546CBF011C)

Styles defined using @Extend can be used only in the file where they are declared and cannot be exported to other files.

For styles requiring cross-file reuse, you are advised to use [AttributeModifier](../../../using-customization-capabilities/modifier/attribute-modifier-attributemodifier/document.md).

**Incorrect Usage**

@Entry
@Component
struct FancyUse {
  // Incorrect. @Extend must be defined globally, outside of any component declaration.
  @Extend(Text) function fancy (fontSize: number) {
    .fontSize(fontSize)
  }

  build() {
    Row({ space: 10 }) {
      Text('Fancy')
        .fancy(16)
    }
  }
}

**Correct Usage**

// Correct usage.
@Extend(Text)
function fancy(fontSize: number) {
  .fontSize(fontSize)
}

@Entry
@Component
struct FancyUse {
  build() {
    Row({ space: 10 }) {
      Text('Fancy')
        .fancy(16)
    }
  }
}

#### Use Cases

The following example declares three Text components, each of which is set with the [fontStyle](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-appendix-enums#fontstyle), [fontWeight](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-appendix-enums#fontweight), and [backgroundColor](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-attributes-background#backgroundcolor) styles.

@Entry
@Component
struct FancyUse {
  @State label: string = 'Hello World';

  build() {
    Row({ space: 10 }) {
      Text(\`${this.label}\`)
        .fontStyle(FontStyle.Italic)
        .fontWeight(500)
        .backgroundColor(Color.Yellow)
      Text(\`${this.label}\`)
        .fontStyle(FontStyle.Italic)
        .fontWeight(600)
        .backgroundColor(Color.Pink)
      Text(\`${this.label}\`)
        .fontStyle(FontStyle.Italic)
        .fontWeight(700)
        .backgroundColor(Color.Orange)
    }.margin('20%')
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/FEVlHHg-Qr-unBi20TpONw/en-us_image_0000002568684147.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061928Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=F6357C8B398A8B50F0A8ED9E113A75313681158DC707CB8925E053196BD62187)

Using @Extend for style composition and reuse:

@Extend(Text)
function fancyText(weightValue: number, color: Color) {
  .fontStyle(FontStyle.Italic)
  .fontWeight(weightValue)
  .backgroundColor(color)
}

Simplified code with the use of @Extend:

@Entry
@Component
struct FancyUse {
  @State label: string = 'Hello World';

  build() {
    Row({ space: 10 }) {
      Text(\`${this.label}\`)
        .fancyText(100, Color.Blue)
      Text(\`${this.label}\`)
        .fancyText(200, Color.Pink)
      Text(\`${this.label}\`)
        .fancyText(300, Color.Orange)
    }.margin('20%')
  }
}

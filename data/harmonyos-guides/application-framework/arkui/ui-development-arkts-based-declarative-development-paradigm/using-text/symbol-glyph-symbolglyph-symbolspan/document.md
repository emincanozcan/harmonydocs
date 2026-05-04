# Symbol Glyph (SymbolGlyph/SymbolSpan)

**SymbolGlyph** is a component designed for icon glyphs, making it easy to use sophisticated icons, including multi-colored and animated icons. You can add symbol glyphs in text through the use of the **SymbolSpan** component, a child of the **Text** component. For details, see [SymbolGlyph](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-symbolglyph) and [SymbolSpan](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-symbolspan).

#### Creating a Symbol Glyph

You create a symbol glyph by referencing a resource through $r. Currently, only the preset symbol resources are supported.

For details about related resources, see [System Icons](https://developer.huawei.com/consumer/en/doc/design-guides/system-icons-0000001929854962).

SymbolGlyph($r('sys.symbol.ohos\_folder\_badge\_plus'))
  .fontSize(96)
  .renderingStrategy(SymbolRenderingStrategy.SINGLE)
  .fontColor(\[Color.Black, Color.Green, Color.White\])

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/briAYe8WT-WaQ-Db7nk0Yg/en-us_image_0000002568684379.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=7E88D2C837D6891A1F399BA993627696FEBCB3C9B623289745E922ED97EDF1ED)

#### Adding to Text

To embed a symbol glyph within a text string, use [SymbolSpan](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-symbolspan) as a child of the [Text](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-text) component. You can nest multiple **SymbolSpan** components to display a series of symbol glyphs.

-   Create a **SymbolSpan** component.
    
    A **SymbolSpan** component is only visible when embedded within a **Text** component. Using a **SymbolSpan** independently displays no content.
    
    Text() {
      SymbolSpan($r('sys.symbol.ohos\_trash'))
        .fontWeight(FontWeight.Normal)
        .fontSize(96)
    }
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/-m_SlvZ8Sm64dz6XZTtYyA/en-us_image_0000002568764389.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=E614D61F369B7F5E2D1090328F67D9EDFF0C48B4D1CC5452C8C95D4C07123359)
    
-   Set the size of the **SymbolSpan** component through [fontSize](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-symbolspan#fontsize).
    
    Row() {
      Column() {
        Text('48')
        Text() {
          SymbolSpan($r('sys.symbol.ohos\_folder\_badge\_plus'))
            .fontSize(48)
            .renderingStrategy(SymbolRenderingStrategy.SINGLE)
            .fontColor(\[Color.Black, Color.Green, Color.White\])
        }
      }
    
      Column() {
        Text('72')
        Text() {
          SymbolSpan($r('sys.symbol.ohos\_folder\_badge\_plus'))
            .fontSize(72)
            .renderingStrategy(SymbolRenderingStrategy.SINGLE)
            .fontColor(\[Color.Black, Color.Green, Color.White\])
        }
      }
    
      Column() {
        Text('96')
        Text() {
          SymbolSpan($r('sys.symbol.ohos\_folder\_badge\_plus'))
            .fontSize(96)
            .renderingStrategy(SymbolRenderingStrategy.SINGLE)
            .fontColor(\[Color.Black, Color.Green, Color.White\])
        }
      }
    }
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/YyclJ5hHRy-493L4B9xAEw/en-us_image_0000002537764664.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=97F17800A9B0743016F30F0FE3AB906F6C5EA55C289CD19EF0CA0AD0D909DBD8)
    
-   Set the weight of the **SymbolSpan** component through [fontWeight](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-symbolspan#fontweight).
    
    Row() {
      Column() {
        Text('Light')
        Text() {
          SymbolSpan($r('sys.symbol.ohos\_trash'))
            .fontWeight(FontWeight.Lighter)
            .fontSize(96)
        }
      }
    
      Column() {
        Text('Normal')
        Text() {
          SymbolSpan($r('sys.symbol.ohos\_trash'))
            .fontWeight(FontWeight.Normal)
            .fontSize(96)
        }
      }
    
      Column() {
        Text('Bold')
        Text() {
          SymbolSpan($r('sys.symbol.ohos\_trash'))
            .fontWeight(FontWeight.Bold)
            .fontSize(96)
        }
      }
    }
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/AURA2NqqQI6u7SMAF6Mc1g/en-us_image_0000002537924604.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=09ED9096B4E700BCBF027953C10CEB3AE2F1E02CAEDAA1D402F4BD23EDD406BA)
    
-   Set the color of the **SymbolSpan** component through [fontColor](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-symbolspan#fontcolor).
    
    Row() {
      Column() {
        Text('Black')
        Text() {
          SymbolSpan($r('sys.symbol.ohos\_folder\_badge\_plus'))
            .fontSize(96)
            .fontColor(\[Color.Black\])
        }
      }
    
      Column() {
        Text('Green')
        Text() {
          SymbolSpan($r('sys.symbol.ohos\_folder\_badge\_plus'))
            .fontSize(96)
            .fontColor(\[Color.Green\])
        }
      }
    
      Column() {
        Text('Pink')
        Text() {
          SymbolSpan($r('sys.symbol.ohos\_folder\_badge\_plus'))
            .fontSize(96)
            .fontColor(\[Color.Pink\])
        }
      }
    }
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/ehoCvR81SmeZyQHDCU7JOg/en-us_image_0000002568684381.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=3F7F3DB14442244B5C43551C8C85442CE8ACC97F2F41D37730FCC8B949706DBB)
    
-   Set the rendering strategy of the **SymbolSpan** component through [renderingStrategy](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-symbolspan#renderingstrategy).
    
    Row() {
      Column() {
        // Replace $r('app.string.single\_color') with the actual resource file. In this example, the value in the resource file is "Single-color mode."
        Text($r('app.string.single\_color'));
        Text() {
          SymbolSpan($r('sys.symbol.ohos\_folder\_badge\_plus'))
            .fontSize(96)
            .renderingStrategy(SymbolRenderingStrategy.SINGLE)
            .fontColor(\[Color.Black, Color.Green, Color.White\])
        }
      }
    
      Column() {
        // Replace $r('app.string.multi\_color') with the actual resource file. In this example, the value in the resource file is "Multi-color mode."
        Text($r('app.string.multi\_color'));
        Text() {
          SymbolSpan($r('sys.symbol.ohos\_folder\_badge\_plus'))
            .fontSize(96)
            .renderingStrategy(SymbolRenderingStrategy.MULTIPLE\_COLOR)
            .fontColor(\[Color.Black, Color.Green, Color.White\])
        }
      }
    
      Column() {
        // Replace $r('app.string.hierarchical') with the actual resource file. In this example, the value in the resource file is "Layered mode."
        Text($r('app.string.hierarchical'));
        Text() {
          SymbolSpan($r('sys.symbol.ohos\_folder\_badge\_plus'))
            .fontSize(96)
            .renderingStrategy(SymbolRenderingStrategy.MULTIPLE\_OPACITY)
            .fontColor(\[Color.Black, Color.Green, Color.White\])
        }
      }
    }
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/hZZmjSJ0RTmx7Ie4U2rHLQ/en-us_image_0000002568764391.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=949C44C731646901BB117119BDBC106FDC85C5DAEF99536D15484E566A7A7FB0)
    
-   Set the effect strategy of the **SymbolSpan** component through [effectStrategy](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-symbolspan#effectstrategy).
    
    Row() {
      Column() {
        // Replace $r('app.string.no\_action') with the actual resource file. In this example, the value in the resource file is "No effect."
        Text($r('app.string.no\_action'));
        Text() {
          SymbolSpan($r('sys.symbol.ohos\_wifi'))
            .fontSize(96)
            .effectStrategy(SymbolEffectStrategy.NONE)
        }
      }
    
      Column() {
        // Replace $r('app.string.overall\_scaling\_animation\_effect') with the actual resource file. In this example, the value in the resource file is "Overall scale effect."
        Text($r('app.string.overall\_scaling\_animation\_effect'));
        Text() {
          SymbolSpan($r('sys.symbol.ohos\_wifi'))
            .fontSize(96)
            .effectStrategy(SymbolEffectStrategy.SCALE)
        }
      }
    
      Column() {
        // Replace $r('app.string.hierarchical\_animation') with the actual resource file. In this example, the value in the resource file is "Hierarchical effect."
        Text($r('app.string.hierarchical\_animation'));
        Text() {
          SymbolSpan($r('sys.symbol.ohos\_wifi'))
            .fontSize(96)
            .effectStrategy(SymbolEffectStrategy.HIERARCHICAL)
        }
      }
    }
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/H8ItlL62QV2xuZwYuN1U3A/en-us_image_0000002537764666.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=D77B98F1D38F9404811F497748F55A501C874034EB09EBAC5F937529DC952AF8)
    
-   **SymbolSpan** does not support universal events.
    

#### Customizing Symbol Glyph Animations

In addition to using the **effectStrategy** attribute, which triggers an animation once it is activated, you can control the animation playback and choose from a variety of effect strategies using the following two methods.

For details about how **effectStrategy** works with **symbolEffect**, see [SymbolGlyph.symbolEffect](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-symbolglyph#symboleffect12-1).

-   Use the **symbolEffect** attribute to set both the effect strategy and playback state of **SymbolGlyph**.
    
    @State isActive: boolean = true;
    
    Column() {
      // Replace $r('app.string.variable\_color\_animation') with the actual resource file. In this example, the value in the resource file is "Variable color effect."
      Text($r('app.string.variable\_color\_animation'));
      SymbolGlyph($r('sys.symbol.ohos\_wifi'))
        .fontSize(96)
        .symbolEffect(new HierarchicalSymbolEffect(EffectFillStyle.ITERATIVE), this.isActive)
      // Replace $r('app.string.off') with the actual resource file. In this example, the value in the resource file is "Off."
      // Replace $r('app.string.on') with the actual resource file. In this example, the value in the resource file is "Play."
      Button(this.isActive ? $r('app.string.off') : $r('app.string.on')).onClick(() => {
        this.isActive = !this.isActive;
      })
    }
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/DLsEp0znQVmygONZ5KZD5A/en-us_image_0000002537924606.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=F198A787B38056EBEB366417F9F7A0569836291FF31D920FB0AF0240D07BC105)
    
-   Use the **symbolEffect** attribute to set both the effect strategy and the trigger for playback of **SymbolGlyph**.
    
    @State triggerValueReplace: number = 0;
    
    Column() {
      // Replace $r('app.string.bounce\_animation') with the actual resource file. In this example, the value in the resource file is "Bounce effect."
      Text($r('app.string.bounce\_animation'));
      SymbolGlyph($r('sys.symbol.ellipsis\_message\_1'))
        .fontSize(96)
        .fontColor(\[Color.Gray\])
        .symbolEffect(new BounceSymbolEffect(EffectScope.WHOLE, EffectDirection.UP),
                      this.triggerValueReplace)
      Button('trigger').onClick(() => {
        this.triggerValueReplace = this.triggerValueReplace + 1;
      })
    }
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/E6qNeibCQ5W_Rz_5y8KJQA/en-us_image_0000002568684383.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=CA22FECDDFEA00DE596466670E87BBB1F5AC9E724A59DD293543F37DA8313D93)
    
-   Since API version 20, you can configure the slash overlay effect of **SymbolGlyph** and its trigger conditions by setting **SymbolEffect** to [ReplaceSymbolEffect](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-symbolglyph#replacesymboleffect12) and specifying [ReplaceEffectType](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-symbolglyph#replaceeffecttype20) as **ReplaceEffectType.SLASH\_OVERLAY**.
    
    @State triggerValueReplace: number = 0;
    replaceFlag: boolean = true;
    @State renderMode: number = 1;
    
    Column() {
      // Replace $r('app.string.disable\_animation') with the actual resource file. In this example, the value in the resource file is "Slash overlay."
      Text($r('app.string.disable\_animation'));
      SymbolGlyph(this.replaceFlag ? $r('sys.symbol.eye\_slash') : $r('sys.symbol.eye'))
        .fontSize(96)
        .renderingStrategy(this.renderMode)
        .symbolEffect(new ReplaceSymbolEffect(EffectScope.LAYER, ReplaceEffectType.SLASH\_OVERLAY),
                      this.triggerValueReplace)
      Button('trigger').onClick(() => {
        this.replaceFlag = !this.replaceFlag;
        this.triggerValueReplace = this.triggerValueReplace + 1;
      })
    }
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/IRRhUt34RvK3Jw9lyCirog/en-us_image_0000002568764393.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=3FC9DAF30604D24006C3099DB310F93D11B33BCCFCF33C1D62485310E2F4E717)
    
-   Since API version 20, you can configure the cross-fade transition effect of **SymbolGlyph** and its trigger conditions by setting **SymbolEffect** to [ReplaceSymbolEffect](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-symbolglyph#replacesymboleffect12) and specifying [ReplaceEffectType](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-symbolglyph#replaceeffecttype20) as **ReplaceEffectType.CROSS\_FADE**.
    
    @State triggerValueReplace: number = 0;
    replaceFlag: boolean = true;
    
    Column() {
      // Replace $r('app.string.quick\_replacement\_animation') with the actual resource file. In this example, the value in the resource file is "Cross-fade transition."
      Text($r('app.string.quick\_replacement\_animation'));
      SymbolGlyph(this.replaceFlag ? $r('sys.symbol.checkmark\_circle') : $r('sys.symbol.repeat\_1'))
        .fontSize(96)
        .symbolEffect(new ReplaceSymbolEffect(EffectScope.WHOLE, ReplaceEffectType.CROSS\_FADE),
                      this.triggerValueReplace)
      Button('trigger').onClick(() => {
        this.replaceFlag = !this.replaceFlag;
        this.triggerValueReplace = this.triggerValueReplace + 1;
      })
    }
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/ZgfbtJiNQ7ioqUdjgASivg/en-us_image_0000002537764668.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=B7945B2234EAC6921C239EA2A494A6DC7CA4864527E7D8A31F83F6ABDA1F58EB)
    

#### Setting Shadow and Gradient Color Effects

-   Since API version 20, you can apply shadow effects to the **SymbolGlyph** component using the [symbolShadow](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-symbolglyph#symbolshadow20) API.
    
    @State isActive: boolean = true;
    
    options: ShadowOptions = {
      radius: 10.0,
      color: Color.Blue,
      offsetX: 10,
      offsetY: 10,
    };
    
    Column() {
      // Replace $r('app.string.shadow\_ability') with the actual resource file. In this example, the value in the resource file is "Shadow effect."
      Text($r('app.string.shadow\_ability'));
      SymbolGlyph($r('sys.symbol.ohos\_wifi'))
        .fontSize(96)
        .symbolEffect(new HierarchicalSymbolEffect(EffectFillStyle.ITERATIVE), !this.isActive)
        .symbolShadow(this.options)
      // Replace $r('app.string.off') with the actual resource file. In this example, the value in the resource file is "Off."
      // Replace $r('app.string.on') with the actual resource file. In this example, the value in the resource file is "Play."
      Button(!this.isActive ? $r('app.string.off') : $r('app.string.on')).onClick(() => {
        this.isActive = !this.isActive;
      })
    }
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/SagxRLQ7ToKtHkG8RrWVQQ/en-us_image_0000002537924608.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=A9A3A95835CD57F7BFAFADC91BADFD762A274B3DE582FD919C9412E4683375F1)
    
-   Since API version 20, you can implement gradient color effects for the **SymbolGlyph** component using the [shaderStyle](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-symbolglyph#shaderstyle20) API.
    
    radialGradientOptions: RadialGradientOptions = {
      center: \['50%', '50%'\],
      radius: '20%',
      colors: \[\[Color.Red, 0.0\], \[Color.Blue, 0.3\], \[Color.Green, 0.5\]\],
      repeating: true,
    };
    
    Column() {
      // Replace $r('app.string.radial\_gradient') with the actual resource file. In this example, the value in the resource file is "Radial gradient."
      Text($r('app.string.radial\_gradient'))
        .fontSize(18)
        .fontColor(0xCCCCCC)
        .textAlign(TextAlign.Center)
      SymbolGlyph($r('sys.symbol.ohos\_folder\_badge\_plus'))
        .fontSize(96)
        .shaderStyle(\[new RadialGradientStyle(this.radialGradientOptions)\])
    }
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/zO-5uxVzTCC2vexycbq5Zg/en-us_image_0000002568684385.jpg?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=14A82B218DDEDC1D2CE694919DB8544498BB2AEE6EFF8806B7AD4E6CFD9CEAFD)
    

#### Adding Events

You can add universal events, such as [onClick](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-events-click#onclick) and [onTouch](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-events-touch#ontouch), to the **SymbolGlyph** component to handle user interactions.

@State wifiColor: ResourceColor = Color.Black;

SymbolGlyph($r('sys.symbol.ohos\_wifi'))
  .fontSize(96)
  .fontColor(\[this.wifiColor\])
  .onClick(() => {
    this.wifiColor = Color.Gray;
  })

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4/v3/xx1dNPzFSlajdGdwO851ag/en-us_image_0000002568764395.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=9184B6386B09BA744465D0646C0E229F2DCDFB727BC6A4B29028B06D06D3BDCB)

#### Example

This example shows how to implement a playlist with the use of **symbolEffect**, **fontSize**, and **fontColor**.

// resourceGetString is a utility function for retrieving string resources from the application's resource directory.
import resourceGetString from '../../common/resource';

@Entry
@Component
struct SymbolMusicDemo {
  @State triggerValueReplace: number = 0;
  @State symbolSources: Resource\[\] =
    \[$r('sys.symbol.repeat'), $r('sys.symbol.repeat\_1'), $r('sys.symbol.arrow\_left\_arrow\_right')\];
  @State symbolSourcesIndex: number = 0;
  @State symbolText: string\[\] = \[
    // Replace $r('app.string.play\_in\_order') with the actual resource file. In this example, the value in the resource file is "Play in order."
    this.getUIContext()
      .getHostContext()!.resourceManager.getStringSync($r('app.string.play\_in\_order').id),
    // Replace $r('app.string.play\_in\_single\_repeat') with the actual resource file. In this example, the value in the resource file is "Loop song."
    this.getUIContext()
      .getHostContext()!.resourceManager.getStringSync($r('app.string.play\_in\_single\_repeat').id),
    // Replace $r('app.string.shuffle\_play') with the actual resource file. In this example, the value in the resource file is "Shuffle."
    this.getUIContext()
      .getHostContext()!.resourceManager.getStringSync($r('app.string.shuffle\_play').id),
  \];
  @State symbolTextIndex: number = 0;
  @State fontColorValue: ResourceColor = Color.Grey;
  @State fontColorValue1: ResourceColor = '#E8E8E8';

  build() {
    Column({ space: 10 }) {
      Row() {
        Text() {
          // Replace $r('app.string.current\_playlist') with the actual resource file. In this example, the value in the resource file is "Playlist."
          Span(this.getUIContext()
            .getHostContext()!.resourceManager.getStringSync($r('app.string.current\_playlist').id))
            .fontSize(20)
            .fontWeight(FontWeight.Bolder)
          Span('(101)')
        }
      }

      Row() {
        Row({ space: 5 }) {
          SymbolGlyph(this.symbolSources\[this.symbolSourcesIndex\])
            .symbolEffect(new ReplaceSymbolEffect(EffectScope.WHOLE), this.triggerValueReplace)
            .fontSize(20)
            .fontColor(\[this.fontColorValue\])
          Text(this.symbolText\[this.symbolTextIndex\])
            .fontColor(this.fontColorValue)
        }
        .onClick(() => {
          this.symbolTextIndex++;
          this.symbolSourcesIndex++;
          this.triggerValueReplace++;
          if (this.symbolSourcesIndex > (this.symbolSources.length - 1)) {
            this.symbolSourcesIndex = 0;
            this.triggerValueReplace = 0;
          }
          if (this.symbolTextIndex > (this.symbolText.length - 1)) {
            this.symbolTextIndex = 0;
          }
        })
        .width('75%')

        Row({ space: 5 }) {
          Text() {
            SymbolSpan($r('sys.symbol.arrow\_down\_circle\_badge\_vip\_circle\_filled'))
              .fontColor(\[this.fontColorValue\])
              .fontSize(20)
          }

          Text() {
            SymbolSpan($r('sys.symbol.heart\_badge\_plus'))
              .fontColor(\[this.fontColorValue\])
              .fontSize(20)
          }

          Text() {
            SymbolSpan($r('sys.symbol.ohos\_trash'))
              .fontColor(\[this.fontColorValue\])
              .fontSize(20)
          }
        }
        .width('25%')
      }

      Divider().width(5).color(this.fontColorValue1).width('98%')
      Row() {
        Row() {
          // Replace $r('app.string.song') with the actual resource file. In this example, the value in the resource file is "Song 1."
          Text($r('app.string.song'))
        }.width('82%')

        Row({ space: 5 }) {
          SymbolGlyph($r('sys.symbol.play\_arrow\_triangle\_2\_circlepath'))
            .fontColor(\[this.fontColorValue\])
            .fontSize(20)
          SymbolGlyph($r('sys.symbol.trash'))
            .fontColor(\[this.fontColorValue\])
            .fontSize(20)
        }
      }

      Divider().width(5).color(this.fontColorValue1).width('98%')
      Row() {
        Row() {
          // Replace $r('app.string.song\_again') with the actual resource file. In this example, the value in the resource file is "Song 2."
          Text($r('app.string.song\_again'))
        }.width('82%')

        Row({ space: 5 }) {
          SymbolGlyph($r('sys.symbol.play\_arrow\_triangle\_2\_circlepath'))
            .fontColor(\[this.fontColorValue\])
            .fontSize(20)
          SymbolGlyph($r('sys.symbol.trash'))
            .fontColor(\[this.fontColorValue\])
            .fontSize(20)
        }
      }

      Divider().width(5).color(this.fontColorValue1).width('98%')
      Row() {
        Row() {
          // Replace $r('app.string.again\_song') with the actual resource file. In this example, the value in the resource file is "Song 3."
          Text($r('app.string.again\_song'))
        }.width('82%')

        Row({ space: 5 }) {
          SymbolGlyph($r('sys.symbol.play\_arrow\_triangle\_2\_circlepath'))
            .fontColor(\[this.fontColorValue\])
            .fontSize(20)
          SymbolGlyph($r('sys.symbol.trash'))
            .fontColor(\[this.fontColorValue\])
            .fontSize(20)
        }
      }

      Divider().width(5).color(this.fontColorValue1).width('98%')
      Row() {
        Row() {
          // Replace $r('app.string.song\_repeat') with the actual resource file. In this example, the value in the resource file is "Song 4."
          Text($r('app.string.song\_repeat'))
        }.width('82%')

        Row({ space: 5 }) {
          SymbolGlyph($r('sys.symbol.play\_arrow\_triangle\_2\_circlepath'))
            .fontColor(\[this.fontColorValue\])
            .fontSize(20)
          SymbolGlyph($r('sys.symbol.trash'))
            .fontColor(\[this.fontColorValue\])
            .fontSize(20)
        }
      }

      Divider().width(5).color(this.fontColorValue1).width('98%')
      Row() {
        Row() {
          // Replace $r('app.string.repeat\_song') with the actual resource file. In this example, the value in the resource file is "Song 5."
          Text($r('app.string.repeat\_song'))
        }.width('82%')

        Row({ space: 5 }) {
          SymbolGlyph($r('sys.symbol.play\_arrow\_triangle\_2\_circlepath'))
            .fontColor(\[this.fontColorValue\])
            .fontSize(20)
          SymbolGlyph($r('sys.symbol.trash'))
            .fontColor(\[this.fontColorValue\])
            .fontSize(20)
        }
      }

      Divider().width(5).color(this.fontColorValue1).width('98%')
      Row() {
        Row() {
          // Replace $r('app.string.song\_play') with the actual resource file. In this example, the value in the resource file is "Song 6."
          Text($r('app.string.song\_play'))
        }.width('82%')

        Row({ space: 5 }) {
          SymbolGlyph($r('sys.symbol.play\_arrow\_triangle\_2\_circlepath'))
            .fontColor(\[this.fontColorValue\])
            .fontSize(20)
          SymbolGlyph($r('sys.symbol.trash'))
            .fontColor(\[this.fontColorValue\])
            .fontSize(20)
        }
      }

      Divider().width(5).color(this.fontColorValue1).width('98%')
      Row() {
        Row() {
          // Replace $r('app.string.play\_song') with the actual resource file. In this example, the value in the resource file is "Song 7."
          Text($r('app.string.play\_song'))
        }.width('82%')

        Row({ space: 5 }) {
          SymbolGlyph($r('sys.symbol.play\_arrow\_triangle\_2\_circlepath'))
            .fontColor(\[this.fontColorValue\])
            .fontSize(20)
          SymbolGlyph($r('sys.symbol.trash'))
            .fontColor(\[this.fontColorValue\])
            .fontSize(20)
        }
      }

      Divider().width(5).color(this.fontColorValue1).width('98%')
      Column() {
        // Replace $r('app.string.off') with the actual resource file. In this example, the value in the resource file is "Close."
        Text($r('app.string.off'))
      }
      .alignItems(HorizontalAlign.Center)
      .width('98%')
    }
    .alignItems(HorizontalAlign.Start)
    .width('100%')
    .height(400)
    .padding({
      left: 10,
      top: 10
    })
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/wrnCxFbQQEydQ606D5raLg/en-us_image_0000002537764670.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=FE1CE3F1E930BEF2FCD8873DAE4786419741DADE0724411D5508F245E4582432)

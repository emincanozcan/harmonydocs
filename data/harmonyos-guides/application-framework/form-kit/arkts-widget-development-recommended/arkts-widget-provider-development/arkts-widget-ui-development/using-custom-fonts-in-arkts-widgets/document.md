# Using Custom Fonts in ArkTS Widgets

Starting from API version 22, the [ohos.graphics.text.FontCollection.getLocalInstance](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-graphics-text#getlocalinstance22) API has been added to obtain the local font set instance. Applications can use this local instance to load custom fonts for widgets.

#### How to Develop

1.  Create a dynamic widget. For details, see [Creating an ArkTS Widget](../../../creating-an-arkts-widget/document.md).
    
2.  Add the custom font file xxx.ttf to the entry\\src\\main\\resources\\rawfile directory of the project.
    
3.  Implement the page layout code in **entry/src/main/ets/widget/pages/WidgetCard.ets**.
    
    Add two buttons to the widget page. Tapping the load font button triggers **loadFontSync** to load the font, while tapping the unload font button triggers **unloadFontSync** to unload it.
    

// entry/src/main/ets/widget/pages/WidgetCard.ets
import { text } from '@kit.ArkGraphics2D';

@Entry
@Component
struct loadFontSyncCard {
  // Use getLocalInstance to access the local font set instance.
  private fc: text.FontCollection = text.FontCollection.getLocalInstance();
  @State content: string = 'Default font';

  build() {
    Column({ space: 10 }) {
      Text(this.content)
        .fontFamily('custom') // Declare that the component uses a custom font.
      Button('load font')
        .onClick(() => {
          // Load the custom font file.
          this.fc.loadFontSync('custom', $rawfile('xxx.ttf'));
          this.content = 'Custom font';
        })
      Button('unload font')
        .onClick(() => {
          this.fc.unloadFontSync('custom');
          this.content = 'Default font';
        })
    }.width('100%')
    .height('100%')
    .justifyContent(FlexAlign.Center)
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/INoNtAKfT2ycvncO-rqeGA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061953Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=8E54C6918FD07BC109ABD5354503959A84A9E79327BB135817D391EBB1968A1C)

-   The local font set can load multiple custom fonts, with a total memory limit of 20 MB for all loaded fonts.
    
-   All widgets in an application share a single local font set instance. When a custom font is loaded or unloaded, the font settings for all widgets update synchronously.
    

## Effect

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/2V4nSZmFQlm5k0lMcy6U0g/en-us_image_0000002568764783.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061953Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=4F94805BCAEE63D8578CD650E1834A6FFE1B49ABF7AA850CE3B952B61F646F3F)

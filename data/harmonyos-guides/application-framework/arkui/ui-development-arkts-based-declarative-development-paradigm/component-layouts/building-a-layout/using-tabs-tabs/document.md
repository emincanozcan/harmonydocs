# Using Tabs (Tabs)

When there is a large amount of page information, to enable the user to focus on the currently displayed content, the page content needs to be classified to improve the page space utilization. The [Tabs](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-tabs) component can quickly switch between views on a page, improving information search efficiency and reducing the amount of information that users receive at a time.

#### Basic Layout

The **Tabs** component consists of two parts: [TabContent](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-tabcontent) and [TabBar](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-tabcontent#tabbar). **TabContent** is the content page, and **TabBar** is the navigation tab bar. The following figure shows the page structure. The layout varies according to the navigation type. In bottom navigation, top navigation, and side navigation, the navigation tab bar is located at the bottom, top, and edge, respectively.

**Figure 1** Tabs component layout

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/dr-xL05iThKbYszswoOTQA/en-us_image_0000002568684301.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=AFDA4047B8CAD7C171EF623E804BC79AFFBA23EEE49F733FEE25DFED62B3B136)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/Itp0KnBWQbCiSuC2drAE0w/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=4E48D53865CEAA82A8E2D145628F54F001D62E36BC477238D8D5758DF22F1A0E)

-   The **TabContent** component does not support setting of the common width attribute. By default, its width is the same as that of the parent **Tabs** component.
    
-   The **TabContent** component does not support setting of the common height attribute. Its height is determined by the height of the parent **Tabs** component and the **TabBar** component.
    

The **Tabs** component uses braces to wrap **TabContent** child components, as shown in Figure 2.

**Figure 2** Using Tabs and TabContent

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/IJI2DMoxRT6jLeUSxBufag/en-us_image_0000002568764311.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=D811C98F0FFEBDADB3A162529C9521D61DB4CE477C3DAF23D71C6AF112B3C879)

Each **TabContent** component should be mapped to a tab page, which can be configured through the **tabBar** attribute. The following is an example.

TabContent() {
  // The value in the app.string.homepage\_content resource file is "Home tab content."
  Text($r('app.string.homepage\_content'))
    .fontSize(30)
}
// The value in the app.string.homepage resource file is "Home."
.tabBar($r('app.string.homepage'))

When setting multiple **TabContent** components, place them in sequence in the **Tabs** component.

Tabs() {
  TabContent() {
    // The value in the app.string.homepage\_content resource file is "Home tab content."
    Text($r('app.string.homepage\_content'))
      .fontSize(30)
  }
  // The value in the app.string.homepage resource file is "Home."
  .tabBar($r('app.string.homepage'))

  TabContent() {
    // The value in the app.string.recommend\_content resource file is "Recommended tab content."
    Text($r('app.string.recommend\_content'))
      .fontSize(30)
  }
  // The value in the app.string.recommend resource file is "Recommended."
  .tabBar($r('app.string.recommend'))

  TabContent() {
    // The value in the app.string.discover\_content resource file is "Discover tab content."
    Text($r('app.string.discover\_content'))
      .fontSize(30)
  }
  // The value in the app.string.discover resource file is "Discover."
  .tabBar($r('app.string.discover'))

  TabContent() {
    // The value in the app.string.mine\_content resource file is "Me tab content."
    Text($r('app.string.mine\_content'))
      .fontSize(30)
  }
  // The value in the app.string.mine\_content resource file is "Me."
  .tabBar($r('app.string.mine'))
}

#### Bottom Navigation

Bottom navigation is the most common navigation mode in applications. The bottom navigation bar is located at the bottom of the level-1 page of the application. It enables the user to quickly have a picture of the feature categories the moment they open the application. In addition, it facilitates one-hand operations of the user. Bottom navigation generally exists as a main navigation form of an application, in that it provides convenient access to primary destinations anywhere in the application.

**Figure 3** Bottom navigation bar

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/AuKZA-yxT26O9Nc7UaHd-g/en-us_image_0000002537764586.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=510B7F6AC55C283B38E429DE8ECD14BD55E54D9F013C66B7621240734BEDE890)

You set the position of the navigation bar through the **barPosition** parameter of the **Tabs** component. By default, **barPosition** is set to **BarPosition.Start**, which means that the navigation bar is located on the top. To display the navigation bar at the bottom, set **barPosition** to **BarPosition.End**.

Tabs({ barPosition: BarPosition.End }) {
  // TabContent: Home, Discover, Recommended, and Me
  // ···
}

You can customize the appearance of the bottom navigation bar by setting the [BottomTabBarStyle](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-tabcontent#bottomtabbarstyle9) attribute of **TabContent**. For details, see [Example 9: Using Symbol Icons for Bottom Tabs](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-tabcontent#example-9-using-symbol-icons-for-bottom-tabs).

#### Top Navigation

Top navigation comes in handy when there are many content categories and users need to frequently switch between them. It is usually a further subdivision of the categories in the bottom navigation bar. For example, a theme application may provide a top navigation bar that classifies themes into image, video, and font.

**Figure 4** Top navigation bar

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/Bs0-idcXRuO-Vm_8QASh2A/en-us_image_0000002537924526.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=B325D4E88CE7FB933E85B10019D29F3B0BA9C8D3ED0128C9F49D9CDD4D3D9E6A)

Tabs({ barPosition: BarPosition.Start }) {
  // TabContent: Following, Video, Game, Digital, Technology, Sports, Movie
  // ···
}

#### Side Navigation

Side navigation is seldom used in applications. It is more applicable to landscape screens. Because the natural eye movement pattern is from left to right, the side navigation bar is located on the left side by default.

**Figure 5** Side navigation bar

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/E5YFfiLzS0KP-H2S0hCGAw/en-us_image_0000002568684303.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=67A2FFBDEFE7C7A2119B453C1D2181D7263339CE59815FA45C8AA720857E6672)

To implement the side navigation bar, set the [vertical](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-tabs#vertical) attribute of the **Tabs** component to true. By default, **vertical** is set to **false**, indicating that the content page and navigation bar are aligned vertically.

  Tabs({ barPosition: BarPosition.Start }) {
    // TabContent: Home, Discover, Recommended, and Me
    // ···
  }
// ···
  .vertical(true)
  .barWidth(100)
  .barHeight(200)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/fMiG2ZhdQK--7ats_bwJSA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=E7D6E3CB6AC4B0B92DED3983033B168D706E352D657F346277CA4BF5A52A033E)

-   When the **vertical** attribute is set to **false**, the tab bar takes up the whole screen width by default. Set [barWidth](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-tabs#barwidth) to a proper value.
    
-   When the **vertical** attribute is set to **true**, the tab bar takes up the actual content height by default. Set [barHeight](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-tabs#barheight) to a proper value.
    

#### Restricting the Scrolling of the Navigation Bar

By default, the navigation bar is scrollable. On some pages that require multi-level classification of content, for example, when both bottom navigation and top navigation are used, the scroll effect of the bottom navigation bar may conflict with that of the top navigation bar. In this case, the scrolling of the bottom navigation bar needs to be restricted to improve user experience.

**Figure 6** Restricting the scrolling of the bottom navigation bar

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/8LvdJIweSCawBggNK31BdQ/en-us_image_0000002568764313.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=CAB59815327EDBA3FFB30F4983526E17C30EC82F334E2B6CA18C67C3D7CACB80)

The attribute that enables or disables the scrolling is **scrollable**. Its default value is **true**, indicating that scrolling is enabled. To disable the scrolling, set the attribute to **false**.

  Tabs({ barPosition: BarPosition.End }) {
    TabContent() {
      Column() {
        Tabs() {
          // Content on the top navigation bar
        // ···
        }
      }
      .backgroundColor('#ff08a8f1')
      .width('100%')
    }
    // The value in the app.string.homepage resource file is "Home."
    .tabBar($r('app.string.homepage'))

    // Other TabContent content: Discover, Recommended, and Me
    // ···
  }
// ···
  .scrollable(false)

#### Fixed Navigation Bar

When the content categories are relatively fixed and not scalable, a fixed navigation bar can be used. For example, it can be used for the bottom navigation bar, which generally contains 3 to 5 categories. The fixed navigation bar cannot be scrolled or dragged. The tab bar width is evenly distributed among the categories.

**Figure 7** Fixed navigation bar

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/H3pyjvh0RmaMMOLrMRF08g/en-us_image_0000002537764588.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=3EB07D6307E29729A314E9884FB8D5C60074AF4FA32D34CBCFF7AC6DB4BABAF9)

To use a fixed navigation bar, set the [barMode](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-tabs#barmode10) attribute of the **Tabs** component to **BarMode.Fixed** (default).

Tabs({ barPosition: BarPosition.End }) {
  // TabContent: Home, Discover, Recommended, and Me
  // ···
}
.barMode(BarMode.Fixed)

#### Scrollable Navigation Bar

The top navigation bar or side navigation bar can be set to be scrollable if the screen width cannot fully accommodate all the tabs. With a scrollable navigation bar, users can reveal tabs beyond the visible area by touching or swiping on the navigation bar.

**Figure 8** Scrollable navigation bar

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/SFgvZaRoT7e5rRdW-WWjIA/en-us_image_0000002537924528.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=92E522F283E9158277F47AB04D6086AA19676533ACC049851BFC666CA7CEAFF5)

To use a scrollable navigation bar, set the **barMode** attribute of the **Tabs** component to **BarMode.Scrollable**.

Tabs({ barPosition: BarPosition.Start }) {
  // TabContent: follow, video, game, digital, technology, sports, movie, humanities, art, nature, and military
  // ···
}
.barMode(BarMode.Scrollable)

#### Customizing the Navigation Bar

The bottom navigation bar is generally used on the home page of an application. To deliver a more vibrant experience, you can customize the style of the navigation bar, combining use of text and icons to signify the tab content.

**Figure 9** Custom navigation bar

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/Ym4w5mKOSo2hEkBgk03lxg/en-us_image_0000002568684305.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=46366FD07E71F591BA6963C6B1FAB0511BCD24303F7FACCD40E6F042AADE3F0A)

By default, the system uses an underscore (\_) to indicate the active tab. For a custom navigation bar, you need to implement the corresponding style to distinguish active tabs from inactive tabs.

To customize the navigation bar, use the **tabBar** parameter and pass in to it custom function component styles in **CustomBuilder** mode. In this example, a custom function component **tabBuilder** is declared, and the input parameters include **title** (tab title), **targetIndex** (target index of the tab), **selectedImg** (image for the selected state), and **normalImg** (image for the unselected state). The UI display style is determined based on whether the value of **currentIndex** (index of the active tab) matches that of **targetIndex** (target index of the tab).

@State currentIndex: number = 0;

@Builder
tabBuilder(title: ResourceStr, targetIndex: number, selectedImg: Resource, normalImg: Resource) {
  Column() {
    Image(this.currentIndex === targetIndex ? selectedImg : normalImg)
      .size({ width: 25, height: 25 })
    Text(title)
      .fontColor(this.currentIndex === targetIndex ? '#1698CE' : '#6B6B6B')
  }
  .width('100%')
  .height(50)
  .justifyContent(FlexAlign.Center)
}

Pass the custom function component to the **tabBar** attribute corresponding to the tab content and transfer the corresponding parameters.

TabContent() {
  Column() {
    // The value in the app.string.mine\_content resource file is "Me tab content."
    Text($r('app.string.mine\_content'))
  }
  .width('100%')
  .height('100%')
  .backgroundColor('#007DFF')
}
// The value in the app.string.mine resource file is "Me."
.tabBar(this.tabBuilder($r('app.string.mine'), 0, $r('app.media.mine\_selected'), $r('app.media.mine\_normal')))

#### Switching to a Specified Tab

Non-custom navigation bars follow the default switching logic. If you are using a custom navigation bar, you must manually implement the logic for switching tabs so that when the user switches to a tab, the application displays the corresponding tab page.

**Figure 10** Content page and tab bar not synced

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/ADfkEGpYSIq00ftsdxFd5g/en-us_image_0000002568764315.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=B2EBA9AF66C2DA2B94F040C648FD8E8FFC93EC23E000A5D31C76CFF8117A7308)

Since API version 18, the **Tabs** component supports the [onSelected](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-tabs#onselected18) event method. This method listens for index changes and passes the selected element's index value to **selectIndex**, enabling tab switching functionality.

@Entry
@Component
export struct ContentPageNoAndTabLinkage {

  @State selectIndex: number = 0;
  @Builder tabBuilder(title: Resource, targetIndex: number) {
    Column() {
      Text(title)
        .fontColor(this.selectIndex === targetIndex ? '#1698CE' : '#6B6B6B')
    }
  }
  build() {
    NavDestination() {
      Column({ space: 12 }) {
        // ...
          Tabs({ barPosition: BarPosition.End }) {
            TabContent() {
              // The value in the app.string.homepage\_content resource file is "Home tab content."
              Text($r('app.string.homepage\_content')).width('100%').height('100%').backgroundColor('rgb(213,213,213)')
                .fontSize(40).fontColor(Color.Black).textAlign(TextAlign.Center)
            // The value in the app.string.homepage resource file is "Home."
            }.tabBar(this.tabBuilder($r('app.string.homepage'), 0))

            TabContent() {
              // The value in the app.string.discover\_content resource file is "Discover tab content."
              Text($r('app.string.discover\_content')).width('100%').height('100%').backgroundColor('rgb(112,112,112)')
                .fontSize(40).fontColor(Color.Black).textAlign(TextAlign.Center)
            // The value in the app.string.discover resource file is "Discover."
            }.tabBar(this.tabBuilder($r('app.string.discover'), 1))

            TabContent() {
              // The value in the app.string.recommend\_content resource file is "Recommended tab content."
              Text($r('app.string.recommend\_content')).width('100%').height('100%').backgroundColor('rgb(39,135,217)')
                .fontSize(40).fontColor(Color.Black).textAlign(TextAlign.Center)
            // The value in the app.string.recommend resource file is "Recommended."
            }.tabBar(this.tabBuilder($r('app.string.recommend'), 2))

            TabContent() {
              // The value in the app.string.mine\_content resource file is "Me tab content."
              Text($r('app.string.mine\_content')).width('100%').height('100%').backgroundColor('rgb(0,74,175)')
                .fontSize(40).fontColor(Color.Black).textAlign(TextAlign.Center)
            }
            // The value in the app.string.mine resource file is "Me."
            .tabBar(this.tabBuilder($r('app.string.mine'), 3))
          }
          .animationDuration(0)
          .backgroundColor('#F1F3F5')
          .onSelected((index: number) => {
            this.selectIndex = index;
          })
        // ...
      }
      .width('100%')
      // ...
    }
    // ...
  }
}

**Figure 11** Content page and tab bar synced

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/3ClosRFsQ3-pziBjX_7XpA/en-us_image_0000002537764590.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=AF4B64CAB3107950ECE15F7EFD557D2971CC3A7DA5B39798F8D2D2EE4C1CD2D7)

To enable switching between content pages and tabs without swiping, you can pass **currentIndex** to the **index** parameter of **Tabs**. By changing the value of **currentIndex**, you can navigate to the content page corresponding to a specific index. Alternatively, use [TabsController](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-tabs#tabscontroller), which is the controller for the **Tabs** component, to manage switching of tabs. By using the **changeIndex** API of **TabsController**, you can set your application to display the tab content corresponding to the specified index.

// ...
  @State currentIndex: number = 2;
  @State currentAnimationMode: AnimationMode = AnimationMode.CONTENT\_FIRST;
  private controller: TabsController = new TabsController();

  // ...
              Tabs({ barPosition: BarPosition.End, index: this.currentIndex, controller: this.controller }) {
                // ...
              }
              .animationDuration(0)
              .height(300)
              .animationMode(this.currentAnimationMode)
              .onChange((index: number) => {
                this.currentIndex = index;
              })

              // The value in the app.string.ContentWillChange\_animationMode resource file is "Dynamically Change AnimationMode."
              Button($r('app.string.ContentWillChange\_animationMode')).width('50%').margin({ top: 20 })
                .onClick(()=>{
                  if (this.currentAnimationMode === AnimationMode.CONTENT\_FIRST) {
                    this.currentAnimationMode = AnimationMode.ACTION\_FIRST;
                  } else if (this.currentAnimationMode === AnimationMode.ACTION\_FIRST) {
                    this.currentAnimationMode = AnimationMode.NO\_ANIMATION;
                  } else if (this.currentAnimationMode === AnimationMode.NO\_ANIMATION) {
                    this.currentAnimationMode = AnimationMode.CONTENT\_FIRST\_WITH\_JUMP;
                  } else if (this.currentAnimationMode === AnimationMode.CONTENT\_FIRST\_WITH\_JUMP) {
                    this.currentAnimationMode = AnimationMode.ACTION\_FIRST\_WITH\_JUMP;
                  } else if (this.currentAnimationMode === AnimationMode.ACTION\_FIRST\_WITH\_JUMP) {
                    this.currentAnimationMode = AnimationMode.CONTENT\_FIRST;
                  }
                })

              // The value in the app.string.ContentWillChange\_changeIndex resource file is "Dynamically Change Index."
              Button($r('app.string.ContentWillChange\_changeIndex')).width('50%').margin({ top: 20 })
                .onClick(() => {
                  this.currentIndex = (this.currentIndex + 1) % 4;
                })

              Button('changeIndex').width('50%').margin({ top: 20 })
                .onClick(() => {
                  let index = (this.currentIndex + 1) % 4;
                  this.controller.changeIndex(index);
                })

**Figure 12** Switching to a specific tab page

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/ENWHZ0ymR_KtnHs_re9yWQ/en-us_image_0000002537924530.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=778A039898A5AAA8A4CC1FC5DFC603462414A7AA1BABCD9CAF8020407537AE89)

You can use the [onContentWillChange](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-tabs#oncontentwillchange12) API of the **Tabs** component to customize the interception callback. The interception callback function is called when a new page is about to be displayed. If the callback returns **true**, the tab can switch to the new page. If the callback returns **false**, the tab cannot switch to the new page and will remain on the current page.

  Tabs({ barPosition: BarPosition.End, index: this.currentIndex, controller: this.controllerTwo }) {
    // ···
  }
// ···
  .onContentWillChange((currentIndex, comingIndex) => {
    if (comingIndex == 2) {
      return false;
    }
    return true;
  })

**Figure 13** Customizing the page switching interception event

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/07/v3/5Ssi-iMXQSGoSEVt_k8QDQ/en-us_image_0000002568684307.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=2C74BEA9F2AAB69F3B9DC2D2A4CF9A3AD0B526FA67302957E6100E8CAAB51BAC)

#### Supporting Aging-Friendly Design

In aging-friendly scenarios with large font sizes, the bottom tab bar offers a dialog box with large fonts for content display. When the component detects a large font setting, it constructs a long-press dialog box based on the configured text and icons. After the user long-presses the tab bar and then swipes in the dialog box to switch to the next tab, the dialog box updates with content of the new tab. Upon releasing, the dialog box closes and the UI switches to the corresponding tab page.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/13ucggXhTvOIPPJKvdRDaw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=4DFB81223FCF25093F8F6D87108D1F5E831EEC99C066CB89E4B1823F1CC8EF6D)

The dialog box applies only to bottom tab bars, that is, tab bars in the style of **BottomTabBarStyle**.

**Figure 14** Displaying an aging-friendly dialog box by long-pressing the bottom tab bar in an aging-friendly scenario

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/0LKNfIDHQSCPaPWk9j6bsg/en-us_image_0000002568764317.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=E19B8920AC6E64C2422B091C7A9E89113C0C7D730CDBBBAEDCAEF977F9898C30)

import { abilityManager, Configuration } from '@kit.AbilityKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { uiAppearance } from '@kit.ArkUI';
import { hilog } from '@kit.PerformanceAnalysisKit';

const DOMAIN = 0x0000;
const TAG: string = 'AgeFriendlyTabs';
@Entry
@Component
export struct AgeFriendlyTabs {
  @State fontColor: string = '#182431';
  @State selectedFontColor: string = '#007DFF';
  @State currentIndex: number = 0;
  @State currentFontSizeScale: string = '';
  @State showBuilderTab: boolean = false;
  @State fontSize: number = 15;
  private darkModeKey: string\[\] = Object.keys(uiAppearance.DarkMode).filter(
    key => typeof uiAppearance.DarkMode\[key\] === 'number');

  async setFontScale(scale: number): Promise<void> {
    let configInit: Configuration = {
      fontSizeScale: scale,
    };
    abilityManager.updateConfiguration(configInit, (err: BusinessError) => {
      if (err) {
        hilog.error(DOMAIN, TAG, 'updateConfiguration fail, err: %{public}s', JSON.stringify(err));
        this.getUIContext().getPromptAction().showToast({ message: \`scale:${scale}, err:${JSON.stringify(err)}\` });
      } else {
        this.currentFontSizeScale = String(scale);
        if (scale > 1) {
          this.fontSize = 8;
        } else {
          this.fontSize = 15;
        }
        hilog.info(DOMAIN, TAG, 'updateConfiguration success.');
        this.getUIContext().getPromptAction().showToast({ message: \`scale:${scale}, updateConfiguration success.\` });
      }
    });
  }

  darkMode(isDarkMode: boolean): void {
    let mode: uiAppearance.DarkMode = uiAppearance.DarkMode.ALWAYS\_LIGHT;
    if (isDarkMode) {
      mode = uiAppearance.DarkMode.ALWAYS\_DARK;
    }
    if (mode == uiAppearance.getDarkMode()) {
      hilog.info(DOMAIN, TAG, \`TitleDarkMode Set ${this.darkModeKey\[mode\]} successfully.\`);
      return;
    }
    try {
      uiAppearance.setDarkMode(mode).then(() => {
        hilog.info(DOMAIN, TAG, \`TitleDarkMode Set ${this.darkModeKey\[mode\]} successfully.\`);
      }).catch((error: Error) => {
        hilog.error(DOMAIN, TAG, \`TitleDarkMode Set ${this.darkModeKey\[mode\]} failed, ${error.message}\`);
      });
    } catch (error) {
      let message = (error as BusinessError).message;
      hilog.error(DOMAIN, TAG, \`TitleDarkMode Set dark-mode failed, ${message}\`);
    }
  }

  build() {
    NavDestination() {
      Column() {
        Column() {
          Row() {
            Text(\`current fontSizeScale:${this.currentFontSizeScale}\`)
              .margin({ top: 5, bottom: 5 })
              .fontSize(this.fontSize)
          }

          Row() {
            Button('1.75')
              .margin({ top: 5, bottom: 5 })
              .fontSize(this.fontSize)
              .width('40%')
              .onClick(async () => {
                await this.setFontScale(1.75);
              })
            Button('2')
              .margin({ top: 5, bottom: 5 })
              .fontSize(this.fontSize)
              .width('40%')
              .onClick(async () => {
                await this.setFontScale(2);
              })
          }.margin({ top: 25 })

          Row() {
            Button('3.2')
              .margin({ top: 5, bottom: 5 })
              .fontSize(this.fontSize)
              .width('40%')
              .onClick(async () => {
                await this.setFontScale(3.2);
              })
            Button('1')
              .margin({ top: 5, bottom: 5 })
              .fontSize(this.fontSize)
              .width('40%')
              .onClick(async () => {
                await this.setFontScale(1);
              })
          }

          Row() {
            // The value in the app.string.Dark\_mode resource file is "Dark Mode."
            Button($r('app.string.Dark\_mode'))
              .margin({ top: 5, bottom: 5 })
              .fontSize(this.fontSize)
              .width('40%')
              .onClick(async () => {
                this.darkMode(true);
              })
            // The value in the app.string.Light\_mode resource file is "Light Mode."
            Button($r('app.string.Light\_mode'))
              .margin({ top: 5, bottom: 5 })
              .fontSize(this.fontSize)
              .width('40%')
              .onClick(async () => {
                this.darkMode(false);
              })
          }
        }.alignItems(HorizontalAlign.Start)

        Column() {
          Tabs({ barPosition: BarPosition.End }) {
            TabContent() {
              Column().width('100%').height('100%').backgroundColor(Color.Pink)
            }.tabBar(new BottomTabBarStyle($r('sys.media.ohos\_app\_icon'), 'OverLength'))
            TabContent() {
              Column().width('100%').height('100%').backgroundColor(Color.Yellow)
            }.tabBar(new BottomTabBarStyle($r('sys.media.ohos\_app\_icon'), 'SixLine'))
            TabContent() {
              Column().width('100%').height('100%').backgroundColor(Color.Blue)
            }.tabBar(new BottomTabBarStyle($r('sys.media.ohos\_app\_icon'), 'Blue'))
            TabContent() {
              Column().width('100%').height('100%').backgroundColor(Color.Green)
            }.tabBar(new BottomTabBarStyle($r('sys.media.ohos\_app\_icon'), 'Green'))
          }
          .vertical(false)
          .scrollable(true)
          .barMode(BarMode.Fixed)
          .onChange((index: number) => {
            hilog.info(DOMAIN, TAG, index.toString());
          })
          .width('100%')
          .backgroundColor(0xF1F3F5)
        }.width('80%').height(200)
        .margin({ top: 200 })
      }.width('100%')
    }
  }
}

#### Controlling the Number of Cached Pages

Since API version 19, you can use the cachedMaxCount API to set the maximum number of cached child components and specify the cache mode. By default, all **TabContent** components are preloaded when the **Tabs** component is created, and the loaded pages remain in memory, which may cause performance and memory issues. To control the number of cached pages, set the cachedMaxCount attribute. Once this attribute is configured, pages are no longer preloaded but instead use lazy loading (pages load only when switched to). When users switch between pages, the [TabsCacheMode](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-tabs#tabscachemode19) attribute determines whether to retain or release pages based on the specified mode.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/jfJ7BhlsRo-ko8yXMKnBOA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=B5C8981547D88C4A2A57E571751E65552B0E53BB08223530488E762508603A72)

-   When **TabsCacheMode** is set to **CACHE\_BOTH\_SIDE**, the currently displayed child component and the adjacent components on both sides are cached.
    
-   When **TabsCacheMode** is set to **CACHE\_LATEST\_SWITCHED**, the currently displayed child component and the most recently switched child component are cached.
    
-   If a page switching animation is enabled and users switch directly from page 1 to page 3, the animation will include page 2, causing it to be temporarily loaded. If page 2 falls outside the cache range, it will be released immediately after the page switching animation completes.
    

**Figure 15** Page switching by clicking the yellow button with page caching enabled

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/3WTL6-4WRxKyASsddUjobg/en-us_image_0000002537764592.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=A8CAF00A2E57C25E90D7CD62CC959FF2CCE3DB4F14AF5B117EBDA9611E3EA5A0)

@Entry
@Component
export struct NumberOfCachesTabBar {
  build() {
    // ···
          Tabs({ barPosition: BarPosition.Start }) {
            TabContent() {
              MyComponent({ color: '#00CB87' })
            }.tabBar(SubTabBarStyle.of('green'))

            TabContent() {
              MyComponent({ color: '#007DFF' })
            }.tabBar(SubTabBarStyle.of('blue'))

            TabContent() {
              MyComponent({ color: '#FFBF00' })
            }.tabBar(SubTabBarStyle.of('yellow'))

            TabContent() {
              MyComponent({ color: '#E67C92' })
            }.tabBar(SubTabBarStyle.of('pink'))

            TabContent() {
              MyComponent({ color: '#FF0000' })
            }.tabBar(SubTabBarStyle.of('red'))
          }
          .width(360)
          .height(296)
          .backgroundColor('#F1F3F5')
          .cachedMaxCount(1, TabsCacheMode.CACHE\_BOTH\_SIDE)
        // ···
  }
}

@Component
struct MyComponent {
  private color: string = '';

  aboutToAppear(): void {
    console.info('aboutToAppear backgroundColor:' + this.color);
  }

  aboutToDisappear(): void {
    console.info('aboutToDisappear backgroundColor:' + this.color);
  }

  build() {
    Column()
      .width('100%')
      .height('100%')
      .backgroundColor(this.color)
  }
}

Based on the preceding example code, the caching behavior in different scenarios is as follows:

1.  In Figure 16, the default page switching animation is enabled and the **CACHE\_BOTH\_SIDE** mode is used with **n=2**. When users switch to the yellow page using the tab bar, TabContent1 through TabContent3 are cached. Subsequently switching to the red page releases TabContent1 and TabContent2, while caching TabContent3 through TabContent5.
    
    **Figure 16** Default page switching animation in CACHE\_BOTH\_SIDE mode
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/KkT3GNjpS_yYFcUgvGr8aA/en-us_image_0000002537924532.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=056955121959B19E671992429CC0346953031504C13AAFC77A211DC76F6272DF)
    
2.  In Figure 17, the default page switching animation is enabled and the **CACHE\_LATEST\_SWITCHED** mode is used with **n=2**. When users switch to the yellow page using the tab bar, TabContent1 and TabContent3 are cached while TabContent2 is released. Subsequently switching to the red page caches TabContent1, TabContent3, and TabContent5, while releasing TabContent4.
    
    **Figure 17** Default page switching animation in CACHE\_LATEST\_SWITCHED mode
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/ancq5BCTQTiSovDTQY3HZg/en-us_image_0000002568684309.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=33EFD7AD0DF2B356532B6C8D6A0B71AF0B7C22621309330652C4D02F6C0D0F36)
    
3.  In Figure 18, the default page switching animation is disabled and the **CACHE\_BOTH\_SIDE** mode is used with **n=2**. When users switch to the yellow page using the tab bar, TabContent1 and TabContent3 are cached. Subsequently switching to the red page caches TabContent3 and TabContent5, while releasing TabContent1.
    
    **Figure 18** CACHE\_BOTH\_SIDE mode with the page switching animation disabled
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/F9Hg_W7vT5m0yuRNjAeHGQ/en-us_image_0000002568764319.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=D1E0736AC07DDF953FAC39315D215797CC93547211598B6448F997A39EFB34E9)
    
4.  In Figure 19, the default page switching animation is disabled and the **CACHE\_LATEST\_SWITCHED** mode is used with **n=2**. When users switch to the yellow page using the tab bar, TabContent1 and TabContent3 are cached. Subsequently switching to the red page caches TabContent1, TabContent3, and TabContent5.
    
    **Figure 19** CACHE\_LATEST\_SWITCHED mode with the page switching animation disabled
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0a/v3/vDkqb4qKQiyU0Xv_H1X7jg/en-us_image_0000002537764594.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=B45FDAEABDA480E1BD462668B1DDDDB82957E7F633EC9047058B320C0D69FBAE)

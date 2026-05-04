# Adapting the Application Layout to Multi-Window

#### Significance of Adapting the Application Layout to Multi-Window

After an application enters the Multi-Window (floating window or split-screen) mode from the full-screen mode, the window size and aspect ratio change. As such, you need to develop the adaptive layout of the application window in different sizes and aspect ratios, to ensure that the application window can deliver the best visual effect and user experience.

## Aspect Ratios of Floating Windows

The following table lists the aspect ratios of floating windows supported by different devices.

| 
Device

 | 

Aspect Ratio of a Portrait Floating Window

 | 

Aspect Ratio of a Landscape Floating Window

 |
| :-- | :-- | :-- |
| 

Mobile phone

 | 

3:4.575

 | 

16:9

 |
| 

Unfolded screens of a foldable mobile phone

 | 

9:16

 | 

16:9

 |

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/7o1qtFSXSyC-eO90pccHXg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061946Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=F323BBC657E50D65637AB93CD3384EC9FD468FD9F36FA8CBFFA10F897F763068)

-   The avoid area of the window-top control bar is not included in the application layout area. The height of the application layout area is equal to the window height minus the 32 vp of the avoid area.
-   Mobile phone: In floating window mode, the actual width of the application window is the screen width. The height is dynamically adjusted based on the aspect ratio 3:4.575 in portrait mode and 16:9 in landscape mode. (If the 16:9 ratio goes beyond the screen's dimensions, the current full-screen ratio is used for calculations).
-   Unfolded screens of a foldable mobile phone: In floating window mode, the actual width of the application window is the screen width measured when the screens are folded. The height is dynamically adjusted based on the aspect ratio 9:16 in portrait mode and 16:9 in landscape mode.

## Ratios of Split Screens

Currently, both upper/lower split screens and left/right split screens are supported.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/Apr0hwPUQBWjNAqISRrTxg/en-us_image_0000002529582157.jpg?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061946Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=4B0E7F77A6283E2C0C5A8AA6926B6C7379505BD18A977FDC251DE9E8FE0BE4B3 "Click to enlarge")

The split-screen ratio refers to the ratio of the sizes of two application windows in split-screen mode. Adjusting this ratio will adjust the sizes of the application windows.

By default, the split-screen ratio is 1:1. Users can drag the divider in the middle to change this ratio. The ratio of upper and lower split screens can be 1:2, 1:1, or 2:1, and that of the left and right split screens can only be 1:1. The ratio for unfolded screens of a foldable mobile phone can only be 1:1, regardless of whether they are upper/lower split or left/right split.

| 
Device

 | 

Default Split-Screen Ratio

 | 

Adjustable Split-Screen Ratio

 |
| :-- | :-- | :-- |
| 

Mobile phone

 | 

1:1

 | 

Upper and lower split screens: 1:1, 1:2, and 2:1

Left and right split screens: 1:1

 |
| 

Unfolded screens of a foldable mobile phone

 | 

1:1

 | 

Upper and lower split screens and left and right split screens: 1:1

 |

The application layout can be updated in adaptive layout and responsive layout modes to avoid truncation, extrusion, and stacking.

#### Solutions of Adapting the Application Layout to Multi-Window

When an application enters the Multi-Window mode (regardless of whether it is in floating window or split-screen mode), its window size changes. Therefore, the application needs to adjust its layout based on the window size.

The application can call the [on('windowSizeChange')](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-window-window#onwindowsizechange7) API to listen for window size changes, and then adjust its layout based on the changed window size.

The procedure is as follows:

1.  Obtain a **Window** object from the **onWindowStageCreate** callback.
2.  Obtain the window size from **windowRect** in the return value of the **getWindowProperties** API and write the window size into the AppStorage as the initial window size on the UI side.
3.  Use **on('windowSizeChange')** to listen for window size changes and write the changes into the AppStorage for layout on the UI side.
4.  Use @StorageLink to bind the UI side to the AppStorage. Once the binding is successful, changes in the data corresponding to the key values in the AppStorage will be synchronized to the UI side.
5.  As the data decorated by @StorageLink is a status variable, components are re-rendered if the window size changes. You need to dynamically adjust the application layout based on the latest window size.

// EntryAbility.ets
import { UIAbility } from '@kit.AbilityKit';
import { window } from '@kit.ArkUI';

export default class EntryAbility extends UIAbility {
  onWindowStageCreate(windowStage: window.WindowStage): void {
    console.info('Ability onWindowStageCreate.');
    windowStage.getMainWindow().then((windowClass) => {
      // Obtain the window size and write it into the AppStorage.
      AppStorage.setOrCreate('winWidth', windowClass.getWindowProperties().windowRect.width);
      AppStorage.setOrCreate('winHeight', windowClass.getWindowProperties().windowRect.height);
      // Listen for window size changes.
      windowClass.on('windowSizeChange', (windowSize) => {
        AppStorage.setOrCreate('winWidth', windowSize.width);
        AppStorage.setOrCreate('winHeight', windowSize.height);
      });
    });
    windowStage.loadContent('pages/Index', (err) => {
      if (err.code) {
        console.error('Failed to load the content. Cause: ' + JSON.stringify(err));
        return;
      }
      console.info('Succeeded in loading the content.');
    });
  }
}

// Index.ets
@Entry
@Component
struct Index {
  // Initialize parameter settings, which are initialized to the values stored in the AppStorage.
  @StorageLink('winWidth') winWidth: number = 1260;
  @StorageLink('winHeight') winHeight: number = 2224;

  aboutToAppear() {
    console.info('Current window size. width: ' + this.winWidth + ', height: ' + this.winHeight);
  }

  build() {
    Row() {
      // Dynamically adjust the application layout based on the winWidth and winHeight.
      // ...
    }
    .size({
      width: this.getUIContext().px2vp(this.winWidth),
      height: this.getUIContext().px2vp(this.winHeight)
    })
  }
}

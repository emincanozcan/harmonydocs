# Environment: Querying the Device Environment

You may want your application to behave differently based on the device environment where the application is running, for example, switching to dark mode or a specific language. In this case, you need the **Environment** API for device environment query.

The **Environment** API is a singleton object created by the ArkUI framework at application startup, providing [AppStorage](../appstorage-storing-application-wide-ui-state/document.md) with properties reflecting the application's runtime state. All properties are immutable and simple types.

The **Environment** API enables reading system environment variables and writing their values to AppStorage. You must access these values through AppStorage. For details, see [Environment Built-in Parameters](#environment-built-in-parameters).

Before reading this topic, you are advised to read [AppStorage](../appstorage-storing-application-wide-ui-state/document.md).

#### Environment Built-in Parameters

| Key | Data Type | Description |
| :-- | :-- | :-- |
| accessibilityEnabled | string | Whether to enable screen reader accessibility. **true**: enable; **false**: disable. |
| colorMode | [ColorMode](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-state-management-environment-variables#colormode) | 
Color mode.

\- **ColorMode.LIGHT**: light color mode.

\- **ColorMode.DARK**: dark color mode.

 |
| fontScale | number | 

Font scale. To enable the font scale to change with the system, set the [configuration](../../../../../../../getting-started/development-fundamentals/application-configuration-files-in-stage-model/app-json5-configuration-file/document.md#configuration) tag.

The default value follows the default system settings.

 |
| fontWeightScale | number | 

Font weight. The value range varies by system or device model.

The default value follows the default system settings.

 |
| layoutDirection | [LayoutDirection](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-state-management-environment-variables#layoutdirection) | 

Layout direction.

**LayoutDirection.LTR**: from left to right.

**LayoutDirection.RTL**: from right to left.

 |
| languageCode | string | 

System language code. The value must be in lowercase, for example, **zh**.

The default value follows the default system settings.

 |

#### Constraints

**Environment** can be called only when [UIContext](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-uicontext) is specified. You call this API inside [runScopedTask](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-uicontext#runscopedtask) to make context explicit. If the call is not made in a location where the UI context is explicit, no device environment data can be obtained.

import { UIAbility } from '@kit.AbilityKit';
import { window } from '@kit.ArkUI';

export default class EntryAbility extends UIAbility {
  onWindowStageCreate(windowStage: window.WindowStage) {
    windowStage.loadContent('pages/Index');
    let window = windowStage.getMainWindow();
    window.then(window => {
      let uiContext = window.getUIContext();
      uiContext.runScopedTask(() => {
        Environment.envProp('languageCode', 'en');
      });
    });
  }
}

#### Use Scenarios

## Accessing Environment Parameters from the UI

-   Use Environment.[envProp](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-state-management#envprop10) to store device environment variables in AppStorage.
    
    // Store languageCode to AppStorage. The default value is en.
    Environment.envProp('languageCode', 'en');
    
-   Obtain the value of **languageCode** through @StorageProp in the custom component.
    
    @StorageProp('languageCode') lang: string = 'en';
    

The chain of updates is as follows: Environment > AppStorage > Component.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/07/v3/TsQzNT5PSSy6lvX23oui4A/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061929Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=C43A0A2F18725F393A3615582B034686A1EEB409F3902FF13AC6FD768034BCE6)

The application cannot modify environment variables. Therefore, @StorageProp is used to obtain them. In this way, even if environment variables are modified in the component, the modification is not synchronized back to AppStorage, affecting the result of obtaining the environment variables in other components.

// Store languageCode to AppStorage.
Environment.envProp('languageCode', 'en');

@Entry
@Component
struct UiEnvironment {
  @StorageProp('languageCode') languageCode: string = 'en';

  build() {
    Row() {
      Column() {
        // Obtain the current device language code.
        Text(this.languageCode)
      }
    }
  }
}

## Using Environment in Application Logic

import { hilog } from '@kit.PerformanceAnalysisKit';

const DOMAIN = 0x0001;
const TAG = 'environmentalProject';

// Store languageCode to AppStorage.
Environment.envProp('languageCode', 'en');
// Obtain the one-way bound languageCode variable from AppStorage.
const lang: SubscribedAbstractProperty<string> = AppStorage.prop('languageCode');

if (lang.get() === 'en') {
  // Replace $r('app.string.AppliedLogic\_Hello') with the actual resource file. In this example, the value in the resource file is 'Hello!'.
  hilog.info(DOMAIN, TAG, \`${$r('app.string.AppliedLogic\_Hello')}\`);
} else {
  hilog.info(DOMAIN, TAG, 'Hello!');
}

# Implementing Dark and Light Mode Adaptation

#### Overview

To enhance user experience, applications should adapt to the system's dark and light modes. There are two primary scenarios for implementing this adaptation:

[Following the system's color mode](#following-the-systems-color-mode)

[Setting the color mode independently](#setting-the-color-mode-independently)

#### Following the System's Color Mode

1.  Color Adaptation
    
    -   Custom Resource Implementation
        
        Create a **dark** folder under the **resources** directory and add a **color.json** file to define dark mode color resources. For details, see [Resource Categories and Access](../../../../../getting-started/resource-categories-and-access/document.md).
        
        Figure 1 Structure of the resources directory
        
        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/E0IN-9w5RIe8NKJJAHQdkQ/en-us_image_0000002537924798.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=EF7D347BF425659EB71E32F47E95C852C01F5B249CF4919254FCC1206D7FF562)
        
        The following is the example configuration:
        
        **base/element/color.json** file:
        
        {
          "color": \[
            {
              "name": "app\_title\_color",
              "value": "#000000"
            }
          \]
        }
        
        **dark/element/color.json** file:
        
        {
          "color": \[
            {
              "name": "app\_title\_color",
              "value": "#FFFFFF"
            }
          \]
        }
        
    -   System Resource Implementation
        
        You can use [system-provided resources](../../../../../getting-started/resource-categories-and-access/document.md#system-resources), which automatically adapt to different configurations including the device type and dark or light mode. The same resource ID can have different values under these configurations. This means you don't need to create separate color resources for dark and light modes. Instead, you can reference system resources to maintain a consistent look. For example, to set your application's text color, simply use:
        
        Text('Use system-defined colors')
          .fontColor($r('sys.color.ohos\_id\_color\_text\_primary'))
        
2.  Image Resource Adaptation
    
    To adapt images to dark and light modes, use resource qualifier directories. Specifically, place images with the same name in the **dark/media** directory. Reference these images using the **$r** syntax based on their **key** values. The system will automatically load the appropriate image based on the current mode.
    
    For SVG icons, use the [fillColor](../../media-display/image-display-image/document.md#displaying-vector-images) attribute with system resources to dynamically adjust their appearance for dark and light modes, eliminating the need for separate image sets.
    
    Image($r('app.media.pic\_svg'))
      .width(50)
      .fillColor($r('sys.color.ohos\_id\_color\_text\_primary'))
    
3.  Web Component Adaptation
    
    The **Web** component supports dark color mode configuration. For details, see [Setting the Dark Mode](../../../../arkweb/setting-basic-attributes-and-events/setting-dark-mode/document.md).
    
4.  Custom Node Adaptation
    
    Custom nodes **BuilderNode** and **ComponentContent** require manual propagation of system environment change events to trigger complete node updates. For implementation details, see the [BuilderNode system environment change](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-buildernode#updateconfiguration12) section.
    
    // Record the created custom node object.
    const builderNodeMap: BuilderNode<\[Params\]>\[\] = \[\];
    
    class MyFrameCallback extends FrameCallback {
      onFrame() {
        updateColorMode();
      }
    }
    
    function updateColorMode() {
      builderNodeMap.forEach((value, index) => {
        // Notify the BuilderNode of the environment changes to trigger switching between light and dark modes.
        value.updateConfiguration();
      })
    }
    // ···
      aboutToAppear(): void {
        // ···
            this.getUIContext()?.postFrameCallback(new MyFrameCallback());
        // ···
      }
    
5.  Listening for Color Mode Switching Events
    
    Applications can listen for system color mode changes and perform custom logic, such as initializing resources of other types. When an application uses [setColorMode](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-inner-application-uiabilitycontext#setcolormode18) to manually set the color mode, it will not receive the **onConfigurationUpdate** callback. Except for this case, this listener remains effective regardless of whether the application follows the system's color mode changes.
    
    a. Save the current color mode to the AppStorage in the **onCreate()** lifecycle of the AbilityStage.
    
    onCreate(): void {
      // ···
      AppStorage.setOrCreate('currentColorMode', this.context.config.colorMode);
    }
    
    b. Update the color mode to the AppStorage in the **onConfigurationUpdate()** lifecycle callback of the AbilityStage..
    
    onConfigurationUpdate(newConfig: Configuration): void {
      AppStorage.setOrCreate('currentColorMode', newConfig.colorMode);
      hilog.info(0x0000, 'testTag', 'the newConfig.colorMode is %{public}s', JSON.stringify(AppStorage.get('currentColorMode')) ?? '');
    }
    
    c. Use @StorageProp and @Watch to listen for color mode changes and refresh the state variable.
    
    @StorageProp('currentColorMode') @Watch('onColorModeChange') currentMode: number =
      ConfigurationConstant.ColorMode.COLOR\_MODE\_LIGHT;
    
    d. Refresh the state variable based on the latest color mode in the **aboutToAppear()** API.
    
    aboutToAppear(): void {
      // ···
      if (this.currentMode == ConfigurationConstant.ColorMode.COLOR\_MODE\_LIGHT) {
        // Resource initialization logic for light mode
      // ···
      } else {
        // Resource initialization logic for dark mode
      // ···
      }
    }
    
    e. Implement the same logic in the @Watch callback function.
    
    onColorModeChange(): void {
      if (this.currentMode == ConfigurationConstant.ColorMode.COLOR\_MODE\_LIGHT) {
        // Resource initialization logic for light mode
      // ···
      } else {
        // Resource initialization logic for dark mode
      // ···
      }
    }
    
6.  Partial Adaptation
    
    Using [WithTheme](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-with-theme), you can set three [color modes](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-attributes-foreground-blur-style#themecolormode): follow the system, light mode, and dark mode.
    
    Within the scope of **WithTheme**, component styles adapt to the specified color mode by accessing the corresponding system and application resource values, ensuring components adjust their appearance based on the configured mode. For details, see [Setting a Custom Theme Style for Specific Application Pages](../configuring-in-application-theme-skinning/document.md#setting-a-custom-theme-style-for-specific-application-pages).
    

#### Setting the Color Mode Independently

By default, applications follow the system's color mode. When configured this way, the application's color mode becomes fixed and no longer follows system changes.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/YPIIShooSL-sYUGbLE7zBA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=D285BBC572E76889C383EE19DC3A2763E18A65ACB70DC57BC1D654D3DBB6FCA9)

If an application is not specifically adapted for dark mode, directly following the system settings may cause display issues in dark mode. As a workaround, this method can be used to lock the application in light mode.

onCreate(want: Want, launchParam: AbilityConstant.LaunchParam): void {
  try {
    hilog.info(0x0000, 'testTag', '%{public}s', 'Ability onCreate');
    this.context.getApplicationContext().setColorMode(ConfigurationConstant.ColorMode.COLOR\_MODE\_LIGHT);
  } catch (err) {
    hilog.error(DOMAIN, 'testTag', 'Failed to set colorMode. Cause: %{public}s', JSON.stringify(err));
  }
  hilog.info(DOMAIN, 'testTag', '%{public}s', 'Ability onCreate');
}

#### System Rules for Determining the Application Color Mode

1.  If the application calls the **setColorMode** API, its effect takes precedence.
    
2.  If the application does not call the **setColorMode** API:
    
    -   If there are dark resources in the **dark** directory of the application project, system components automatically switch to dark mode.
        
    -   If no dark resources are available, system components maintain light color appearances in dark mode.
        
        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/JcY5e05KRCmPfb_PI-NaWw/en-us_image_0000002568684575.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=6E737A82835B8F52FF2DB5A72DB4A9A4EE2E9A57F152B13EC70A2D7AAD08DD55)
        

If your application is built using system components or colors and needs to synchronize with the system's color mode, refer to the following example to modify your code and ensure proper application behavior.

onCreate(): void {
  this.context.getApplicationContext().setColorMode(ConfigurationConstant.ColorMode.COLOR\_MODE\_NOT\_SET);
  AppStorage.setOrCreate('currentColorMode', this.context.config.colorMode);
}

#### Recommendations and Precautions

-   Recommended Approach
    
    Use the [AbilityStage listener callback](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-abilitystage#onconfigurationupdate) or [Ability listener callback](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-ability#abilityonconfigurationupdate) to proactively listen for system code mode changes. Execute specific service logic by binding state variables when color mode changes.
    
-   Not Recommended Approach
    
    Avoid adapting to color mode changes through function return values in attribute settings that rely on re-executing attribute setting code during the color mode switching process. Incorrect usage:
    
    getResource() : string {
      // Obtain the system color mode.
      if (colorMode == "dark") {
        return "#FF000000"
      } else {
        return "#FFFFFFFF"
      }
    }
    // ... other code ...
    build() {
      // ... other code ...
      Button.backgroundColor(this.getResource())
      // ... other code ...
    }
    
    The approach described in the preceding example relies on re-executing attribute setting code during the mode switching process. As the system evolves and performance optimizations are implemented, there is no guarantee that all attribute code will be re-executed. In most hot update scenarios, re-executing all page construction and attribute setting code is clearly redundant and inefficient.
    

#### Optimizing Color Mode Switching Overhead

By default, color mode switching requires a full redraw, including resetting attributes for all components. The performance overhead increases linearly with application UI complexity.

Starting from API version 20, the system provides an optimized color mode switching mechanism. You can enable this capability by adding the [metadata](../../../../../getting-started/development-fundamentals/application-configuration-files-in-stage-model/module-json5-configuration-file/document.md#metadata) configuration item to reduce overhead during mode transitions.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/F7e7_A3MS0CqR4bC1KmkhQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=6FF95F28D08D3306FE964E2EE529D3134EAB941757F10941E656B68EC8772EB4)

When configuring **metadata**, ensure that color mode switching is not implemented through function return values in attribute settings.

1.  Enable color mode switching optimization through **metadata**.
    
    To reduce color mode switching overhead, add the **metadata** field to the **module.json5** file and ensure proper adaptation of component attributes:
    
    "metadata": \[
      {
        "name": "configColorModeChangePerformanceInArkUI",
        "value": "true"
      }
    \]
    
2.  Ensure proper adaptation of your application's custom behavior.
    
    After enabling color mode switching optimization, frontend code and attribute settings are not re-executed during mode switching. Only essential attributes are updated and redrawn. If your application relies on function-based attribute settings to handle mode changes, this adaptation approach will no longer work. You must implement proper adaptation before enabling the optimization. For detailed guidance, see [Recommendations and Precautions](#recommendations-and-precautions). Below are three typical adaptation scenarios:
    

-   Returning different resource values based on the current color mode
    
    After enabling the optimization, you can actively listen for system color mode changes using either the [AbilityStage's callback](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-abilitystage#onconfigurationupdate) or the [Ability's callback](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-ability#abilityonconfigurationupdate), and update the text color accordingly. Example:
    
    // EntryAbility.ets
    import { Configuration, UIAbility } from '@kit.AbilityKit';
    
    export default class EntryAbility extends UIAbility {
    
      onConfigurationUpdate(newConfig: Configuration): void {
        AppStorage.setOrCreate('colorMode', newConfig.colorMode);
      }
    }
    
    // Index.ets
    import { ConfigurationConstant } from '@kit.AbilityKit';
    
    @Entry
    @Component
    struct MainPage {
      @StorageLink('colorMode') @Watch('colorModeChange') colorMode: ConfigurationConstant.ColorMode = ConfigurationConstant.ColorMode.COLOR\_MODE\_NOT\_SET;
      @State textColor: Resource = $r("app.color.color\_light");
    
      colorModeChange() {
        if (this.colorMode === ConfigurationConstant.ColorMode.COLOR\_MODE\_LIGHT) {
          this.textColor = $r("app.color.color\_light")
        } else {
          this.textColor = $r("app.color.color\_night")
        }
      }
    
      build() {
        Column() {
          Text('fontColor')
            .fontColor(this.textColor)
        }
      }
    }
    
-   Returning different resource values based on a custom theme mode
    
    fter enabling the optimization, you need to bind both the text content and the text color of the **Text** component to state variables. When a color mode switch event occurs, update the component attributes through those state variables. Example:
    
    // ResourceTheme.ets
    export enum ThemeMode {
      mode1 = 0,
      mode2
    }
    
    export class ResourceTheme {
      fontColor: ResourceColor = this.getColor();
      themeMode: ThemeMode = ThemeMode.mode1;
    
      setThemeMode(mode: ThemeMode) {
        this.themeMode = mode
      }
      getThemeMode(): ThemeMode {
        return this.themeMode
      }
      getColor(): ResourceColor {
        if (this.themeMode === ThemeMode.mode1) {
          return $r("app.color.color\_light")
        } else {
          return $r("app.color.color\_night")
        }
      }
    }
    
    // Index.ets
    import { ConfigurationConstant } from '@kit.AbilityKit';
    import { ResourceTheme, ThemeMode } from './ResourceTheme';
    
    @Entry
    @Component
    struct MainPage {
      @StorageLink('colorMode') @Watch('colorModeChange') colorMode: ConfigurationConstant.ColorMode = ConfigurationConstant.ColorMode.COLOR\_MODE\_NOT\_SET;
      resourceTheme = new ResourceTheme();
      @State textColor: ResourceColor = this.resourceTheme.getColor();
      @State textContent: string = this.resourceTheme.getThemeMode().toString();
    
      colorModeChange() {
        if (this.colorMode === ConfigurationConstant.ColorMode.COLOR\_MODE\_LIGHT) {
          this.resourceTheme.setThemeMode(ThemeMode.mode1)
        } else {
          this.resourceTheme.setThemeMode(ThemeMode.mode2)
        }
        this.textContent = this.resourceTheme.getThemeMode().toString()
        this.textColor = this.resourceTheme.getColor()
      }
    
      build() {
        Column() {
          Text('ThemeMode is ' + this.textContent)
            .fontColor(this.textColor)
        }
      }
    }
    
-   Returning different resource values based on a member variable's value
    
    After enabling the optimization, you need to bind the text color attribute to a state variable. During a color mode switch, update the state variable via a callback so that attribute changes are applied on the next mode switch. Example:
    
    // Index.ets
    import { ConfigurationConstant } from '@kit.AbilityKit';
    
    @Entry
    @Component
    struct MainPage {
      mode: number = 0;
      @StorageLink('colorMode') @Watch('colorModeChange') colorMode: ConfigurationConstant.ColorMode = ConfigurationConstant.ColorMode.COLOR\_MODE\_NOT\_SET;
      @State textColor: Resource = $r("app.color.color\_light");
    
      colorModeChange() {
        if (this.mode % 2 === 0) {
          return $r("app.color.color\_light")
        } else {
          return $r("app.color.color\_night")
        }
      }
    
      build() {
        Column() {
          Button('change mode')
            .onClick((event: ClickEvent) => {
              this.mode++
            })
          Text('fontColor')
            .fontColor(this.textColor)
        }
      }
    }
    

#### Using Color Inversion for Quick Dark Mode Adaptation

Starting from API version 20, for applications with a large existing codebase that have already partially adapted to dark mode via [resource configuration](#following-the-systems-color-mode) or [theme](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-with-theme) approaches, you can use the system's built‑in color inversion capability to quickly achieve full dark‑mode adaptation.

While offering less granular control compared to resource configuration and theme modes, color inversion significantly reduces adaptation effort and prevents application package size growth from extensive resource definitions. This method provides visually acceptable results in most scenarios.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/7NoT4S7NTN68HIJrYy5dbw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=A680F17214D5C7F71B61776A765123DDAE91EADD2957B3EF9EEB0A534B2FD57A)

-   The color inversion capability requires [enabled color mode switching overhead optimization](#optimizing-color-mode-switching-overhead).
-   If color inversion is required in cross-process scenarios, the [UIExtensionAbility](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-uiextensionability) and [its host](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-uiextension) must be adapted at the same time.

1.  Implement color inversion.
    
    The ArkUI framework introduces the [OH\_ArkUI\_SetForceDarkConfig](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-native-node-h#oh_arkui_setforcedarkconfig) API in API version 20. This feature automatically applies color inversion based on your custom algorithms during color mode switching. The inversion only affects color attributes set with non-resource values; when colors are defined via $r references, resource file configurations take precedence.
    
    This capability proves particularly useful when applications require multiple color attribute configurations but lack comprehensive dark mode resource definitions.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/XeofWv-3StC7TXq22lWIBQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=2BFC2E9AF69819B5D20F6B24297E6E6BDAA139DD32100A33FC20EA4DEF4CB05C)
    
    -   Before calling **OH\_ArkUI\_SetForceDarkConfig**, ensure that [OH\_ArkUI\_QueryModuleInterfaceByName(ARKUI\_NATIVE\_NODE, "ArkUI\_NativeNodeAPI\_1")](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-native-interface-h#oh_arkui_querymoduleinterfacebyname) is loaded.
        
    -   The **OH\_ArkUI\_SetForceDarkConfig** API must be called in the UI thread before node creation. **After a page is created, dynamically modifying the application's color inversion capability status via this API is not supported.**
        
    -   The **OH\_ArkUI\_SetForceDarkConfig** API takes effect only at the process level. Different instances cannot use different color inversion algorithms.
        
    -   The **OH\_ArkUI\_SetForceDarkConfig** API supports only C API implementation. This design avoids significant cross-language call overhead during frequent color mode transitions.
        
    -   If a component has an invalid color value or **undefined** configured, the color inversion capability will not take effect.
        
    
    This example demonstrates the fundamental usage of the **OH\_ArkUI\_SetForceDarkConfig** API. Configure a custom color inversion algorithm based on actual scenarios to display appropriate color values during color mode transitions.
    
    OH\_ArkUI\_SetForceDarkConfig(nullptr, true, ArkUI\_NodeType::ARKUI\_NODE\_UNDEFINED, nullptr); // Apply the default system color inversion algorithm to all components.
    
    // Use the color inversion capability when creating components on the ArkTS side.
    // By default, the default color inversion algorithm is applied to all components. Text colors invert during theme switching.
    build() {
      // ... other code ...
      Text("Test color inversion algorithm")
        .fontColor(Color.Black)
      // ... other code ...
    }
    
    The **OH\_ArkUI\_SetForceDarkConfig** API supports various configuration modes.
    
    // Custom color inversion algorithm function.
    uint32\_t colorInvertFunc(uint32\_t color) {
      return ~color;
    }
    OH\_ArkUI\_SetForceDarkConfig(nullptr, true, ArkUI\_NodeType::ARKUI\_NODE\_UNDEFINED, colorInvertFunc); // Apply the custom inversion algorithm to all components.
    
    OH\_ArkUI\_SetForceDarkConfig(nullptr, false, ArkUI\_NodeType::ARKUI\_NODE\_UNDEFINED, nullptr); // Disable color inversion for all components. The original system logic is used.
    
    OH\_ArkUI\_SetForceDarkConfig(nullptr, true, ArkUI\_NodeType::ARKUI\_NODE\_TEXT, nullptr); // Apply the default inversion algorithm only to text components.
    
    // Custom color inversion algorithm function.
    uint32\_t colorInvertFunc(uint32\_t color) {
      return ~color;
    }
    OH\_ArkUI\_SetForceDarkConfig(nullptr, true, ArkUI\_NodeType::ARKUI\_NODE\_TEXT, colorInvertFunc); // Apply the custom inversion algorithm only to text components.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/iigw0SSfSci7ooPsq4SZZQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=502C288F5B64167E9FD7821D56BA7AD2CB3027E1F8DDD82A91EAE4B35A3357CD)
    
    -   Component-specific inversion requires global capability enablement.
        
    -   The color inversion algorithm cannot be disabled only for a certain type of components when the global color inversion capability is enabled.
        
    
2.  Understand the following color inversion priority order that the system follows when applying color treatments:
    
    a. Dark mode color resources
    
    b. Component-specific inversion algorithms
    
    c. Global inversion algorithms
    
3.  Implement inversion capability control.
    
    Starting from API version 21, you can use the [allowForceDark](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-allow-force-dark#allowforcedark) attribute as an escape mechanism to disable automatic color inversion for specific components, preserving their original appearance during theme transitions.

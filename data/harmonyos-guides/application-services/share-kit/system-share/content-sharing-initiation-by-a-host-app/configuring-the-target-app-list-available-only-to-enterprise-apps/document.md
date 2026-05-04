# Configuring the Target App List (Available Only to Enterprise Apps)

#### Use Case

This function is available only to enterprise apps. Starting from version 6.0.1(21), a host app developer can configure the target app list (supporting up to 50 target apps). After the configuration, only the target apps in the list can be displayed in the recommendation area and sharing mode area of the system sharing panel.

#### Permission Application

This capability is restricted currently. To use it, you need to apply for the **ohos.permission.SET\_SYSTEMSHARE\_APPLAUNCHTRUSTLIST** permission.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/RKwd2QkDRoaQwl74NpJAKg/caution_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062121Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=53D6730D2E02245B3EE9980FC2C1CDBE96CC9C33FE3388F478E7D2D8B26E6B76)

This permission is used by a host app to restrict the supported target apps. This permission is available only to enterprise apps, enabling them to restrict target apps to a set of trusted apps for secure internal data sharing.

When applying for the permission, you need to enter the enterprise app information and its application scenario in **reasonPrompt**. For example, the permission is used by the XXX enterprise app to restrict sharing of the enterprise's internal information only within the enterprise.

For details about how to apply for a restricted permission, please refer to [Requesting Restricted Permissions](../../../../../system/security/application-access-control/application-permission-management/requesting-application-permissions/requesting-restricted-permissions/document.md).

#### Sample Code

1.  Declare the permission required by your app under **requestPermissions** in the **module.json5** file. For details, please refer to [Declaring Permissions](../../../../../system/security/application-access-control/application-permission-management/requesting-application-permissions/declaring-permissions/document.md).
    
    {
      "module": {
        // ...
        "requestPermissions": \[
          {
            "name": "ohos.permission.SET\_SYSTEMSHARE\_APPLAUNCHTRUSTLIST",
            "reason": '$string:permission\_reason\_set\_system\_share\_app\_launch\_trust\_list'
          },
        \]
      }
    }
    
2.  Set the **appLaunchTrustInfo** parameter to specify the target apps that can be displayed on the sharing panel.
    
    import { common } from '@kit.AbilityKit';
    import { systemShare } from '@kit.ShareKit';
    import { uniformTypeDescriptor as utd } from '@kit.ArkData';
    
    @Component
    export struct ShareAppTrustInfo {
      build() {
        Button('share').onClick(() => {
          this.share();
        })
      }
    
      private share() {
        // Construct **ShareData**. You need to configure a valid data record.
        let data: systemShare.SharedData = new systemShare.SharedData({
          utd: utd.UniformDataType.PLAIN\_TEXT,
          content: 'Hello HarmonyOS'
        });
        let uiContext: UIContext = this.getUIContext();
        // Build **ShareController**.
        let controller: systemShare.ShareController = new systemShare.ShareController(data);
        let context: common.UIAbilityContext = uiContext.getHostContext() as common.UIAbilityContext;
        // Display the sharing panel.
        controller.show(context, {
          previewMode: systemShare.SharePreviewMode.DEFAULT,
          selectionMode: systemShare.SelectionMode.SINGLE,
          appLaunchTrustInfo: \['5765880207853060000', '1171817433862770000'\], // This is only an example of **appIdentifiers** of target apps.
        })
      }
    }

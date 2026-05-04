# Initiating Content Sharing Through the Sharing Panel

#### API Description

**Table 1** Sharing APIs called by the host app
| 
Class

 | 

API

 | 

Description

 |
| :-- | :-- | :-- |
| 

SharedData

 | 

[constructor](https://developer.huawei.com/consumer/en/doc/harmonyos-references/share-system-share#section12493192913448)(record: [SharedRecord](https://developer.huawei.com/consumer/en/doc/harmonyos-references/share-system-share#section20696483813))

 | 

**SharedData** constructor.

 |
| 

[addRecord](https://developer.huawei.com/consumer/en/doc/harmonyos-references/share-system-share#section11132201919101)(record: [SharedRecord](https://developer.huawei.com/consumer/en/doc/harmonyos-references/share-system-share#section20696483813)): void

 | 

Adds a sharing record.

 |
| 

[getRecords](https://developer.huawei.com/consumer/en/doc/harmonyos-references/share-system-share#section14943101911111)(): Array<[SharedRecord](https://developer.huawei.com/consumer/en/doc/harmonyos-references/share-system-share#section20696483813)\>

 | 

Obtains sharing records.

 |
| 

ShareController

 | 

[constructor](https://developer.huawei.com/consumer/en/doc/harmonyos-references/share-system-share#section1834181561418)(data: [SharedData](https://developer.huawei.com/consumer/en/doc/harmonyos-references/share-system-share#section816451553012))

 | 

**ShareController** constructor.

 |
| 

[show](https://developer.huawei.com/consumer/en/doc/harmonyos-references/share-system-share#section3392161117158)(context: [common.UIAbilityContext](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-inner-application-uiabilitycontext), options: [ShareControllerOptions](https://developer.huawei.com/consumer/en/doc/harmonyos-references/share-system-share#section107934816010)): Promise<void>

 | 

Displays the sharing panel.

 |
| 

[on](https://developer.huawei.com/consumer/en/doc/harmonyos-references/share-system-share#section107214125161)(event: 'dismiss', callback: () => void): void

 | 

Registers a listener for sharing panel closing events.

 |
| 

[off](https://developer.huawei.com/consumer/en/doc/harmonyos-references/share-system-share#section774510361177)(event: 'dismiss', callback: () => void): void

 | 

Unregisters a listener for sharing panel closing events.

 |

#### Development Procedure

The following table lists the reference for development in different sharing scenarios.

| 
Sharing Scenario

 | 

Reference

 |
| :-- | :-- |
| 

Sharing a link of App Linking to go to a specified in-app page

 | 

[Sharing a Link of App Linking to Go to a Specified In-app Page](../../common-sharing-scenarios/sharing-links/document.md#section195231314185618)

 |
| 

Sharing images

 | 

[Sharing Images](../../common-sharing-scenarios/sharing-images/document.md)

 |
| 

Sharing videos

 | 

[Sharing Videos](../../common-sharing-scenarios/sharing-videos/document.md)

 |
| 

Sharing a common link to be opened using a browser

 | 

[Sharing a Common Link to Be Opened Using a Browser](../../common-sharing-scenarios/sharing-links/document.md#section10921210165819)

 |
| 

Sharing text

 | 

[Sharing Text](../../common-sharing-scenarios/sharing-text/document.md)

 |

**You can configure the display position of the sharing panel on a 2-in-1 device.** The following is for your reference:

1.  Import required modules.
    
    import { common } from '@kit.AbilityKit';
    import { systemShare } from '@kit.ShareKit';
    import { uniformTypeDescriptor as utd } from '@kit.ArkData';
    
2.  Construct the data to be shared. You can add multiple sharing records.
    
    // Construct **ShareData**. You need to configure a valid data record.
    let data: systemShare.SharedData = new systemShare.SharedData({
      utd: utd.UniformDataType.PLAIN\_TEXT,
      content: 'Hello HarmonyOS'
    });
    
3.  Start the sharing panel, during which configure the display position or associated component ID of the sharing panel. The panel will be displayed in a pop-up window.
    
    // Build **ShareController**.
    let controller: systemShare.ShareController = new systemShare.ShareController(data);
    // Obtain the **UIAbility** context object.
    let uiContext: UIContext = this.getUIContext();
    let context: common.UIAbilityContext = uiContext.getHostContext() as common.UIAbilityContext;
    // Register a listener for sharing panel closing events.
    controller.on('dismiss', () => {
      console.info('Share panel closed');
      // The sharing ends and other services can be processed.
    });
    
    // Display the sharing panel.
    // Method 1: Configure the ID of the component associated with the sharing panel.
    controller.show(context, {
      anchor: 'shareButtonId'
    });
    // Method 2: Configure the display position coordinates of the sharing panel.
    controller.show(context, {
      anchor: {
        // (Mandatory) Window offset to the anchor.
        windowOffset: { x: 100, y: 100 },
        // (Optional) Width and height of the component. After the configuration, the component size will be calculated comprehensively.
        size: { width: 0, height: 0 }
      }
    });

# Sharing Contact Information to the Recommendation Area

Intents Kit enables target apps to share contact information to the recommendation area on the sharing panel. For details, please refer to [Habit-based Recommendation > Integration Solution](../../../../../ai/intents-kit/habit-based-recommendation-solution/integration-solution/document.md).

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/rpNzEDuPRKy3TYg_cymCAQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062121Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=1BC5175D347089902BEE0B7BD70E4A430B2EA8ECB6AAEE73A1ADD88C5D4B5E91)

To run the sample code, you must apply to be on the Intents Kit trustlist. For details, please refer to [Intents Kit Integration Process](../../../../../ai/intents-kit/intents-kit-integration-process/document.md).

#### Development Procedure

1.  Import required modules.
    
    import BuildProfile from 'BuildProfile';
    import { util } from '@kit.ArkTS';
    import { BusinessError } from '@kit.BasicServicesKit';
    import { insightIntent } from '@kit.IntentsKit';
    
2.  Construct contact data for the target app.
    
    const intent: insightIntent.InsightIntent = {
      intentName: 'SendMessage', // Intent name.
      intentVersion: '1.0', // Intent version.
      identifier: util.generateRandomUUID(), // Intent identifier.
      intentActionInfo: { // Intent execution information.
        actionMode: 'EXECUTED', // Action mode.
        executedTimeSlots: { // Actual execution period.
          executedStartTime: new Date().getTime(),
          executedEndTime: new Date().getTime(),
        }
      },
      intentEntityInfo: { // Intent entity information.
        entityId: 'this-is-id', // Entity ID.
        entityName: 'Contact', // Entity name.
        name: 'Nickname', // Contact nickname.
        icon: 'data:image/png;base64,...', // Contact avatar.
        phoneNumbers: \[\], // Contact phone number.
        extras: {
          shareParams: {
            bundleName: BuildProfile.BUNDLE\_NAME, // App package name.
            moduleName: 'entry', // Enter your app module name.
            abilityName: 'SampleContactAbility', // Enter your app ability name.
            action: 'ohos.want.action.sendData', // Indicates that the data is used for sharing. The value cannot be modified.
          }
        }
      }
    };
    
3.  Share contact data from the target app.
    
    let uiContext: UIContext = this.getUIContext();
    let context: Context = uiContext.getHostContext() as Context;
    insightIntent.shareIntent(context, \[intent\]).then(() => {
      console.info('shareIntent ok');
    }).catch((err: BusinessError) => {
      console.error(\`shareIntent failed. Code: ${err.code}. message: ${err.message}\`);
    });

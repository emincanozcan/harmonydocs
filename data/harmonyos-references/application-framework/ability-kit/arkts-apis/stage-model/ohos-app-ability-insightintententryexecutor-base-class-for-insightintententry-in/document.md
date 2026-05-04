# @ohos.app.ability.InsightIntentEntryExecutor (Base Class for @InsightIntentEntry Intent Execution)

The module provides the base class for implementing the execution of intents decorated with [@InsightIntentEntry](../ohos-app-ability-insightintentdecorator-intent-decorator/document.md#insightintententry). It must be used together with the @InsightIntentEntry decorator.

You are required to implement the [onExecute()](#onexecute) callback for intent execution in the child class that inherits from this base class and use the @InsightIntentEntry decorator to decorate the child class.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/ll5MKuuUQ5yCDCBSQjU6uw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062205Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=A4ECF3AFD4031437231E178CB94AF1D3FDB5D3BB1DB8D52E2BFC00DF2F5E4092)

The initial APIs of this module are supported since API version 20. Newly added APIs will be marked with a superscript to indicate their earliest API version.

The APIs of this module can be used only in the stage model.

#### Modules to Import

import { InsightIntentEntryExecutor } from '@kit.AbilityKit';

#### InsightIntentEntryExecutor<T>

#### \[h2\]Properties

**System capability**: SystemCapability.Ability.AbilityRuntime.Core

**Atomic service API**: This API can be used in atomic services since API version 20.

| Name | Type | Read-Only | Optional | Description |
| :-- | :-- | :-- | :-- | :-- |
| executeMode | [insightIntent.ExecuteMode](../ohos-app-ability-insightintent-basic-definitions-of-insightintent-framework/document.md#executemode) | No | No | Intent execution mode, that is, execution mode supported when the bound ability is started. |
| context | [InsightIntentContext](../ohos-app-ability-insightintentcontext-intent-execution-context/document.md) | No | No | Context for intent execution. |
| windowStage | [window.WindowStage](../../../../arkui/arkts-api/window-manager/ohos-window-window/interface-windowstage/document.md) | No | Yes | WindowStage instance, which is the same as the WindowStage instance in the [onWindowStageCreate](../ohos-app-ability-uiability-ability-with-ui/document.md#onwindowstagecreate) API and can be used to load the page for intent execution. It is valid only when **executeMode** is set to **UI\_ABILITY\_FOREGROUND** (the UIAbility needs to be displayed in the foreground during intent execution). |
| uiExtensionSession | [UIExtensionContentSession](../ohos-app-ability-uiextensioncontentsession-uiextensionability-ui-operation-class/document.md) | No | Yes | UIExtensionContentSession instance, which is the same as the UIExtensionContentSession instance in the [onSessionCreate](../ohos-app-ability-uiextensionability-extensionability-with-ui/document.md#onsessioncreate) API and can be used to load the page for intent execution. It takes effect only when **executeMode** is set to **UI\_EXTENSION\_ABILITY** (the UIExtensionAbility needs to be started during intent execution). |

#### \[h2\]onExecute

onExecute(): Promise<insightIntent.IntentResult<T>>

When the AI entry triggers intent execution, the system starts the ability bound to this class and triggers this callback. You can implement the required intent operations in this callback. This API uses a promise to return the result.

The following table describes the relationship between the callback and the intent execution mode.

| Intent Execution Mode | API Calling Timing and Sequence |
| :-- | :-- |
| 
[UI\_ABILITY\_FOREGROUND](../ohos-app-ability-insightintent-basic-definitions-of-insightintent-framework/document.md#executemode)

Foreground mode of the UIAbility

 | 

\- If the UIAbility is cold started, the UIAbility lifecycle callbacks are triggered in the following sequence during intent execution: [onCreate](../ohos-app-ability-uiability-ability-with-ui/document.md#oncreate), [onWindowStageCreate](../ohos-app-ability-uiability-ability-with-ui/document.md#onwindowstagecreate), onExecute, and [onForeground](../ohos-app-ability-uiability-ability-with-ui/document.md#onforeground).

\- If the UIAbility is hot started in the background, the UIAbility lifecycle callbacks are triggered in the following sequence during intent execution: [onNewWant](../ohos-app-ability-uiability-ability-with-ui/document.md#onnewwant), onExecute, and [onForeground](../ohos-app-ability-uiability-ability-with-ui/document.md#onforeground).

\- If the UIAbility is hot started in the foreground, the UIAbility lifecycle callbacks are triggered in the following sequence during intent execution: onExecute.

 |
| 

[UI\_ABILITY\_BACKGROUND](../ohos-app-ability-insightintent-basic-definitions-of-insightintent-framework/document.md#executemode)

Background mode of the UIAbility

 | 

\- If the UIAbility is cold started, the UIAbility lifecycle callbacks are triggered in the following sequence during intent execution: [onCreate](../ohos-app-ability-uiability-ability-with-ui/document.md#oncreate), onExecute, and [onBackground](../ohos-app-ability-uiability-ability-with-ui/document.md#onbackground).

\- If the UIAbility is hot started, the UIAbility lifecycle callbacks are triggered in the following sequence during intent execution: onExecute.

 |
| 

[UI\_EXTENSION\_ABILITY](../ohos-app-ability-insightintent-basic-definitions-of-insightintent-framework/document.md#executemode)

UIExtension mode

 | The UIExtensionAbility lifecycle callbacks are triggered in the following sequence during intent execution: [onCreate](../ohos-app-ability-uiextensionability-extensionability-with-ui/document.md#oncreate), [onSessionCreate](../ohos-app-ability-uiextensionability-extensionability-with-ui/document.md#onsessioncreate), onExecute, and [onForeground](../ohos-app-ability-uiextensionability-extensionability-with-ui/document.md#onforeground). |

**System capability**: SystemCapability.Ability.AbilityRuntime.AbilityCore

**Atomic service API**: This API can be used in atomic services since API version 20.

**Return value**

| Type | Description |
| :-- | :-- |
| Promise<insightIntent.IntentResult<T>> | Promise used to return an [insightIntent.IntentResult<T>](../ohos-app-ability-insightintent-basic-definitions-of-insightintent-framework/document.md#intentresultt20) object, indicating the intent execution result. |

**Example**

import { insightIntent, InsightIntentEntry, InsightIntentEntryExecutor } from '@kit.AbilityKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

const LOG\_TAG: string = 'testTag-EntryIntent';

// Use the @InsightIntentEntry decorator to define an intent.
@InsightIntentEntry({
  intentName: 'PlayMusic',
  domain: 'MusicDomain',
  intentVersion: '1.0.1',
  displayName: 'Play Music',
  displayDescription: 'Intent to play music',
  icon: $r('app.media.app\_icon'), // $r indicates a local icon, which must be defined in the resource catalog.
  llmDescription: 'Supports passing song names to play music',
  keywords: \['music playback', 'play music', 'PlayMusic'\],
  abilityName: 'EntryAbility',
  executeMode: \[insightIntent.ExecuteMode.UI\_ABILITY\_FOREGROUND\],
  parameters: {
    'schema': 'http://json-schema.org/draft-07/schema#',
    'type': 'object',
    'title': 'Song Schema',
    'description': 'A schema for describing songs and their artists',
    'properties': {
      'songName': {
        'type': 'string',
        'description': 'The name of the song',
        'minLength': 1
      }
    },
    'required': \['songName'\]
  }
})
export default class PlayMusicDemo extends InsightIntentEntryExecutor<string> {
  songName: string = '';

  onExecute(): Promise<insightIntent.IntentResult<string>> {
    hilog.info(0x0000, LOG\_TAG, 'PlayMusicDemo executeMode %{public}s', JSON.stringify(this.executeMode));
    hilog.info(0x0000, LOG\_TAG, '%{public}s', JSON.stringify(this));
    let storage = new LocalStorage();
    storage.setOrCreate('songName', this.songName);
    // Start the PlayMusicPage page based on the executeMode parameter.
    if (this.executeMode == insightIntent.ExecuteMode.UI\_ABILITY\_FOREGROUND) {
      this.windowStage?.loadContent('pages/PlayMusicPage', storage);
    } else if (this.executeMode == insightIntent.ExecuteMode.UI\_EXTENSION\_ABILITY) {
      this.uiExtensionSession?.loadContent('pages/PlayMusicPage', storage);
    }
    // Define the intent execution result.
    let result: insightIntent.IntentResult<string> = {
      code: 123,
      result: 'result'
    }
    hilog.info(0x0000, LOG\_TAG, 'PlayMusicDemo return %{public}s', JSON.stringify(result));
    // Return the intent execution result in Promise mode.
    return Promise.reject(result);
  }
}

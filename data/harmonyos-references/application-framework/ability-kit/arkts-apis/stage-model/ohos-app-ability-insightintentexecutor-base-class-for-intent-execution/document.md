# @ohos.app.ability.InsightIntentExecutor (Base Class for Intent Execution)

The module provides the base class for intent execution. You can use this module to interface with the [InsightIntent framework](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/insight-intent-overview) on the device side and implement intent service logic through [configuration files](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/insight-intent-config-development).

In addition to developing intents via configuration files, intents can also be developed using decorators. For API version 20 and later, you are advised to [develop intents using decorators](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/insight-intent-decorator-development).

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/IdYc97V9ThiG2tFKeVC-dw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062205Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=036000CBA3ECD899E47B76F637C53257BA5306B41BC8CA5261EF967CB7C3047C)

The initial APIs of this module are supported since API version 11. Newly added APIs will be marked with a superscript to indicate their earliest API version.

The APIs of this module can be used only in the stage model.

#### Modules to Import

import { InsightIntentExecutor } from '@kit.AbilityKit';

#### InsightIntentExecutor

Base class for intent execution.

#### \[h2\]Properties

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.Ability.AbilityRuntime.Core

| Name | Type | Read-only | Optional | Description |
| :-- | :-- | :-- | :-- | :-- |
| context | [InsightIntentContext](../ohos-app-ability-insightintentcontext-intent-execution-context/document.md) | No | No | Context for intent execution. |

#### \[h2\]onExecuteInUIAbilityForegroundMode

onExecuteInUIAbilityForegroundMode(name: string, param: Record<string, Object>, pageLoader: window.WindowStage): insightIntent.ExecuteResult | Promise<insightIntent.ExecuteResult>

Called during the UIAbility lifecycle when the [UIAbility](../ohos-app-ability-uiability-ability-with-ui/document.md) that the intent execution depends on is started in the foreground. Both synchronous calls and asynchronous calls using Promise are supported.

-   If the UIAbility is cold started, the UIAbility lifecycle callbacks are triggered in the following sequence during intent execution: [onCreate](../ohos-app-ability-uiability-ability-with-ui/document.md#oncreate), [onWindowStageCreate](../ohos-app-ability-uiability-ability-with-ui/document.md#onwindowstagecreate), onExecuteInUIAbilityForegroundMode, and [onForeground](../ohos-app-ability-uiability-ability-with-ui/document.md#onforeground).
-   If the UIAbility is hot started in the background, the UIAbility lifecycle callbacks are triggered in the following sequence during intent execution: [onNewWant](../ohos-app-ability-uiability-ability-with-ui/document.md#onnewwant), onExecuteInUIAbilityForegroundMode, and [onForeground](../ohos-app-ability-uiability-ability-with-ui/document.md#onforeground).
-   If the UIAbility is hot started in the foreground, the UIAbility lifecycle callbacks are triggered in the following sequence during intent execution: onExecuteInUIAbilityForegroundMode.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.Ability.AbilityRuntime.AbilityCore

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Intent name. |
| param | Record<string, Object> | Yes | Intent parameter, which is the data passed from the system entry point to the application for this intent execution. |
| pageLoader | [window.WindowStage](../../../../arkui/arkts-api/window-manager/ohos-window-window/interface-windowstage/document.md) | Yes | WindowStage instance, which is the same as the WindowStage instance in the [onWindowStageCreate](../ohos-app-ability-uiability-ability-with-ui/document.md#onwindowstagecreate) API and can be used to load the page for intent execution. |

**Return value**

| Type | Description |
| :-- | :-- |
| [insightIntent.ExecuteResult](../ohos-app-ability-insightintent-basic-definitions-of-insightintent-framework/document.md#executeresult) | Promise<[insightIntent.ExecuteResult](../ohos-app-ability-insightintent-basic-definitions-of-insightintent-framework/document.md#executeresult)\> | Intent execution result or a Promise object containing the intent execution result, representing the data returned to the system entry point from this intent execution. |

**Example**

The code snippet below shows the synchronous call that returns the intent execution result:

import { InsightIntentExecutor, insightIntent } from '@kit.AbilityKit';
import { window } from '@kit.ArkUI';
import { hilog } from '@kit.PerformanceAnalysisKit';

export default class IntentExecutorImpl extends InsightIntentExecutor {
  onExecuteInUIAbilityForegroundMode(name: string, param: Record<string, Object>,
    pageLoader: window.WindowStage): insightIntent.ExecuteResult {
    let result: insightIntent.ExecuteResult;
    if (name !== 'SupportedInsightIntentName') {
      hilog.warn(0x0000, 'testTag', 'Unsupported insight intent %{public}s', name);
      result = {
        // decided by developer
        code: 404,
        result: {
          message: 'Unsupported insight intent.',
        }
      };
      return result;
    }

    // if developer need load intent content, 'pages/IntentPage' is intent page.
    pageLoader.loadContent('pages/IntentPage', (err, data) => {
      if (err.code) {
        hilog.error(0x0000, 'testTag', 'Failed to load the content. Cause: %{public}s', JSON.stringify(err));
      } else {
        hilog.info(0x0000, 'testTag', '%{public}s', 'Succeeded in loading the content');
      }
    });

    result = {
      code: 0,
      result: {
        message: 'Execute insight intent succeed.',
      }
    };
    return result;
  }
}

The code snippet below shows the promise-based asynchronous call that returns the intent execution result:

import { InsightIntentExecutor, insightIntent } from '@kit.AbilityKit';
import { window } from '@kit.ArkUI';
import { hilog } from '@kit.PerformanceAnalysisKit';

async function executeInsightIntent(param: Record<string, Object>): Promise<insightIntent.ExecuteResult> {
  return new Promise((resolve, reject) => {
    let result: insightIntent.ExecuteResult = {
      code: 0,
      result: {
        message: 'Execute insight intent succeed.',
      }
    };
    resolve(result);
  })
}

export default class IntentExecutorImpl extends InsightIntentExecutor {
  // Use the async/await syntax to implement an asynchronous API. The async keyword declares that the API is asynchronous.
  async onExecuteInUIAbilityForegroundMode(name: string, param: Record<string, Object>,
    pageLoader: window.WindowStage): Promise<insightIntent.ExecuteResult> {
    let result: insightIntent.ExecuteResult;
    if (name !== 'SupportedInsightIntentName') {
      hilog.warn(0x0000, 'testTag', 'Unsupported insight intent %{public}s', name);
      result = {
        // decided by developer
        code: 404,
        result: {
          message: 'Unsupported insight intent.',
        }
      };
      return result;
    }

    result = await executeInsightIntent(param);
    return result;
  }
}

#### \[h2\]onExecuteInUIAbilityBackgroundMode

onExecuteInUIAbilityBackgroundMode(name: string, param: Record<string, Object>): insightIntent.ExecuteResult | Promise<insightIntent.ExecuteResult>

Called during the UIAbility lifecycle when the [UIAbility](../ohos-app-ability-uiability-ability-with-ui/document.md) that the intent execution depends on is started in the background. Both synchronous calls and asynchronous calls using Promise are supported.

-   If the UIAbility is cold started, the UIAbility lifecycle callbacks are triggered in the following sequence during intent execution: [onCreate](../ohos-app-ability-uiability-ability-with-ui/document.md#oncreate), onExecuteInUIAbilityBackgroundMode, and [onBackground](../ohos-app-ability-uiability-ability-with-ui/document.md#onbackground).
-   If the UIAbility is hot started, the UIAbility lifecycle callbacks are triggered in the following sequence during intent execution: onExecuteInUIAbilityBackgroundMode.

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.Ability.AbilityRuntime.AbilityCore

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Intent name. |
| param | Record<string, Object> | Yes | Intent parameter, which is the data passed from the system entry point to the application for this intent execution. |

**Return value**

| Type | Description |
| :-- | :-- |
| [insightIntent.ExecuteResult](../ohos-app-ability-insightintent-basic-definitions-of-insightintent-framework/document.md#executeresult) | Promise<[insightIntent.ExecuteResult](../ohos-app-ability-insightintent-basic-definitions-of-insightintent-framework/document.md#executeresult)\> | Intent execution result or a Promise object containing the intent execution result, representing the data returned to the system entry point from this intent execution. |

**Example**

The code snippet below shows the synchronous call that returns the intent execution result:

import { InsightIntentExecutor, insightIntent } from '@kit.AbilityKit';

export default class IntentExecutorImpl extends InsightIntentExecutor {
  onExecuteInUIAbilityBackgroundMode(name: string, param: Record<string, Object>): insightIntent.ExecuteResult {
    let result: insightIntent.ExecuteResult = {
      code: 0,
      result: {
        message: 'Execute insight intent succeed.',
      }
    };
    return result;
  }
}

The code snippet below shows the promise-based asynchronous call that returns the intent execution result:

import { InsightIntentExecutor, insightIntent } from '@kit.AbilityKit';

async function executeInsightIntent(param: Record<string, Object>): Promise<insightIntent.ExecuteResult> {
  return new Promise((resolve, reject) => {
    let result: insightIntent.ExecuteResult = {
      code: 0,
      result: {
        message: 'Execute insight intent succeed.',
      }
    };
    resolve(result);
  })
}

export default class IntentExecutorImpl extends InsightIntentExecutor {
  // Use the async/await syntax to implement an asynchronous API. The async keyword declares that the API is asynchronous.
  async onExecuteInUIAbilityBackgroundMode(name: string,
    param: Record<string, Object>): Promise<insightIntent.ExecuteResult> {
    let result: insightIntent.ExecuteResult = await executeInsightIntent(param);
    return result;
  }
}

#### \[h2\]onExecuteInUIExtensionAbility

onExecuteInUIExtensionAbility(name: string, param: Record<string, Object>, pageLoader: UIExtensionContentSession): insightIntent.ExecuteResult | Promise<insightIntent.ExecuteResult>

Called during the UIExtensionAbility lifecycle when the [UIExtensionAbility](../ohos-app-ability-uiextensionability-extensionability-with-ui/document.md) that the intent execution depends on is started. Both synchronous calls and asynchronous calls using Promise are supported.

-   The UIExtensionAbility lifecycle callbacks are triggered in the following sequence during intent execution: [onCreate](../ohos-app-ability-uiextensionability-extensionability-with-ui/document.md#oncreate), [onSessionCreate](../ohos-app-ability-uiextensionability-extensionability-with-ui/document.md#onsessioncreate), onExecuteInUIExtensionAbility, and [onForeground](../ohos-app-ability-uiextensionability-extensionability-with-ui/document.md#onforeground).

**System capability**: SystemCapability.Ability.AbilityRuntime.Core

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Intent name. |
| param | Record<string, Object> | Yes | Intent parameter, which is the data passed from the system entry point to the application for this intent execution. |
| pageLoader | [UIExtensionContentSession](../ohos-app-ability-uiextensioncontentsession-uiextensionability-ui-operation-class/document.md) | Yes | UIExtensionContentSession instance, which is the same as the UIExtensionContentSession instance in the [onSessionCreate](../ohos-app-ability-uiextensionability-extensionability-with-ui/document.md#onsessioncreate) API and can be used to load the page for intent execution. |

**Return value**

| Type | Description |
| :-- | :-- |
| [insightIntent.ExecuteResult](../ohos-app-ability-insightintent-basic-definitions-of-insightintent-framework/document.md#executeresult) | Promise<[insightIntent.ExecuteResult](../ohos-app-ability-insightintent-basic-definitions-of-insightintent-framework/document.md#executeresult)\> | Intent execution result or a Promise object containing the intent execution result, representing the data returned to the system entry point from this intent execution. |

**Example**

The code snippet below shows the synchronous call that returns the intent execution result:

import { InsightIntentExecutor, insightIntent, UIExtensionContentSession } from '@kit.AbilityKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

export default class IntentExecutorImpl extends InsightIntentExecutor {
  onExecuteInUIExtensionAbility(name: string, param: Record<string, Object>,
    pageLoader: UIExtensionContentSession): insightIntent.ExecuteResult {
    let result: insightIntent.ExecuteResult;
    if (name !== 'SupportedInsightIntentName') {
      hilog.warn(0x0000, 'testTag', 'Unsupported insight intent %{public}s', name);
      result = {
        // decided by developer
        code: 404,
        result: {
          message: 'Unsupported insight intent.',
        }
      };
      return result;
    }

    // if developer need load intent content, 'pages/IntentPage' is intent page.
    pageLoader.loadContent('pages/Index');

    result = {
      code: 0,
      result: {
        message: 'Execute insight intent succeed.',
      }
    };
    return result;
  }
}

The code snippet below shows the promise-based asynchronous call that returns the intent execution result:

import { InsightIntentExecutor, insightIntent, UIExtensionContentSession } from '@kit.AbilityKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

async function executeInsightIntent(param: Record<string, Object>): Promise<insightIntent.ExecuteResult> {
  return new Promise((resolve, reject) => {
    let result: insightIntent.ExecuteResult = {
      code: 0,
      result: {
        message: 'Execute insight intent succeed.',
      }
    };
    resolve(result);
  })
}

export default class IntentExecutorImpl extends InsightIntentExecutor {
  // Use the async/await syntax to implement an asynchronous API. The async keyword declares that the API is asynchronous.
  async onExecuteInUIExtensionAbility(name: string, param: Record<string, Object>,
    pageLoader: UIExtensionContentSession): Promise<insightIntent.ExecuteResult> {
    let result: insightIntent.ExecuteResult;
    if (name !== 'SupportedInsightIntentName') {
      hilog.warn(0x0000, 'testTag', 'Unsupported insight intent %{public}s', name);
      result = {
        // decided by developer
        code: 404,
        result: {
          message: 'Unsupported insight intent.',
        }
      };
      return result;
    }

    result = await executeInsightIntent(param);
    return result;
  }
}

#### \[h2\]onExecuteInServiceExtensionAbility

onExecuteInServiceExtensionAbility(name: string, param: Record<string, Object>): insightIntent.ExecuteResult | Promise<insightIntent.ExecuteResult>

Called during the ServiceExtensionAbility lifecycle when the ServiceExtensionAbility that the intent execution depends on is started. Both synchronous calls and asynchronous calls using Promise are supported.

-   The ServiceExtensionAbility lifecycle callbacks are triggered in the following sequence during intent execution: **onCreate**, **onRequest**, and **onExecuteInServiceExtensionAbility**.

**System capability**: SystemCapability.Ability.AbilityRuntime.Core

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| name | string | Yes | Intent name. |
| param | Record<string, Object> | Yes | Intent parameter, which is the data passed from the system entry point to the application for this intent execution. |

**Return value**

| Type | Description |
| :-- | :-- |
| [insightIntent.ExecuteResult](../ohos-app-ability-insightintent-basic-definitions-of-insightintent-framework/document.md#executeresult) | Promise<[insightIntent.ExecuteResult](../ohos-app-ability-insightintent-basic-definitions-of-insightintent-framework/document.md#executeresult)\> | Intent execution result or a Promise object containing the intent execution result, representing the data returned to the system entry point from this intent execution. |

**Example**

The code snippet below shows the synchronous call that returns the intent execution result:

import { InsightIntentExecutor, insightIntent } from '@kit.AbilityKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

export default class IntentExecutorImpl extends InsightIntentExecutor {
  onExecuteInServiceExtensionAbility(name: string, param: Record<string, Object>): insightIntent.ExecuteResult {
    let result: insightIntent.ExecuteResult;
    if (name !== 'SupportedInsightIntentName') {
      hilog.warn(0x0000, 'testTag', 'Unsupported insight intent %{public}s', name);
      result = {
        // decided by developer
        code: 404,
        result: {
          message: 'Unsupported insight intent.',
        }
      };
      return result;
    }

    result = {
      code: 0,
      result: {
        message: 'Execute insight intent succeed.',
      }
    };
    return result;
  }
}

The code snippet below shows the promise-based asynchronous call that returns the intent execution result:

import { InsightIntentExecutor, insightIntent } from '@kit.AbilityKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

async function executeInsightIntent(param: Record<string, Object>): Promise<insightIntent.ExecuteResult> {
  return new Promise((resolve, reject) => {
    let result: insightIntent.ExecuteResult = {
      code: 0,
      result: {
        message: 'Execute insight intent succeed.',
      }
    };
    resolve(result);
  });
}

export default class IntentExecutorImpl extends InsightIntentExecutor {
  // Use the async/await syntax to implement an asynchronous API. The async keyword declares that the API is asynchronous.
  async onExecuteInServiceExtensionAbility(name: string,
    param: Record<string, Object>): Promise<insightIntent.ExecuteResult> {
    let result: insightIntent.ExecuteResult;
    if (name !== 'SupportedInsightIntentName') {
      hilog.warn(0x0000, 'testTag', 'Unsupported insight intent %{public}s', name);
      result = {
        // decided by developer
        code: 404,
        result: {
          message: 'Unsupported insight intent.',
        }
      };
      return result;
    }

    result = await executeInsightIntent(param);
    return result;
  }
}

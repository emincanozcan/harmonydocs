# @ohos.hiviewdfx.FaultLogExtensionContext (Delayed Fault Notification Context)

FaultLogExtensionContext is the context of [FaultLogExtensionAbility](../ohos-hiviewdfx-faultlogextensionability-delayed-fault-notification/document.md) and inherits from [ExtensionContext](../../../../../application-framework/ability-kit/arkts-apis/dependent-elements-and-definitions/application/extensioncontext/document.md).

This module provides APIs for accessing resources of a specific [FaultLogExtensionAbility](../ohos-hiviewdfx-faultlogextensionability-delayed-fault-notification/document.md). An ExtensionAbility can use the context directly provided by ExtensionContext or that extended from ExtensionContext.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/0UaEgLLiQseYtVL0yQV7hQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062413Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=C9B1C403165015A30E6E2D96AA98D3A22771A8F7016D9375DE489C47FB5D86F0)

-   The initial APIs of this module are supported since API version 21. Newly added APIs will be marked with a superscript to indicate their earliest API version.
-   The APIs of this module can be used only in the stage model.

#### How to Use

You can obtain a **FaultLogExtensionContext** object through a **FaultLogExtensionAbility** child class instance.

import { FaultLogExtensionAbility } from '@kit.PerformanceAnalysisKit';

export default class MyFaultLogExtension extends FaultLogExtensionAbility {
    onFaultReportReady() {
        let context = this.context; // Obtain FaultLogExtensionContext.
        console.info('cache dir is' + context.cacheDir); // Access the members in the context.
    }
}

#### FaultLogExtensionContext

Represents the context of [FaultLogExtensionAbility](../ohos-hiviewdfx-faultlogextensionability-delayed-fault-notification/document.md).

**System capability**: SystemCapability.HiviewDFX.Hiview.FaultLogger

# Passive Update of ArkTS Widgets

This section provides the development guidelines for passive update. For details about the update process, see [Passive Update](../overview-of-arkts-widget-update/document.md#passive-update).

#### Interval-based Update

Form Kit provides the following methods for interval-based update:

-   Setting the update interval: The widget content will be automatically updated at the specified interval by calling [onUpdateForm](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-form-formextensionability#formextensionabilityonupdateform). The interval is specified by the updateDuration field in the [form\_config.json](../../../configuring-arkts-widget-configuration-files/document.md#fields-in-configuration-file) file. For example, the value of the updateDuration field can be set to **2**, indicating that the update interval is 1 hour (2 periods of 30 minutes).
    
    {
      "forms": \[
        {
          "name": "UpdateDuration",
          "description": "$string:widget\_updateduration\_desc",
          "src": "./ets/updateduration/pages/UpdateDurationCard.ets",
          "uiSyntax": "arkts",
          "window": {
            "designWidth": 720,
            "autoDesignWidth": true
          },
          "isDefault": true,
          "updateEnabled": true,
          "scheduledUpdateTime": "10:30",
          "updateDuration": 2,
          "defaultDimension": "2\*2",
          "supportDimensions": \[
            "2\*2"
          \]
        }
      \]
    }
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/M6hrGLVkQ6iBo4DxZTAngw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061953Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=61E7B0E57AF61505278143E0AD3B71BEFD3A470A2D7E19D8BADC48A333965B79)
    
    To use interval-based update, set the updateEnabled field to true in the **form\_config.json** file.
    
-   Setting the next update time: The widget will be updated at the next specified time, which is specified by calling [setFormNextRefreshTime](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-form-formprovider#formprovidersetformnextrefreshtime), at the minimum of 5 minutes. For example, you can configure the widget to update within 5 minutes after the API is called.
    
    // entry/src/main/ets/updatebytimeformability/UpdateByTimeFormAbility.ts
    import { formBindingData, FormExtensionAbility, formInfo, formProvider } from '@kit.FormKit';
    import { hilog } from '@kit.PerformanceAnalysisKit';
    import { BusinessError } from '@kit.BasicServicesKit';
    import { Want } from '@kit.AbilityKit';
    
    const TAG: string = 'UpdateByTimeFormAbility';
    const FIVE\_MINUTE: number = 5;
    const DOMAIN\_NUMBER: number = 0xFF00;
    
    export default class UpdateByTimeFormAbility extends FormExtensionAbility {
      onAddForm(want: Want): formBindingData.FormBindingData {
        // Called to return a FormBindingData object.
        let formData = {};
        return formBindingData.createFormBindingData(formData);
      }
    // ···
      onFormEvent(formId: string, message: string): void {
        // Called when the message event of the postCardAction API of the widget provider is triggered.
        hilog.info(DOMAIN\_NUMBER, TAG, \`FormAbility onFormEvent, formId = ${formId}, message: ${JSON.stringify(message)}\`);
        try {
          // Configure the widget to update in 5 minutes.
          formProvider.setFormNextRefreshTime(formId, FIVE\_MINUTE, (err: BusinessError) => {
            if (err) {
              hilog.error(DOMAIN\_NUMBER, TAG,
                \`Failed to setFormNextRefreshTime. Code: ${err.code}, message: ${err.message}\`);
              return;
            } else {
              hilog.info(DOMAIN\_NUMBER, TAG, 'Succeeded in setFormNextRefreshTiming.');
            }
          });
        } catch (err) {
          hilog.error(DOMAIN\_NUMBER, TAG,
            \`Failed to setFormNextRefreshTime. Code: ${(err as BusinessError).code},
             message: ${(err as BusinessError).message}\`);
        }
      }
      onAcquireFormState(want: Want): formInfo.FormState {
        // Called when the widget host queries the widget state. The initial state is returned by default.
        return formInfo.FormState.READY;
      }
    }
    

When interval-based update or next update is triggered, the system calls the [onUpdateForm](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-form-formextensionability#formextensionabilityonupdateform) lifecycle callback of the FormExtensionAbility. In the callback, [updateForm](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-form-formprovider#formproviderupdateform) can be used to update the widget. For details about how to use onUpdateForm, see [Widget Lifecycle Management](../../../managing-arkts-widget-lifecycle/document.md).

**Constraints**

1.  Each widget can be updated at the specified interval for a maximum of 50 times every day, including updates triggered by modifying the [updateDuration](../../../configuring-arkts-widget-configuration-files/document.md#fields-in-configuration-file) field or calling [setFormNextRefreshTime](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-form-formprovider#formprovidersetformnextrefreshtime). When the limit is reached, the widget cannot be updated in this mode again. The number of update times is reset at 00:00 every day.
2.  A single timer is used for interval-based updates. Therefore, if a widget is configured to update at specified intervals, the first update may have a maximum deviation of 30 minutes. For example, if widget A (updated every half an hour) is added at 03:20 and widget B (also updated every half an hour) is added at 03:40, the first update of widget B has a deviation of 10 minutes to the expected time: The timer starts at 03:20 when widget A is added, triggers an update for widget A at 03:50, and triggers another update for widget B at 04:20 (instead of 04:10 as expected).
3.  Interval-based updates are triggered only when the widget is visible. If the widget is invisible, the update action and data are recorded. The layout is refreshed once the widget becomes visible.
4.  If the update-through-proxy feature is enabled, the settings for the update interval and next update time will not take effect.

#### Time-specific Update

Form Kit provides the following methods for time-specific widget update:

-   Setting a single update time: The widget content will be automatically updated at a designated time every day. This time is specified by the scheduledUpdateTime field in the **form\_config.json** file. For example, you can configure the widget to update at 10:30 every day.
    
    {
      "forms": \[
        {
          "name": "ScheduledUpdateTime",
          "description": "$string:widget\_scheduledUpdateTime\_desc",
          "src": "./ets/scheduledupdatetime/pages/ScheduledUpdateTimeCard.ets",
          "uiSyntax": "arkts",
          "window": {
            "designWidth": 720,
            "autoDesignWidth": true
          },
          "isDefault": true,
          "updateEnabled": true,
          "scheduledUpdateTime": "10:30",
          "updateDuration": 0,
          "defaultDimension": "2\*2",
          "supportDimensions": \[
            "2\*2"
          \]
        }
      \]
    }
    
-   Setting multiple update times: The widget content will be automatically updated at several specific times every day. These times are specified by the multiScheduledUpdateTime field in the **form\_config.json** file. For example, you can configure the widget to update at 11:30 and 16:30 every day.
    
    {
      "forms": \[
      {
          "name": "ScheduledUpdateTime",
          "description": "$string:widget\_scheduledUpdateTime\_desc",
          "src": "./ets/scheduledupdatetime/pages/ScheduledUpdateTimeCard.ets",
          "uiSyntax": "arkts",
          "window": {
            "designWidth": 720,
            "autoDesignWidth": true
          },
          "isDefault": true,
          "updateEnabled": true,
          "scheduledUpdateTime": "10:30",
          "multiScheduledUpdateTime": "11:30,16:30",
          "updateDuration": 0,
          "defaultDimension": "2\*2",
          "supportDimensions": \[
            "2\*2"
          \]
        }
      \]
    }
    

When a time-specific update is triggered, the system calls the [onUpdateForm](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-form-formextensionability#formextensionabilityonupdateform) lifecycle callback of the FormExtensionAbility. In the callback, [updateForm](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-form-formprovider#formproviderupdateform) can be used to update the widget. For details about how to use onUpdateForm, see [Widget Lifecycle Management](../../../managing-arkts-widget-lifecycle/document.md).

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/56a9ht2ZQr6SHhq67IkrkA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061953Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=91934AFD411258EABC76C6B42800F28E1183735162C7654540E19461151CB415)

-   If both interval-based update (updateDuration) and time-specific update (scheduledUpdateTime) are configured, the interval-based update takes precedence, and the time-specific update will not be executed. To enable time-specific updates, set updateDuration to **0**.
-   A maximum of 24 times can be set for multiScheduledUpdateTime.
-   If both update at a single time and update at multiple times are configured, only the update at multiple times takes effect.
-   To ensure forward compatibility, retain the scheduledUpdateTime field.

**Constraints**

1.  Interval-based updates are triggered only when the widget is visible. If the widget is invisible, the update action and data are recorded. The layout is refreshed once the widget becomes visible.

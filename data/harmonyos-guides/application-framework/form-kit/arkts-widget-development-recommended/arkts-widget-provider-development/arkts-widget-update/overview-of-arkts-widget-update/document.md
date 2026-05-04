# Overview of ArkTS Widget Update

Both the widget host (for example, the home screen) and the widget provider can trigger updates to the widget page. Moreover, the widget framework notifies the widget provider of updates according to the scheduled information. Therefore, widget updates include active updates initiated by the widget provider, active updates initiated by the widget host, and interval-based or time-specific updates. In all these update modes, the widget provider is responsible for pushing the widget data to be updated.

#### Widget Data Interaction

The ArkTS Widget Manager supports the data interaction between the widget provider (for example, applications) and widget. The widget transfers data to the widget provider through [postCardAction](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-postcardaction#postcardaction-1), and the widget provider can transfer data to the widget through [updateForm](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-form-formprovider#formproviderupdateform). After the widget provider transfers data to the widget, the data can be used for page update.

The widget provider and widget are independent of each other. Therefore, data can be transferred only through [LocalStorageProp](../../../../../arkui/ui-development-arkts-based-declarative-development-paradigm/ui-paradigm-state-management/state-management-v1/application-state-management/localstorage-storing-page-level-ui-state/document.md#localstorageprop), and the **getContext** method cannot be used. After the widget provider pushes data, the widget UI receives it via **LocalStorageProp**, and converts the received data to a string.

#### Page Update Modes

Widgets can be updated actively or passively based on the triggering mode.

## Active Update

Active updates include the updates triggered by the widget provider and the widget host. For details, see [Active Update of ArkTS Widgets](../active-update-of-arkts-widgets/document.md).

**Figure 1** Flowchart of active update by the widget provider

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/mDR50lGgTD2R6q0NFlPogw/en-us_image_0000002537765058.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061953Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=05A014765573AE7072D3565B4648084A843313429C4BE8451476FF8C11692089)

If there is a need to update widget data, the widget provider, as long as it is running, can proactively update the widget using the [updateForm](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-form-formprovider#formproviderupdateform) API provided by formProvider.

**Figure 2** Flowchart of active update by the widget host

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/AS_YXilESjyRh3usnHjgXA/en-us_image_0000002537924998.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061953Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=29EA8B18CB962DF47DEA345F055A10788ABD88D8C473FB15D637E37B56560BE7)

If changes in system language or color scheme are detected, the widget host, as long as it is running, can proactively request to update the widget using the **requestForm** API provided by formHost. The Widget Manager then instructs the widget provider to complete the update.

## Passive Update

Passive update includes interval-based update and time-specific update. For details, see [Passive Update of ArkTS Widgets](../passive-update-of-arkts-widgets/document.md).

Interval-based update: The widget content will be automatically updated at the specified interval by calling [onUpdateForm](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-form-formextensionability#formextensionabilityonupdateform).

Time-specific update: The widget content will be automatically updated at a designated time every day.

**Figure 3** Flowchart of interval-based and time-specific updates by the widget provider

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/FB30172fTEyNfPXBUbxdcg/en-us_image_0000002568684775.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061953Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=946CFE6BACDBBC1598CA47B041A3F68E1349F9FC82B7F0BBE7B070C210C18530)

Based on the scheduled update information configured by the widget provider, the widget manager determines whether to instruct the provider to update the widget, considering factors such as timing information, widget visibility status, and the number of updates.

#### Constraints

1.  The widget provider is only allowed to update its own widgets.
2.  The widget host is only allowed to update the widgets added to it.
3.  Starting from API version 20, when widget refresh data is updated via shared memory, the total size of the refreshed data must not exceed 10 MB, and the number of refreshed images must not exceed 20. For API version 19 and earlier versions, the maximum number of image files is 5, with a 2 MB memory limit per image. Any images that exceed these limits will display abnormally.

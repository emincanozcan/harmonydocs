# Requesting One-Time User Authorization

To comply with the minimum authorization principle and protect user data against unauthorized access from applications and abuse, the **Allow this time only** option is added to the user authorization dialog box for certain sensitive permissions.

During development, simply call requestPermissionsFromUser()[Requesting User Authorization](../requesting-user-authorization/document.md) without any additional configurations. The system displays a dialog box based on the [requested permissions](#supported-permissions).

The following figure shows an example of the user authorization dialog box.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/Jm--xdugSDCnD84Jrocqmg/en-us_image_0000002568764803.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061958Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=3E1ADF0569CDFAF812B2BB93DA6B6E5C97B4E97C4DE8AD79CFF24A97A213FD4C)

Users can change the authorization in the Settings. The navigation path is Settings > Privacy > Permission Manager > Apps > App > Location.

#### Supported Permissions

Currently, the **Allow this time only** option is available only for the following permissions. When an application requests any of these permissions, the user authorization dialog box displayed contains the **Allow this time only** option, and permission settings dialog box contains the **Ask each time** option.

-   [ohos.permission.READ\_PASTEBOARD](../../application-permissions/restricted-permissions/document.md#ohospermissionread_pasteboard)
-   [ohos.permission.APPROXIMATELY\_LOCATION](../../application-permissions/open-user-grant-permissions/document.md#ohospermissionapproximately_location)
-   [ohos.permission.LOCATION](../../application-permissions/open-user-grant-permissions/document.md#ohospermissionlocation)
-   [ohos.permission.LOCATION\_IN\_BACKGROUND](../../application-permissions/open-user-grant-permissions/document.md#ohospermissionlocation_in_background)

#### Constraints

-   When the user selects **Allow this time only**, the permission is authorized to the application temporarily.
    
    -   The authorized permission remains valid as long as the application is running in the foreground, the application widget is [visible on the home screen](../../../../../../application-framework/form-kit/arkts-widget-development-recommended/managing-arkts-widget-lifecycle/document.md), or the application has a [continuous task](../../../../../../application-framework/background-tasks-kit/continuous-task-arkts/document.md) (currently, only the location task is supported) in the background.
        
        In other cases, the permission will be revoked after a 10-second timer has expired. If the application needs the permission again, you need to request the permission.
        
    -   When an application with the temporary permission is switched to the background, a 10-second timer starts. During the 10 seconds, if the application widget is visible on the home screen or the application has a continuous task, the timer stops.
        
        When the application widget is invisible on the home screen or the continuous task is complete, the timer starts again. The temporary permission will be revoked when the timer has expired.
        
        As shown in the following figure, the Celia Suggestions card is displayed in the visible state.
        
        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/QhGl63u5Q6-juE-wDlSEgg/en-us_image_0000002537765078.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061958Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=F91EB8093DDF545769421BAA84D4FE467261D2ADA738B34AAE913A50A3133BDC)
        
-   If the user selects **Ask each time** in the permission settings, the ohos.permission.LOCATION and ohos.permission.APPROXIMATELY\_LOCATION permissions will be granted to the application temporarily. The permissions will be revoked in the same way as described above.

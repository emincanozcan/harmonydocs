# What is the mechanism of applying for the notification permission with the requestEnableNotification API?

-   If **requestEnableNotification** is executed for the first time, a dialog box for applying for the notification permission is displayed. The callback function of this API is irrelevant to whether the user is authorized.
-   If **requestEnableNotification** is not executed for the first time, the dialog box for applying for the notification permission is not displayed. In addition, a success message is returned regardless of whether the user grants the notification permission.

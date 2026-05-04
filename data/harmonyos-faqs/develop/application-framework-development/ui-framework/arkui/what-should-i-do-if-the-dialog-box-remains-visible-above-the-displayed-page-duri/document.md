# What should I do if the dialog box remains visible above the displayed page during page redirection through customDialog?

**Solution**

By default, the ArkUI dialog box is not a page-level dialog box. Dialog boxes do not close automatically when you switch pages unless you manually call the **close** method. To enable a dialog box to be dismissed during page redirection, consider using the navigation page displayed in dialog mode (applicable to scenarios where the navigation stack relationship needs to be maintained) or page-level dialog box (applicable to scenarios where full-screen modal coverage is required).

**Reference**

[Page Display Mode](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/arkts-navigation-navigation#page-display-mode)

[Page-Level Dialog Box](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/arkts-embedded-dialog)

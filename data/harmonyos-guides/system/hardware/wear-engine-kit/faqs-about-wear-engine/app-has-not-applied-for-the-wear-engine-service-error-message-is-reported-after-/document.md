# "App has not applied for the Wear Engine service" error message is reported after API calling

1.  Make sure that you have [applied for integrating Wear Engine](../../phone-app-development/getting-started/applying-for-integrating-wear-engine/document.md) on HUAWEI Developers and the application has been approved.
2.  If the issue persists, the possible cause is that you have called the API before applying for integrating Wear Engine on HUAWEI Developers. After the application is approved, the local cache records have not been updated (updated every 24 hours). To resolve this, clear the data of the Huawei Health app in the app manager or uninstall and re-install the app, and then try again.
3.  If the issue persists, [submit a ticket online](https://developer.huawei.com/consumer/en/support/feedback/#/) on HUAWEI Developers for assistance.

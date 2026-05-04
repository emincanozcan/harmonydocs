# In the On-Demand Loading Scenario, Can a User Uninstall a Specified Module That Has Been Loaded and Initiate a Request Again?

Yes, the user can uninstall a specified module, and the app can call the [fetchModules](https://developer.huawei.com/consumer/en/doc/harmonyos-references/store-moduleinstallmanager#section1375123411137) API again to initiate another on-demand loading request.

After uninstalling the specified module of the specified app using the **hdc** command, for example, **hdc shell bm uninstall -n _com.xxxx.instantdownloaddemo_ -m _modulelibName_** command, the user can re-initiate a request.

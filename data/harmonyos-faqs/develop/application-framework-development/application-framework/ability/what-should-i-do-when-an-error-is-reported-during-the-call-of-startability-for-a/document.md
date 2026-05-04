# What should I do when an error is reported during the call of startAbility() for a multi-module application?

**Possible Causes**

A device in the project has multiple modules with mutual calls, but not all HAPs of the modules are installed to the device.

**Solution**

Choose **Run** > **Edit Configurations** and set the installation method for the HAP file of a specified module. Selecting **Keep Application Data** will install the application or service in overwrite mode, which retains the application or service cached data.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/NNrhNPIsSp2aKibKwxb2_g/en-us_image_0000002194318612.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062538Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=E649803070113C84611AB7B9FFC06F109B596CB40C964115D441AA2CE0E9377D "Click to enlarge")

**Reference**

[Setting the HAP Installation Mode](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/ide-run-debug-configurations#section531811771410)

[module.json5 Configuration File](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/module-configuration-file)

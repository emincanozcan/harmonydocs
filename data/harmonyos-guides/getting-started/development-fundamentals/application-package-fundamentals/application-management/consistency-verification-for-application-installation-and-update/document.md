# Consistency Verification for Application Installation and Update

As applications become more and more complex, they are split into multiple modules for development and maintenance. Different teams are responsible for one or more modules. During application installation and update, consistency verification is performed on different fields to ensure application security and validity. This topic describes the consistency verification rules for signing certificates and configuration files during multi-module installation or update.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/4FkCs2ioQ6SF2rGGs8Y9pg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061912Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=9B9DB09E2C52C4B753701225479A2D02A75E9626A9615D8AE1B8F47784E8E28D)

If the values of the **versionCode** field in the [app.json5 configuration file](../../../application-configuration-files-in-stage-model/app-json5-configuration-file/document.md) are the same, the installed or updated packages are of the same version.

During application packaging, validity verification is performed. For details, see [Packing Tool](../../../../../system/debugging-tools/debugging-commands/packing-and-unpacking-tools/packing-tool/document.md).

#### Consistency Verification for Signing Certificate

| Field | Description | Consistency Verification for Installations | Consistency Verification for Updates |
| :-- | :-- | :-- | :-- |
| appId | Application ID, which is a unique identifier of the application. For details, see [What is appId](../../../faqs-about-application-packages/document.md#what-is-appid). | Yes | Either **appId** or **appIdentifier** is the same. |
| appIdentifier | Unique ID of the application. For details, see [What Is appIdentifier](../../../faqs-about-application-packages/document.md#what-is-appidentifier). | Yes | Either **appId** or **appIdentifier** is the same. |
| appDistributionType | Application distribution type specified in the application [profile](https://developer.huawei.com/consumer/en/doc/app/agc-help-release-profile-0000002248341090). | Yes | No consistency verification is performed when an application is updated to a later version. |
| appProvisionType | Profile type. [Profile](https://developer.huawei.com/consumer/en/doc/app/agc-help-profile-overview-0000002283260125) type. Profiles are classified into two types: debug profiles are used for local debugging and release profiles are used for application release. | Yes | No consistency verification is performed when an application is updated to a later version. |
| apl | Application [APLs](../../../../../system/security/application-access-control/application-permission-management/application-permission-management-overview/document.md#basic-concepts-in-the-permission-mechanism), which are classified into three levels: normal, system\_basic, and system\_core. | Yes | No consistency verification is performed when an application is updated to a later version. |

#### Consistency Verification for Configuration File

| Field | Description | Consistency Verification for Installations | Consistency Verification for Updates |
| :-- | :-- | :-- | :-- |
| bundleName | Bundle name. This field comes from the [app.json5 configuration file](../../../application-configuration-files-in-stage-model/app-json5-configuration-file/document.md). | Yes | Yes |
| versionCode | Version code of the application. This field comes from the [app.json5 configuration file](../../../application-configuration-files-in-stage-model/app-json5-configuration-file/document.md). | Yes | Yes |
| apiReleaseType | Release type of the SDK used to run an application. An uninstalled application contains multiple module packages. When the modules are installed one by one, consistency verification is not performed. This field comes from the [app.json5 configuration file](../../../application-configuration-files-in-stage-model/app-json5-configuration-file/document.md). | No | Yes |
| targetBundleName | Target bundle name. The application with this field has the overlay feature. This field comes from the [app.json5 configuration file](../../../application-configuration-files-in-stage-model/app-json5-configuration-file/document.md). | Yes | Yes |
| targetPriority | Priority of the target application. This field comes from the [app.json5 configuration file](../../../application-configuration-files-in-stage-model/app-json5-configuration-file/document.md). | Yes | Yes |
| bundleType | Bundle type. This field comes from the [app.json5 configuration file](../../../application-configuration-files-in-stage-model/app-json5-configuration-file/document.md). | Yes | Yes |
| installationFree | Whether installation-free is supported. This field comes from the [module.json5 configuration file](../../../application-configuration-files-in-stage-model/module-json5-configuration-file/document.md). | Yes | Yes |
| debug | Whether the application can be debugged. This field comes from the [app.json5 configuration file](../../../application-configuration-files-in-stage-model/app-json5-configuration-file/document.md). | Yes | No |
| moduleType | Module type. This field comes from the **type** field in the [module.json5 configuration file](../../../application-configuration-files-in-stage-model/module-json5-configuration-file/document.md). | Yes. In the same version, the module name of the entry type cannot be modified. | Yes |

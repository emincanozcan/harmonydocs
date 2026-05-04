# Permissions for Enterprise Applications

The following permissions are open to enterprise applications.

Enterprise applications include normal enterprise applications and mobile device management (MDM) applications.

Enterprise applications have the following characteristics:

-   It runs only on enterprise-customized devices and does not run on common consumer devices.
-   The distribution types are enterprise\_normal (normal enterprise applications) and enterprise\_mdm (MDM applications).
-   The application will not be released on Huawei AppGallery.

For details about how to request the permissions for enterprise applications, see [declaring permissions](../../requesting-application-permissions/declaring-permissions/document.md).

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/Oy-QOqqCS-2QAOMDLNvgeg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061958Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=862986ED79926D9A3F2C5942F715E93A135489E84E71C461EF1714D4E3D56105)

The following permissions do not support automatic code signing. You must [manually sign the code](../../../../../../coding-and-debugging/configuring-a-debug-signature/document.md#section297715173233) during the debugging and release phases.

#### ohos.permission.SET\_FILE\_GUARD\_POLICY

Allows an application to update the file guard policy.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Valid since**: 10

**Changelog**: For API versions 10 to 14, this permission is of the system\_core level and available only to MDM applications. Starting from API version 14, the permission level is changed to system\_basic and this permission is accessible to normal enterprise applications.

#### ohos.permission.FILE\_GUARD\_MANAGER

Allows an application to scan media and sandbox and set file extended properties.

Currently, the extended attributes include the file security level and file label.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Valid since**: 10

**Changelog**: For API versions 10 to 14, this permission is of the system\_core level and available only to MDM applications. Starting from API version 14, the permission level is changed to system\_basic and this permission is accessible to normal enterprise applications.

#### ohos.permission.FILE\_GUARD\_FILE\_WRITE

Allows an enterprise application to modify files.

With this permission, the application can obtain the write permission on user files and modify them.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Supported devices**: PCs/2-in-1 devices

**Valid since**: 20

#### ohos.permission.INTERACT\_ACROSS\_LOCAL\_ACCOUNTS

Allows an application to interact across local accounts.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Valid since**: 7

**Changelog**: This permission is available only to system applications in API versions 7 to 13. From API version 14, it is available to normal enterprise applications.

#### ohos.permission.GET\_RUNNING\_INFO

Allows an application to obtain running status information of another application.

With this permission, the application can obtain the runtime information of other applications, including the **Ability**, **Extension**, and **Application** information.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Valid since**: 7

**Changelog**: This permission is available only to system applications in API versions 7 to 13. From API version 14, it is available to normal enterprise applications.

#### ohos.permission.RUNNING\_STATE\_OBSERVER

Allows an application to listen for the state of another application.

With this permission, the application can register an application state observer.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Valid since**: 7

**Changelog**: This permission is available only to system applications in API versions 7 to 13. From API version 14, it is available to normal enterprise applications.

#### ohos.permission.GET\_BUNDLE\_INFO\_PRIVILEGED

Allows an application to obtain basic information and sensitive information about another application,

such as the app bundle name and version.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Valid since**: 7

**Changelog**: This permission is available only to system applications in API versions 7 to 13. From API version 14, it is available to normal enterprise applications.

#### ohos.permission.GET\_WIFI\_CONFIG

Allows an application to obtain the Wi-Fi configuration.

With this permission, the application can obtain Wi-Fi configurations, such as the SSID, PSK, and encryption mode.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Supported devices**: PCs/2-in-1 devices

**Valid since**: 8

**Changelog**: This permission is available only to system applications in API versions 8 to 14. From API version 15, it is available to normal enterprise applications.

#### ohos.permission.SET\_WIFI\_CONFIG

Allows an application to configure Wi-Fi information.

With this permission, the application can add and delete Wi-Fi networks, and modify Wi-Fi configurations.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Valid since**: 8

**Changelog**: This permission is available only to system applications in API versions 8 to 14. From API version 15, it is available to normal enterprise applications.

#### ohos.permission.GET\_DOMAIN\_ACCOUNTS

Allows an application to obtain domain account information.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Valid since**: 10

**Changelog**: This permission is available only to system applications in API versions 10 to 13. From API version 14, it is available to normal enterprise applications.

#### ohos.permission.QUERY\_AUDIT\_EVENT

Allows an enterprise security application to query security audit events.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Valid since**: 12

**Changelog**: This permission is available only to MDM applications in API versions 12 to 13. From API version 14, it is available to normal enterprise applications.

#### ohos.permission.KILL\_APP\_PROCESSES

Allows a system application to kill other application processes.

With this permission, the system application can terminate other running applications and manage processes in the system when necessary.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Valid since**: 12

**Changelog**: This permission is available only to system applications in API versions 7 to 13. From API version 14, it is available to normal enterprise applications.

#### ohos.permission.MANAGE\_ENTERPRISE\_WIFI\_CONNECTION

Allows an application to manage Wi-Fi connections.

With this permission, the application can enable or disable Wi-Fi, connect to Wi-Fi, and disconnect from Wi-Fi.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Enable via ACL**: true

**Valid since**: 15

#### ohos.permission.ACCESS\_ENTERPRISE\_USER\_TRUSTED\_CERT

Allows an application to access the user CA certificates of enterprise devices.

With this permission, the enterprise application can install private CA certificates on enterprise devices and manage the installed certificates.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Valid since**: 18

#### ohos.permission.MANAGE\_NET\_FIREWALL

Allows a system application to configure firewall rules.

Currently, this permission is available only to 2-in-1 device applications.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Valid since**: 12

**Changelog**: This permission is available only to system applications in API versions 12 to 14. From API version 15, it is available to normal enterprise applications.

#### ohos.permission.GET\_NET\_FIREWALL

Allows a system application to obtain firewall rules and firewall interception records.

Currently, this permission is available only to 2-in-1 device applications.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Valid since**: 12

**Changelog**: This permission is available only to system applications in API versions 12 to 14. From API version 15, it is available to normal enterprise applications.

#### ohos.permission.GET\_DOMAIN\_ACCOUNT\_SERVER\_CONFIGS

Allows an application to obtain domain account server configurations.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Valid since**: 18

#### ohos.permission.MANAGE\_DOMAIN\_ACCOUNT\_SERVER\_CONFIGS

Allows an application to manage domain account server configurations.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Valid since**: 18

#### ohos.permission.MANAGE\_DOMAIN\_ACCOUNTS

Allows an application to manage domain accounts.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Valid since**: 18

#### ohos.permission.GET\_SIGNATURE\_INFO

Allows an application to obtain the application package signature information.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Valid since**: 18

#### ohos.permission.VISIBLE\_WINDOW\_INFO

Allows an application to obtain visible window information of the current screen.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Valid since**: 18

#### ohos.permission.kernel.AUTH\_AUDIT\_EVENT

Allows an enterprise security application to block security audit events.

With this permission, the enterprise security application can block security audit events, including file creation, opening, and deletion.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Supported devices**: PCs/2-in-1 devices

**Valid since**: 20

#### ohos.permission.SUPPORT\_APP\_SERVICE\_EXTENSION

Allows an application to be started as an **AppServiceExtension**.

With this permission, the application can be started or connected as an **AppServiceExtension** by the same application or an application in the **appidentifierAllowList** configuration.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Supported devices**: PCs/2-in-1 devices

**Valid since**: 20

#### ohos.permission.ENTERPRISE\_MANAGE\_EAP

Allows enterprise network security software to add private information to EAP packets.

With this permission, the software can obtain 802.1X packets and add information to complete custom authentication.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Supported devices**: PCs/2-in-1 devices

**Valid since**: 20

#### ohos.permission.SUPPORT\_INSTALL\_ON\_U1

Allows a normal enterprise application to be installed under the specific user.

The specific user supports applications running in singleton mode.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Supported devices**: PCs/2-in-1 devices

**Valid since**: 20

#### ohos.permission.QUERY\_LOCAL\_WORKSPACES

Allows a normal enterprise application to query workspaces and the list of workspaces that cannot be deleted.

With this permission, the application can query the basic information about workspaces and the workspaces that cannot be deleted.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Supported devices**: PCs/2-in-1 devices

**Valid since**: 20

#### ohos.permission.SET\_NET\_EXT\_ATTRIBUTE

Allows an application to set network-specific extended attributes.

With this permission, the application can specify whether a network is identified as internal or external.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Supported devices**: PCs/2-in-1 devices

**Valid since**: 20

#### ohos.permission.MANAGE\_ANTIVIRUS

Allows an enterprise application to manage antivirus software.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Supported devices**: PCs/2-in-1 devices

**Valid since**: 20

#### ohos.permission.REGISTER\_ANTIVIRUS

Allows enterprise antivirus software to register with the system and update basic information.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Supported devices**: PCs/2-in-1 devices

**Valid since**: 20

#### ohos.permission.CALL\_TPM\_CMD

Allows an application to call Trusted Platform Module (TPM) commands.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Supported devices**: PCs/2-in-1 devices

**Valid since**: 20

#### ohos.permission.ENTERPRISE\_WORKSPACES\_EVENT\_SUBSCRIBE

Allows an enterprise application to subscribe to events related to the enterprise workspace.

With this permission, the application can call **spaceManager.subscribeEvent** or **spaceManager.unsubscribeEvent** to subscribe to or unsubscribe from events related to the enterprise workspace.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Supported devices**: PCs/2-in-1 devices

**Valid since**: 20

#### ohos.permission.sec.ACCESS\_UDID

Allows an application to obtain the Unified Device ID (UDID).

The UDID uniquely identifies a device.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Valid since**: 7

**Changelog**: This permission is available only to system applications in API versions 7 to 19. From API version 20, it is available to normal enterprise applications.

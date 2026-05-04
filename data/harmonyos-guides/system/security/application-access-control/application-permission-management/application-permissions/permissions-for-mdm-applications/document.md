# Permissions for MDM Applications

The following permissions are available only to Mobile Device Management (MDM) applications. For details about MDM applications, see [Introduction to MDM Kit](../../../../../basic-functions/mdm-kit/about-this-kit/document.md).

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/9rg3zQN9Sy6gNekB_Jt6tA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061958Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=20BD0D44F9D51B221046793FCCBE7910B8F624C3A98A0559E2DDA442173F3647)

The following permissions do not support automatic code signing. You must [manually sign the code](../../../../../../coding-and-debugging/configuring-a-debug-signature/document.md#section297715173233) during the debugging and release phases.

#### ohos.permission.ENTERPRISE\_GET\_DEVICE\_INFO

Allows an application to activate a device administrator application.

With this permission, the application can read the device ID, hard disk serial number, operating system version, and device name.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Valid since**: 10

#### ohos.permission.ENTERPRISE\_GET\_NETWORK\_INFO

Allows a device administrator application to query network information.

With this permission, the application can query the network adapter settings, IP address, MAC address, and network adapter on/off status.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Valid since**: 10

#### ohos.permission.ENTERPRISE\_INSTALL\_BUNDLE

Allows a device administrator application to install and uninstall applications.

**Permission level**: system\_core

**Authorization mode**: system\_grant

**Valid since**: 10

#### ohos.permission.ENTERPRISE\_MANAGE\_SET\_APP\_RUNNING\_POLICY

Allows a device administrator application to set application running policies.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Valid since**: 10

#### ohos.permission.ENTERPRISE\_RESET\_DEVICE

Allows a device administrator application to restore devices' factory settings.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Valid since**: 10

#### ohos.permission.ENTERPRISE\_SET\_ACCOUNT\_POLICY

Allows a device administrator application to set account management policies.

With this permission, the application can add accounts.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Valid since**: 10

#### ohos.permission.ENTERPRISE\_SET\_BUNDLE\_INSTALL\_POLICY

Allows a device administrator application to set bundle installation policies.

With this permission, the application can set the bundle installation trustlist.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Valid since**: 10

#### ohos.permission.ENTERPRISE\_SET\_DATETIME

Allows a device administrator application to set the system time.

With this permission, the application can set the system time and prohibiting users from modifying the system time.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Valid since**: 9

#### ohos.permission.ENTERPRISE\_SET\_NETWORK

Allows a device administrator application to set network information.

With this permission, the application can disable and enable network adapters.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Valid since**: 10

#### ohos.permission.ENTERPRISE\_SET\_WIFI

Allows a device administrator application to set and query Wi-Fi information.

With this permission, the application can query whether Wi-Fi is disabled and set the Wi-Fi connection.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Valid since**: 10

#### ohos.permission.ENTERPRISE\_SUBSCRIBE\_MANAGED\_EVENT

Allows a device administrator application to subscribe to management events,

such as application installation, application uninstallation, and system update events. After the subscription is successful, the MDM app will be notified when the event is triggered.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Valid since**: 9

#### ohos.permission.ENTERPRISE\_RESTRICT\_POLICY

Allows a device administrator application to deliver and obtain restriction policies.

With this permission, the application can disable HDC and direct printing services.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Valid since**: 10

#### ohos.permission.ENTERPRISE\_SET\_SCREENOFF\_TIME

Allows the device administrator application to set the screen off time.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Valid since**: 10

#### ohos.permission.ENTERPRISE\_MANAGE\_USB

Allows a device administrator application to manage the USB.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Valid since**: 10

#### ohos.permission.ENTERPRISE\_MANAGE\_NETWORK

Allows a device administrator application to manage the network.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Valid since**: 10

#### ohos.permission.ENTERPRISE\_MANAGE\_CERTIFICATE

Allows a device administrator application to manage certificates.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Valid since**: 10

#### ohos.permission.ENTERPRISE\_GET\_SETTINGS

Allows a device administrator application to obtain the **Settings** application data.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Valid since**: 10

#### ohos.permission.ENTERPRISE\_SET\_BROWSER\_POLICY

Allows the device to set or cancel browser policies.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Valid since**: 10

#### ohos.permission.SET\_ENTERPRISE\_INFO

Allows a device administrator application to set enterprise information.

With this permission, the application, once activated, can set enterprise information, including the enterprise name and description, which are used by the system UI to display the management information of the device.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Valid since**: 9

#### ohos.permission.ENTERPRISE\_MANAGE\_SECURITY

Allows a device administrator application to set security management policies for devices.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Valid since**: 11

#### ohos.permission.ENTERPRISE\_MANAGE\_BLUETOOTH

Allows a device administrator application to set and query Bluetooth information.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Valid since**: 11

#### ohos.permission.ENTERPRISE\_MANAGE\_SYSTEM

Allows a device administrator application to manage system parameters.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Valid since**: 11

#### ohos.permission.ENTERPRISE\_MANAGE\_WIFI

Allows a device administrator application to set and query Wi-Fi information.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Valid since**: 11

#### ohos.permission.ENTERPRISE\_MANAGE\_RESTRICTIONS

Allows a device administrator application to manage restriction policies.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Valid since**: 11

#### ohos.permission.ENTERPRISE\_MANAGE\_APPLICATION

Allows a device administrator application to manage application policies.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Valid since**: 11

#### ohos.permission.ENTERPRISE\_MANAGE\_LOCATION

Allows a device administrator application to set and query location information.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Valid since**: 11

#### ohos.permission.ENTERPRISE\_REBOOT

Allows a device administrator application to shut down and restart devices.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Valid since**: 11

#### ohos.permission.ENTERPRISE\_LOCK\_DEVICE

Allows a device administrator application to lock devices.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Valid since**: 11

#### ohos.permission.ENTERPRISE\_MANAGE\_SETTINGS

Allows a device administrator application to manage settings.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Valid since**: 11

#### ohos.permission.ENTERPRISE\_OPERATE\_DEVICE

Allows a device administrator application to operate devices.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Valid since**: 12

#### ohos.permission.ENTERPRISE\_ADMIN\_MANAGE

Allows an application to manage a device administrator application.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Valid since**: 12

#### ohos.permission.ENTERPRISE\_RECOVERY\_KEY

Allows an application to manage the enterprise recovery keys.

**Permission level**: system\_core

**Authorization mode**: system\_grant

**Valid since**: 13

#### ohos.permission.ENTERPRISE\_MANAGE\_DELEGATED\_POLICY

Allows a device administrator application to delegate other applications to set device management policies.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Valid since**: 14

#### ohos.permission.ENTERPRISE\_GET\_ALL\_BUNDLE\_INFO

Allows a device administrator application to obtain information about all applications of the device.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Supported devices**: phones | PCs/2-in-1 devices | tablets

**Valid since**: 20

#### ohos.permission.ENTERPRISE\_SET\_USER\_RESTRICTION

Allows a device administrator application to restrict users from modifying system settings.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Supported devices**: phones | PCs/2-in-1 devices | tablets

**Valid since**: 20

#### ohos.permission.ENTERPRISE\_MANAGE\_APN

Allows a device administrator application to manage device APN policies.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Supported devices**: phones | PCs/2-in-1 devices | tablets

**Valid since**: 20

#### ohos.permission.ENTERPRISE\_MANAGE\_TELEPHONY

Allows a device administrator application to manage device telephony policies.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Supported devices**: phones | PCs/2-in-1 devices | tablets

**Valid since**: 20

#### ohos.permission.ENTERPRISE\_SET\_KIOSK

Allows a device administrator application to set the Kiosk mode.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Supported devices**: phones | PCs/2-in-1 devices | tablets

**Valid since**: 20

#### ohos.permission.ENTERPRISE\_MANAGE\_LOCAL\_PUBLICSPACES

Allows an enterprise application to enable, create, and delete workspaces.

With this permission, the application can set the password-free login duration for workspace switching, user photos, and the list of non-deletable workspaces.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Supported devices**: PCs/2-in-1 devices

**Valid since**: 20

#### ohos.permission.ENTERPRISE\_FILE\_TRANSFER\_AUDIT\_POLICY\_MANAGEMENT

Allows an MDM application to manage file transfer policies and audit information.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Supported devices**: PCs/2-in-1 devices

**Valid since**: 20

#### ohos.permission.ENTERPRISE\_SET\_WALLPAPER

Allows a device administrator application to set wallpapers.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Supported devices**: phones | PCs/2-in-1 devices | tablets

**Valid since**: 20

#### ohos.permission.MANAGE\_PREINSTALLED\_ANTIVIRUS

Allows an MDM application to manage pre-installed antivirus software.

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Supported devices**: PCs/2-in-1 devices

**Valid since**: 20

#### ohos.permission.ENTERPRISE\_MANAGE\_USER\_GRANT\_PERMISSION

Allows a mobile device management (MDM) application to configure user\_grant permission policies.

With this permission, the MDM application can configure user\_grant permission policies for managed applications. Specifically, permissions can be silently granted, denied, or retained (without interfering with application requests).

**Permission level**: system\_basic

**Authorization mode**: system\_grant

**Supported devices**: phones | PCs/2-in-1 devices | tablets

**Valid since**: 20

#### ohos.permission.ENTERPRISE\_DATA\_IDENTIFY\_FILE

Allows a mobile device management (MDM) application to identify sensitive file content.

**Permission level**: system\_core

**Authorization mode**: system\_grant

**Supported devices**: PCs/2-in-1 devices

**Since**: 21

#### ohos.permission.ENTERPRISE\_ACCESS\_DLP\_FILE

Allows MDM applications to generate and decrypt DLP files, and query DLP file policies.

**Permission level**: system\_core

**Authorization mode**: system\_grant

**Supported devices**: PCs/2-in-1 devices

**Valid since**: 20

**Changelog**: This permission is available only to system applications in API version 20. From API version 21, it's also available to MDM applications.

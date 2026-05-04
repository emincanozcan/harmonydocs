# KioskStatus (Kiosk Status Information)

The module provides the kiosk status information, including whether the system is in kiosk mode and the information about the application in kiosk mode.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/QhEQRlD8RqymCo1twgiSDw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062210Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=F8E7CFA4AC2D16C799AF8384D61AA997FC5EEA175F81392BB3CA5F482F152C58)

The initial APIs of this module are supported since API version 20. Newly added APIs will be marked with a superscript to indicate their earliest API version.

The APIs of this module can be used only in the stage model.

#### KioskStatus

**System capability**: SystemCapability.Ability.AbilityRuntime.Core

| Name | Type | Read-Only | Optional | Description |
| :-- | :-- | :-- | :-- | :-- |
| isKioskMode | boolean | No | No | Whether the system is in kiosk mode. **true** if in kiosk mode, **false** otherwise. |
| kioskBundleName | string | No | No | Bundle name of the application in kiosk mode. |
| kioskBundleUid | number | No | No | UID of the application in kiosk mode. |

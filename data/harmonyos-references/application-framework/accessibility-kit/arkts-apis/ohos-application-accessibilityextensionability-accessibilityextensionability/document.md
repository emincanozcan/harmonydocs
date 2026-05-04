# @ohos.application.AccessibilityExtensionAbility (AccessibilityExtensionAbility)

The **AccessibilityExtensionAbility** module provides accessibility extension capabilities based on the ExtensionAbility framework.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/j3Z9O9ccTBObKozh8dXZRg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062214Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=FFC077E0B5C0334B5892ED74A9132C91F8EB31DED2E703A901B1FDBC921FC7D9)

-   The initial APIs of this module are supported since API version 9. Newly added APIs will be marked with a superscript to indicate their earliest API version.

#### Modules to Import

import { AccessibilityExtensionAbility } from '@kit.AccessibilityKit';

#### AccessibilityExtensionAbility

The **AccessibilityExtensionAbility** module provides accessibility extension capabilities based on the ExtensionAbility framework.

#### \[h2\]Properties

**System capability**: SystemCapability.BarrierFree.Accessibility.Core

| Name | Type | Read-Only | Optional | Description |
| :-- | :-- | :-- | :-- | :-- |
| context | [AccessibilityExtensionContext](../accessibilityextensioncontext-accessibility-extension-context/document.md) | No | No | Context of the accessibility extension ability. |

#### AccessibilityEvent

Defines an accessibility event.

#### \[h2\]Properties

**System capability**: SystemCapability.BarrierFree.Accessibility.Core

| Name | Type | Read-Only | Optional | Description |
| :-- | :-- | :-- | :-- | :-- |
| eventType | [accessibility.EventType](../ohos-accessibility-accessibility/document.md#eventtype) | [accessibility.WindowUpdateType](../ohos-accessibility-accessibility/document.md#windowupdatetype) | [TouchGuideType](#touchguidetype) | [GestureType](#gesturetype) | [PageUpdateType](#pageupdatetype) | No | No | 
Event type.

**EventType**: accessibility event type.

**WindowUpdateType**: window update type.

**TouchGuideType**: touch guide type.

**GestureType**: gesture type.

**PageUpdateType**: page update type.

 |
| target | [AccessibilityElement](../accessibilityextensioncontext-accessibility-extension-context/document.md#accessibilityelement) | No | Yes | Target component where the event occurs. |
| timeStamp | number | No | Yes | Timestamp of the event, in milliseconds. The default value is **0**. |
| elementId12+ | number | No | Yes | Component ID for auto-focusing. The default value is **0**. |
| textAnnouncedForAccessibility12+ | string | No | Yes | Content for auto-broadcasting. Set the broadcast content based on the actual scenario. No special restrictions. |
| extraInfo20+ | string | No | Yes | Added or deleted text content carried by the **TextArea**, **TextInput**, **SearchField**, or **RichEdit** component. Set this parameter based on site requirements. No special restrictions. |

#### AccessibilityElement10+

type AccessibilityElement = \_AccessibilityElement

Indicates an accessibility element. For details, see [AccessibilityElement](../accessibilityextensioncontext-accessibility-extension-context/document.md#accessibilityelement).

**System capability**: SystemCapability.BarrierFree.Accessibility.Core

| Type | Description |
| :-- | :-- |
| \_AccessibilityElement | Indicates an accessibility element. For details, see [AccessibilityElement](../accessibilityextensioncontext-accessibility-extension-context/document.md#accessibilityelement). |

**Example**

import { AccessibilityElement } from '@kit.AccessibilityKit';

let accessibilityElement: AccessibilityElement;

#### ElementAttributeValues10+

type ElementAttributeValues = \_ElementAttributeValues

Provides attribute names and value types of a node element. For details, see [ElementAttributeValues](../accessibilityextensioncontext-accessibility-extension-context/document.md#elementattributevalues).

**System capability**: SystemCapability.BarrierFree.Accessibility.Core

| Type | Description |
| :-- | :-- |
| \_ElementAttributeValues | Attribute names and value types of a node element. For details, see [ElementAttributeValues](../accessibilityextensioncontext-accessibility-extension-context/document.md#elementattributevalues). |

**Example**

import { ElementAttributeValues } from '@kit.AccessibilityKit';

let elementAttributeValues: ElementAttributeValues;

#### FocusDirection10+

type FocusDirection = \_FocusDirection

Enumerates the focus directions. For details, see [FocusDirection](../accessibilityextensioncontext-accessibility-extension-context/document.md#focusdirection).

**System capability**: SystemCapability.BarrierFree.Accessibility.Core

| Type | Description |
| :-- | :-- |
| \_FocusDirection | Focus directions. For details, see [FocusDirection](../accessibilityextensioncontext-accessibility-extension-context/document.md#focusdirection). |

**Example**

import { FocusDirection } from '@kit.AccessibilityKit';

let focusDirection: FocusDirection;

#### ElementAttributeKeys10+

type ElementAttributeKeys = keyof ElementAttributeValues

Describes the attribute name of [ElementAttributeValues](../accessibilityextensioncontext-accessibility-extension-context/document.md#elementattributevalues).

**System capability**: SystemCapability.BarrierFree.Accessibility.Core

| Type | Description |
| :-- | :-- |
| keyof [ElementAttributeValues](../accessibilityextensioncontext-accessibility-extension-context/document.md#elementattributevalues) | Union type of all attribute names in [ElementAttributeValues](../accessibilityextensioncontext-accessibility-extension-context/document.md#elementattributevalues). |

**Example**

import { ElementAttributeKeys } from '@kit.AccessibilityKit';

let elementAttributeKeys: ElementAttributeKeys;

#### FocusType10+

type FocusType = \_FocusType

Enumerates the focus types. For details, see [FocusType](../accessibilityextensioncontext-accessibility-extension-context/document.md#focustype).

**System capability**: SystemCapability.BarrierFree.Accessibility.Core

| Type | Description |
| :-- | :-- |
| \_FocusType | Focus types. For details, see [FocusType](../accessibilityextensioncontext-accessibility-extension-context/document.md#focustype). |

**Example**

import { FocusType } from '@kit.AccessibilityKit';

let focusType: FocusType;

#### WindowType 10+

type WindowType = \_WindowType

Enumerates the window types. For details, see [WindowType](../accessibilityextensioncontext-accessibility-extension-context/document.md#windowtype).

**System capability**: SystemCapability.BarrierFree.Accessibility.Core

| Type | Description |
| :-- | :-- |
| \_WindowType | Window types. For details, see [WindowType](../accessibilityextensioncontext-accessibility-extension-context/document.md#windowtype). |

**Example**

import { WindowType } from '@kit.AccessibilityKit';

let windowType: WindowType;

#### Rect10+

type Rect = \_Rect

Defines a rectangle. For details, see [Rect](../accessibilityextensioncontext-accessibility-extension-context/document.md#rect).

**System capability**: SystemCapability.BarrierFree.Accessibility.Core

| Type | Description |
| :-- | :-- |
| \_Rect | Rectangle. For details, see [Rect](../accessibilityextensioncontext-accessibility-extension-context/document.md#rect). |

**Example**

import { Rect } from '@kit.AccessibilityKit';

let rect: Rect;

#### AccessibilityExtensionContext10+

type AccessibilityExtensionContext = \_AccessibilityExtensionContext.default

Defines the context of the accessibility extension. For details, see [AccessibilityExtensionContext](../accessibilityextensioncontext-accessibility-extension-context/document.md).

**System capability**: SystemCapability.BarrierFree.Accessibility.Core

| Type | Description |
| :-- | :-- |
| \_AccessibilityExtensionContext.default | Context of the accessibility extension. For details, see [AccessibilityExtensionContext](../accessibilityextensioncontext-accessibility-extension-context/document.md). |

**Example**

import { AccessibilityExtensionAbility } from '@kit.AccessibilityKit';

class EntryAbility extends AccessibilityExtensionAbility {
  onConnect(): void {
    let axContext = this.context;
  }
}

#### GestureType

type GestureType = 'left' | 'leftThenRight' | 'leftThenUp' | 'leftThenDown' | 'right' | 'rightThenLeft' | 'rightThenUp' | 'rightThenDown' | 'up' | 'upThenLeft' | 'upThenRight' | 'upThenDown' | 'down' | 'downThenLeft' | 'downThenRight' | 'downThenUp' | 'twoFingerSingleTap' | 'twoFingerDoubleTap' | 'twoFingerDoubleTapAndHold' | 'twoFingerTripleTap' | 'twoFingerTripleTapAndHold' | 'threeFingerSingleTap' | 'threeFingerDoubleTap' | 'threeFingerDoubleTapAndHold' | 'threeFingerTripleTap' | 'threeFingerTripleTapAndHold' | 'fourFingerSingleTap' | 'fourFingerDoubleTap' | 'fourFingerDoubleTapAndHold' | 'fourFingerTripleTap' | 'fourFingerTripleTapAndHold' | 'threeFingerSwipeUp' | 'threeFingerSwipeDown' | 'threeFingerSwipeLeft' | 'threeFingerSwipeRight' | 'fourFingerSwipeUp' | 'fourFingerSwipeDown' | 'fourFingerSwipeLeft' | 'fourFingerSwipeRight'

Enumerates gesture types.

**System capability**: SystemCapability.BarrierFree.Accessibility.Core

| Type | Description |
| :-- | :-- |
| 'left' | Left gesture. |
| 'leftThenRight' | Left-then-right gesture. |
| 'leftThenUp' | Left-then-up gesture. |
| 'leftThenDown' | Left-then-down gesture. |
| 'right' | Right gesture. |
| 'rightThenLeft' | Right-then-left gesture. |
| 'rightThenUp' | Right-then-up gesture. |
| 'rightThenDown' | Right-then-down gesture. |
| 'up' | Up gesture. |
| 'upThenLeft' | Up-then-left gesture. |
| 'upThenRight' | Up-then-right gesture. |
| 'upThenDown' | Up-then-down gesture. |
| 'down' | Down gesture. |
| 'downThenLeft' | Down-then-left gesture. |
| 'downThenRight' | Down-then-right gesture. |
| 'downThenUp' | Down-then-up gesture. |
| 'twoFingerSingleTap'11+ | Two-finger single-tap gesture. |
| 'twoFingerDoubleTap'11+ | Two-finger double-tap gesture. |
| 'twoFingerDoubleTapAndHold'11+ | Two-finger double-tap-and-hold gesture. |
| 'twoFingerTripleTap'11+ | Two-finger triple-tap gesture. |
| 'twoFingerTripleTapAndHold'11+ | Two-finger triple-tap-and-hold gesture. |
| 'threeFingerSingleTap'11+ | Three-finger single-tap gesture. |
| 'threeFingerDoubleTap'11+ | Three-finger double-tap gesture. |
| 'threeFingerDoubleTapAndHold'11+ | Three-finger double-tap-and-hold gesture. |
| 'threeFingerTripleTap'11+ | Three-finger triple-tap gesture. |
| 'threeFingerTripleTapAndHold'11+ | Three-finger triple-tap-and-hold gesture. |
| 'fourFingerSingleTap'11+ | Four-finger single-tap gesture. |
| 'fourFingerDoubleTap'11+ | Four-finger double-tap gesture. |
| 'fourFingerDoubleTapAndHold'11+ | Four-finger double-tap-and-hold gesture. |
| 'fourFingerTripleTap'11+ | Four-finger triple-tap gesture. |
| 'fourFingerTripleTapAndHold'11+ | Four-finger triple-tap-and-hold gesture. |
| 'threeFingerSwipeUp'11+ | Three-finger swipe-up gesture. |
| 'threeFingerSwipeDown'11+ | Three-finger swipe-down gesture. |
| 'threeFingerSwipeLeft'11+ | Three-finger swipe-left gesture. |
| 'threeFingerSwipeRight'11+ | Three-finger swipe-right gesture. |
| 'fourFingerSwipeUp'11+ | Four-finger swipe-up gesture. |
| 'fourFingerSwipeDown'11+ | Four-finger swipe-down gesture. |
| 'fourFingerSwipeLeft'11+ | Four-finger swipe-left gesture. |
| 'fourFingerSwipeRight'11+ | Four-finger swipe-right gesture. |

#### PageUpdateType

type PageUpdateType = 'pageContentUpdate' | 'pageStateUpdate'

Enumerates the page update types.

**System capability**: SystemCapability.BarrierFree.Accessibility.Core

| Type | Description |
| :-- | :-- |
| 'pageContentUpdate' | Update of the page content. |
| 'pageStateUpdate' | Update of the page status. |

#### TouchGuideType

type TouchGuideType = 'touchBegin' | 'touchEnd'

Enumerates the touch guide event types.

**System capability**: SystemCapability.BarrierFree.Accessibility.Core

| Type | Description |
| :-- | :-- |
| 'touchBegin' | Start of touch. |
| 'touchEnd' | End of touch. |

#### AccessibilityExtensionAbility.onConnect(deprecated)

onConnect(): void;

Called when the **AccessibilityExtensionAbility** is enabled and connected to the system service. In this API, you can have the service logic initialized. This API can be overridden as required.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/JdF6_z8TS1GCWWykwaB5hA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062214Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=961147AA58FB3EDC897611ED9830D40FAB8C03735A4C0709955AD2A16A97657A)

This API is supported since API version 9 and deprecated since API version 12. Related capabilities are no longer available in the system.

**System capability**: SystemCapability.BarrierFree.Accessibility.Core

**Example**

import { AccessibilityExtensionAbility } from '@kit.AccessibilityKit';

class MyAccessibilityExtensionAbility extends AccessibilityExtensionAbility {
  onConnect(): void {
    console.info('AxExtensionAbility onConnect');
  }
}

#### AccessibilityExtensionAbility.onDisconnect(deprecated)

onDisconnect(): void;

Called when the **AccessibilityExtensionAbility** is disabled and disconnected from the system service. In this API, you can implement the service logic of resource release and exit. This API can be overridden as required.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/i69Ff94aTEitv35N7GsRBg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062214Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=1B711D532B95CD912DC0C6AFC361C159C957356948086B8DA35752B909A68EA0)

This API is supported since API version 9 and deprecated since API version 12. Related capabilities are no longer available in the system.

**System capability**: SystemCapability.BarrierFree.Accessibility.Core

**Example**

import { AccessibilityExtensionAbility } from '@kit.AccessibilityKit';

class MyAccessibilityExtensionAbility extends AccessibilityExtensionAbility {
  onDisconnect(): void {
    console.info('AxExtensionAbility onDisconnect');
  }
}

#### AccessibilityExtensionAbility.onAccessibilityEvent(deprecated)

onAccessibilityEvent(event: AccessibilityEvent): void;

Called when an event that matches the specified bundle and event type occurs. In this API, you can implement event-specific service logic. Generally, this API needs to be overridden.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/eFyRcRczQeuwk1sSCE2IBA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062214Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=B5D0C586406254F6CF3009C6F981C0C8C3D5E2BAD22E766D109A88CB93F24658)

This API is supported since API version 9 and deprecated since API version 12. Related capabilities are no longer available in the system.

**System capability**: SystemCapability.BarrierFree.Accessibility.Core

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| event | [AccessibilityEvent](#accessibilityevent) | Yes | Accessibility event. No return value. |

**Example**

import { AccessibilityExtensionAbility, AccessibilityEvent } from '@kit.AccessibilityKit';

class MyAccessibilityExtensionAbility extends AccessibilityExtensionAbility {
  onAccessibilityEvent(event: AccessibilityEvent): void {
    console.info('AxExtensionAbility onAccessibilityEvent');
    if (event.eventType === 'click') {
      console.info('AxExtensionAbility onAccessibilityEvent: click');
    }
  }
}

#### AccessibilityExtensionAbility.onKeyEvent(deprecated)

onKeyEvent(keyEvent: KeyEvent): boolean;

Called when a physical key is pressed. In this API, you can determine whether to consume the event based on the service.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/Axs9Ti3ORU-OBSYIt3S4OQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062214Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=CF75A40744AEE82C6CD6F0AB93900CA815C1204C1D21F6A08CFEBC9361B784F8)

This API is supported since API version 9 and deprecated since API version 12. Related capabilities are no longer available in the system.

**System capability**: SystemCapability.BarrierFree.Accessibility.Core

**Parameters**

| Name | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| keyEvent | [KeyEvent](../../../../system/basic-functions/input-kit/arkts-apis/ohos-multimodalinput-keyevent-key-event/document.md#keyevent) | Yes | Key event. If **true** is returned, the key is consumed. |

**Return value**

| Type | Description |
| :-- | :-- |
| boolean | 
Returns **true** if the event is consumed and will not be transferred;

returns **false** if the event is not consumed and will be transferred.

 |

**Example**

import { AccessibilityExtensionAbility } from '@kit.AccessibilityKit';
import { KeyEvent } from '@kit.InputKit';

class MyAccessibilityExtensionAbility extends AccessibilityExtensionAbility {
  onKeyEvent(keyEvent: KeyEvent): boolean {
    console.info('AxExtensionAbility onKeyEvent');
    if (keyEvent.key.code === 16) {
      console.info('AxExtensionAbility onKeyEvent: intercept 16');
      return true;
    }
    return false;
  }
}

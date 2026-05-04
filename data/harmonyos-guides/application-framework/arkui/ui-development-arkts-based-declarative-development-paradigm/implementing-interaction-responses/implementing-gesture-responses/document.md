# Implementing Gesture Responses

When a user action matches the predefined characteristics of a gesture, the system recognizes it as that gesture. This process is called gesture recognition. To respond to a gesture, you need to attach a gesture object to a component so the system can collect and process the gesture input.

#### Basic Gestures and Features

| Gesture | Operation Feature | Triggering Example |
| :-- | :-- | :-- |
| [TapGesture](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-gestures-tapgesture) | Quick press and release (≤ 300 ms by default). | Tap with a finger or stylus on a touchscreen; left-click with a mouse; single tap on a touchpad. |
| [LongPressGesture](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-gestures-longpressgesture) | Press and hold for a sustained duration. | Long press with a finger or stylus; hold down the left mouse button; long press on a touchpad. |
| [PanGesture](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-gestures-pangesture) | Press and drag (displacement-based movement). | Drag with a finger or stylus; move the mouse while holding the left button; swipe with two fingers on a touchpad; scroll the mouse wheel over a scrollable component. |
| [PinchGesture](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-gestures-pinchgesture) | Pinch inward or outward using two fingers. | Pinch gesture on touchscreen or touchpad; scroll the mouse wheel while holding **Ctrl** over a pinch-enabled component. |
| [RotationGesture](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-gestures-rotationgesture) | Rotate two fingers around a central point. | Rotate gesture using two fingers on a touchscreen. |
| [SwipeGesture](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-gestures-swipegesture) | Speed-based directional swipe (triggered on release velocity). The key distinction between **PanGesture** and **SwipeGesture** lies in their recognition criteria: **PanGesture** is triggered based on movement distance while the pointer is still active; **SwipeGesture** is triggered based on release velocity after the pointer is lifted. | Quick swipe with one finger on a touchscreen; two-finger swipe on a touchpad; fast scroll with a mouse wheel. |

#### Gesture Response Rules

Basic Rules

-   Gesture recognition is based on the component hit at a specific location and time.
-   If multiple components define the same gesture type, the gesture on the child component takes precedence over the parent.
-   For gestures with different recognition conditions, the gesture that meets its condition first is triggered.
-   If no parallel gestures are defined, once one gesture succeeds, others are excluded from recognition during that interaction.
-   When a gesture of the same type succeeds on a child component, the same gesture type on the parent component is also considered successful.
-   Built-in gestures (automatically bound by the framework) have higher priority than developer-defined gestures of the same type, unless you explicitly sets a higher priority using the **priority** binding mode.

The following scenarios illustrate these rules in practice:

**Scenario 1**:

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/y_73ZzMART2t4ycskObITA/en-us_image_0000002537764776.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061936Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=9F6AD99474CBC524440A051E831AEFCC19E81C7C1158F9866CCB8788A27AA214)

Pan A and Pan B are defined with identical threshold conditions. Pan B is bound to a child component, while Pan A is bound to the parent. As a result, Pan B is triggered first due to child component precedence.

**Scenario 2**:

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/xp7wCbslRfefrHJpPkSUbg/en-us_image_0000002537924716.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061936Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=745A1354EF4847B44838252AB3A78EB8A7267EBE03E04CDC1234F8FD47C8A965)

Pan A and Pan B are defined with different threshold conditions. Pan B is on a child component and has higher structural priority. However, Pan A has a lower threshold and may succeed first under normal movement speed. If the movement speed is high, both gestures may succeed due to spacing between report points. In this case, Pan B wins in contention because it processes the report point first.

**Scenario 3**:

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/h7zd4LA4Taqy6mMcyprlvQ/en-us_image_0000002568684493.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061936Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=72BDD95E5203D9AE4942224ECE2560B7ADB3691B63B9DC049D1CA042A014C3AC)

The gesture that matches the actual user operation is triggered.

Example: If the user lifts their finger before the pan gesture threshold is met, a tap gesture is recognized instead.

#### Intervention in Gesture Processing

While the ArkUI gesture framework automatically handles gesture recognition based on predefined rules, applications often require dynamic control over gesture behavior. This allows you to intervene in the recognition process to achieve specific interaction outcomes, as long as the standard response rules are respected.

Gesture recognition is still initiated based on [hit testing](../interaction-mechanism-overview/document.md#hit-testing), and any method used to intervene in basic event processing can also be applied to gestures. In addition, ArkUI offers several advanced APIs for gesture-level intervention:

| Method | Purpose | API | Description |
| :-- | :-- | :-- | :-- |
| Custom gesture judgment | Allows applications to conditionally approve or reject a gesture before the system finalizes recognition. | [onGestureJudgeBegin](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-gesture-customize-judge#ongesturejudgebegin) | Invoked when a gesture is about to be recognized as successful. The application can override the system's decision by returning a rejection, allowing other gestures to compete for recognition. |
| Enhanced gesture judgment | Allows applications to conditionally approve or reject a gesture before the system finalizes recognition. | [onGestureRecognizerJudgeBegin](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-gesture-blocking-enhancement#ongesturerecognizerjudgebegin13) | 
1\. Works similarly to **onGestureJudgeBegin**, but with higher priority.

2\. If this API is bound, **onGestureJudgeBegin** becomes ineffective.

 |
| Parallel gesture control | Enables concurrent gesture recognition between parent and child components, which is useful for nested scrolling. | [shouldBuiltInRecognizerParallelWith](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-gesture-blocking-enhancement#shouldbuiltinrecognizerparallelwith) | 

1\. Triggered when the user presses a component and the system begins collecting gesture objects.

2\. Returns built-in gestures (currently only **PanGesture**) on the current component and previously collected gestures of the same type from child components. By default, child gestures have higher priority and override parent gestures.

3\. Allows the application to forcibly specify that the low-priority gesture (for example, pan) on the current component runs in parallel with the high-priority gesture of the same type on the child component. That is, when the high-priority gesture on the child component is successfully recognized, the gesture of the same type on the current component can also be triggered and responded to successfully.

4\. The returned gesture object provides an API to control the enabling of gesture responses. Therefore, after gestures are set to run in parallel, the application can control the response behavior of the two parallel gestures to achieve nested scrolling (e.g., one scrolls first, and the other triggers when the edge is reached).

**NOTE**

This method only takes effect when the bound component has built-in system gestures (e.g., **List** or **Swiper**). Otherwise, it has no effect.

 |
| Gesture recognition prevention | Prevents specific gestures from participating in recognition before they are processed. | [preventBegin](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-gesture-common#preventbegin20) | 

1\. Triggered during the [onTouchTestDone](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-gesture-blocking-enhancement#ontouchtestdone20) callback when the user presses the screen.

2\. Returns all gesture recognizers eligible for processing at the current position.

3\. You can selectively call **preventBegin** on recognizers to exclude them from recognition, helping avoid gesture conflicts.

This capability is supported since API version 20.

 |

For details, see [Gesture Conflict Handling](gesture-conflict-handling/document.md).

-   **[Gesture Binding](gesture-binding/document.md)**  
    
-   **[Single Gesture](single-gesture/document.md)**  
    
-   **[Combined Gestures](combined-gestures/document.md)**  
    
-   **[Multi-level Gesture Events](multi-level-gesture-events/document.md)**  
    
-   **[Gesture Conflict Handling](gesture-conflict-handling/document.md)**

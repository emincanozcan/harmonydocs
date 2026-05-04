# Interaction Mechanism Overview

For pointer-based interactions including [touch events](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-events-touch), [mouse events](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-mouse-key), and [axis events](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-events-axis), the interaction framework determines event and gesture targets through coordinate-based hit testing. This process assembles a response chain by identifying components within the interaction area. The system then dispatches events to appropriate UI components by correlating touch coordinates, event types, and layout information. Multiple events can combine to trigger gestures or features, for example, long press, click, and drag.

#### Event Interaction Pipeline

The event interaction pipeline describes the end-to-end process where ArkUI receives touch-type or mouse-type input events from upstream systems, collects event response chains based on developer-configured parameters, and dispatches them to components to trigger callbacks. This pipeline consists of three key phases:

1.  Event Generation
    
    Hardware input devices report events to target ArkUI instances through drivers and multi-mode modules. The rendering pipeline of ArkUI performs unified event processing.
    
2.  Event Response Chain Formation and Event Dispatch
    
    The event response chain forms the core of the event interaction pipeline. After receiving an event, the pipeline performs hit testing to construct an event response chain, which drives decision-making for event dispatch and gesture recognition.
    
    (1) Hit Testing
    
    After receiving an initial touch event, the pipeline performs spatial hit testing using event coordinates and component boundaries and constructs an event response chain. You can configure attributes to affect the formation of the event response chain.
    
    (2) Dispatch to the Touch Event Response Chain
    
    Through the constructed touch response chain, the system delivers the touch event to target components.
    
    (3) Dispatch to the Gesture Response Chain and Gesture Recognition
    
    Components with registered gestures form a gesture response chain. The system combines events to detect gestures, resolves gesture conflicts through competition logic, and triggers the callback of the winning gesture.
    
    (4) Event Interception
    
    You can intercept events at two levels:
    
    Pre-chain: Configure hit test properties to affect the formation of the event response chain.
    
    Post-chain:
    
    During event dispatch to the touch event response chain, you can block touch event propagation using touch interceptors.
    
    During dispatch to the gesture response chain, you can suppress gesture recognition using gesture interceptors.
    
3.  Callback Execution
    
    During response chain formation, registered callbacks are collected. Then, after response chain formation and event dispatch, callbacks are executed for qualifying events and gestures.
    

#### Event Response Chain Mechanism

ArkUI constructs event response chains through hit testing using a reverse post-order traversal (right-subtree-first) of the component tree.

Consider the following component tree, where all components have **hitTestBehavior** set to **Default**. If the user taps component 5, the final response chain collected will be \[5 -> 3 -> 1\].

This is because component 3 has **hitTestBehavior** set to **Default**, which blocks the collection from its sibling nodes after receiving the event, thereby excluding the left subtree of component 1 (that is, component 2) from the response chain.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/A-tE1Z21T5apN9XvmBErkQ/en-us_image_0000002537764760.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061936Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=E8EA6FD967AE570F73E21505EB5CF990746B3519C67A767EE07EA730E693FED1)

#### Hit Testing

Touch testing, also known as hit testing, is the process by which the system determines which components' events or gestures can participate in responding to a user interaction before the interaction begins.

## Implementation Principles

For dispatching pointer events, the system does not recursively traverse all component nodes starting from the root node. Instead, during the initial event occurrence, it identifies the range of components capable of responding to the interaction—that is, detecting which component the user has clicked. Components not clicked will not respond to this interaction. This process is called hit testing, or touch testing. The system determines whether a component is clicked by checking whether its response region contains the event coordinates.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/cdcsD_0GRWyjZ_258bTVEQ/en-us_image_0000002537924700.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061936Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=0F155709647F30F252E3B923929DC0E7BE2F4716191F50B61C4202AC54A85AAA)

The basic process of hit testing is as follows: When the user triggers a press event, the system traverses the component tree from top to bottom and right to left, collects gestures and events bound to each component, and then bubbles up this information level by level to parent components for consolidation, constructing a complete event response chain.

Assume that the user presses at point T (Touch Down). Components A, B, and D are identified as hit, and the chain formed by these components is called the response chain for this interaction. Base events are propagated along this chain: They are first delivered to the leaf node, and then passed to parent nodes, bubbling upward. This process is known as event bubbling.

Below shows the hit testing process.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/dDq3YnqZSRejXX46GLORFA/en-us_image_0000002568684477.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061936Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=2ADF00685AF6DD4D0931DA8631ADE1BAF9675A579DDFB46F7903B3FFC8710ADF)

As shown in the figure, when the initial event is dispatched to a component, the component collects gestures and events bound to it, and then passes the collection result to the parent component until the root node is reached. If a component is transparent, has been removed from the component tree, or the event coordinates are outside the component's response region, the collection process is not triggered, and the parent component receives an empty response. Otherwise, all components will collect gestures and events and send the collection result to the parent component.

## Hit Test Intervention

Applications can intervene in hit test results through the following methods to influence the final response scope, thereby controlling which components are included in the event response chain.

| Intervention Mode | Description | API | Remarks |
| :-- | :-- | :-- | :-- |
| Response region setting | Sets the region where a component can respond to user interactions. | [responseRegion](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-attributes-touch-target#responseregion) | 
1\. The response region is used to determine whether the user's touch falls within its range; only touches within the range will be collected.

2\. The response region also affects gesture recognition, such as clicks, which are triggered only when the touch is released within the response region range.

 |
| Response region setting | Sets the region where a component can respond to mouse interactions. | [mouseResponseRegion](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-attributes-touch-target#mouseresponseregion10) | 

Sets one or more mouse response regions. The function is similar to that of **responseRegion**, but it takes effect only for mouse events.

 |
| Response region setting | Sets the touch hotspot list of the component. | [responseRegionList](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-attributes-touch-target#responseregionlist22) | 

Sets the touch hotspot list of the component. You can specify the input tool type (such as mouse and touch) applicable to each hotspot. When this API is called, the **responseRegion** and **mouseResponseRegion** APIs do not take effect. This function is supported since API version 22.

 |
| Hit test control | Intervenes in the collection results of the component itself and other components. | [hitTestBehavior](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-attributes-hit-test-behavior#hittestbehavior) | **hitTestBehavior** works similarly to **onTouchIntercept**, but it is statically configured. |
| Custom event interception | Intervenes in the collection results of the component itself and other components. | [onTouchIntercept](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-attributes-on-touch-intercept#ontouchintercept) | 

This callback is triggered when the user triggers a press event and the system begins collecting all components that need to participate in event processing at the current position. Applications can return a **HitTestMode** value through this callback to influence the system's behavior in collecting child or sibling nodes. This enables dynamic control over interaction responses, such as allowing certain components to participate in interactions only under specific service conditions.

**onTouchIntercept** works similarly to **hitTestBehavior**, but it is a dynamic callback.

 |

1.  Response Region Setting
    
    By default, a component's response region matches its own position and size, ensuring maximum consistency between user actions and visual feedback. In rare cases, you need to adjust the hotspot size to limit or expand the operation range of the component.
    
    ArkUI provides the following three APIs to set the touch hotspot of a component:
    
    -   **responseRegion**: sets one or more touch hotspots, which is applicable to all input device types (such as touch and mouse). This API is supported since API version 8.
        
    -   **mouseResponseRegion**: sets one or more mouse touch hotspots, which is valid only for mouse events. This API is supported since API version 10.
        
    -   **responseRegionList**: sets the touch hotspot list of a component. You can specify the applicable input tool type for each hotspot. When this API is called, the **responseRegion** and **mouseResponseRegion** APIs do not take effect. This API is supported since API version 22.
        
    
    The response region affects the dispatch of pointer events and can be specified relative to the component's own area. One or more areas can be defined to partition the component's response region into multiple sections.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/2PEpkDnfTVe4n-roXDd9XQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061936Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=8218EC05FDFFBB901432C2878D8D0917E36AA035A7B32725AB966668C905EC5A)
    
    **x** and **y** can be set to a positive or negative percentage value. Setting **x** to **'100%'** shifts the response region rightward by the component's width, while setting **x** to **'-100%'** shifts the response region leftward by the component's width. Setting **y** to **'100%'** shifts the response region downward by the component's height, while setting **y** to **'-100%'** shifts the response region upward by the component's height.
    
    **width** and **height** can only be set to positive percentage values. When **width** is set to **'100%'**, the width of the response region is equal to that of the component. For example, if the width of a component is 100 vp, **'100%'** indicates that the width of the response region is also 100 vp. When **height** is set to **'100%'**, the height of the response region is equal to that of the component.
    
    Percentage values are calculated relative to the component's own width and height.
    
    The following is an example of binding multiple response regions:
    
    @Entry
    @Component
    struct FocusOnclickExample {
      @State text: string = '';
      @State number: number = 0;
    
      build() {
        Column() {
          Text(this.text)
            .margin({ bottom: 20 })
          // Replace $r('app.string.button') with the actual resource file. In this example, the value in the resource file is "Button."
          Button($r('app.string.button'))
            .responseRegion(\[
              {
                x: 0,
                y: 0,
                width: '30%',
                height: '100%'
              }, // First response region: left 1/3 of the button
              {
                x: '70%',
                y: 0,
                width: '30%',
                height: '100%'
              },// Second response region: right 1/3 of the button
            \])
            .onClick(() => {
              this.number++;
              this.text = 'button' + this.number + 'clicked';
            })
            .width(200)
        }.width('100%').justifyContent(FlexAlign.Center)
      }
    }
    
    The above code divides the button into three parts, with the middle 40% area non-responsive to clicks, while the remaining areas on both sides remain responsive.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/-7FhrVNFQmG8DDIf-7eXPw/en-us_image_0000002568764487.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061936Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=4183095FD13BADE5D6C79BA6780D099D4DE2BC6667593768D45CDBCA614BF7C9)
    
2.  Hit Test Control
    
    When [hit test control](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-attributes-hit-test-behavior) is bound to a component, it may affect the hit testing of sibling nodes and parent and child nodes. The impact of a child component on its parent component's hit testing depends on the status of the last child component that is not blocked in hit testing.
    
    You can configure hit test control to block the hit test of the component itself or other components.
    
    -   **HitTestMode.Default**: This mode is used by default when the **hitTestBehavior** attribute is not specified. In this mode, if the component itself is hit, it will block the hit testing of sibling components, but will not block the hit testing of child components.
        
        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/SbJRbTRTSD2u-e5ehUksWg/en-us_image_0000002537764762.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061936Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=66D0B04176A72CA099648847661B9796C998CC28E7FF73BE718ED4ACFC1B75C7)
        
    -   **HitTestMode.None**: In this mode, the component neither receives events nor interferes with the hit testing of its sibling components or child components.
        
        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/uNM1e-vERpat2DuEXx2-lw/en-us_image_0000002537924702.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061936Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=17EC614A3DE34844FDED596636446693D2AD6C7B3A57CEB91ECE5FE75A15D165)
        
    -   **HitTestMode.Block**: This mode blocks the hit testing of child components. If the component itself is hit during a hit test, it will also block the hit testing of sibling and parent components.
        
        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/E_9-mQ45T8mYr4LcgQpuGg/en-us_image_0000002568684479.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061936Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=B614DBEF8ECAD0BDCB9189AB3E17DB3DA472C9D3EAD4EBB89758CC51B1BCAF0E)
        
    -   **HitTestMode.Transparent**: This mode allows the component to participate in hit testing itself, without blocking the hit testing of sibling or parent components.
        
        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/s1G5MVXmQo6k7R6RI7IuxQ/en-us_image_0000002568764489.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061936Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=530FA99B2543599DA0F3BFC0BCF32D688E8F73ACE393BA7BAE624FA4866E444E)
        
    -   **HitTestMode.BLOCK\_HIERARCHY** (available since API version 20): In this mode, the node itself and its child nodes respond to the hit test, while all parent nodes and sibling nodes with lower priority are blocked from participating in the hit test.
        
        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/wRWMBUxQSJu-VwuGw1Mmgg/en-us_image_0000002537764764.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061936Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=F2E4A18A504898EE8083BBFCDD2C859BFBC3718E3DD0100E8FD535CB89F7727B)
        
    -   **HitTestMode.BLOCK\_DESCENDANTS** (available since API version 20): In this mode, the node itself does not respond to the hit test, and all its descendants (children, grandchildren, and more) also do not respond to the hit test. It does not affect the hit test of ancestor nodes.
        
        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/8yn2lgBKRAyhAmqrtEt9-A/en-us_image_0000002537924704.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061936Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=17018B0614E52B9326C6C6B7D810F127CBF6B4927C6C605C2E93655BFCA3343B)
        
3.  Custom Event Interception
    
    When a user performs a press action, the callback for [custom event interception](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-attributes-on-touch-intercept) bound to the component is triggered. You can dynamically adjust the **hitTestBehavior** attribute of the component based on the application status to affect the hit test process.
    

#### Enable/Disable Control

[Disabled](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-attributes-enable) components, including their children, do not initiate the hit test process; instead, they pass the events back to the parent to continue the hit test.

#### Security Components

ArkUI provides security components, including [PasteButton](../../../../../system/security/application-access-control/using-security-components/using-pastebutton/document.md) and [SaveButton](../../../../../system/security/application-access-control/using-security-components/using-savebutton/document.md).

If a component has a higher [z-order](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-attributes-z-order) than a security component and covers it, the security component's touch events are sent directly to the parent node for further hit testing.

#### Event Bubbling

Basic events propagate through the response chain following a bubbling mechanism, where the innermost component processes the event first, and then the event propagates up to parent components layer by layer. Any component can terminate the further transmission of the event, that is, stop the bubbling. However, it should be noted that stopping the bubbling does not affect gesture recognition in parent components.

**stopPropagation** can terminate event bubbling. As shown in the figure below, when a touch event reaches component C and **stopPropagation()** is called, components B and root will no longer receive this event. However, gesture objects attached to component B can still process the touch event.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/4GKgDxMeQ-qK-KgMhFUc2Q/en-us_image_0000002568684481.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061936Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=89681B76E9D9422EB4AC6AE8A1D01A3679372DBB9245A1611FF867E0C78C4357)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/Yz8Tc6jmQqers2qKJcPhZA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061936Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=783CA2BF2306FC4280F74ED1498E867C905B7C7CEAAC27EAD264F44EEE80D0C3)

When using **stopPropagation** to intervene in event bubbling, maintain consistent handling rules for all event types (including **Down**, **Move**, and **Up**) to avoid situations where upper-level nodes only receive partial types of events, resulting in incomplete event cycles. For example, if node B only receives the **Down** event but not the **Up** event, it will affect the integrity of events on node B. For press-type interactions, always ensure the integrity of events.

#### Cancel Event

When handling basic events, you will encounter various types of cancel events, such as [TouchType](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-appendix-enums#touchtype).Cancel and [MouseAction](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-appendix-enums#mouseaction8).CANCEL. These cancel events are generated by the system in specific scenarios. For example, during a drag operation, when the user drags a draggable object (configured with **onDragStart**) with a finger or mouse device, the application typically receives touch or mouse events first. Once the displacement threshold is reached, the [onDragStart](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-events-drag-drop#ondragstart) callback is triggered. Once the drag action starts, the system dispatches a cancel event to inform the application that the normal basic events have ended.

The meaning of Cancel is the same as that of Up, both indicating the end of event processing. If you are handling scenarios involving **Up** and **Release** events, you should also handle cancel events simultaneously.

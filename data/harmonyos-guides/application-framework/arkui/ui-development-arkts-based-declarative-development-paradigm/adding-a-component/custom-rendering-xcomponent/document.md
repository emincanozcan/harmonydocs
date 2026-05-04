# Custom Rendering (XComponent)

#### Overview

The **XComponent** is a rendering component that can be used for EGL/OpenGL ES and media data output. It uses the held [NativeWindow](../../../../../graphics/arkgraphics-2d/native-window-development-c-c/document.md) to render graphics and is typically employed to meet advanced custom rendering needs, such as displaying camera preview streams and rendering game graphics. You can specify different rendering methods through the **type** field, which are [XComponentType](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-appendix-enums#xcomponenttype10).SURFACE and **XComponentType.TEXTURE**. For the SURFACE type, you display the custom drawing content on the screen separately. For the TEXTURE type, you combine custom drawing content with the content of the **XComponent** and display it on the screen.

You can compare the **XComponent** component to a canvas. On the canvas, you can use various rendering technologies (such as OpenGL and Vulkan) to draw complex graphics. The **XComponent** component manages the canvas, including its position, size, and interaction events.

Currently, the **XComponent** component is mainly used in the following two scenarios:

| Type | Scenario |
| :-- | :-- |
| High-performance rendering | Game graphics, 3D graphics, complex animations, and more |
| Media data processing | Camera preview, video playback, image processing, and more |

#### Constraints

If your custom drawn content includes transparent elements, they will blend with the content below the surface. For example, if your content is fully transparent, the background of the **XComponent** is black, and the surface maintains its default size and position, the final display will be a black area.

#### XComponent Rendering and Display Principles

The **XComponent** components holds a **Surface**. You can call APIs such as [NativeWindow](../../../../../graphics/arkgraphics-2d/native-window-development-c-c/document.md) to apply for and submit buffer to the graphics queue, and then transfer self-rendered content to the surface. The main process is as follows:

The application obtains an idle frame by calling **RequestBuffer** → The application produces frame data → The application calls **FlushBuffer** to submit it to **BufferQueue** → The system rendering side acquires the frame via **AcquireBuffer** → The system renders it to the screen → The system rendering side releases the frame by calling **ReleaseBuffer**.

After the preceding process is complete, the self-rendered content of the application can be displayed in the surface held by **XComponent**. **XComponent** integrates the surface into the UI, and the displayed content is the self-drawn content you sent. By default, the surface matches the size and position of the **XComponent**. Yet, you can adjust its position and size using the [setXComponentSurfaceRect](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-xcomponent#setxcomponentsurfacerect12) API if needed. The **XComponent** is responsible for creating the surface and notifying the application of surface-related information through callbacks. Applications can set the properties of the surface through dedicated APIs. It should be noted that the component itself has no awareness of the actual drawn content and does not provide direct rendering APIs.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/OmaAh_nDT_i7t2l9950tmA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061545Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=613B8A8CF045A220DF516B5581312497D0EA928B029B4A5449AAC630909560F8)

The **RequestBuffer** and **FlushBuffer** operations mentioned in the main process are generally encapsulated by related APIs (such as the camera module, player module, and OpenGL APIs) in specific scenarios. Therefore, you only need to call these APIs as required, and do not need to directly operate the buffer queue.

#### Creating an XComponent and Managing the Surface Lifecycle

To meet your various requirements, **XComponent** provides multiple creation modes and surface lifecycle management modes. The following describes these modes.

## Creating an XComponent

Currently, ArkUI provides three methods for creating UI components: using [declarative UI description](../../basic-syntax-of-ui-paradigms/declarative-ui-description/document.md), [ArkTS custom component nodes](../../using-customization-capabilities/custom-nodes/custom-component-node-framenode/document.md), and [NDK APIs](../../../using-ndk-apis-to-build-uis/ndk-based-ui-development-overview/document.md).

In general UI development scenarios, you are advised to use ArkTS declarative UI description to create an **XComponent** component. For details about the scenarios where ArkTS custom component nodes and NDK APIs are used to create UI components, see the related descriptions of the two methods.

## Managing the Lifecycle of the Surface Held by XComponent

As mentioned in the [XComponent Rendering and Display Principles](#xcomponent-rendering-and-display-principles), the ability of **XComponent** to display self-rendered content relies on **Surface** it holds . Therefore, understanding how to obtain the lifecycle of **Surface** held by **XComponent** is also crucial.

You are advised to use either of the following methods to obtain the lifecycle of **Surface** held by **XComponent**: using [XComponentController](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-xcomponent#xcomponentcontroller) on the ArkTS side, or using [OH\_ArkUI\_SurfaceHolder](https://developer.huawei.com/consumer/en/doc/harmonyos-references/component-native-xcomponent-oh-arkui-surfaceholder) to manage the surface lifecycle on the Native side.

For scenarios where development is performed using encapsulated interfaces on the ArkTS side (such as camera preview and video playback) or for cross-language development where performance overhead is not a critical concern, it is recommended to directly use **XComponentController** on the ArkTS side to manage the lifecycle of **Surface**. The lifecycle is triggered as follows:

-   onSurfaceCreated
    
    Triggered after an **XComponent** is created and a surface is created.
    
    ArkTS-side sequence
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/cjMskz5DQwqVyi9S6jD63Q/en-us_image_0000002568684429.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061545Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=97420BBC055C3FF392620CE780CC2FDB28D08E9FC747098A013C277D86C3F3F5)
    
-   onSurfaceChanged
    
    Triggered after surface size changes trigger re-layout.
    
    ArkTS-side sequence
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/v8eOw2_uR5uzK-7IpHatGA/en-us_image_0000002568764439.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061545Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=7BAD185844B0FE57CB272BE44414DE39C5DFD1C85E2E57C1670894CD86419E1D)
    
-   onSurfaceDestroyed
    
    Triggered when the **XComponent** component is destroyed, which is consistent with the destruction timing of common ArkUI components.
    
    ArkTS-side sequence
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/h_VALRciTrukIjC1MrvCYQ/en-us_image_0000002537764714.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061545Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=6A4ABED8E73B850B51EBF9E4FD9AA9E1D2C74488CDF82A293DE183AC16C355F4)
    

For complex interactive logic that requires cross-language development, pursuit of extreme rendering performance, or business needs demanding autonomous control over **Surface** creation and destruction, you are advised to use **OH\_ArkUI\_SurfaceHolder** on the Native side to manage the lifecycle of **Surface**. The lifecycle trigger conditions are as follows:

-   OnSurfaceCreated
    
    Triggered when the **XComponent** component and its **Surface** are created, and either of the following conditions is met:
    
    1.  The component is attached to the component tree with **autoInitialize = true**.
    2.  The **OH\_ArkUI\_XComponent\_Initialize** API is called.
    
    ArkTS-side sequence
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/MaeO6d2RTzypaNm-32MW5A/en-us_image_0000002537924654.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061545Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=809F6E314293E6101141F86B4B21D74EE5EC9864D17DC6D6829827DFDFA344CB)
    
-   OnSurfaceChanged
    
    Triggered when surface size changes trigger re-layout, after the **OnSurfaceCreated** callback is successfully triggered.
    
    ArkTS-side sequence
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/KBTzF0uxR7afjJNJsUKZBA/en-us_image_0000002568684431.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061545Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=F72C239EA4761E0C48B61607AED4589B9B682070EB352C645B0671DF58F3E98E)
    
-   OnSurfaceDestroyed
    
    Triggered when the component is detached from the component tree with **autoInitialize=true** or the **OH\_ArkUI\_XComponent\_Finalize** API is called.
    
    ArkTS-side sequence
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/3qPMf_cwQguTCQB03YS6yg/en-us_image_0000002568764441.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061545Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=3734AF250DE55B449576E3589AD00E9A67B0A73207CC6BC0F3FD9119626228AA)
    

## XComponent Development Paradigms

By combining the methods for [creating an XComponent](#creating-an-xcomponent) and [managing the lifecycle of the surface held by an XComponent](#managing-the-lifecycle-of-the-surface-held-by-xcomponent), there are currently five **XComponent** development paradigms, except that **XComponent** created using NDK APIs cannot use **XComponentController** on the ArkTS side to manage the lifecycle of **Surface**:

-   Create a component using the declarative UI description in ArkTS and use **XComponentController** to manage the lifecycle of **Surface**.
    
    import nativeRender from 'libnativerender.so';
    
    // Override XComponentController to set lifecycle callbacks.
    class MyXComponentController extends XComponentController{
      onSurfaceCreated(surfaceId: string): void {
        console.info(\`onSurfaceCreated surfaceId: ${surfaceId}\`);
        nativeRender.SetSurfaceId(BigInt(surfaceId));
      }
      onSurfaceChanged(surfaceId: string, rect: SurfaceRect): void {
        console.info(\`onSurfaceChanged surfaceId: ${surfaceId}, rect: ${JSON.stringify(rect)}}\`);
        // Call ChangeSurface to draw content in onSurfaceChanged.
        nativeRender.ChangeSurface(BigInt(surfaceId), rect.surfaceWidth, rect.surfaceHeight);
      }
      onSurfaceDestroyed(surfaceId: string): void {
        console.info(\`onSurfaceDestroyed surfaceId: ${surfaceId}\`);
        nativeRender.DestroySurface(BigInt(surfaceId));
      }
    }
    
    @Entry
    @Component
    struct Index {
      @State currentStatus: string = 'index';
      xComponentController: XComponentController = new MyXComponentController();
      build() {
        Column() {
          // ···
          // Define XComponent in xxx.ets.
          Column({ space: 10 }) {
            XComponent({
              type: XComponentType.SURFACE,
              controller: this.xComponentController
            })
            Text(this.currentStatus)
              .fontSize('24fp')
              .fontWeight(500)
          }
          .onClick(() => {
            let surfaceId = this.xComponentController.getXComponentSurfaceId();
            nativeRender.ChangeColor(BigInt(surfaceId));
            let hasChangeColor: boolean = false;
            if (nativeRender.GetXComponentStatus(BigInt(surfaceId))) {
              hasChangeColor = nativeRender.GetXComponentStatus(BigInt(surfaceId)).hasChangeColor;
            }
            if (hasChangeColor) {
              this.currentStatus = "change color";
            }
          })
          // ···
        }
        .width('100%')
        .height('100%')
      }
    }
    
-   Use the declarative UI description in ArkTS to create a component and use **OH\_ArkUI\_SurfaceHolders** to manage the lifecycle of **Surface**.
    
    import native from 'libnativerender.so';
    
    // ...
    
    @Component
    export struct SurfaceHolderDeclarative {
      @State currentStatus: string = 'init';
      private xcNode: FrameNode | null = null;
      build() {
        NavDestination() {
          // ...
          Column({ space: 10 }) {
            // Create a XComponent component.
            XComponent({
              type: XComponentType.SURFACE,
            })
              .id('XComponentSurfaceHolder')
              .onAttach(() => {
                this.xcNode = this.getUIContext().getAttachedFrameNodeById('XComponentSurfaceHolder');
                if (!this.xcNode) {
                  return;
                }
                native.bindNode('XComponentSurfaceHolder', this.xcNode); // Cross-language calling to the native side to obtain SurfaceHolder and bind the Surface lifecycle callback.
              })
              .onDetach(() => {
                native.unbindNode('XComponentSurfaceHolder');
                this.xcNode = null;
              })
          }
          // ...
        }
      }
    }
    
    Obtains SurfaceHolder on the native side and binds surface lifecycle callbacks.
    
    napi\_value PluginManager::BindNode(napi\_env env, napi\_callback\_info info)
    {
        size\_t argc = 2;
        napi\_value args\[2\] = {nullptr};
        napi\_get\_cb\_info(env, info, &argc, args, nullptr, nullptr);
        std::string nodeId = value2String(env, args\[0\]);
        ArkUI\_NodeHandle handle;
        OH\_ArkUI\_GetNodeHandleFromNapiValue(env, args\[1\], &handle);             // Obtain nodeHandle.
        OH\_ArkUI\_SurfaceHolder \*holder = OH\_ArkUI\_SurfaceHolder\_Create(handle); // Obtain SurfaceHolder.
        nodeHandleMap\_\[nodeId\] = handle;
        surfaceHolderMap\_\[handle\] = holder;
        auto callback = OH\_ArkUI\_SurfaceCallback\_Create(); // Create a SurfaceCallback.
        callbackMap\_\[holder\] = callback;
        auto render = new EGLRender();
        OH\_ArkUI\_SurfaceHolder\_SetUserData(holder, render);                                // Save render to holder.
        OH\_ArkUI\_SurfaceCallback\_SetSurfaceCreatedEvent(callback, OnSurfaceCreatedNative); // Register the OnSurfaceCreated callback.
        OH\_ArkUI\_SurfaceCallback\_SetSurfaceChangedEvent(callback, OnSurfaceChangedNative); // Register the OnSurfaceChanged callback.
        OH\_ArkUI\_SurfaceCallback\_SetSurfaceDestroyedEvent(callback, OnSurfaceDestroyedNative); // Register the OnSurfaceDestroyed callback.
        OH\_ArkUI\_SurfaceHolder\_AddSurfaceCallback(holder, callback);                // Register the SurfaceCallback callback.
        // ...
        return nullptr;
    }
    
-   Use the custom component node of ArkTS to create components and use **XComponentController** to manage the lifecycle of **Surface**.
    
    // Override XComponentController to set lifecycle callbacks.
    class MyXComponentController extends XComponentController {
      onSurfaceCreated(surfaceId: string): void {
        console.info(\`onSurfaceCreated surfaceId: ${surfaceId}\`);
      }
    
      onSurfaceChanged(surfaceId: string, rect: SurfaceRect): void {
        console.info(\`onSurfaceChanged surfaceId: ${surfaceId}, rect: ${JSON.stringify(rect)}}\`);
      }
    
      onSurfaceDestroyed(surfaceId: string): void {
        console.info(\`onSurfaceDestroyed surfaceId: ${surfaceId}\`);
      }
    }
    
    class MyNodeController extends NodeController {
      public xComponent: typeNode.XComponent | undefined = undefined;
      public xComponentId: string = 'xcp' + (new Date().getTime());
      public node: FrameNode | undefined = undefined;
      public column: typeNode.Column | undefined = undefined;
      private xcController: MyXComponentController = new MyXComponentController();
    
      makeNode(uiContext: UIContext): FrameNode | null {
        this.node = new FrameNode(uiContext);
        this.column = typeNode.createNode(uiContext, 'Column')
        this.column.initialize()
          .width('100%')
          .height('100%')
        try {
          this.node.appendChild(this.column);
        } catch (error) {
          console.error('Fail to append child: ', error);
        }
        // Create an XComponent node and bind it to XComponentController.
        this.xComponent =
          typeNode.createNode(uiContext, 'XComponent', { type: XComponentType.SURFACE, controller: this.xcController });
        this.xComponent.attribute
        try {
          this.column.appendChild(this.xComponent);
        } catch (error) {
          console.error('Fail to append child: ', error);
        }
        return this.node;
      }
    }
    
-   Use the ArkTS custom component nodes to create a component and use **OH\_ArkUI\_SurfaceHolder** to manage the lifecycle of **Surface**.
    
    import native from 'libnativerender.so';
    import { FrameNode, NodeController, typeNode, UIContext } from '@kit.ArkUI';
    
    class MyNodeController extends NodeController {
      // ...
    
      makeNode(uiContext: UIContext): FrameNode | null {
        // ...
        // Create an XComponent node.
        this.xComponent = typeNode.createNode(uiContext, 'XComponent', { type: XComponentType.SURFACE });
        this.xComponent.attribute
          .id(this.xComponentId)
          .focusable(true)
          .focusOnTouch(true)
        native.bindNode(this.xComponentId, this.xComponent) // Cross-language calling to the Native side to bind the Surface lifecycle callback.
        // ...
      }
    
      // ...
    }
    
    // ...
    
    @Component
    export struct SurfaceHolderTypeNode {
      // ...
      myNodeController: MyNodeController = new MyNodeController();
    
      build() {
        NavDestination() {
          Column() {
            // ...
            Column() {
              if (this.isShow) {
                NodeContainer(this.myNodeController)
                  .width(200)
                  .height(200)
                  .focusable(true)
                  .focusOnTouch(true)
                  .defaultFocus(true)
              }
            }.height(200)
            // ...
          }
          .width('100%')
        }
      }
    }
    
    Code for binding the **Surface** lifecycle callback on the native side:
    
    napi\_value PluginManager::BindNode(napi\_env env, napi\_callback\_info info)
    {
        size\_t argc = 2;
        napi\_value args\[2\] = {nullptr};
        napi\_get\_cb\_info(env, info, &argc, args, nullptr, nullptr);
        std::string nodeId = value2String(env, args\[0\]);
        ArkUI\_NodeHandle handle;
        OH\_ArkUI\_GetNodeHandleFromNapiValue(env, args\[1\], &handle);             // Obtain nodeHandle.
        OH\_ArkUI\_SurfaceHolder \*holder = OH\_ArkUI\_SurfaceHolder\_Create(handle); // Obtain SurfaceHolder.
        nodeHandleMap\_\[nodeId\] = handle;
        surfaceHolderMap\_\[handle\] = holder;
        auto callback = OH\_ArkUI\_SurfaceCallback\_Create(); // Create a SurfaceCallback.
        callbackMap\_\[holder\] = callback;
        auto render = new EGLRender();
        OH\_ArkUI\_SurfaceHolder\_SetUserData(holder, render);                                // Save render to holder.
        OH\_ArkUI\_SurfaceCallback\_SetSurfaceCreatedEvent(callback, OnSurfaceCreatedNative); // Register the OnSurfaceCreated callback.
        OH\_ArkUI\_SurfaceCallback\_SetSurfaceChangedEvent(callback, OnSurfaceChangedNative); // Register the OnSurfaceChanged callback.
        OH\_ArkUI\_SurfaceCallback\_SetSurfaceDestroyedEvent(callback, OnSurfaceDestroyedNative); // Register the OnSurfaceDestroyed callback.
        OH\_ArkUI\_SurfaceHolder\_AddSurfaceCallback(holder, callback);                // Register the SurfaceCallback callback.
        return nullptr;
    }
    
-   Use NDK APIs to create components and use **OH\_ArkUI\_SurfaceHolder** to manage the lifecycle of **Surface**.
    
    @Component
    export struct SurfaceHolderNDK {
      @State currentStatus: string = 'init';
      private nodeContent: NodeContent = new NodeContent();
    
      aboutToAppear(): void {
        nativeNode.createNativeNode(this.nodeContent, 'SurfaceHolderNDK');
        this.currentStatus = 'index'
      }
    
      build() {
        NavDestination() {
          Column() {
            // ...
            Column({ space: 10 }) {
              ContentSlot(this.nodeContent);
              // ...
            }
            // ...
          }
          .width('100%')
          .height('100%')
        }
      }
    }
    
    Code for implementing **createNativeNode** on the native side:
    
    napi\_value PluginManager::createNativeNode(napi\_env env, napi\_callback\_info info)
    {
        // ...
        ArkUI\_NodeContentHandle nodeContentHandle\_ = nullptr;
        OH\_ArkUI\_GetNodeContentFromNapiValue(env, args\[0\], &nodeContentHandle\_);
        nodeAPI = reinterpret\_cast<ArkUI\_NativeNodeAPI\_1 \*>(
            OH\_ArkUI\_QueryModuleInterfaceByName(ARKUI\_NATIVE\_NODE, "ArkUI\_NativeNodeAPI\_1"));
        std::string tag = value2String(env, args\[1\]);
        // ...
        if (nodeAPI != nullptr && nodeAPI->createNode != nullptr && nodeAPI->addChild != nullptr) {
            OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "PluginManager", "CreateNativeNode tag=%{public}s",
                         tag.c\_str());
            auto nodeContentEvent = \[\](ArkUI\_NodeContentEvent \*event) {
              ArkUI\_NodeContentHandle handle = OH\_ArkUI\_NodeContentEvent\_GetNodeContentHandle(event);
              std::string \*userData = reinterpret\_cast<std::string \*>(OH\_ArkUI\_NodeContent\_GetUserData(handle));
              if (!userData) {
                  return;
              }
              if (OH\_ArkUI\_NodeContentEvent\_GetEventType(event) != NODE\_CONTENT\_EVENT\_ON\_ATTACH\_TO\_WINDOW) {
                  return;
              }
              ArkUI\_NodeHandle testNode;
              if (userData->find("SurfaceHolder") == std::string::npos) {
                  // ...
              } else {
                  // Create an XComponent component and use SurfaceHolder to manage the lifecycle of Surface.
                  testNode = CreateNodeHandleUsingSurfaceHolder(\*userData);
              }
              delete userData;
              userData = nullptr;
              OH\_ArkUI\_NodeContent\_AddNode(handle, testNode);
          };
            OH\_ArkUI\_NodeContent\_RegisterCallback(nodeContentHandle\_, nodeContentEvent);
        }
        return nullptr;
    }
    
    Code for creating an **XComponent** component and using **SurfaceHolder** to manage the **Surface** lifecycle callback:
    
    ArkUI\_NodeHandle CreateNodeHandleUsingSurfaceHolder(const std::string &tag)
    {
        ArkUI\_NodeHandle column = nodeAPI->createNode(ARKUI\_NODE\_COLUMN);
        // ...
        xc = nodeAPI->createNode(ARKUI\_NODE\_XCOMPONENT); // Create an XComponent node.
        // ...
        OH\_ArkUI\_SurfaceHolder \*holder = OH\_ArkUI\_SurfaceHolder\_Create(xc); // Obtain SurfaceHolder.
        PluginManager::surfaceHolderMap\_\[xc\] = holder;
        PluginManager::nodeHandleMap\_\[tag\] = xc;
        auto callback = OH\_ArkUI\_SurfaceCallback\_Create(); // Create a SurfaceCallback.
        PluginManager::callbackMap\_\[holder\] = callback;
        auto render = new EGLRender();
        OH\_ArkUI\_SurfaceHolder\_SetUserData(holder, render);                                // Save render to holder.
        OH\_ArkUI\_SurfaceCallback\_SetSurfaceCreatedEvent(callback, OnSurfaceCreatedNative); // Register the OnSurfaceCreated callback.
        OH\_ArkUI\_SurfaceCallback\_SetSurfaceChangedEvent(callback, OnSurfaceChangedNative); // Register the OnSurfaceChanged callback.
        OH\_ArkUI\_SurfaceCallback\_SetSurfaceDestroyedEvent(callback, OnSurfaceDestroyedNative); // Register the OnSurfaceDestroyed callback.
        OH\_ArkUI\_SurfaceHolder\_AddSurfaceCallback(holder, callback); // Add the SurfaceCallback callback.
        if (!nodeAPI->addNodeEventReceiver(xc, onEvent)) {           // Add an event listener and return the success code 0.
            OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "onBind", "addNodeEventReceiver error");
        }
        if (!nodeAPI->registerNodeEvent(xc, NODE\_TOUCH\_EVENT, 0, nullptr)) { // Register the touch event using the C API. The return code 0 indicates success.
            OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "onBind", "registerTouchEvent error");
        }
        nodeAPI->addChild(column, xc); // Mount XComponent to Column.
        return column;
    }
    

#### Migrating from OH\_NativeXComponent to OH\_ArkUI\_SurfaceHolder

Starting from API version 8, you can use the APIs related to the [OH\_NativeXComponent](https://developer.huawei.com/consumer/en/doc/harmonyos-references/vexcomponent-native-xcomponent-oh-nativexcomponent) instance to listen to the lifecycle of **Surface** held by the XComponent component, obtain the **NativeWindow** instance, and listen to basic events, thereby implementing rendering, drawing, and interaction response. However, using the APIs related to **OH\_NativeXComponent** has the following problems:

-   The lifecycle of an **OH\_NativeXComponent** instance is closely related to the **XComponent** component. If you still operate this instance after the **XComponent** is destroyed, the appication may crash due to stability issues.
-   The interaction event APIs provided by **OH\_NativeXComponent** are limited, offering only basic touch, mouse, and keyboard interaction APIs. To recognize advanced gestures such as long press or drag, you must implement your own recognition logic.

Given the above issues, it is recommended to use the **OHArkUI\_SurfaceHolder**\-related APIs as a replacement for the **OH\_NativeXComponent**\-related APIs. The following uses the creation of a component via ArkTS declarative UI description as an example to explain how to switch from managing the **Surface** lifecycle with **OH\_NativeXComponent** to managing it with **OH\_ArkUI\_SurfaceHolder**.

## Creating a Component

The main differences during component creation are as follows: When using **OH\_NativeXComponent**, the **id** and **libraryname** attributes must be passed to support obtaining the corresponding **OH\_NativeXComponent** instance on the Native side. When using **OH\_ArkUI\_SurfaceHolder** to manage the **Surface** lifecycle, the **XComponent** component no longer requires passing the **id** and **libraryname** attributes in its constructor parameters. Instead, the **FrameNode** node corresponding to the component is directly passed to the Native side for lifecycle binding and other configurations.

-   OH\_NativeXComponent
    
    XComponent({
      id: 'xcomponentId',
      type: XComponentType.SURFACE,
      libraryname: 'nativerender' // Use the id and libraryname attributes to obtain NativeXComponent from the native side and bind the Surface lifecycle.
    })
      .onLoad((xComponentContext) => {
        this.xComponentContext = xComponentContext as XComponentContext;
        this.currentStatus = 'index';
      })
      .onDestroy(() => {
        console.info('onDestroy');
      })
      .id('xcomponent')
    
-   OH\_ArkUI\_SurfaceHolder
    
    XComponent({
      type: XComponentType.SURFACE,
    })
      .id('XComponentSurfaceHolder')
      .onAttach(() => {
        this.xcNode = this.getUIContext().getAttachedFrameNodeById('XComponentSurfaceHolder');
        if (!this.xcNode) {
          return;
        }
        native.bindNode('XComponentSurfaceHolder', this.xcNode); // Cross-language calling to the native side to obtain SurfaceHolder and bind the Surface lifecycle callback.
        this.currentStatus = 'index';
      })
      .onDetach(() => {
        native.unbindNode('XComponentSurfaceHolder');
        this.xcNode = null;
      })
    

## Binding the Surface Lifecycle Callback

The main difference in binding the **Surface** lifecycle callback lies in the APIs used to register lifecycle callbacks, while the logic executed within the specific callbacks remains largely unchanged.

-   OH\_NativeXComponent
    
    void PluginManager::Export(napi\_env env, napi\_value exports)
    {
        if ((env == nullptr) || (exports == nullptr)) {
            OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "PluginManager", "Export: env or exports is null");
            return;
        }
    
        napi\_value exportInstance = nullptr;
        // Use the OH\_NATIVE\_XCOMPONENT\_OBJ field to obtain the NativeXComponent instance.
        if (napi\_get\_named\_property(env, exports, OH\_NATIVE\_XCOMPONENT\_OBJ, &exportInstance) != napi\_ok) {
            OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "PluginManager", "Export: napi\_get\_named\_property fail");
            return;
        }
    
        OH\_NativeXComponent \*nativeXComponent = nullptr;
        if (napi\_unwrap(env, exportInstance, reinterpret\_cast<void \*\*>(&nativeXComponent)) != napi\_ok) {
            OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "PluginManager", "Export: napi\_unwrap fail");
            return;
        }
    
        char idStr\[OH\_XCOMPONENT\_ID\_LEN\_MAX + 1\] = {'\\0'};
        uint64\_t idSize = OH\_XCOMPONENT\_ID\_LEN\_MAX + 1;
        // Obtain the id attribute from the NativeXComponent instance to establish a one-to-one mapping with the XComponent component on the ArkTS side.
        if (OH\_NativeXComponent\_GetXComponentId(nativeXComponent, idStr, &idSize) != OH\_NATIVEXCOMPONENT\_RESULT\_SUCCESS) {
            OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "PluginManager",
                         "Export: OH\_NativeXComponent\_GetXComponentId fail");
            return;
        }
    
        std::string id(idStr);
        auto context = PluginManager::GetInstance();
        if ((context != nullptr) && (nativeXComponent != nullptr)) {
            context->SetNativeXComponent(id, nativeXComponent);
            auto render = context->GetRender(id);
            if (render != nullptr) {
                // Register the Surface lifecycle.
                render->RegisterCallback(nativeXComponent);
                render->Export(env, exports);
            }
        }
    }
    
    Code for registering the **Surface** lifecycle:
    
    void PluginRender::RegisterCallback(OH\_NativeXComponent\* nativeXComponent)
    {
        renderCallback\_.OnSurfaceCreated = OnSurfaceCreatedCB;
        renderCallback\_.OnSurfaceChanged = OnSurfaceChangedCB;
        renderCallback\_.OnSurfaceDestroyed = OnSurfaceDestroyedCB;
        // ...
        OH\_NativeXComponent\_RegisterCallback(nativeXComponent, &renderCallback\_);
        // ...
    }
    
-   OH\_ArkUI\_SurfaceHolder
    
    napi\_value PluginManager::BindNode(napi\_env env, napi\_callback\_info info)
    {
        size\_t argc = 2;
        napi\_value args\[2\] = {nullptr};
        napi\_get\_cb\_info(env, info, &argc, args, nullptr, nullptr);
        std::string nodeId = value2String(env, args\[0\]);
        ArkUI\_NodeHandle handle;
        OH\_ArkUI\_GetNodeHandleFromNapiValue(env, args\[1\], &handle);             // Obtain nodeHandle.
        OH\_ArkUI\_SurfaceHolder \*holder = OH\_ArkUI\_SurfaceHolder\_Create(handle); // Obtain SurfaceHolder.
        nodeHandleMap\_\[nodeId\] = handle;
        surfaceHolderMap\_\[handle\] = holder;
        auto callback = OH\_ArkUI\_SurfaceCallback\_Create(); // Create a SurfaceCallback.
        callbackMap\_\[holder\] = callback;
        auto render = new EGLRender();
        OH\_ArkUI\_SurfaceHolder\_SetUserData(holder, render);                                // Save render to holder.
        OH\_ArkUI\_SurfaceCallback\_SetSurfaceCreatedEvent(callback, OnSurfaceCreatedNative); // Register the OnSurfaceCreated callback.
        OH\_ArkUI\_SurfaceCallback\_SetSurfaceChangedEvent(callback, OnSurfaceChangedNative); // Register the OnSurfaceChanged callback.
        OH\_ArkUI\_SurfaceCallback\_SetSurfaceDestroyedEvent(callback, OnSurfaceDestroyedNative); // Register the OnSurfaceDestroyed callback.
        OH\_ArkUI\_SurfaceHolder\_AddSurfaceCallback(holder, callback);                // Register the SurfaceCallback callback.
        // ...
        return nullptr;
    }
    

## Obtaining the NativeWindow

The differences in obtaining the NativeWindow are as follows:

-   OH\_NativeXComponent
    
    Obtain from the parameter (\*void window) returned by the lifecycle callback such as **OnSurfaceCreated**.
    
    void OnSurfaceCreatedCB(OH\_NativeXComponent \*component, void \*window)
    {
        // ...
    }
    void OnSurfaceChangedCB(OH\_NativeXComponent \*component, void \*window)
    {
        // ...
    }
    void OnSurfaceDestroyedCB(OH\_NativeXComponent \*component, void \*window)
    {
        // ...
    }
    void DispatchTouchEventCB(OH\_NativeXComponent \*component, void \*window)
    {
        // ...
    }
    
-   OH\_ArkUI\_SurfaceHolder
    
    Call the **OH\_ArkUI\_XComponent\_GetNativeWindow** API to obtain the NativeWindow from **OH\_ArkUI\_SurfaceHolder**.
    
    void OnSurfaceCreatedNative(OH\_ArkUI\_SurfaceHolder \*holder)
    {
        auto window = OH\_ArkUI\_XComponent\_GetNativeWindow(holder); // Obtain the \*\*NativeWindow\*\* instance.
        // ...
    }
    

## Listening to Interaction Events

When using **OH\_NativeXComponent** to listen to interaction events, you can only use the related APIs of **OH\_NativeXComponent** to listen to basic events such as touch, mouse, and key events. However, when using the APIs related to **OH\_ArkUI\_SurfaceHolder**, you can listen to advanced gestures such as long press and drag in addition to basic events.

-   OH\_NativeXComponent
    
    renderCallback\_.DispatchTouchEvent = DispatchTouchEventCB; // Register the touch event callback.
    OH\_NativeXComponent\_RegisterCallback(nativeXComponent, &renderCallback\_);
    mouseCallback\_.DispatchMouseEvent = DispatchMouseEventCB;
    mouseCallback\_.DispatchHoverEvent = DispatchHoverEventCB;
    OH\_NativeXComponent\_RegisterMouseEventCallback(nativeXComponent, &mouseCallback\_); // Register the mouse event callback.
    
    OH\_NativeXComponent\_RegisterFocusEventCallback(nativeXComponent, OnFocusEventCB); // Register the focus event callback.
    OH\_NativeXComponent\_RegisterKeyEventCallback(nativeXComponent, OnKeyEventCB);  // Register the key event callback.
    OH\_NativeXComponent\_RegisterBlurEventCallback(nativeXComponent, OnBlurEventCB); // Register the blur event callback.
    
-   OH\_ArkUI\_SurfaceHolder
    
    The following uses the touch event callback as an example to demonstrate how to register a callback. For details about how to register the mouse, key, and more event callbacks, see [Listening for Component Events](../../../using-ndk-apis-to-build-uis/adding-interaction-events/listening-for-component-events/document.md).
    
    if (!nodeAPI->addNodeEventReceiver(handle, onEvent)) { // Add an event listener. The return code 0 indicates success.
        OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "onBind", "addNodeEventReceiver error");
    }
    if (!nodeAPI->registerNodeEvent(handle, NODE\_TOUCH\_EVENT, 0, nullptr)) { // Register the touch event using the C API. The return code 0 indicates success.
        OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "onBind", "registerTouchEvent error");
    }
    

#### Development Example

## Using NativeWindow on the Native Side for Rendering and Drawing

The following is a complete example of using **NativeWindow** and **EGL** APIs for self-rendering. The main development scenarios are as follows:

-   For **XComponent** components created on the ArkTS side, you can pass the corresponding FrameNode to the native side to obtain an **ArkUI\_NodeHandle** object. For **XComponent** components created on the native side, you can directly obtain the **ArkUI\_NodeHandle** object. Then, call the **OH\_ArkUI\_SurfaceHolder\_Create** API to create an **OH\_ArkUI\_SurfaceHolder** instance.
-   Register the corresponding lifecycle callback based on the **OH\_ArkUI\_SurfaceHolder** instance to obtain the **NativeWindow** instance.
-   Use the **NativeWindow** and **EGL** APIs to develop custom drawing content, and apply for and submit the buffer to the graphics queue.
-   The accessibility and variable frame rate capabilities of the **XComponent** are implemented through related APIs based on **ArkUI\_NodeHandle**.
-   You can use the ArkUI NDK APIs to listen to basic events (such as click and touch) and gesture events (such as swipe and zoom) on the **XComponent** component through the **ArkUI\_NodeHandle** object. For details, see [Listening for Component Events](../../../using-ndk-apis-to-build-uis/adding-interaction-events/listening-for-component-events/document.md).

**Available APIs**

| API | Description |
| :-- | :-- |
| OH\_ArkUI\_QueryModuleInterfaceByName(ArkUI\_NativeAPIVariantKind type, const char\* structName) | Obtains the native API set of a specified type. |
| OH\_ArkUI\_XComponent\_GetNativeWindow(OH\_ArkUI\_SurfaceHolder\* surfaceHolder) | Obtains the **NativeWindow** instance associated with an **OH\_ArkUI\_SurfaceHolder** instance. |
| OH\_ArkUI\_SurfaceHolder\_RemoveSurfaceCallback(OH\_ArkUI\_SurfaceHolder\* surfaceHolder, OH\_ArkUI\_SurfaceCallback\* callback) | Removes the previously added surface lifecycle callback from an **OH\_ArkUI\_SurfaceHolder** instance. |
| OH\_ArkUI\_SurfaceCallback\_Dispose(OH\_ArkUI\_SurfaceCallback\* callback) | Disposes of an **OH\_ArkUI\_SurfaceCallback** object. |
| OH\_ArkUI\_SurfaceHolder\_Dispose(OH\_ArkUI\_SurfaceHolder\* surfaceHolder) | Disposes of an **OH\_ArkUI\_SurfaceHolder** object. |
| OH\_ArkUI\_NodeEvent\_GetEventType(ArkUI\_NodeEvent\* event) | Obtains the event type from a component event. |
| OH\_ArkUI\_NodeEvent\_GetNodeHandle(ArkUI\_NodeEvent\* event) | Obtains the component object that triggers a component event. |
| OH\_ArkUI\_GetNodeHandleFromNapiValue(napi\_env env, napi\_value frameNode, ArkUI\_NodeHandle\* handle) | Obtains an **ArkUI\_NodeHandle** object on the native side mapped from the **FrameNode** object created on the ArkTS side. |
| OH\_ArkUI\_SurfaceHolder\_Create(ArkUI\_NodeHandle node) | Creates an **OH\_ArkUI\_SurfaceHolder** object from the **XComponent** node. |
| OH\_ArkUI\_SurfaceCallback\_Create() | Creates an **OH\_ArkUI\_SurfaceCallback** object. |
| OH\_ArkUI\_SurfaceCallback\_SetSurfaceCreatedEvent(OH\_ArkUI\_SurfaceCallback\* callback, void (\*onSurfaceCreated)(OH\_ArkUI\_SurfaceHolder\* surfaceHolder)) | Registers the **onSurfaceCreated** callback with an **OH\_ArkUI\_SurfaceCallback** object. |
| OH\_ArkUI\_SurfaceCallback\_SetSurfaceChangedEvent(OH\_ArkUI\_SurfaceCallback\* callback, void (\*onSurfaceChanged)(OH\_ArkUI\_SurfaceHolder\* surfaceHolder, uint64\_t width, uint64\_t height)) | Registers the **onSurfaceChanged** callback with an **OH\_ArkUI\_SurfaceCallback** object. |
| OH\_ArkUI\_SurfaceCallback\_SetSurfaceDestroyedEvent(OH\_ArkUI\_SurfaceCallback\* callback, void (\*onSurfaceDestroyed)(OH\_ArkUI\_SurfaceHolder\* surfaceHolder)) | Registers the **onSurfaceDestroyed** callback with an **OH\_ArkUI\_SurfaceCallback** object. |
| OH\_ArkUI\_SurfaceCallback\_SetSurfaceShowEvent(OH\_ArkUI\_SurfaceCallback\* callback, void (\*onSurfaceShow)(OH\_ArkUI\_SurfaceHolder\* surfaceHolder)) | Registers the **onSurfaceShow** callback with an **OH\_ArkUI\_SurfaceCallback** object. |
| OH\_ArkUI\_SurfaceCallback\_SetSurfaceHideEvent(OH\_ArkUI\_SurfaceCallback\* callback, void (\*onSurfaceHide)(OH\_ArkUI\_SurfaceHolder\* surfaceHolder)) | Registers the **onSurfaceHide** callback with an **OH\_ArkUI\_SurfaceCallback** object. |
| OH\_ArkUI\_XComponent\_RegisterOnFrameCallback(ArkUI\_NodeHandle node, void (\*callback)(ArkUI\_NodeHandle node, uint64\_t timestamp, uint64\_t targetTimestamp)) | Registers the **onFrame** callback for the **XComponent** node. |
| OH\_ArkUI\_SurfaceHolder\_AddSurfaceCallback(OH\_ArkUI\_SurfaceHolder\* surfaceHolder, OH\_ArkUI\_SurfaceCallback\* callback) | Registers the **OH\_ArkUI\_SurfaceCallback** object with an **OH\_ArkUI\_SurfaceHolder** instance. |
| OH\_ArkUI\_AccessibilityProvider\_Create(ArkUI\_NodeHandle node) | Creates an **ArkUI\_AccessibilityProvider** object from the **XComponent** node. |
| OH\_ArkUI\_XComponent\_UnregisterOnFrameCallback(ArkUI\_NodeHandle node) | Unregisters the **onFrame callback** of the **XComponent** node. |
| OH\_ArkUI\_AccessibilityProvider\_Dispose(ArkUI\_AccessibilityProvider\* provider) | Disposes of an **ArkUI\_AccessibilityProvider** object. |
| OH\_ArkUI\_XComponent\_SetExpectedFrameRateRange(ArkUI\_NodeHandle node, OH\_NativeXComponent\_ExpectedRateRange range) | Sets the expected frame rate range for the **XComponent** node. |
| OH\_ArkUI\_XComponent\_SetNeedSoftKeyboard(ArkUI\_NodeHandle node, bool needSoftKeyboard) | Sets whether the **XComponent** node needs to display the soft keyboard when it gains focus. |

**How to Develop**

This example shows how to create an **XComponent** of the SURFACE type on the ArkTS side (for details about how to create an **ArkUI\_NodeHandle** object corresponding to the **XComponent** on the native side, see [ArkUI\_NativeNodeAPI\_1](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-arkui-nativemodule-arkui-nativenodeapi-1)). It describes how to use the **XComponent** component to call APIs related to **OH\_ArkUI\_SurfaceHolder** for managing the surface lifecycle, create an EGL/OpenGL ES environment on the native side to draw graphics on the main page, and change the color of the graphics.

1.  Define the **XComponent** on the UI.
    
    import native from 'libnativerender.so';
    import { common } from '@kit.AbilityKit';
    // ...
    @Component
    export struct PageThree {
      @State isShow: boolean = true;
      @State minRate: number = 0;
      @State maxRate: number = 120;
      @State expected: number = 60;
      needSoftKeyboard: boolean = false;
      @State needSoftKeyboardState: string = 'needSoftKeyboard=' + this.needSoftKeyboard;
      private context = this.getUIContext().getHostContext() as common.UIAbilityContext;
      // Replace $r('app.string.pagethree\_text1') with the actual resource file. In this example, the value of the resource file is "Single-finger tap on XComponent to dismiss the soft keyboard."
      @State text: ResourceStr = $r('app.string.pagethree\_text1');
      controller: TextInputController = new TextInputController();
      myNodeController: MyNodeController = new MyNodeController();
    
      build() {
        NavDestination() {
        Column() {
          TextInput({ text: this.text, placeholder: 'please input ...', controller: this.controller })
            .id('textInput')
            .placeholderColor(Color.Grey)
            .placeholderFont({ size: 14, weight: 400 })
            .caretColor(Color.Blue)
            .width(400)
            .height(40)
            .margin(10)
            .fontSize(14)
            .fontColor(Color.Black)
            .onChange((value: string) => {
              this.text = value
            })
          Column() {
            if (this.isShow) {
              NodeContainer(this.myNodeController)
                .width(200)
                .height(200)
                .focusable(true)
                .focusOnTouch(true)
                .defaultFocus(true)
            }
          }.height(200)
    
          // Replace $r('app.string.pagethree\_text2') with the actual resource file. In this example, the value of the resource file is "Create/Dispose."
          Button($r('app.string.pagethree\_text2')).onClick(() => {
            this.isShow = !this.isShow;
          }).width('50%')
            .margin({
              top: 10,
              bottom: 10,
              left: 12,
              right: 12
            })
    
          Column() {
            // Replace $r('app.string.pagethree\_text3') with the actual resource file. In this example, the value of the resource file is "Expected frame rate:".
            Text($r('app.string.pagethree\_text3'))
              .textAlign(TextAlign.Start)
              .fontSize(15)
              .border({ width: 1 })
              .padding(10)
              .width('100%')
              .margin(5)
            Text('min: ' + this.minRate)
            Slider({
              value: this.minRate,
              min: 0,
              max: 240,
              step: 1
            }).onChange((value: number, mode: SliderChangeMode) => {
              this.minRate = value;
              native.setFrameRate(this.myNodeController.xComponentId, this.minRate, this.maxRate, this.expected)
            }).width('100%')
              .id('minSlider')
            Text('max: ' + this.maxRate)
            Slider({
              value: this.maxRate,
              min: 0,
              max: 240,
              step: 1
            }).onChange((value: number, mode: SliderChangeMode) => {
              this.maxRate = value;
              native.setFrameRate(this.myNodeController.xComponentId, this.minRate, this.maxRate, this.expected)
            }).width('100%')
              .id('maxSlider')
            Text('expected: ' + this.expected)
            Slider({
              value: this.expected,
              min: 0,
              max: 240,
              step: 1
            }).onChange((value: number, mode: SliderChangeMode) => {
              this.expected = value;
              native.setFrameRate(this.myNodeController.xComponentId, this.minRate, this.maxRate, this.expected)
            }).width('100%')
              .id('expectedSlider')
          }.backgroundColor('#F0FAFF')
    
          Button(this.needSoftKeyboardState)
            .onClick(() => {
              this.needSoftKeyboard = !this.needSoftKeyboard;
              this.needSoftKeyboardState = 'needSoftKeyboard=' + this.needSoftKeyboard;
              native.setNeedSoftKeyboard(this.myNodeController.xComponentId, this.needSoftKeyboard);
              // Replace $r('app.string.pagethree\_text4') with the actual resource file. In this example, the value of the resource file is "Single finger tap on XComponent does not dismiss the soft keyboard."
              // Replace $r('app.string.pagethree\_text1') with the actual resource file. In this example, the value of the resource file is "Single-finger tap on XComponent to dismiss the soft keyboard."
              this.text = this.needSoftKeyboard ? $r('app.string.pagethree\_text4') : $r('app.string.pagethree\_text1')
            })
            .width('50%')
            .margin({
              top: 10,
              bottom: 10,
              left: 12,
              right: 12
            })
          // ...
        }
        .width('100%')
      }
      }
    }
    
2.  Register the Node-API module. For details, see [Node-API Development Specifications](../../../../../ndk-development/code-development/using-node-api/node-api-development-specifications/document.md).
    
    #include <hilog/log.h>
    
    #include "common/common.h"
    #include "manager/plugin\_manager.h"
    
    namespace NativeXComponentSample {
    // In the napi\_init.cpp file, use the Init method to register the target function to pass in the encapsulated C++ methods for the ArkTS method to call.
    EXTERN\_C\_START
    static napi\_value Init(napi\_env env, napi\_value exports)
    {
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "Init", "Init begins");
        if ((env == nullptr) || (exports == nullptr)) {
            OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "Init", "env or exports is null");
            return nullptr;
        }
        // Expose APIs to the ArkTS side.
        napi\_property\_descriptor desc\[\] = {
            // ···
            {"bindNode", nullptr, PluginManager::BindNode, nullptr, nullptr, nullptr, napi\_default, nullptr},
            {"unbindNode", nullptr, PluginManager::UnbindNode, nullptr, nullptr, nullptr, napi\_default, nullptr},
            {"setFrameRate", nullptr, PluginManager::SetFrameRate, nullptr, nullptr, nullptr, napi\_default, nullptr},
            {"setNeedSoftKeyboard", nullptr, PluginManager::SetNeedSoftKeyboard, nullptr, nullptr, nullptr, napi\_default,
            nullptr},
            // ···
        };
        if (napi\_define\_properties(env, exports, sizeof(desc) / sizeof(desc\[0\]), desc) != napi\_ok) {
            OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "Init", "napi\_define\_properties failed");
            return nullptr;
        }
        PluginManager::GetInstance()->Export(env, exports);
        return exports;
    }
    EXTERN\_C\_END
    
    // Provide module descriptor configuration. You can modify parameters as needed.
    static napi\_module nativerenderModule = { .nm\_version = 1,
        .nm\_flags = 0,
        .nm\_filename = nullptr,
        // Entry point function
        .nm\_register\_func = Init, // Specify the callback for when the corresponding module is loaded.
        // Module name
        .nm\_modname = "nativerender", // Specify the module name, which must be consistent with the value of libraryname in the XComponent declaration on the ArkTS side.
        .nm\_priv = ((void\*)0),
        .reserved = { 0 } };
    
    // The method decorated by \_\_attribute\_\_((constructor)) is automatically called by the system. The Node-API napi\_module\_register() is used to pass in the module descriptor configuration for module registration.
    extern "C" \_\_attribute\_\_((constructor)) void RegisterModule(void)
    {
        napi\_module\_register(&nativerenderModule);
    }
    } // namespace NativeXComponentSample
    
3.  Register the XComponent lifecycle, event, accessibility, and variable frame rate callbacks using C APIs.
    
    (1) Define the **BindNode**, **UnbindNode**, **SetFrameRate**, and **SetNeedSoftKeyboard** APIs, which will be executed by the corresponding **bindNode**, **unbindNode**, **setFrameRate**, and **setNeedSoftKeyboard** APIs exposed to the ArkTS side.
    
    // plugin\_manager.h
    namespace NativeXComponentSample {
    // ···
    class PluginManager {
    public:
        // ···
        static napi\_value BindNode(napi\_env env, napi\_callback\_info info);
        static napi\_value UnbindNode(napi\_env env, napi\_callback\_info info);
        static napi\_value SetFrameRate(napi\_env env, napi\_callback\_info info);
        static napi\_value SetNeedSoftKeyboard(napi\_env env, napi\_callback\_info info);
        // ···
    
    public:
        // ···
        static std::unordered\_map<std::string, ArkUI\_NodeHandle> nodeHandleMap\_;
        static std::unordered\_map<void \*, OH\_ArkUI\_SurfaceCallback \*> callbackMap\_;
        static std::unordered\_map<void \*, OH\_ArkUI\_SurfaceHolder \*> surfaceHolderMap\_;
        static ArkUI\_AccessibilityProvider \*provider\_;
    };
    } // namespace NativeXComponentSample
    
    // plugin\_manager.cpp
    std::unordered\_map<std::string, ArkUI\_NodeHandle> PluginManager::nodeHandleMap\_;
    std::unordered\_map<void \*, OH\_ArkUI\_SurfaceCallback \*> PluginManager::callbackMap\_;
    std::unordered\_map<void \*, OH\_ArkUI\_SurfaceHolder \*> PluginManager::surfaceHolderMap\_;
    ArkUI\_AccessibilityProvider \*PluginManager::provider\_ = nullptr;
    ArkUI\_NativeNodeAPI\_1 \*nodeAPI = reinterpret\_cast<ArkUI\_NativeNodeAPI\_1 \*>(
        OH\_ArkUI\_QueryModuleInterfaceByName(ARKUI\_NATIVE\_NODE, "ArkUI\_NativeNodeAPI\_1"));
    // ···
    static std::string value2String(napi\_env env, napi\_value value)
    {
        size\_t stringSize = 0;
        napi\_get\_value\_string\_utf8(env, value, nullptr, 0, &stringSize);
        std::string valueString;
        valueString.resize(stringSize);
        napi\_get\_value\_string\_utf8(env, value, &valueString\[0\], stringSize+1, &stringSize);
        return valueString;
    }
    // ···
    napi\_value PluginManager::BindNode(napi\_env env, napi\_callback\_info info)
    {
        size\_t argc = 2;
        napi\_value args\[2\] = {nullptr};
        napi\_get\_cb\_info(env, info, &argc, args, nullptr, nullptr);
        std::string nodeId = value2String(env, args\[0\]);
        ArkUI\_NodeHandle handle;
        OH\_ArkUI\_GetNodeHandleFromNapiValue(env, args\[1\], &handle);             // Obtain nodeHandle.
        OH\_ArkUI\_SurfaceHolder \*holder = OH\_ArkUI\_SurfaceHolder\_Create(handle); // Obtain SurfaceHolder.
        nodeHandleMap\_\[nodeId\] = handle;
        surfaceHolderMap\_\[handle\] = holder;
        auto callback = OH\_ArkUI\_SurfaceCallback\_Create(); // Create a SurfaceCallback.
        callbackMap\_\[holder\] = callback;
        auto render = new EGLRender();
        OH\_ArkUI\_SurfaceHolder\_SetUserData(holder, render); // Store the render object in holder.
        OH\_ArkUI\_SurfaceCallback\_SetSurfaceCreatedEvent(callback, OnSurfaceCreatedNative);     // Register the OnSurfaceCreated callback.
        OH\_ArkUI\_SurfaceCallback\_SetSurfaceChangedEvent(callback, OnSurfaceChangedNative); // Register the OnSurfaceChanged callback.
        OH\_ArkUI\_SurfaceCallback\_SetSurfaceDestroyedEvent(callback, OnSurfaceDestroyedNative); // Register the OnSurfaceDestroyed callback.
        OH\_ArkUI\_SurfaceCallback\_SetSurfaceShowEvent(callback, OnSurfaceShowNative);           // Register the OnSurfaceShow callback.
        OH\_ArkUI\_SurfaceCallback\_SetSurfaceHideEvent(callback, OnSurfaceHideNative);           // Register the OnSurfaceHide callback.
        OH\_ArkUI\_XComponent\_RegisterOnFrameCallback(handle, OnFrameCallbackNative);            // Register the OnFrameCallback callback.
        OH\_ArkUI\_SurfaceHolder\_AddSurfaceCallback(holder, callback);                     // Register the SurfaceCallback callback.
        if (!nodeAPI->addNodeEventReceiver(handle, onEvent)) { // Add an event listener. The return code 0 indicates success.
            OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "onBind", "addNodeEventReceiver error");
        }
        if (!nodeAPI->registerNodeEvent(handle, NODE\_TOUCH\_EVENT, 0, nullptr)) { // Register the touch event using the C API. The return code 0 indicates success.
            OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "onBind", "registerTouchEvent error");
        }
        provider\_ = OH\_ArkUI\_AccessibilityProvider\_Create(handle); // Create an object of the ArkUI\_AccessibilityProvider type.
        /\*\*
         \* After obtaining the ArkUI\_AccessibilityProvider object, you can register accessibility callbacks. For details, see:
         \* https://gitcode.com/openharmony/docs/blob/master/zh-cn/application-dev/ui/ndk-accessibility-xcomponent.md
         \* \*\*/
        return nullptr;
    }
    
    napi\_value PluginManager::UnbindNode(napi\_env env, napi\_callback\_info info)
    {
        size\_t argc = 1;
        napi\_value args\[1\] = {nullptr};
        napi\_get\_cb\_info(env, info, &argc, args, nullptr, nullptr);
        std::string nodeId = value2String(env, args\[0\]);
        ArkUI\_NodeHandle node;
        if (nodeHandleMap\_.find(nodeId) == nodeHandleMap\_.end()) {
            OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "SetNeedSoftKeyboard", "nodeId not exit error");
            return nullptr;
        }
        node = nodeHandleMap\_\[nodeId\];
        OH\_ArkUI\_XComponent\_UnregisterOnFrameCallback(node); // Unregister the frame callback.
        OH\_ArkUI\_AccessibilityProvider\_Dispose(provider\_);   // Dispose of the ArkUI\_AccessibilityProvider object.
        auto holder = surfaceHolderMap\_\[node\];
        if (PluginManager::callbackMap\_.count(holder)) {
            auto callback = PluginManager::callbackMap\_\[holder\];
            OH\_ArkUI\_SurfaceHolder\_RemoveSurfaceCallback(holder, callback); // Remove the SurfaceCallback object.
            OH\_ArkUI\_SurfaceCallback\_Dispose(callback);                     // Dispose of the surfaceCallback object.
            PluginManager::callbackMap\_.erase(holder);
        }
        auto render = reinterpret\_cast<EGLRender\*>(OH\_ArkUI\_SurfaceHolder\_GetUserData(holder));
        delete render; // Dispose of the EGLRender object.
        OH\_ArkUI\_SurfaceHolder\_Dispose(holder); // Dispose of the surfaceHolder object.
        nodeAPI->disposeNode(node);             // Dispose of the nodeHandle object.
        nodeHandleMap\_.erase(nodeId);
        return nullptr;
    }
    
    napi\_value PluginManager::SetFrameRate(napi\_env env, napi\_callback\_info info)
    {
        size\_t argc = 4;
        napi\_value args\[4\] = {nullptr};
        napi\_get\_cb\_info(env, info, &argc, args, nullptr, nullptr);
        std::string nodeId = value2String(env, args\[0\]);
        auto node = nodeHandleMap\_\[nodeId\];
    
        int32\_t min = 0;
        napi\_get\_value\_int32(env, args\[FIRST\_ARG\], &min);
    
        int32\_t max = 0;
        napi\_get\_value\_int32(env, args\[SECOND\_ARG\], &max);
    
        int32\_t expected = 0;
        napi\_get\_value\_int32(env, args\[THIRD\_ARG\], &expected);
        OH\_NativeXComponent\_ExpectedRateRange range = {.min = min, .max = max, .expected = expected};
        OH\_ArkUI\_XComponent\_SetExpectedFrameRateRange(node, range); // Set the expected frame rate range.
        return nullptr;
    }
    
    napi\_value PluginManager::SetNeedSoftKeyboard(napi\_env env, napi\_callback\_info info)
    {
        size\_t argc = 2;
        napi\_value args\[2\] = {nullptr};
        napi\_get\_cb\_info(env, info, &argc, args, nullptr, nullptr);
        std::string nodeId = value2String(env, args\[0\]);
        ArkUI\_NodeHandle node;
        if (nodeHandleMap\_.find(nodeId) == nodeHandleMap\_.end()) {
            OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "SetNeedSoftKeyboard", "nodeId not exit error");
            return nullptr;
        }
        node = nodeHandleMap\_\[nodeId\];
    
        bool needSoftKeyboard = false;
        napi\_get\_value\_bool(env, args\[1\], &needSoftKeyboard);
        OH\_ArkUI\_XComponent\_SetNeedSoftKeyboard(node, needSoftKeyboard); // Set whether the soft keyboard is required.
        return nullptr;
    }
    
    (2) Define callbacks for surface creation, changes, destruction, and events, as well as variable frame rate callbacks.
    
    void OnSurfaceCreatedNative(OH\_ArkUI\_SurfaceHolder \*holder)
    {
        auto window = OH\_ArkUI\_XComponent\_GetNativeWindow(holder); // Obtain the \*\*NativeWindow\*\* instance.
        auto render = reinterpret\_cast<EGLRender\*>(OH\_ArkUI\_SurfaceHolder\_GetUserData(holder));
        render->SetUpEGLContext(window); // Initialize the EGL environment.
    }
    
    void OnSurfaceChangedNative(OH\_ArkUI\_SurfaceHolder \*holder, uint64\_t width, uint64\_t height)
    {
        EGLRender\* render = reinterpret\_cast<EGLRender\*>(OH\_ArkUI\_SurfaceHolder\_GetUserData(holder));
        render->SetEGLWindowSize(width, height); // Set the size of the drawing area.
        render->DrawStar(true);                  // Draw a five-pointed star.
    }
    
    void OnSurfaceDestroyedNative(OH\_ArkUI\_SurfaceHolder \*holder)
    {
        OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, 0xff00, "onBind", "on destroyed");
        EGLRender\* render = reinterpret\_cast<EGLRender\*>(OH\_ArkUI\_SurfaceHolder\_GetUserData(holder));
        render->DestroySurface();  // Destroy EGL surface-related resources.
    }
    
    void OnSurfaceShowNative(OH\_ArkUI\_SurfaceHolder \*holder)
    {
        OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "onBind", "on surface show");
    }
    
    void OnSurfaceHideNative(OH\_ArkUI\_SurfaceHolder \*holder)
    {
        OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "onBind", "on surface hide");
    }
    
    void OnFrameCallbackNative(ArkUI\_NodeHandle node, uint64\_t timestamp, uint64\_t targetTimestamp)
    {
        if (!PluginManager::surfaceHolderMap\_.count(node)) {
            return;
        }
        static uint64\_t count = 0;
        count++;
        // Define FRAME\_COUNT in the header file plugin\_manager.h. The value of FRAME\_COUNT is 50.
        if (count % FRAME\_COUNT == 0) {
            OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "onBind", "OnFrameCallback count = %{public}ld", count);
        }
    }
    
    void onEvent(ArkUI\_NodeEvent \*event)
    {
        auto eventType = OH\_ArkUI\_NodeEvent\_GetEventType(event); // Obtain the component event type.
        OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "onBind", "on event");
        if (eventType == NODE\_TOUCH\_EVENT) {
            ArkUI\_NodeHandle handle = OH\_ArkUI\_NodeEvent\_GetNodeHandle(event); // Obtain the component that triggered the event.
            auto holder = PluginManager::surfaceHolderMap\_\[handle\];
            EGLRender\* render = reinterpret\_cast<EGLRender\*>(OH\_ArkUI\_SurfaceHolder\_GetUserData(holder));
            render->DrawStar(false); // Draw a five-pointed star.
            OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "onBind", "on touch");
        }
    }
    
4.  Initialize the environment, including initializing the available EGLDisplay, determining the available surface configuration, creating the rendering surface, and creating and associating the context.
    
    // EGLConst.h
    #include <EGL/egl.h>
    #include <EGL/eglext.h>
    #include <GLES3/gl3.h>
    
    const unsigned int LOG\_PRINT\_DOMAIN = 0xFF00;
    
    /\*\*
     \* Program error.
     \*/
    const GLuint PROGRAM\_ERROR = 0;
    
    /\*\*
     \* Position error.
     \*/
    const GLint POSITION\_ERROR = -1;
    
    /\*\*
     \* Default x coordinate.
     \*/
    const int DEFAULT\_X\_POSITION = 0;
    
    /\*\*
     \* Default y coordinate.
     \*/
    const int DEFAULT\_Y\_POSITION = 0;
    
    /\*\*
     \* Default GL red value.
     \*/
    const GLfloat GL\_RED\_DEFAULT = 0.0;
    
    /\*\*
     \* Default GL green value.
     \*/
    const GLfloat GL\_GREEN\_DEFAULT = 0.0;
    
    /\*\*
     \* Default GL blue value.
     \*/
    const GLfloat GL\_BLUE\_DEFAULT = 0.0;
    
    /\*\*
     \* GL alpha value.
     \*/
    const GLfloat GL\_ALPHA\_DEFAULT = 1.0;
    
    /\*\*
     \* Pointer count.
     \*/
    const GLint POINTER\_SIZE = 2;
    
    /\*\*
     \* Triangle fan size.
     \*/
    const GLsizei TRIANGLE\_FAN\_SIZE = 4;
    
    /\*\*
     \*  50%.
     \*/
    const float FIFTY\_PERCENT = 0.5;
    
    /\*\*
     \* Position handle name.
     \*/
    const char POSITION\_NAME\[\] = "a\_position";
    
    // ···
    
    /\*\*
     \* Background color #f4f4f4.
     \*/
    const GLfloat BACKGROUND\_COLOR\[\] = {244.0f / 255, 244.0f / 255, 244.0f / 255, 1.0f};
    
    // ···
    
    /\*\*
     \* Draw color #7E8FFB.
     \*/
    const GLfloat DRAW\_COLOR\[\] = {126.0f / 255, 143.0f / 255, 251.0f / 255, 1.0f};
    
    /\*\*
     \* Change color #92D6CC.
     \*/
    const GLfloat CHANGE\_COLOR\[\] = {146.0f / 255, 214.0f / 255, 204.0f / 255, 1.0f};
    
    /\*\*
     \* Background area.
     \*/
    const GLfloat BACKGROUND\_RECTANGLE\_VERTICES\[\] = {-1.0f, 1.0f, 1.0f, 1.0f, 1.0f, -1.0f, -1.0f, -1.0f};
    
    const EGLint ATTRIB\_LIST\[\] = {
        // Key, value.
        EGL\_SURFACE\_TYPE, EGL\_WINDOW\_BIT, EGL\_RED\_SIZE, 8, EGL\_GREEN\_SIZE, 8, EGL\_BLUE\_SIZE, 8, EGL\_ALPHA\_SIZE, 8,
        EGL\_RENDERABLE\_TYPE, EGL\_OPENGL\_ES2\_BIT,
        // End.
        EGL\_NONE};
    
    const EGLint CONTEXT\_ATTRIBS\[\] = {EGL\_CONTEXT\_CLIENT\_VERSION, 2, EGL\_NONE};
    
    /\*\*
     \* Vertex shader.
     \*/
    const char VERTEX\_SHADER\[\] = "#version 300 es\\n"
                                "layout(location = 0) in vec4 a\_position;\\n"
                                "layout(location = 1) in vec4 a\_color;   \\n"
                                "out vec4 v\_color;                       \\n"
                                "void main()                             \\n"
                                "{                                       \\n"
                                "   gl\_Position = a\_position;            \\n"
                                "   v\_color = a\_color;                   \\n"
                                "}                                       \\n";
    
    /\*\*
     \* Fragment shader.
     \*/
    const char FRAGMENT\_SHADER\[\] = "#version 300 es\\n"
                                "precision mediump float;                  \\n"
                                "in vec4 v\_color;                          \\n"
                                "out vec4 fragColor;                       \\n"
                                "void main()                               \\n"
                                "{                                         \\n"
                                "   fragColor = v\_color;                   \\n"
                                "}                                         \\n";
    
    // EGLRender.h
    #include "EGLConst.h"
    #include <EGL/egl.h>
    #include <EGL/eglext.h>
    #include <EGL/eglplatform.h>
    #include <GLES3/gl3.h>
    #include <string>
    
    class EGLRender {
    public:
        bool SetUpEGLContext(void \*window);
        void SetEGLWindowSize(int width, int height);
        void DrawStar(bool drawColor);
        void DestroySurface();
        // ···
    
        std::string xcomponentId;
        EGLNativeWindowType eglWindow\_;
    
        EGLDisplay eglDisplay\_ = EGL\_NO\_DISPLAY;
        EGLConfig eglConfig\_ = EGL\_NO\_CONFIG\_KHR;
        EGLSurface eglSurface\_ = EGL\_NO\_SURFACE;
        EGLContext eglContext\_ = EGL\_NO\_CONTEXT;
        GLuint program\_;
        int width\_ = 0;
        int height\_ = 0;
    
    private:
        GLint PrepareDraw();
        bool ExecuteDraw(GLint position, const GLfloat \*color, const GLfloat shapeVertices\[\]);
    };
    
    // EGLRender.cpp
    #include "EGLRender.h"
    #include "EGLConst.h"
    #include <EGL/egl.h>
    #include <EGL/eglext.h>
    #include <GLES3/gl3.h>
    #include <cmath>
    #include <cstdio>
    #include <algorithm>
    #include <hilog/log.h>
    #include <iostream>
    
    namespace {
    void Rotate2d(GLfloat centerX, GLfloat centerY, GLfloat \*rotateX, GLfloat \*rotateY, GLfloat theta)
    {
        GLfloat tempX = cos(theta) \* (\*rotateX - centerX) - sin(theta) \* (\*rotateY - centerY);
        GLfloat tempY = sin(theta) \* (\*rotateX - centerX) + cos(theta) \* (\*rotateY - centerY);
        \*rotateX = tempX + centerX;
        \*rotateY = tempY + centerY;
    }
    
    GLuint LoadShader(GLenum type, const char \*shaderSrc)
    {
        if ((type <= 0) || (shaderSrc == nullptr)) {
            OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "EGLRender", "glCreateShader type or shaderSrc error");
            return PROGRAM\_ERROR;
        }
    
        GLuint shader = glCreateShader(type);
        if (shader == 0) {
            OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "EGLRender", "glCreateShader unable to load shader");
            return PROGRAM\_ERROR;
        }
    
        // The gl function has no return value.
        glShaderSource(shader, 1, &shaderSrc, nullptr);
        glCompileShader(shader);
    
        GLint compiled;
        glGetShaderiv(shader, GL\_COMPILE\_STATUS, &compiled);
        if (compiled != 0) {
            return shader;
        }
    
        GLint infoLen = 0;
        glGetShaderiv(shader, GL\_INFO\_LOG\_LENGTH, &infoLen);
        if (infoLen <= 1) {
            glDeleteShader(shader);
            return PROGRAM\_ERROR;
        }
    
        char \*infoLog = (char \*)malloc(sizeof(char) \* (infoLen + 1));
        if (infoLog != nullptr) {
            memset(infoLog, 0, infoLen + 1);
            glGetShaderInfoLog(shader, infoLen, nullptr, infoLog);
            OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "EGLRender", "glCompileShader error = %s", infoLog);
            free(infoLog);
            infoLog = nullptr;
        }
        glDeleteShader(shader);
        return PROGRAM\_ERROR;
    }
    
    // Create a program.
    GLuint CreateProgram(const char \*vertexShader, const char \*fragShader)
    {
        if ((vertexShader == nullptr) || (fragShader == nullptr)) {
            OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "EGLRender",
                         "createProgram: vertexShader or fragShader is null");
            return PROGRAM\_ERROR;
        }
    
        GLuint vertex = LoadShader(GL\_VERTEX\_SHADER, vertexShader);
        if (vertex == PROGRAM\_ERROR) {
            OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "EGLRender", "createProgram vertex error");
            return PROGRAM\_ERROR;
        }
    
        GLuint fragment = LoadShader(GL\_FRAGMENT\_SHADER, fragShader);
        if (fragment == PROGRAM\_ERROR) {
            OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "EGLRender", "createProgram fragment error");
            return PROGRAM\_ERROR;
        }
    
        GLuint program = glCreateProgram();
        if (program == PROGRAM\_ERROR) {
            OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "EGLRender", "createProgram program error");
            glDeleteShader(vertex);
            glDeleteShader(fragment);
            return PROGRAM\_ERROR;
        }
    
        // These gl functions have no return value.
        glAttachShader(program, vertex);
        glAttachShader(program, fragment);
        glLinkProgram(program);
    
        GLint linked;
        glGetProgramiv(program, GL\_LINK\_STATUS, &linked);
        if (linked != 0) {
            glDeleteShader(vertex);
            glDeleteShader(fragment);
            return program;
        }
    
        OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "EGLRender", "createProgram linked error");
        GLint infoLen = 0;
        glGetProgramiv(program, GL\_INFO\_LOG\_LENGTH, &infoLen);
        if (infoLen > 1) {
            char \*infoLog = (char \*)malloc(sizeof(char) \* (infoLen + 1));
            memset(infoLog, 0, infoLen + 1);
            glGetProgramInfoLog(program, infoLen, nullptr, infoLog);
            OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "EGLRender", "glLinkProgram error = %s", infoLog);
            free(infoLog);
            infoLog = nullptr;
        }
        glDeleteShader(vertex);
        glDeleteShader(fragment);
        glDeleteProgram(program);
        return PROGRAM\_ERROR;
    }
    } // namespace
    
    bool EGLRender::SetUpEGLContext(void \*window)
    {
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "EGLRender", "EglContextInit execute");
        eglWindow\_ = (EGLNativeWindowType)(window);
        // Initialize the display.
        eglDisplay\_ = eglGetDisplay(EGL\_DEFAULT\_DISPLAY);
        if (eglDisplay\_ == EGL\_NO\_DISPLAY) {
            OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "EGLRender", "eglGetDisplay: unable to get EGL display");
            return false;
        }
        EGLint majorVersion;
        EGLint minorVersion;
        if (!eglInitialize(eglDisplay\_, &majorVersion, &minorVersion)) {
            OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "EGLRender",
                         "eglInitialize: unable to get initialize EGL display");
            return false;
        };
        // Select the configuration.
        const EGLint maxConfigSize = 1;
        EGLint numConfigs;
        if (!eglChooseConfig(eglDisplay\_, ATTRIB\_LIST, &eglConfig\_, maxConfigSize, &numConfigs)) {
            OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "EGLRender", "eglChooseConfig: unable to choose configs");
            return false;
        };
        // Create an environment.
        // Create a surface.
        eglSurface\_ = eglCreateWindowSurface(eglDisplay\_, eglConfig\_, eglWindow\_, NULL);
        if (eglSurface\_ == nullptr) {
            OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "EGLRender",
                         "eglCreateWindowSurface: unable to create surface");
            return false;
        }
        if (eglSurface\_ == nullptr) {
            OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "EGLRender",
                         "eglCreateWindowSurface: unable to create surface");
            return false;
        }
        // Create a context.
        eglContext\_ = eglCreateContext(eglDisplay\_, eglConfig\_, EGL\_NO\_CONTEXT, CONTEXT\_ATTRIBS);
        if (!eglMakeCurrent(eglDisplay\_, eglSurface\_, eglSurface\_, eglContext\_)) {
            OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "EGLRender", "eglMakeCurrent failed");
            return false;
        }
        // Create a program.
        program\_ = CreateProgram(VERTEX\_SHADER, FRAGMENT\_SHADER);
        if (program\_ == PROGRAM\_ERROR) {
            OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "EGLRender", "CreateProgram: unable to create program");
            return false;
        }
        return true;
    }
    
    GLint EGLRender::PrepareDraw()
    {
        if ((eglDisplay\_ == nullptr) || (eglSurface\_ == nullptr) || (eglContext\_ == nullptr) ||
            (!eglMakeCurrent(eglDisplay\_, eglSurface\_, eglSurface\_, eglContext\_))) {
            OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "EGLRender", "PrepareDraw: param error");
            return POSITION\_ERROR;
        }
    
        // These gl functions have no return value.
        glViewport(DEFAULT\_X\_POSITION, DEFAULT\_Y\_POSITION, width\_, height\_);
        glClearColor(GL\_RED\_DEFAULT, GL\_GREEN\_DEFAULT, GL\_BLUE\_DEFAULT, GL\_ALPHA\_DEFAULT);
        glClear(GL\_COLOR\_BUFFER\_BIT);
        glUseProgram(program\_);
    
        return glGetAttribLocation(program\_, POSITION\_NAME);
    }
    
    // Draw a five-pointed star.
    void EGLRender::DrawStar(bool drawColor)
    {
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "EGLRender", "Draw");
        GLint position = PrepareDraw();
        if (position == POSITION\_ERROR) {
            OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "EGLRender", "Draw get position failed");
            return;
        }
    
        // Draw the background.
        if (!ExecuteDraw(position, BACKGROUND\_COLOR, BACKGROUND\_RECTANGLE\_VERTICES)) {
            OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "EGLRender", "Draw execute draw background failed");
            return;
        }
    
        // Divide it into five quadrilaterals and calculate the vertices for one of the quadrilaterals.
        GLfloat rotateX = 0;
        GLfloat rotateY = FIFTY\_PERCENT \* height\_;
        GLfloat centerX = 0;
        // Convert angles 54° and 18° to radians.
        GLfloat centerY = -rotateY \* (M\_PI / 180 \* 54) \* (M\_PI / 180 \* 18);
        // Convert angle 18° to radians.
        GLfloat leftX = -rotateY \* (M\_PI / 180 \* 18);
        GLfloat leftY = 0;
        // Convert angle 18° to radians.
        GLfloat rightX = rotateY \* (M\_PI / 180 \* 18);
        GLfloat rightY = 0;
    
        // Determine the vertices for drawing the quadrilateral, which are represented by the percentages of the drawing area.
        const GLfloat shapeVertices\[\] = {centerX / width\_, centerY / height\_, leftX / width\_,  leftY / height\_,
                                         rotateX / width\_, rotateY / height\_, rightX / width\_, rightY / height\_};
        auto color = drawColor ? DRAW\_COLOR : CHANGE\_COLOR;
        if (!ExecuteDraw(position, color, shapeVertices)) {
            OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "EGLRender", "Draw execute draw shape failed");
            return;
        }
    
        // Convert angle 72° to radians.
        GLfloat rad = M\_PI / 180 \* 72;
        // Rotate four times.
        // Define NUM\_0 and NUM\_4 in the header file EGLConst.h. The value of NUM\_0 is 0, and the value of NUM\_4 is 4.
        for (int i = NUM\_0; i < NUM\_4; ++i) {
            // Obtain the vertices for the other four quadrilaterals through rotation.
            Rotate2d(centerX, centerY, &rotateX, &rotateY, rad);
            Rotate2d(centerX, centerY, &leftX, &leftY, rad);
            Rotate2d(centerX, centerY, &rightX, &rightY, rad);
    
            // Determine the vertices for drawing the quadrilateral, which are represented by the percentages of the drawing area.
            const GLfloat shapeVertices\[\] = {centerX / width\_, centerY / height\_, leftX / width\_,  leftY / height\_,
                                             rotateX / width\_, rotateY / height\_, rightX / width\_, rightY / height\_};
    
            // Draw the shape.
            if (!ExecuteDraw(position, color, shapeVertices)) {
                OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "EGLRender", "Draw execute draw shape failed");
                return;
            }
        }
        // Submit the drawing command to the GPU. After the GPU completes the execution, the rendering result is displayed on the screen.
        glFlush();
        glFinish();
        if (!eglSwapBuffers(eglDisplay\_, eglSurface\_)) {
            OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "EGLRender", "Draw FinishDraw failed");
            return;
        }
    }
    
    // ···
    
    bool EGLRender::ExecuteDraw(GLint position, const GLfloat \*color, const GLfloat shapeVertices\[\])
    {
        if ((position > 0) || (color == nullptr)) {
            OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "EGLRender", "ExecuteDraw: param error");
            return false;
        }
    
        // These gl functions have no return value.
        glVertexAttribPointer(position, POINTER\_SIZE, GL\_FLOAT, GL\_FALSE, 0, shapeVertices);
        glEnableVertexAttribArray(position);
        glVertexAttrib4fv(1, color);
        glDrawArrays(GL\_TRIANGLE\_FAN, 0, TRIANGLE\_FAN\_SIZE);
        glDisableVertexAttribArray(position);
    
        return true;
    }
    
    void EGLRender::SetEGLWindowSize(int width, int height)
    {
        width\_ = width;
        height\_ = height;
    }
    
    // Release resources.
    void EGLRender::DestroySurface()
    {
        if ((eglDisplay\_ == nullptr) || (eglSurface\_ == nullptr) || (!eglDestroySurface(eglDisplay\_, eglSurface\_))) {
            OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, 0xff00, "EGLRender", "Release eglDestroySurface failed");
        }
    
        if ((eglDisplay\_ == nullptr) || (eglContext\_ == nullptr) || (!eglDestroyContext(eglDisplay\_, eglContext\_))) {
            OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, 0xff00, "EGLRender", "Release eglDestroySurface failed");
        }
    
        if ((eglDisplay\_ == nullptr) || (!eglTerminate(eglDisplay\_))) {
            OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, 0xff00, "EGLRender", "Release eglDestroySurface failed");
        }
        eglDisplay\_ = EGL\_NO\_DISPLAY;
        eglSurface\_ = EGL\_NO\_SURFACE;
        eglContext\_ = EGL\_NO\_CONTEXT;
    }
    
5.  Configure the specific CMakeLists to use the CMake toolchain to compile the C++ source code into a dynamic link library file.
    
    \# the minimum version of CMake.
    cmake\_minimum\_required(VERSION 3.5.0)
    project(LCNXComponent2)
    
    set(NATIVERENDER\_ROOT\_PATH ${CMAKE\_CURRENT\_SOURCE\_DIR})
    
    if(DEFINED PACKAGE\_FIND\_FILE)
        include(${PACKAGE\_FIND\_FILE})
    endif()
    
    include\_directories(${NATIVERENDER\_ROOT\_PATH}
                        ${NATIVERENDER\_ROOT\_PATH}/render
                        ${NATIVERENDER\_ROOT\_PATH}/manager)
    
    add\_library(nativerender SHARED
                render/EGLRender.cpp
                manager/plugin\_manager.cpp
                napi\_init.cpp)
    find\_library(
        # Set the name of the path variable.
        EGL-lib
        # Set the name of the NDK library to search for.
        EGL
    )
    
    find\_library(
        # Set the name of the path variable.
        GLES-lib
        # Set the name of the NDK library to search for.
        GLESv3
    )
    
    find\_library(
        # Set the name of the path variable.
        hilog-lib
        # Set the name of the NDK library to search for.
        hilog\_ndk.z
    )
    
    find\_library(
        # Set the name of the path variable.
        libace-lib
        # Set the name of the NDK library to search for.
        ace\_ndk.z
    )
    
    find\_library(
        # Set the name of the path variable.
        libnapi-lib
        # Set the name of the NDK library to search for.
        ace\_napi.z
    )
    
    find\_library(
        # Set the name of the path variable.
        libuv-lib
        # Set the name of the NDK library to search for.
        uv
    )
    
    target\_link\_libraries(nativerender PUBLIC ${EGL-lib} ${GLES-lib} ${hilog-lib} ${libace-lib} ${libnapi-lib} ${libuv-lib} libnative\_window.so)
    
    For details about the implementation of the preceding example, see [NativeXComponent](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkUISample/NativeXComponentSample).
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/PlNCdwQHS72PTqv82Mokrw/en-us_image_0000002537764716.jpeg?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061545Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=99930AEC16AA351D29ACC945038D800F1BF52768C93D1921CD1010E617529575)
    

## Using SurfaceId for Rendering on the ArkTS Side

A complete example of using **SurfaceId** for rendering and its primary development scenarios are as follows:

-   Create an **XComponent** on the ArkTS side and use **XComponentController** to manage the lifecycle of **Surface**.
-   Obtain **surfaceId** in the **OnSurfaceCreated** callback and pass it to **AVPlayer**.
-   Use **surfaceId** to initialize **AVPlayer** and set necessary information for it to play the video.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/Qs9dBokmRFezPoLdiU0SEQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061545Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=E85B7F1643E4BF8BA28A7C9A3F0D0254938958156A46905738BB1931C9D4D463)

For more information about how to use **AVPlayer**, see [AVPlayer](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-media-avplayer).

**Available APIs**

| API | Description |
| :-- | :-- |
| onSurfaceCreated(surfaceId: string): void | Called when the surface held by the **XComponent** is created. |

**How to Develop**

The following demonstrates how to create an **XComponent** of the surface type on the ArkTS side, obtain the surface ID, and pass the surface ID to **AVPlayer** to play the video.

1.  Create an **XComponent** and pass **XComponentController**.
    
    XComponent({ type: XComponentType.SURFACE, controller: this.videoXComponentController })
    
2.  Register the **onSurfaceCreated** lifecycle callback in **XComponentController**, obtain the surface ID, and pass the obtained surface ID and the information about the video source to be played to **AVPlayer**.
    
    class VideoXComponentController extends XComponentController {
      private avPlayerController: AVPlayerController;
    
      constructor(avPlayerController: AVPlayerController) {
        super();
        this.avPlayerController = avPlayerController;
      }
    
      onSurfaceCreated(surfaceId: string): void {
        let source: VideoData = {
          type: VideoDataType.RAW\_FILE,
          videoSrc: 'videoTest.mp4'
        };
        // Pass the surface ID and video source to AVPlayer.
        this.avPlayerController.initAVPlayer(source, surfaceId);
      }
    }
    
3.  Initialize AVPlayer.
    
    public async initAVPlayer(source: VideoData, surfaceId: string) {
      this.curSource = source;
      if (source.seekTime) {
        this.seekTime = source.seekTime;
      }
      if (source.isMuted) {
        this.isMuted = source.isMuted;
      }
      if (!this.curSource) {
        return;
      }
      this.surfaceID = surfaceId; // Store the surface ID.
      try {
        this.avPlayer = await media.createAVPlayer();
        this.setAVPlayerCallback();
        // Set the video source based on the video file format.
        switch (this.curSource.type) {
          case VideoDataType.RAW\_FILE:
            let fileDescriptor = await this.context?.resourceManager.getRawFd(this.curSource.videoSrc);
            this.avPlayer.fdSrc = fileDescriptor;
            break;
          case VideoDataType.URL:
            this.avPlayer.url = this.curSource.videoSrc;
            break;
          case VideoDataType.RAW\_M3U8\_FILE:
            // ...
          case VideoDataType.RAW\_MAP4\_FILE:
            // ...
          default:
            break;
        }
      } catch (err) {
        hilog.error(CommonConstants.LOG\_DOMAIN, TAG,
          \`InitPlayer failed, code is ${err.code}, message is ${err.message}\`);
      }
    }
    
    private setAVPlayerCallback() {
      if (!this.avPlayer) {
        return;
      }
      this.avPlayer.on('durationUpdate', (time: number) => {
        AppStorage.setOrCreate('DurationTime', time); // Update the total video duration.
      });
      this.avPlayer.on('timeUpdate', (time: number) => {
        this.currentTime = time; // Update the current progress.
        AppStorage.setOrCreate('CurrentTime', time);
      });
      this.avPlayer.on('error', (err: BusinessError) => {
        if (!this.avPlayer) {
          return;
        }
        hilog.error(CommonConstants.LOG\_DOMAIN, TAG,
          \`Invoke avPlayer failed, code is ${err.code}, message is ${err.message}\`);
        this.avPlayer.reset().catch((err: BusinessError) => {
          hilog.error(CommonConstants.LOG\_DOMAIN, TAG,
            \`Reset failed, code is ${err.code}, message is ${err.message}\`);
        });
      })
      this.setStateChangeCallback();
    }
    
    private setStateChangeCallback() {
      if (!this.avPlayer) {
        return;
      }
      this.avPlayer.on('stateChange', async (state) => {
        if (!this.avPlayer) {
          return;
        }
        switch (state) {
          case 'idle':
            hilog.info(CommonConstants.LOG\_DOMAIN, TAG, \`setAVPlayerCallback AVPlayer state idle called.\`);
            break;
          case 'initialized':
            this.avPlayer.surfaceId = this.surfaceID; // Set the surface ID, which is used as the canvas for carrying video images.
            this.avPlayer.prepare().catch((err: BusinessError) => {
              hilog.error(CommonConstants.LOG\_DOMAIN, TAG,
                \`prepare failed, code is ${err.code}, message is ${err.message}\`);
            });
            break;
          case 'prepared':
            // ...
            // Implement automatic playback.
            this.avPlayer.play().catch((err: BusinessError) => {
              hilog.error(CommonConstants.LOG\_DOMAIN, TAG, \`play failed, code is ${err.code}, message is ${err.message}\`);
            })
            break;
          case 'playing':
            this.isPlaying = true;
            break;
          case 'completed':
            this.currentTime = 0;
            break;
          default:
            break;
        }
      });
    }

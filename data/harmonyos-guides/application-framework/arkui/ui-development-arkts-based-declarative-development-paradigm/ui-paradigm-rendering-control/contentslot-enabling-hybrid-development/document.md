# ContentSlot: Enabling Hybrid Development

The **ContentSlot** component enables rendering and management of components created using C APIs on the native layer.

With support for development in [blend mode](../../../../../graphics/arkgraphics-2d/graphics-drawing-and-display/drawing-effects/complex-drawing-effects-c-c/document.md#blend-mode), **ContentSlot** serves the recommended placeholder component when the container is an ArkTS component with child components created on the native side.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/QpOOIddGQdyZzu9Zz0yZ8g/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061932Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=19971573E778C29BB3458600EF2616D1F2EEDF803B25879FA8C92A94A9DD9080)

**ContentSlot** is supported since API version 12.

This topic serves as a development guide. For details about the component API specifications, see [ContentSlot](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-components-contentslot).

#### APIs

## ArkTS-side APIs

| Name | Description |
| :-- | :-- |
| ContentSlot(content: Content) | Container component for hybrid development. The **Content** object acts as the manager for **ContentSlot**, providing native-side APIs to register tree attachment and detachment callbacks and manage child components. |

abstract class Content {
}

## Native-side APIs

| Name | Description |
| :-- | :-- |
| OH\_ArkUI\_NodeContent\_RegisterCallback(ArkUI\_NodeContentHandle content, ArkUI\_NodeContentCallback callback) | Registers an event with the **Content** manager. |
| OH\_ArkUI\_NodeContentEvent\_GetEventType(ArkUI\_NodeContentEvent\* event) | Obtains the type of the event triggered on the **Content**. |
| OH\_ArkUI\_NodeContent\_AddNode(ArkUI\_NodeContentHandle content, ArkUI\_NodeHandle node) | Adds a child component to **Content**. |
| OH\_ArkUI\_NodeContent\_InsertNode(ArkUI\_NodeContentHandle content, ArkUI\_NodeHandle node, int32\_t position) | Inserts a child component into **Content**. |
| OH\_ArkUI\_NodeContent\_RemoveNode(ArkUI\_NodeContentHandle content, ArkUI\_NodeHandle node) | Removes a child component from **Content**. |
| OH\_ArkUI\_GetNodeContentFromNapiValue(napi\_env env, napi\_value value, ArkUI\_NodeContentHandle\* content) | Obtains a **NodeContent** object on the ArkTS side and maps it to an **ArkUI\_NodeContentHandle** object on the native side. |
| OH\_ArkUI\_NodeContentEvent\_GetNodeContentHandle(ArkUI\_NodeContentEvent\* event) | Obtains the **Content** object that triggers the attach and detach events. |
| OH\_ArkUI\_NodeContent\_SetUserData(ArkUI\_NodeContentHandle content, void\* userData) | Sets the custom attributes on **Content**. |
| OH\_ArkUI\_NodeContent\_GetUserData(ArkUI\_NodeContentHandle content) | Obtains the custom attributes from **Content**. |
| 
typedef enum {

NOTE\_CONTENT\_EVENT\_ON\_ATTACH\_TO\_WINDOW = 0,

NOTE\_CONTENT\_EVENT\_ON\_DETACH\_FROM\_WINDOW = 1,

} ArkUI\_NodeContentEventType

 | Enumerates the event types on **Content**. |

#### Development and Implementation

## ArkTS-side Implementation

import nativeNode from 'libentry.so'; // Developer-implemented .so file.
import { NodeContent } from '@kit.ArkUI';

@Entry
@Component
struct Parent {
  private nodeContent: Content = new NodeContent();
  // ···

  aboutToAppear() {
    // Create a node through the C API and add it to the nodeContent manager.
    nativeNode.createNativeNode(this.nodeContent);
    // ···
  }

  build() {
    Column() {
      // Display the native components stored in the nodeContent manager.
      ContentSlot(this.nodeContent);
    // ···
    }
  }
}

## Native-side Implementation

For details about the basic development knowledge of Node-API, see [Getting Started with the NDK](../../../../../ndk-development/about-this-kit/document.md).

This topic only describes how to implement the logic code related to **ContentSlot**. For details about how to create a component on the C side, see [NDK API Overview](../../../using-ndk-apis-to-build-uis/ndk-based-ui-development-overview/document.md).

#include "napi/native\_api.h"
#include "arkui/native\_type.h"
#include "arkui/native\_node.h"
#include "arkui/native\_node\_napi.h"
#include "arkui/native\_interface.h"
#include "hilog/log.h"
// ···
ArkUI\_NodeContentHandle nodeContentHandle\_ = nullptr;
ArkUI\_NativeNodeAPI\_1 \*nodeAPI;
const unsigned int LOG\_PRINT\_DOMAIN = 0xFF00;

// Create a 480 vp x 480 vp Column component with a red (0xFFFF0000) background on the native side. For details about how to create a node tree, see ArkUI C API documentation.
ArkUI\_NodeHandle NodeManager::CreateNodeHandle()
{
    ArkUI\_NodeHandle column = nodeAPI->createNode(ARKUI\_NODE\_COLUMN);
    ArkUI\_NumberValue value\[\] = {480};
    ArkUI\_AttributeItem item{value, 1};
    nodeAPI->setAttribute(column, NODE\_WIDTH, &item);
    nodeAPI->setAttribute(column, NODE\_HEIGHT, &item);
    value\[0\].u32 = 0xFFFF0000;
    nodeAPI->setAttribute(column, NODE\_BACKGROUND\_COLOR, &item);
    return column;
}
    
// Native-side implementation of the ArkTS createNativeNode API.
napi\_value NodeManager::CreateNativeNode(napi\_env env, napi\_callback\_info info)
{
    // Solve null pointer and out-of-bounds issues related to Node-API.
    if ((env == nullptr) || (info == nullptr)) {
        return nullptr;
    }

    size\_t argc = 1;
    napi\_value args\[1\] = { nullptr };
    if (napi\_get\_cb\_info(env, info, &argc, args, nullptr, nullptr) != napi\_ok) {
        OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, LOG\_PRINT\_DOMAIN, "Manager", "CreateNativeNode napi\_get\_cb\_info failed");
    }

    if (argc != 1) {
        return nullptr;
    }

    nodeAPI = reinterpret\_cast<ArkUI\_NativeNodeAPI\_1 \*>(
        OH\_ArkUI\_QueryModuleInterfaceByName(ARKUI\_NATIVE\_NODE, "ArkUI\_NativeNodeAPI\_1"));

    // Point nodeContentHandle\_ to a nodeContent object passed in from ArkTS.
    OH\_ArkUI\_GetNodeContentFromNapiValue(env, args\[0\], &nodeContentHandle\_);

    if (nodeAPI != nullptr) {
        if (nodeAPI->createNode != nullptr && nodeAPI->addChild != nullptr) {
            ArkUI\_NodeHandle component;
            // Create a native-side component.
            component = CreateNodeHandle();
            // Add the component to the nodeContent manager.
            OH\_ArkUI\_NodeContent\_AddNode(nodeContentHandle\_, component);
            // ···
        }
    }
    return nullptr;
}

## Native-side API Usage

-   **Registering Tree Events and Obtaining the Corresponding Content Object**
    
    auto nodeContentEvent = \[\](ArkUI\_NodeContentEvent \*event) {
        ArkUI\_NodeContentHandle content = OH\_ArkUI\_NodeContentEvent\_GetNodeContentHandle(event);
        // Additional logic required for different contents.
        if (OH\_ArkUI\_NodeContentEvent\_GetEventType(event) == NODE\_CONTENT\_EVENT\_ON\_ATTACH\_TO\_WINDOW) {
            // Logic to be triggered when an attach event occurs on ContentSlot.
            // ···
        } else if (OH\_ArkUI\_NodeContentEvent\_GetEventType(event) == NODE\_CONTENT\_EVENT\_ON\_DETACH\_FROM\_WINDOW) {
            // Logic to be triggered when a detach event occurs on ContentSlot.
            // ···
        };
    };
    // Register an event with nodeContent.
    OH\_ArkUI\_NodeContent\_RegisterCallback(nodeContentHandle\_, nodeContentEvent);
    
-   **Adding Child Components**
    
    ArkUI\_NodeHandle component;
    // Create a native-side component.
    component = CreateNodeHandle();
    // Add the component to the nodeContent manager.
    OH\_ArkUI\_NodeContent\_AddNode(nodeContentHandle\_, component);
    
-   **Inserting Child Components**
    
    size\_t position = 0;
    ArkUI\_NodeHandle component1 = CreateNodeHandle();
    // Insert a component into the specified position of the nodeContent manager.
    OH\_ArkUI\_NodeContent\_InsertNode(nodeContentHandle\_, component1, position);
    
-   **Removing Child Components**
    
    // Remove a component from the nodeContent manager.
    OH\_ArkUI\_NodeContent\_RemoveNode(nodeContentHandle\_, component1);
    
-   **Setting Custom Attributes**
    
    // Create the custom data to be defined.
    void \*userData = CreateUserData();
    OH\_ArkUI\_NodeContent\_SetUserData(nodeContentHandle\_, userData);
    
-   **Obtaining Custom Attributes**
    
    void \*userData = OH\_ArkUI\_NodeContent\_GetUserData(nodeContentHandle\_);
    

#### Bind Rule Description

A **Content** object can only be bound to one **ContentSlot** component at a time. If the same **Content** object is bound to multiple **ContentSlot** components, only the last binding takes effect and displays the content.

**Reason**

**Content** and **ContentSlot** nodes maintain a strict one-to-one binding relationship. A **Content** node cannot be simultaneously associated with multiple **ContentSlot** nodes. When attempts are made to bind the same **Content** node to multiple **ContentSlot** nodes only the final binding remains active. Previous **ContentSlot** nodes lose their association with the **Content** node, resulting in missing component content.

To display the same content in multiple **ContentSlot** nodes, create separate **Content** node instances for each slot. The following is an example:

import nativeNode from 'libentry.so'; // Developer-implemented .so file.
import { NodeContent } from '@kit.ArkUI';

@Entry
@Component
struct Parent {
  // ···
  private nodeContent\_1: Content = new NodeContent();
  private nodeContent\_2: Content = new NodeContent();

  aboutToAppear() {
    // ···
    // Create a node through the C API and add it to nodeContent\_1 and nodeContent\_2.
    nativeNode.createNativeNode(this.nodeContent\_1);
    nativeNode.createNativeNode(this.nodeContent\_2);
  }

  build() {
    Column() {
      // ···
      ContentSlot(this.nodeContent\_1);// nodeContent\_1 will be mounted to the next Contentslot node and cannot be displayed here.
      ContentSlot(this.nodeContent\_1); // Content is displayed properly.
      ContentSlot(this.nodeContent\_2); // Content is displayed properly.
    }
  }
}

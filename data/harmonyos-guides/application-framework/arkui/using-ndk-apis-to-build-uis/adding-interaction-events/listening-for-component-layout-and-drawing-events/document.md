# Listening for Component Layout and Drawing Events

Since API version 16, NDK APIs provides functions for registering and unregistering callbacks for UI component layout completion and drawing completion events. You can use the following APIs to listen for when specific node layouts are completed or when drawing is finished, and register corresponding callbacks: Use [OH\_ArkUI\_RegisterLayoutCallbackOnNodeHandle](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-native-node-h#oh_arkui_registerlayoutcallbackonnodehandle) to register a layout completion callback. Use [OH\_ArkUI\_RegisterDrawCallbackOnNodeHandle](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-native-node-h#oh_arkui_registerdrawcallbackonnodehandle) to register a drawing completion callback. Use [OH\_ArkUI\_UnregisterLayoutCallbackOnNodeHandle](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-native-node-h#oh_arkui_unregisterlayoutcallbackonnodehandle) to unregister a layout completion callback. Use [OH\_ArkUI\_UnregisterDrawCallbackOnNodeHandle](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-native-node-h#oh_arkui_unregisterdrawcallbackonnodehandle) to unregister a drawing completion callback.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/hGb8gB2jSE6tyWPtCsGr2A/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061940Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=1B1A6E1D3F6A27067E22E7DFCA5172318F9D300EE9360147D3982F0D60E566CF)

[OH\_ArkUI\_RegisterLayoutCallbackOnNodeHandle](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-native-node-h#oh_arkui_registerlayoutcallbackonnodehandle) and [OH\_ArkUI\_RegisterDrawCallbackOnNodeHandle](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-native-node-h#oh_arkui_registerdrawcallbackonnodehandle) can be used to listen for component layout completion or drawing completion events, but only one function pointer can be registered, which means subsequent calls will overwrite the previous callbacks.

The following example is based on the [Integrating with ArkTS Pages](../../integrating-with-arkts-pages/document.md) section, supplementing related event listening.

It implements layout and drawing completion event registration logic in the **ArkUITextNode** object.

// ArkUITextNode.h
// Implement an encapsulation class for the text component.
#ifndef MYAPPLICATION\_ARKUITEXTNODE\_H
#define MYAPPLICATION\_ARKUITEXTNODE\_H

#include <arkui/native\_type.h>
#include <arkui/native\_node.h>
#include <hilog/log.h>
#include "ArkUINode.h"
#include <string>

// ...
namespace NativeModule {
const unsigned int LOG\_PRINT\_DOMAIN = 0xFF00;
// Layout completion callback
void OnLayoutCompleted(void \*userData)
{
    ArkUI\_NodeHandle node = (ArkUI\_NodeHandle)userData;
    OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "Callback", "the text\_node is layout completed");
    ArkUI\_NativeNodeAPI\_1 \*nativeModule = NativeModuleInstance::GetInstance()->GetNativeNodeAPI();
    ArkUI\_AttributeItem item = {nullptr, 0, "layout callback"};
    nativeModule->setAttribute(node, NODE\_TEXT\_CONTENT, &item);
}
// Drawing completion callback
void OnDrawCompleted(void \*userData)
{
    ArkUI\_NodeHandle node = (ArkUI\_NodeHandle)userData;
    OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "Callback", "the text\_node is draw completed");
    ArkUI\_NativeNodeAPI\_1 \*nativeModule = NativeModuleInstance::GetInstance()->GetNativeNodeAPI();
    ArkUI\_AttributeItem item = {nullptr, 0, "draw callback"};
    nativeModule->setAttribute(node, NODE\_TEXT\_CONTENT, &item);
}
// ...
class ArkUITextNode : public ArkUINode {
public:
    ArkUITextNode()
        : ArkUINode((NativeModuleInstance::GetInstance()->GetNativeNodeAPI())->createNode(ARKUI\_NODE\_TEXT)) {}
    void SetFontSize(float fontSize)
    {
        ArkUI\_NumberValue value\[\] = {{.f32 = fontSize}};
        ArkUI\_AttributeItem item = {value, 1};
        nativeModule\_->setAttribute(handle\_, NODE\_FONT\_SIZE, &item);
    }
    void SetFontColor(uint32\_t color)
    {
        ArkUI\_NumberValue value\[\] = {{.u32 = color}};
        ArkUI\_AttributeItem item = {value, 1};
        nativeModule\_->setAttribute(handle\_, NODE\_FONT\_COLOR, &item);
    }
    void SetTextContent(const std::string &content)
    {
        ArkUI\_AttributeItem item = {nullptr, 0, content.c\_str()};
        nativeModule\_->setAttribute(handle\_, NODE\_TEXT\_CONTENT, &item);
    }
    void SetTextAlign(ArkUI\_TextAlignment align)
    {
        ArkUI\_NumberValue value\[\] = {{.i32 = align}};
        ArkUI\_AttributeItem item = {value, 1};
        nativeModule\_->setAttribute(handle\_, NODE\_TEXT\_ALIGN, &item);
    }
    void SetLayoutCallBack(int32\_t nodeId)
    {
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "Callback", "set layout callback");
        // Register a layout completion callback.
        OH\_ArkUI\_RegisterLayoutCallbackOnNodeHandle(handle\_, this, OnLayoutCompleted);
    }
    void ResetLayoutCallBack()
    {
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "Callback", "reset layout callback");
        // Unregister the layout completion callback.
        OH\_ArkUI\_UnregisterLayoutCallbackOnNodeHandle(handle\_);
    }
    void SetDrawCallBack(int32\_t nodeId)
    {
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "Callback", "set draw callback");
        // Register a drawing completion callback.
        OH\_ArkUI\_RegisterDrawCallbackOnNodeHandle(handle\_, this, OnDrawCompleted);
    }
    void ResetDrawCallBack()
    {
        OH\_LOG\_Print(LOG\_APP, LOG\_INFO, LOG\_PRINT\_DOMAIN, "Callback", "reset draw callback");
        // Unregister the drawing completion callback.
        OH\_ArkUI\_UnregisterDrawCallbackOnNodeHandle(handle\_);
    }
    void SetInspectorId(std::string inspectorId)
    {
        ArkUI\_AttributeItem item = {nullptr, 0, inspectorId.c\_str()};
        nativeModule\_->setAttribute(handle\_, NODE\_ID, &item);
    }
    // ...
};
} // namespace NativeModule

#endif // MYAPPLICATION\_ARKUITEXTNODE\_H

// NormalTextListExample.h
// Define custom entry functions.

#ifndef MYAPPLICATION\_NORMALTEXTLISTEXAMPLE\_H
#define MYAPPLICATION\_NORMALTEXTLISTEXAMPLE\_H

#include "ArkUIBaseNode.h"
#include "ArkUIListItemNode.h"
#include "ArkUIListNode.h"
#include "ArkUITextNode.h"
#include <hilog/log.h>
#define SIZE\_16 16
#define SIZE\_100 100
#define COLOR\_BACKGROUND 0xFFfffacd

namespace NativeModule {

std::shared\_ptr<ArkUIBaseNode> CreateTextListExample()
{
    // Create and mount the component.
    // 1: Use smart pointers to create a List component.
    auto list = std::make\_shared<ArkUIListNode>();
    list->SetPercentWidth(1);
    list->SetPercentHeight(1);
    // 2: Create a ListItem child component and mount it to the List component.
    for (int32\_t i = 0; i < 1; ++i) {
        auto listItem = std::make\_shared<ArkUIListItemNode>();
        auto textNode = std::make\_shared<ArkUITextNode>();
        textNode->SetTextContent(std::to\_string(i));
        textNode->SetFontSize(SIZE\_16);
        textNode->SetPercentWidth(1);
        textNode->SetHeight(SIZE\_100);
        textNode->SetBackgroundColor(COLOR\_BACKGROUND);
        textNode->SetTextAlign(ARKUI\_TEXT\_ALIGNMENT\_CENTER);
        // Register a layout callback for the current node.
        textNode->SetLayoutCallBack(i);
        // Register rendering display callback for the current node.
        textNode->SetDrawCallBack(i);
        listItem->AddChild(textNode);
        list->AddChild(listItem);
    }
    return list;
}
} // namespace NativeModule

#endif // MYAPPLICATION\_NORMALTEXTLISTEXAMPLE\_H

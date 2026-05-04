# Setting Custom Node Cross-Language Attributes

#### Overview

ArkUI supports creating imperative nodes using the ArkTS language on the frontend, that is, [FrameNodes](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode). It also allows creating imperative nodes using the C language on the native side, and both types of nodes can be used together to build pages.

For this scenario, ArkUI provides cross-language attribute setting for imperative nodes, meaning nodes created with ArkTS can have their attributes set on the native side, and nodes created in C can have their attributes set in ArkTS.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/9lsrR_RCTSqKd0S895rutQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061938Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=6A23833358E0E4E158B895ED3E0CF497A0EAF460A537DE096D3B48B226ABC537)

In the examples below, native-side configuration must be completed first. For details, see [Integrating with ArkTS Pages](../../../../using-ndk-apis-to-build-uis/integrating-with-arkts-pages/document.md).

#### Setting and Obtaining Cross-Language Options

Cross-language refers to operations between ArkTS and C languages. Cross-language options refer to permission settings for cross-language operations on imperative nodes.

You can set a node's cross-language options using [setCrossLanguageOptions](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#setcrosslanguageoptions15) and [OH\_ArkUI\_NodeUtils\_SetCrossLanguageOption](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-native-node-h#oh_arkui_nodeutils_setcrosslanguageoption). If the node cannot modify or set cross-language options, an exception will be thrown.

You can obtain the current cross-language options using [getCrossLanguageOptions](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#getcrosslanguageoptions15) and [OH\_ArkUI\_NodeUtils\_GetCrossLanguageOption](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-native-node-h#oh_arkui_nodeutils_getcrosslanguageoption).

The following example demonstrates how to set and obtain cross-language options for ArkTS imperative nodes.

// Index.ets
import { NodeController, UIContext, FrameNode, typeNode, BuilderNode } from '@kit.ArkUI';

@Builder
function insideScroll() {
  Column() {
    ForEach(\[1, 2, 3, 4, 5, 6, 7, 8, 9, 10\], (item: number) => {
      Text(item.toString())
        .width("75%")
        .height(50)
        .backgroundColor(0xFFFFFF)
        .borderRadius(15)
        .fontSize(30)
        .textAlign(TextAlign.Center)
        .margin({ top: 10 })
    }, (item: string) => item)
  }
  .width("100%")
}

class MyNodeController extends NodeController {
  uiContext: UIContext | null = null;
  rootNode: FrameNode | null = null;
  scrollNode: FrameNode | null = null;
  scroller: Scroller = new Scroller();

  makeNode(uiContext: UIContext): FrameNode | null {
    this.uiContext = uiContext;
    this.rootNode = new FrameNode(uiContext);
    this.rootNode.commonAttribute.width("80%").height("50%").borderWidth(2).margin(15);
    const scroll = typeNode.createNode(uiContext, 'Scroll');
    scroll.initialize(this.scroller).id("scroll");
    this.scrollNode = scroll;
    this.rootNode.appendChild(this.scrollNode);
    const builderNode = new BuilderNode(uiContext);
    builderNode.build(wrapBuilder(insideScroll));
    this.scrollNode?.appendChild(builderNode.getFrameNode());
    return this.rootNode;
  }
}

@Entry
@Component
struct CrossLanguage {
  myNodeController: MyNodeController = new MyNodeController()
  @State attributeSetting: boolean = false;
  @State getCrossLanguageOptions: string = '{"attributeSetting": false}';

  build() {
    Scroll() {
      Column({ space: 15 }) {
        Column() {
          Scroll() {
            Column() {
              NodeContainer(this.myNodeController)
              Button("setCrossLanguageOptions").margin({ bottom: 15})
                .onClick(() => {
                  this.attributeSetting = !this.attributeSetting;
                  this.myNodeController.scrollNode?.setCrossLanguageOptions({
                    attributeSetting: this.attributeSetting
                  });
                  // If attributeSetting is true, scrollNode supports attribute modification via non-ArkTS languages; otherwise, it does not.
                  this.getCrossLanguageOptions = JSON.stringify(this.myNodeController.scrollNode?.getCrossLanguageOptions());
                })
              Text("CrossLanguageOptions: " + this.getCrossLanguageOptions)
            }
          }.scrollBarColor(Color.Transparent)
        }
        .width('100%')
        .height(350)
        .backgroundColor(0xeeeeee)
        .id('Part\_TS')
      }
      .width('100%')
    }.scrollBarColor(Color.Transparent)
  }
}

#### Setting Cross-Language Node Attributes

After obtaining a node, if its cross-language configuration allows attribute setting, ArkTS can use the **getAttribute** API to access objects for modifying native node attributes, while the native side can use [setAttribute](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-arkui-nativemodule-arkui-nativenodeapi-1#setattribute) to modify ArkTS node attributes.

The following example creates an ArkTS [Scroll](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#scroll12) node and modifies its properties on the native side.

1.  Create an imperative node of type Scroll on the ArkTS side.
    
    // Index.ets
    import nativeNode from 'libentry.so';
    import { NodeController, UIContext, FrameNode, typeNode, BuilderNode, NodeContent } from '@kit.ArkUI';
    
    @Builder
    function insideScroll() {
      Column() {
        ForEach(\[1, 2, 3, 4, 5, 6, 7, 8, 9, 10\], (item: number) => {
          Text(item.toString())
            .width("75%")
            .height(50)
            .backgroundColor(0xFFFFFF)
            .borderRadius(15)
            .fontSize(30)
            .textAlign(TextAlign.Center)
            .margin({ top: 10 })
        }, (item: string) => item)
      }
      .width("100%")
    }
    
    class MyNodeController extends NodeController {
      uiContext: UIContext | null = null;
      rootNode: FrameNode | null = null;
      scrollNode: FrameNode | null = null;
      scroller: Scroller = new Scroller();
    
      makeNode(uiContext: UIContext): FrameNode | null {
        this.uiContext = uiContext;
        this.rootNode = new FrameNode(uiContext);
        this.rootNode.commonAttribute.width("80%").height("50%").borderWidth(2).margin(15);
        const scroll = typeNode.createNode(uiContext, 'Scroll');
        scroll.initialize(this.scroller).id("scroll");
        this.scrollNode = scroll;
        this.rootNode.appendChild(this.scrollNode);
        const builderNode = new BuilderNode(uiContext);
        builderNode.build(wrapBuilder(insideScroll));
        this.scrollNode?.appendChild(builderNode.getFrameNode());
        return this.rootNode;
      }
    }
    
    @Entry
    @Component
    struct CrossLanguage {
      private myNodeController: MyNodeController = new MyNodeController();
      @State attributeSetting: boolean = false;
      @State getCrossLanguageOptions: string = '{"attributeSetting": false}';
      private rootSlot = new NodeContent();
    
      aboutToAppear(): void {
        nativeNode.createNativeRoot(this.rootSlot);
      }
    
      build() {
        Scroll() {
          Column({ space: 15 }) {
            Column() {
              Scroll() {
                Column() {
                  NodeContainer(this.myNodeController)
                  Button("setCrossLanguageOptions").margin({ bottom: 15})
                    .onClick(() => {
                      this.attributeSetting = !this.attributeSetting;
                      this.myNodeController.scrollNode?.setCrossLanguageOptions({
                        attributeSetting: this.attributeSetting
                      });
                      // If attributeSetting is true, scrollNode supports attribute modification via non-ArkTS languages; otherwise, it does not.
                      this.getCrossLanguageOptions = JSON.stringify(this.myNodeController.scrollNode?.getCrossLanguageOptions());
                    })
                  Text("CrossLanguageOptions: " + this.getCrossLanguageOptions)
                }
              }.scrollBarColor(Color.Transparent)
            }
            .width('100%')
            .height(350)
            .backgroundColor(0xeeeeee)
            .id('Part\_TS')
    
            Column() {
              ContentSlot(this.rootSlot)
            }
            .width(500)
            .height(400)
            .id('Part\_C')
          }
          .width('100%')
        }.scrollBarColor(Color.Transparent)
      }
    }
    
2.  Create **CrossLanguageExample.h** to obtain the target node (created in ArkTS) and set its properties.
    
    // CrossLanguageExample.h
    #ifndef MYAPPLICATION\_CROSSLANGUAGEEXAMPLE\_H
    #define MYAPPLICATION\_CROSSLANGUAGEEXAMPLE\_H
    
    #include "ArkUINode.h"
    #include <hilog/log.h>
    
    namespace NativeModule {
    
    std::shared\_ptr<ArkUIBaseNode> CreateCrossLanguageExample() {
        auto nodeAPI = NativeModuleInstance::GetInstance()->GetNativeNodeAPI();
        
        // Create the root Scroll node.
        ArkUI\_NodeHandle scroll = nodeAPI->createNode(ARKUI\_NODE\_SCROLL);
        ArkUI\_NumberValue length\_value\[\] = {{.f32 = 480}};
        ArkUI\_AttributeItem length\_item = {length\_value, sizeof(length\_value) / sizeof(ArkUI\_NumberValue)};
        nodeAPI->setAttribute(scroll, NODE\_WIDTH, &length\_item);
        ArkUI\_NumberValue length\_value1\[\] = {{.f32 = 650}};
        ArkUI\_AttributeItem length\_item1 = {length\_value1, sizeof(length\_value1) / sizeof(ArkUI\_NumberValue)};
        nodeAPI->setAttribute(scroll, NODE\_HEIGHT, &length\_item1);
        ArkUI\_AttributeItem scroll\_id = {.string = "Scroll\_CAPI"};
        nodeAPI->setAttribute(scroll, NODE\_ID, &scroll\_id);
        
        // Create a Column node.
        ArkUI\_NodeHandle column = nodeAPI->createNode(ARKUI\_NODE\_COLUMN);
        ArkUI\_NumberValue value\[\] = {480};
        ArkUI\_AttributeItem item = {value, sizeof(value) / sizeof(ArkUI\_NumberValue)};
        nodeAPI->setAttribute(column, NODE\_WIDTH, &item);
        ArkUI\_NumberValue column\_bc\[\] = {{.u32 = 0xFFF00BB}};
        ArkUI\_AttributeItem column\_item = {column\_bc, 1};
        nodeAPI->setAttribute(column, NODE\_BACKGROUND\_COLOR, &column\_item);
        ArkUI\_AttributeItem column\_id = {.string = "Column\_CAPI"};
        nodeAPI->setAttribute(column, NODE\_ID, &column\_id);
        
        // Create a Text node.
        ArkUI\_NodeHandle text0 = nodeAPI->createNode(ARKUI\_NODE\_TEXT);
        ArkUI\_NumberValue text\_width\[\] = {300};
        ArkUI\_AttributeItem text\_item0 = {text\_width, sizeof(text\_width) / sizeof(ArkUI\_NumberValue)};
        nodeAPI->setAttribute(text0, NODE\_WIDTH, &text\_item0);
        ArkUI\_NumberValue text\_height\[\] = {50};
        ArkUI\_AttributeItem text\_item1 = {text\_height, sizeof(text\_height) / sizeof(ArkUI\_NumberValue)};
        nodeAPI->setAttribute(text0, NODE\_HEIGHT, &text\_item1);
        ArkUI\_AttributeItem text\_item = {.string = "C sets attributes of TypeScript-created node"};
        nodeAPI->setAttribute(text0, NODE\_TEXT\_CONTENT, &text\_item);
        ArkUI\_NumberValue margin\[\] = {10};
        ArkUI\_AttributeItem item\_margin = {margin, sizeof(margin) / sizeof(ArkUI\_NumberValue)};
        nodeAPI->setAttribute(text0, NODE\_MARGIN, &item\_margin);
        
        // Create a Row node.
        ArkUI\_NodeHandle row0 = nodeAPI->createNode(ARKUI\_NODE\_ROW);
        ArkUI\_NumberValue width\_value\[\] = {{.f32=330}};
        ArkUI\_AttributeItem width\_item = {width\_value, sizeof(width\_value) / sizeof(ArkUI\_NumberValue)};
        nodeAPI->setAttribute(row0, NODE\_WIDTH, &width\_item);
        nodeAPI->setAttribute(row0, NODE\_HEIGHT, &text\_item1);
        nodeAPI->setAttribute(row0, NODE\_MARGIN, &item\_margin);
        
        // Create a Button node.
        ArkUI\_NodeHandle bt0 = nodeAPI->createNode(ARKUI\_NODE\_BUTTON);
        ArkUI\_NumberValue btn\_width\[\] = {150};
        ArkUI\_AttributeItem btn\_item0 = {btn\_width, sizeof(btn\_width) / sizeof(ArkUI\_NumberValue)};
        nodeAPI->setAttribute(bt0, NODE\_WIDTH, &btn\_item0);
        nodeAPI->setAttribute(bt0, NODE\_HEIGHT, &text\_item1);
        nodeAPI->setAttribute(bt0, NODE\_MARGIN, &item\_margin);
        ArkUI\_AttributeItem bt0\_item = {.string = "scrollBarColor"};
        nodeAPI->setAttribute(bt0, NODE\_BUTTON\_LABEL, &bt0\_item);
        nodeAPI->registerNodeEvent(bt0, NODE\_ON\_CLICK, 0, nullptr);
        
        ArkUI\_NodeHandle bt1 = nodeAPI->createNode(ARKUI\_NODE\_BUTTON);
        nodeAPI->setAttribute(bt1, NODE\_WIDTH, &btn\_item0);
        nodeAPI->setAttribute(bt1, NODE\_HEIGHT, &text\_item1);
        nodeAPI->setAttribute(bt1, NODE\_MARGIN, &item\_margin);
        ArkUI\_AttributeItem bt1\_item = {.string = "scrollBarWidth"};
        nodeAPI->setAttribute(bt1, NODE\_BUTTON\_LABEL, &bt1\_item);
        nodeAPI->registerNodeEvent(bt1, NODE\_ON\_CLICK, 1, nullptr);
        
        // Register events.
        auto onClick = \[\](ArkUI\_NodeEvent \*event) {
            ArkUI\_NodeHandle node = OH\_ArkUI\_NodeEvent\_GetNodeHandle(event);
            auto nodeAPI = NativeModuleInstance::GetInstance()->GetNativeNodeAPI();
            
            if (OH\_ArkUI\_NodeEvent\_GetTargetId(event) == 0) {  // scrollBarColor
                ArkUI\_NodeHandle node\_ptr = nullptr;
                OH\_ArkUI\_NodeUtils\_GetAttachedNodeHandleById("scroll", &node\_ptr);
                try {
                    ArkUI\_NumberValue scroll\_color\_value\[\] = {{.u32 = 0xff00ff00}};
                    ArkUI\_AttributeItem scroll\_color\_item = {scroll\_color\_value, sizeof(scroll\_color\_value) / sizeof(ArkUI\_NumberValue)};
                    nodeAPI->setAttribute(node\_ptr, NODE\_SCROLL\_BAR\_COLOR, &scroll\_color\_item);
                } catch (...) {
                    OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, 0xFF00, "CrossLanguageExample", "crossLanguage setAttribute error");
                }
            }
            
            if (OH\_ArkUI\_NodeEvent\_GetTargetId(event) == 1) {  // scrollBarWidth
                ArkUI\_NodeHandle node\_ptr = nullptr;
                OH\_ArkUI\_NodeUtils\_GetAttachedNodeHandleById("scroll", &node\_ptr);
                try {
                    ArkUI\_NumberValue scroll\_width\_value\[\] = {{20}};
                    ArkUI\_AttributeItem scroll\_width\_item = {scroll\_width\_value, sizeof(scroll\_width\_value) / sizeof(ArkUI\_NumberValue)};
                    nodeAPI->setAttribute(node\_ptr, NODE\_SCROLL\_BAR\_WIDTH, &scroll\_width\_item);
                } catch (...) {
                    OH\_LOG\_Print(LOG\_APP, LOG\_ERROR, 0xFF00, "CrossLanguageExample", "crossLanguage setAttribute error");
                }
            }
        };
        nodeAPI->registerNodeEventReceiver(onClick);
        
        // Add nodes.
        nodeAPI->addChild(scroll, column);
        nodeAPI->addChild(column, text0);
        nodeAPI->addChild(column, row0);
        nodeAPI->addChild(row0, bt0);
        nodeAPI->addChild(row0, bt1);
        
        return std::make\_shared<ArkUINode>(scroll);
    }
    } // namespace NativeModule
    
    #endif // MYAPPLICATION\_CROSSLANGUAGEEXAMPLE\_H
    
3.  Mount the native node in **NativeEntry.cpp**.
    
    // NativeEntry.cpp
    
    
    #include <arkui/native\_node\_napi.h>
    #include <js\_native\_api.h>
    #include "NativeEntry.h"
    #include "CrossLanguageExample.h"
    
    
    namespace NativeModule {
    
    
    napi\_value CreateNativeRoot(napi\_env env, napi\_callback\_info info) {
        size\_t argc = 1;
        napi\_value args\[1\] = {nullptr};
    
    
        napi\_get\_cb\_info(env, info, &argc, args, nullptr, nullptr);
    
    
        // Obtain NodeContent.
        ArkUI\_NodeContentHandle contentHandle;
        OH\_ArkUI\_GetNodeContentFromNapiValue(env, args\[0\], &contentHandle);
        NativeEntry::GetInstance()->SetContentHandle(contentHandle);
    
    
        // Create a node.
        auto node = CreateCrossLanguageExample();
    
    
        // Keep the native-side object in the management class to maintain its lifecycle.
        NativeEntry::GetInstance()->SetRootNode(node);
        return nullptr;
    }
    
    
    napi\_value DestroyNativeRoot(napi\_env env, napi\_callback\_info info) {
        // Release the native-side object from the management class.
        NativeEntry::GetInstance()->DisposeRootNode();
        return nullptr;
    }
    
    
    } // namespace NativeModule
    
4.  Update the **CMakeLists.txt** file and add the required link libraries.
    
    // CMakeLists.txt
    # the minimum version of CMake.
    cmake\_minimum\_required(VERSION 3.5.0)
    project(CAPI\_DEMO)
    
    set(NATIVERENDER\_ROOT\_PATH ${CMAKE\_CURRENT\_SOURCE\_DIR})
    
    if(DEFINED PACKAGE\_FIND\_FILE)
        include(${PACKAGE\_FIND\_FILE})
    endif()
    
    include\_directories(${NATIVERENDER\_ROOT\_PATH}
                      ${NATIVERENDER\_ROOT\_PATH}/include)
    
    add\_library(entry SHARED napi\_init.cpp NativeEntry.cpp)
    target\_link\_libraries(entry PUBLIC libace\_napi.z.so libace\_ndk.z.so hilog\_ndk.z.so)
    
5.  Run the program. On the ArkTS side, click the button to set **attributeSetting** to **true**. On the native side, click the buttons to set the **Scroll** component's scrollbar color and width.
    

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/DHpU9Ms3TIiH7RcylhS7vg/en-us_image_0000002568684555.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061938Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=E4B960034F294C117E6215F74A35286FC0147F8052AE48F6FFE2D93DBBD7C37E)

#### Node Types Supporting Cross-Language Attribute Setting

Only the following node types support cross-language attribute setting.

| ArkTS [TypedFrameNode](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#typedframenode12) type | Native [ArkUI\_NodeType](https://developer.huawei.com/consumer/en/doc/harmonyos-references/capi-native-node-h#arkui_nodetype) type | ArkTS Attribute Getter | ArkTS Controller Getter/Binding |
| :-- | :-- | :-- | :-- |
| [Button](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#button12) | ARKUI\_NODE\_BUTTON | [getAttribute](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#getattributebutton20) | NA |
| [Checkbox](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#checkbox18) | ARKUI\_NODE\_CHECKBOX | [getAttribute](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#getattributecheckbox20) | NA |
| [Radio](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#radio18) | ARKUI\_NODE\_RADIO | [getAttribute](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#getattributeradio20) | NA |
| [Slider](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#slider18) | ARKUI\_NODE\_SLIDER | [getAttribute](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#getattributeslider20) | NA |
| [Toggle](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#toggle18) | ARKUI\_NODE\_TOGGLE | [getAttribute](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#getattributetoggle20) | NA |
| [Progress](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#progress12) | ARKUI\_NODE\_PROGRESS | [getAttribute](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#getattributeprogress20) | NA |
| [LoadingProgress](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#loadingprogress12) | ARKUI\_NODE\_LOADING\_PROGRESS | [getAttribute](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#getattributeloadingprogress20) | NA |
| [Image](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#image12) | ARKUI\_NODE\_IMAGE | [getAttribute](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#getattributeimage20) | NA |
| [XComponent](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#xcomponent12) | ARKUI\_NODE\_XCOMPONENT | [getAttribute](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#getattributexcomponent20) | getController |
| [Column](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#column12) | ARKUI\_NODE\_COLUMN | [getAttribute](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#getattributecolumn20) | NA |
| [Row](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#row12) | ARKUI\_NODE\_ROW | [getAttribute](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#getattributerow20) | NA |
| [Stack](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#stack12) | ARKUI\_NODE\_STACK | [getAttribute](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#getattributestack20) | NA |
| [Flex](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#flex12) | ARKUI\_NODE\_FLEX | [getAttribute](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#getattributeflex20) | NA |
| [RelativeContainer](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#relativecontainer12) | ARKUI\_NODE\_RELATIVE\_CONTAINER | [getAttribute](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#getattributerelativecontainer20) | NA |
| [Swiper](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#swiper12) | ARKUI\_NODE\_SWIPER | [getAttribute](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#getattributeswiper20) | [bindController](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#bindcontrollerswiper20) |
| [Scroll](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#scroll12) | ARKUI\_NODE\_SCROLL | [getAttribute](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#getattributescroll15) | [bindController](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#bindcontrollerscroll15) |
| [List](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#list12) | ARKUI\_NODE\_LIST | [getAttribute](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#getattributelist20) | [bindController](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#bindcontrollerlist20) |
| [ListItem](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#listitem12) | ARKUI\_NODE\_LIST\_ITEM | [getAttribute](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#getattributelistitem20) | NA |
| [ListItemGroup](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#listitemgroup12) | ARKUI\_NODE\_LIST\_ITEM\_GROUP | [getAttribute](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#getattributelistitemgroup20) | NA |
| [WaterFlow](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#waterflow12) | ARKUI\_NODE\_WATER\_FLOW | [getAttribute](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#getattributewaterflow20) | [bindController](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#bindcontrollerwaterflow20) |
| [FlowItem](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#flowitem12) | ARKUI\_NODE\_FLOW\_ITEM | [getAttribute](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#getattributeflowitem20) | NA |
| [Grid](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#grid14) | ARKUI\_NODE\_GRID | [getAttribute](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#getattributegrid20) | [bindController](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#bindcontrollergrid20) |
| [GridItem](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#griditem14) | ARKUI\_NODE\_GRID\_ITEM | [getAttribute](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#getattributegriditem20) | NA |
| [Text](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#text12) | ARKUI\_NODE\_TEXT | [getAttribute](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#getattributetext20) | [bindController](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#bindcontrollertext20) |
| [TextInput](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#textinput12) | ARKUI\_NODE\_TEXT\_INPUT | [getAttribute](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#getattributetextinput20) | [bindController](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#bindcontrollertextinput20) |
| [TextArea](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#textarea14) | ARKUI\_NODE\_TEXT\_AREA | [getAttribute](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#getattributetextarea20) | [bindController](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode#bindcontrollertextarea20) |

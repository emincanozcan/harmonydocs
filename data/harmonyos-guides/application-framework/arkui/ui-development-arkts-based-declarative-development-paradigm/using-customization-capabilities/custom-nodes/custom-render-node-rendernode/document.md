# Custom Render Node (RenderNode)

#### Overview

For third-party frameworks that lack an inherent rendering environment, leveraging the system's basic rendering and animation capabilities is crucial. Such frameworks often have their own mechanisms for front-end parsing, layout management, and event handling. As a result, the universal attributes and events associated with [FrameNode](../custom-component-node-framenode/document.md) may be redundant for these frameworks, potentially causing duplicate work in managing layout and event logic.

This is where [RenderNode](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-rendernode) becomes beneficial. **RenderNode** is a streamlined render node designed to offer rendering-specific features. It allows for setting of basic rendering attributes and provides the capability to dynamically add and remove nodes and to implement custom drawing. These can be used to provide third-party frameworks with essential rendering and animation capabilities.

#### Creating and Removing Nodes

You can create and remove nodes with **RenderNode**. You can create a custom instance of **RenderNode** using its constructor, and the instance thereby created corresponds to an entity node. You can use the [dispose](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-rendernode#dispose12) API in **RenderNode** to break the binding with the entity node.

#### Operating the Node Tree

With **RenderNode**, you can add, delete, query, and modify nodes, thereby changing the subtree structure of nodes; you can also query the parent-child relationships to obtain the results.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/LU2aA0TAS9qoyUfewjqitQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061938Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=C0F9BC505893817927B2926A9A9466FE672796282EFBECD6C264AD1F55F55D32)

-   The subtree structure obtained from **RenderNode** is constructed based on the parameters passed through the [appendChild](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-rendernode#appendchild) API.
    
-   To integrate a **RenderNode** with the system for display, you need to mount the **RenderNode** obtained from a **FrameNode** onto the component tree.
    

import { FrameNode, NodeController, RenderNode } from '@kit.ArkUI';
import { hilog } from '@kit.PerformanceAnalysisKit';

const DOMAIN = 0x0000;

const TEST\_TAG: string = 'RenderNode';
const renderNode = new RenderNode();
renderNode.frame = {
  x: 0,
  y: 0,
  width: 200,
  height: 350
};
renderNode.backgroundColor = 0xffff0000;
for (let i = 0; i < 5; i++) {
  const node = new RenderNode();
  // Set the frame size of the node.
  node.frame = {
    x: 10,
    y: 10 + 60 \* i,
    width: 50,
    height: 50
  };
  // Set the background color of the node.
  node.backgroundColor = 0xff00ff00;
  // Mount the new node to the RenderNode.
  renderNode.appendChild(node);
}

class MyNodeController extends NodeController {
  private rootNode: FrameNode | null = null;

  makeNode(uiContext: UIContext): FrameNode | null {
    this.rootNode = new FrameNode(uiContext);

    const rootRenderNode = this.rootNode?.getRenderNode();
    if (rootRenderNode) {
      rootRenderNode.appendChild(renderNode);
    }
    return this.rootNode;
  }
}

@Entry
@Component
export struct OperationNodeTree {
  private myNodeController: MyNodeController = new MyNodeController();
  @State myLog: string = '';

  build() {
    // ...
      Column() {
        NodeContainer(this.myNodeController)
          .width(200)
          .height(350);
        Text(this.myLog).width(300).height(40).margin({ top: 20, left: 20, bottom: 20 });
        Button('getNextSibling')
          .onClick(() => {
            const child = renderNode.getChild(1);
            const nextSibling = child!.getNextSibling()
            if (child === null || nextSibling === null) {
              hilog.info(DOMAIN, TEST\_TAG, ' the child or nextChild is null');
              this.myLog = 'the child or nextChild is null';
            } else {
              // Obtain the position of the child node.
              hilog.info(DOMAIN, TEST\_TAG, \`the position of child is x: ${child.position.x}, y: ${child.position.y}, \` +
                \`the position of nextSibling is x: ${nextSibling.position.x}, y: ${nextSibling.position.y}\`);
              this.myLog = \`the position of child is x: ${child.position.x}, y: ${child.position.y}, \` +
                \`the position of nextSibling is x: ${nextSibling.position.x}, y: ${nextSibling.position.y}\`;
            }
          });
      }.width(300).margin({ left: 20 });

      // ...
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/x_eZjnIKRcqCC89ppSVsdw/en-us_image_0000002568684545.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061938Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=00571169DE81AD2855EB1008F50253D5E84601DB27A2D1BD574B89357528FBFC)

#### Setting and Obtaining Rendering-related Attributes

In **RenderNode**, you can set rendering-related attributes, including the following: [backgroundColor](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-rendernode#backgroundcolor), [clipToFrame](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-rendernode#cliptoframe), [opacity](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-rendernode#opacity), [size](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-rendernode#size), [position](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-rendernode#position), [frame](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-rendernode#frame), [pivot](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-rendernode#pivot), [scale](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-rendernode#scale), [translation](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-rendernode#translation), [rotation](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-rendernode#rotation), [transform](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-rendernode#transform), [shadowColor](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-rendernode#shadowcolor), [shadowOffset](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-rendernode#shadowoffset), [shadowAlpha](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-rendernode#shadowalpha), [shadowElevation](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-rendernode#shadowelevation), [shadowRadius](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-rendernode#shadowradius), [borderStyle](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-rendernode#borderstyle12), [borderWidth](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-rendernode#borderwidth12), [borderColor](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-rendernode#bordercolor12), [borderRadius](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-rendernode#borderradius12), [shapeMask](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-rendernode#shapemask12), [shapeClip](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-rendernode#shapeclip12), [markNodeGroup](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-rendernode#marknodegroup12). For details about the supported attributes, see [RenderNode](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-rendernode).

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/Zd5lTWszT6K5hX0sMJZ1WQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061938Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=602C192CEBAA086B54CA17427815E3692FB5BF90E00FD6694818640C07A5957E)

-   The attribute values obtained from **RenderNode** are the values that have been explicitly set.
    
-   If no parameters are provided or if the provided parameters are invalid, the query will return the default values.
    
-   Avoid modifying RenderNodes in a BuilderNode. In **BuilderNode**, how attributes are applied and updated is governed by the state management system, independently of manual intervention. Be aware that setting the same **RenderNode** attribute in both **BuilderNode** and **FrameNode** could lead to unexpected behavior.
    

import { RenderNode, FrameNode, NodeController, ShapeMask, ShapeClip } from '@kit.ArkUI';
import { hilog } from '@kit.PerformanceAnalysisKit';

const DOMAIN = 0x0000;

const TEST\_TAG: string = 'RenderNode';
const mask = new ShapeMask();
mask.setRectShape({
  left: 0,
  right: 150,
  top: 0,
  bottom: 150
});
mask.fillColor = 0X55FF0000;
mask.strokeColor = 0XFFFF0000;
mask.strokeWidth = 24;

const clip = new ShapeClip();
clip.setCommandPath({ commands: 'M100 0 L0 100 L50 200 L150 200 L200 100 Z' });

const renderNode = new RenderNode();
renderNode.backgroundColor = 0xff519db4;
renderNode.size = { width: 100, height: 100 };

class MyNodeController extends NodeController {
  private rootNode: FrameNode | null = null;

  makeNode(uiContext: UIContext): FrameNode | null {
    this.rootNode = new FrameNode(uiContext);

    const rootRenderNode = this.rootNode.getRenderNode();
    if (rootRenderNode !== null) {
      rootRenderNode.appendChild(renderNode);
    }

    return this.rootNode;
  }
}

@Entry
@Component
export struct RenderingProperties {
  private myNodeController: MyNodeController = new MyNodeController();

  build() {
    // ...
      Flex({ direction: FlexDirection.Column, alignItems: ItemAlign.Center, justifyContent: FlexAlign.SpaceBetween }) {
      Column() {
        NodeContainer(this.myNodeController).height(260);
      };

      Flex() {
        // Set the position of the RenderNode.
        Button('position')
          .width(300)
          .onClick(() => {
            renderNode.position = { x: 10, y: 10 };
            hilog.info(DOMAIN, TEST\_TAG, ' position:' + JSON.stringify(renderNode.position));
          });
        Column().width(20);
        // Set the pivot of the RenderNode.
        Button('pivot')
          .width(300)
          .onClick(() => {
            renderNode.pivot = { x: 0.5, y: 0.6 };
            hilog.info(DOMAIN, TEST\_TAG, ' pivot:' + JSON.stringify(renderNode.pivot));
          });
      }

      Flex() {
        // Modify the scale factor of the RenderNode.
        Button('scale')
          .width(300)
          .onClick(() => {
            renderNode.scale = { x: 0.5, y: 1 };
            hilog.info(DOMAIN, TEST\_TAG, ' scale:' + JSON.stringify(renderNode.scale));
          });
        Column().width(20);
        // Set the translation amount of the RenderNode.
        Button('translation')
          .width(300)
          .onClick(() => {
            renderNode.translation = { x: 100, y: 0 };
            hilog.info(DOMAIN, TEST\_TAG, ' translation:' + JSON.stringify(renderNode.translation));
          });
      }

      Flex() {
        // Set the rotation angle of RenderNode.
        Button('rotation')
          .width(300)
          .onClick(() => {
            renderNode.rotation = { x: 45, y: 0, z: 0 };
            hilog.info(DOMAIN, TEST\_TAG, ' rotation:' + JSON.stringify(renderNode.rotation));
          });
        Column().width(20);
        // Set the transformation matrix of the RenderNode.
        Button('transform')
          .width(300)
          .onClick(() => {
            renderNode.transform = \[
              1, 0, 0, 0,
              0, 2, 0, 0,
              0, 0, 1, 0,
              0, 0, 0, 1
            \];
            hilog.info(DOMAIN, TEST\_TAG, ' transform:' + JSON.stringify(renderNode.transform));
          });
      }

      Flex() {
        // Set the shadow attributes of the RenderNode.
        Button('shadow')
          .width(300)
          .onClick(() => {
            renderNode.shadowElevation = 10; // Set shadow elevation.
            renderNode.shadowColor = 0xff2787d9;
            renderNode.shadowOffset = { x: 10, y: 10 };
            renderNode.shadowAlpha = 0.1;
            hilog.info(DOMAIN, TEST\_TAG, ' shadowElevation:' + JSON.stringify(renderNode.shadowElevation));
            hilog.info(DOMAIN, TEST\_TAG, ' shadowColor:' + JSON.stringify(renderNode.shadowColor));
            hilog.info(DOMAIN, TEST\_TAG, ' shadowOffset:' + JSON.stringify(renderNode.shadowOffset));
            hilog.info(DOMAIN, TEST\_TAG, ' shadowAlpha:' + JSON.stringify(renderNode.shadowAlpha));
          });
        Column().width(20);
        // Set the shadow blur radius of the RenderNode.
        Button('shadowRadius')
          .width(300)
          .onClick(() => {
            renderNode.shadowOffset = { x: 10, y: 10 };
            renderNode.shadowAlpha = 0.7;
            renderNode.shadowRadius = 30;
            hilog.info(DOMAIN, TEST\_TAG, ' shadowOffset:' + JSON.stringify(renderNode.shadowOffset));
            hilog.info(DOMAIN, TEST\_TAG, ' shadowAlpha:' + JSON.stringify(renderNode.shadowAlpha));
            hilog.info(DOMAIN, TEST\_TAG, ' shadowRadius:' + JSON.stringify(renderNode.shadowRadius));
          });
      }

      Flex() {
        // Set the border style of the RenderNode.
        Button('border')
          .width(300)
          .onClick(() => {
            renderNode.borderWidth = {
              left: 8,
              top: 8,
              right: 8,
              bottom: 8
            };
            renderNode.borderStyle = {
              left: BorderStyle.Solid,
              top: BorderStyle.Dotted,
              right: BorderStyle.Dashed,
              bottom: BorderStyle.Solid
            }
            renderNode.borderColor = {
              left: 0xffd5d5d5,
              top: 0xffd5d5d5,
              right: 0xffd5d5d5,
              bottom: 0xffd5d5d5
            };
            renderNode.borderRadius = {
              topLeft: 32,
              topRight: 32,
              bottomLeft: 32,
              bottomRight: 32
            };
            hilog.info(DOMAIN, TEST\_TAG, ' borderWidth:' + JSON.stringify(renderNode.borderWidth));
            hilog.info(DOMAIN, TEST\_TAG, ' borderStyle:' + JSON.stringify(renderNode.borderStyle));
            hilog.info(DOMAIN, TEST\_TAG, ' borderColor:' + JSON.stringify(renderNode.borderColor));
            hilog.info(DOMAIN, TEST\_TAG, ' borderRadius:' + JSON.stringify(renderNode.borderRadius));
          })
        Column().width(20);
        // Set the mask of the RenderNode.
        Button('shapeMask')
          .width(300)
          .onClick(() => {
            renderNode.shapeMask = mask;
            hilog.info(DOMAIN, TEST\_TAG, ' shapeMask:' + JSON.stringify(renderNode.shapeMask));
          });
      }

        // Set the clipping shape of the RenderNode.
        Button('shapeClip')
          .width(300)
          .onClick(() => {
            renderNode.shapeClip = clip;
            hilog.info(DOMAIN, TEST\_TAG, ' shapeClip:' + JSON.stringify(renderNode.shapeClip));
          });
      }
      .padding({
        left: 35,
        right: 35,
        top: 35,
        bottom: 35
      })
      .width('100%')
      .height('100%');

      // ...
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/YqLaOyjURz6KRyAFaqasxw/en-us_image_0000002568764555.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061938Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=DE8187B2BBE3CDAFEC7D6FDE87A1C4A4F84310C3C350EE660B9B1D6A7F346A22)

#### Using Custom Drawing

Override the [draw](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-rendernode#draw) API in **RenderNode** to customize the drawing content and use the [invalidate](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-rendernode#invalidate) API to manually trigger a redraw of the node.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/NsG5BqG1SyWclvZTvmBpZg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061938Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=C6D6B4DBCD304B6370B6314468FC57E015D7D08DD6289A00EDD2DC5CB14CC846)

-   Calling **invalidate()** multiple times synchronously will trigger only a single redraw.
    
-   Custom drawing can be implemented by calling ArkTS APIs or Node-APIs.
    

**ArkTS API sample code**

import { FrameNode, NodeController, RenderNode } from '@kit.ArkUI';
import { drawing } from '@kit.ArkGraphics2D';
import { hilog } from '@kit.PerformanceAnalysisKit';

const DOMAIN = 0x0000;

class MyRenderNode extends RenderNode {
  public width: number = 200;

  draw(context: DrawContext) {
    // Obtain the canvas object.
    const canvas = context.canvas;
    // Create a brush.
    const brush = new drawing.Brush();
    // Set the brush color.
    brush.setColor({
      alpha: 255,
      red: 81,
      green: 157,
      blue: 180
    });
    canvas.attachBrush(brush);
    // Draw a rectangle.
    canvas.drawRect({
      left: 0,
      right: this.width,
      top: 0,
      bottom: 200
    });
    canvas.detachBrush();
    hilog.info(DOMAIN, 'testTag', \`RenderNode draw width = ${this.width}\`);
  }
}

const renderNode = new MyRenderNode();
renderNode.frame = {
  x: 0,
  y: 0,
  width: 300,
  height: 300
};
renderNode.backgroundColor = 0xffd5d5d5;
renderNode.opacity = 0.5;

class MyNodeController extends NodeController {
  private rootNode: FrameNode | null = null;

  makeNode(uiContext: UIContext): FrameNode | null {
    this.rootNode = new FrameNode(uiContext);

    const rootRenderNode = this.rootNode?.getRenderNode();
    if (rootRenderNode !== null) {
      rootRenderNode.frame = {
        x: 0,
        y: 0,
        width: 500,
        height: 500
      };
      rootRenderNode.appendChild(renderNode);
    }

    return this.rootNode;
  }
}

@Entry
@Component
export struct CustomDraw {
  private myNodeController: MyNodeController = new MyNodeController();

  build() {
    // ...
      Column() {
        NodeContainer(this.myNodeController)
          .width('100%').height(320);
        Button('Invalidate')
          .onClick(() => {
            // Calling invalidate() multiple times synchronously will trigger only a single redraw. As a result, the log inside the draw callback will be printed only once.
            renderNode.width += 10;
            renderNode.invalidate();
            renderNode.invalidate();
          }).margin({left: -80});
      };

      // ...
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/mYY7Hk1hRam7YOrIb3ffBw/en-us_image_0000002537764830.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061938Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=E234D20D6759EFCE2857917A332EF81E69CB5E1F97C543DA9280281004FF5A88)

#### Adjusting the Transformation Matrix of the Custom Drawing Canvas

Since API version 12, you can customize drawing behavior by overriding the [draw](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-rendernode#draw) method in **RenderNode**.

Use [concatMatrix](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-graphics-drawing-canvas#concatmatrix12) to adjust the transformation matrix of the custom drawing canvas.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/03/v3/wcX-w-vkTo6wN1SzQ00YXA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061938Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=5A42DD35C5B7C307669D546F4003100C4BE1BF3DC142F6979C07B6E0DC25C001)

-   [getTotalMatrix](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-graphics-drawing-canvas#gettotalmatrix12) obtains the transformation matrix of the temporary command-recording canvas.
    
-   To apply transformations to the canvas, use [concatMatrix](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-graphics-drawing-canvas#concatmatrix12) instead of [setMatrix](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-graphics-drawing-canvas#setmatrix12). This is because **setMatrix** overwrites the existing transformation matrix inherited from the actual canvas.
    

**ArkTS API sample code**

import { NodeController, UIContext, RenderNode, DrawContext, FrameNode } from '@kit.ArkUI';
import { drawing } from '@kit.ArkGraphics2D';

function drawImage(canvas: DrawingCanvas) {
  let matrix = new drawing.Matrix();
  matrix.setTranslation(100, 100);
  canvas.concatMatrix(matrix);
  const pen = new drawing.Pen();
  pen.setStrokeWidth(5);
  pen.setColor({
    alpha: 255,
    red: 0,
    green: 74,
    blue: 175
  });
  canvas.attachPen(pen);
  const brush = new drawing.Brush();
  brush.setColor({
    alpha: 255,
    red: 0,
    green: 74,
    blue: 175
  });
  canvas.attachBrush(brush);
  canvas.drawRect({
    left: 10,
    top: 10,
    right: 110,
    bottom: 60
  });
  canvas.detachPen();
}

function drawImage1(canvas: DrawingCanvas) {
  let matrix = new drawing.Matrix();
  matrix.setTranslation(100, 100);
  // 1. getTotalMatrix obtains the transformation matrix of the temporary command-recording canvas.
  // 2. Use concatMatrix instead of setMatrix to apply transformations, as setMatrix overwrites the existing transformation matrix inherited from the actual canvas.
  canvas.getTotalMatrix();
  canvas.setMatrix(matrix);
  const pen = new drawing.Pen();
  pen.setStrokeWidth(5);
  pen.setColor({
    alpha: 255,
    red: 0,
    green: 74,
    blue: 175
  });
  canvas.attachPen(pen);
  const brush = new drawing.Brush();
  brush.setColor({
    alpha: 255,
    red: 0,
    green: 74,
    blue: 175
  });
  canvas.attachBrush(brush);
  canvas.drawRect({
    left: 10,
    top: 10,
    right: 110,
    bottom: 60
  });
  canvas.detachPen();
}

class MyRenderNode extends RenderNode {
  draw(context: DrawContext): void {
    drawImage(context.canvas);
  }
}

class MyRenderNode1 extends RenderNode {
  draw(context: DrawContext): void {
    drawImage1(context.canvas);
  }
}

class MyNodeController extends NodeController {
  makeNode(uiContext: UIContext): FrameNode | null {
    const rootNode: FrameNode = new FrameNode(uiContext);
    rootNode.commonAttribute.width(300).height(300);
    const theRenderNode: MyRenderNode = new MyRenderNode();
    theRenderNode.frame = {
      x: 10,
      y: 100,
      width: 100,
      height: 50
    };
    theRenderNode.backgroundColor = 0xFF2787D9;
    rootNode.getRenderNode()?.appendChild(theRenderNode);
    return rootNode;
  }
}

class MyNodeController1 extends NodeController {
  makeNode(uiContext: UIContext): FrameNode | null {
    const rootNode: FrameNode = new FrameNode(uiContext);
    rootNode.commonAttribute.width(300).height(300);
    const theRenderNode: MyRenderNode1 = new MyRenderNode1();
    theRenderNode.frame = {
      x: 10,
      y: 100,
      width: 100,
      height: 50
    };
    theRenderNode.backgroundColor = 0xFF2787D9;
    rootNode.getRenderNode()?.appendChild(theRenderNode);
    return rootNode;
  }
}

@Entry
@Component
export struct CustomDrawCanvas {
  myNodeController: MyNodeController = new MyNodeController();
  myNodeController1: MyNodeController1 = new MyNodeController1();

  build() {
    // ...
      Row() {
        Column() {
          NodeContainer(this.myNodeController)
        }
        .height('100%')
        .width('45%');

        Column() {
          NodeContainer(this.myNodeController1)
        }
        .height('100%')
        .width('45%');
      };

      // ...
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/zGeFoL6ZRpCTNuU8KgdwJg/en-us_image_0000002537924770.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061938Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=9B216D6F219F2F5A3AD0E5ABFFB41A3157A69CC7E45EC59B8312EE68CEFE42D1)

**Node-API sample code**

The C++ side can obtain the canvas through the Node-API and perform subsequent custom drawing operations.

// native\_bridge.cpp
#include "napi/native\_api.h"
#include <native\_drawing/drawing\_canvas.h>
#include <native\_drawing/drawing\_color.h>
#include <native\_drawing/drawing\_path.h>
#include <native\_drawing/drawing\_pen.h>

namespace {
    const int32\_t ARG\_NUM0 = 0;
    const int32\_t ARG\_NUM1 = 1;
    const int32\_t ARG\_NUM2 = 2;
    const int32\_t ARG\_NUM3 = 3;
    const int32\_t ARG\_NUM4 = 4;
}

static napi\_value OnDraw(napi\_env env, napi\_callback\_info info)
{
    size\_t argc = ARG\_NUM4;
    napi\_value args\[ARG\_NUM4\] = {nullptr};
    napi\_get\_cb\_info(env, info, &argc, args, nullptr, nullptr);

    int32\_t id;
    napi\_get\_value\_int32(env, args\[ARG\_NUM0\], &id);

    // Obtain the pointer to the canvas.
    void \*temp = nullptr;
    napi\_unwrap(env, args\[ARG\_NUM1\], &temp);
    OH\_Drawing\_Canvas \*canvas = reinterpret\_cast<OH\_Drawing\_Canvas \*>(temp);

    // Obtain the canvas width.
    int32\_t width;
    napi\_get\_value\_int32(env, args\[ARG\_NUM2\], &width);

    // Obtain the canvas height.
    int32\_t height;
    napi\_get\_value\_int32(env, args\[ARG\_NUM3\], &height);

    const float kQuarter = 0.25f;
    const float kThreeQuarters  = 0.75f;
    // Pass in information such as the canvas, height, and width to the drawing API for custom drawing.
    auto path = OH\_Drawing\_PathCreate();
    OH\_Drawing\_PathMoveTo(path, width \* kQuarter, height \* kQuarter);
    OH\_Drawing\_PathLineTo(path, width \* kThreeQuarters, height \* kQuarter);
    OH\_Drawing\_PathLineTo(path, width \* kThreeQuarters, height \* kThreeQuarters);
    OH\_Drawing\_PathLineTo(path, width \* kQuarter, height \* kThreeQuarters);
    OH\_Drawing\_PathLineTo(path, width \* kQuarter, height \* kQuarter);
    OH\_Drawing\_PathClose(path);

    auto pen = OH\_Drawing\_PenCreate();
    const int lineWidth = 10;
    OH\_Drawing\_PenSetWidth(pen, lineWidth);
    OH\_Drawing\_PenSetColor(pen, OH\_Drawing\_ColorSetArgb(0xFF, 0xFF, 0x00, 0x00));
    OH\_Drawing\_CanvasAttachPen(canvas, pen);

    OH\_Drawing\_CanvasDrawPath(canvas, path);

    return nullptr;
}

EXTERN\_C\_START
static napi\_value Init(napi\_env env, napi\_value exports)
{
    napi\_property\_descriptor desc\[\] = {
        {"nativeOnDraw", nullptr, OnDraw, nullptr, nullptr, nullptr, napi\_default, nullptr}};
    napi\_define\_properties(env, exports, sizeof(desc) / sizeof(desc\[0\]), desc);
    return exports;
}
EXTERN\_C\_END

static napi\_module demoModule = {
    .nm\_version = 1,
    .nm\_flags = 0,
    .nm\_filename = nullptr,
    .nm\_register\_func = Init,
    .nm\_modname = "entry",
    .nm\_priv = ((void \*)0),
    .reserved = {0},
};

extern "C" \_\_attribute\_\_((constructor)) void RegisterEntryModule(void)
{
    napi\_module\_register(&demoModule);
}

Add the following content to the **src/main/cpp/CMakeLists.txt** file of the project:

\# the minimum version of CMake.
cmake\_minimum\_required(VERSION 3.4.1)
project(NapiTest)

set(NATIVERENDER\_ROOT\_PATH ${CMAKE\_CURRENT\_SOURCE\_DIR})

include\_directories(${NATIVERENDER\_ROOT\_PATH}
                    ${NATIVERENDER\_ROOT\_PATH}/include)

add\_library(entry SHARED NativeBridge.cpp)
target\_link\_libraries(entry PUBLIC libace\_napi.z.so)
target\_link\_libraries(entry PUBLIC libace\_ndk.z.so)
target\_link\_libraries(entry PUBLIC libnative\_drawing.so)

Add the definition of the custom drawing API on the ArkTS side to the **src/main/cpp/types/libentry/index.d.ts** file of the project. The following is an example:

import { DrawContext } from '@kit.ArkUI'

export const nativeOnDraw: (id: number, context: DrawContext, width: number, height: number) => number;

Code in ArkTS:

import bridge from 'libentry.so'; // This .so file is written and generated by Node-API.
import { DrawContext, FrameNode, NodeController, RenderNode } from '@kit.ArkUI';

class MyRenderNode extends RenderNode {
  private uiContext: UIContext;

  constructor(uiContext: UIContext) {
    super();
    this.uiContext = uiContext;
  }

  draw(context: DrawContext) {
    // The width and height in the context need to be converted from vp to px.
    bridge.nativeOnDraw(0, context, this.uiContext.vp2px(context.size.height),
      this.uiContext.vp2px(context.size.width));
  }
}

class MyNodeController extends NodeController {
  private rootNode: FrameNode | null = null;

  makeNode(uiContext: UIContext): FrameNode | null {
    this.rootNode = new FrameNode(uiContext);

    const rootRenderNode = this.rootNode.getRenderNode();
    if (rootRenderNode !== null) {
      const renderNode = new MyRenderNode(uiContext);
      renderNode.size = { width: 100, height: 100 };
      rootRenderNode.appendChild(renderNode);
    }
    return this.rootNode;
  }
}

@Entry
@Component
export struct CustomDrawCanvasNative {
  private myNodeController: MyNodeController = new MyNodeController();

  build() {
    // ...
      Row() {
        NodeContainer(this.myNodeController);
      };

      // ...
  }
}

#### Setting the Label

You can use the [label](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-rendernode#label12) API to assign labels for **RenderNode**s. This makes it easier to distinguish between nodes under node **Inspector**.

import { RenderNode, FrameNode, NodeController, UIContext } from '@kit.ArkUI';
import { hilog } from '@kit.PerformanceAnalysisKit';

const DOMAIN = 0x0000;

class MyNodeController extends NodeController {
  private rootNode: FrameNode | null = null;

  makeNode(uiContext: UIContext): FrameNode | null {
    this.rootNode = new FrameNode(uiContext);
    const renderNode: RenderNode | null = this.rootNode.getRenderNode();
    if (renderNode !== null) {
      const renderChildNode: RenderNode = new RenderNode();
      renderChildNode.frame = {
        x: 0,
        y: 0,
        width: 100,
        height: 100
      };
      renderChildNode.backgroundColor = 0xff519db4;
      renderChildNode.label = 'customRenderChildNode';
      hilog.info(DOMAIN, 'label:', renderChildNode.label);
      renderNode.appendChild(renderChildNode);
    }

    return this.rootNode;
  }
}

@Entry
@Component
export struct SetLabel {
  private myNodeController: MyNodeController = new MyNodeController();

  build() {
    // ...
      Column() {
        NodeContainer(this.myNodeController)
          .width(300)
          .height(700)
          .backgroundColor(0xffd5d5d5);
      };

      // ...
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/02/v3/Vbi4zqbYRgaNZNw-WgND6A/en-us_image_0000002568684547.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061938Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=506AD918121174046EA0BCC8392E2BD1D791DC27F060D8504C1AE668BB43EF30)

#### Checking RenderNode Reference Status

Frontend nodes maintain references to corresponding backend entity nodes. After a node calls the **dispose** API to release this reference, subsequent API calls may cause crashes or return default values. In the ArkUI framework, frontend nodes are created at the ArkTS code level and are responsible for interacting with developers. Backend nodes are entity nodes maintained at the bottom layer of the ArkUI framework and are responsible for processing specific logic.

Since API version 20, you can use the [isDisposed](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-rendernode#isdisposed20) API to check whether a **RenderNode** object has released its reference to backend entity nodes. This enables verification of node validity before operations to prevent potential issues.

import { NodeController, FrameNode, RenderNode } from '@kit.ArkUI';

class MyNodeController extends NodeController {
  private rootNode: FrameNode | null = null;
  private renderNode: RenderNode | null = null;

  makeNode(uiContext: UIContext): FrameNode | null {
    this.rootNode = new FrameNode(uiContext);
    this.renderNode = new RenderNode();
    this.renderNode.size = { width: 300, height: 300 };
    this.renderNode.backgroundColor = 0xffd5d5d5;

    // Mount the RenderNode.
    this.rootNode.getRenderNode()?.appendChild(this.renderNode);
    return this.rootNode;
  }

  disposeRenderNode() {
    // Release the reference between the RenderNode and backend entity nodes.
    this.renderNode?.dispose();
  }

  isDisposed(): string {
    if (this.renderNode !== null) {
      // Check RenderNode reference status.
      if (this.renderNode.isDisposed()) {
        return 'renderNode isDisposed is true';
      } else {
        return 'renderNode isDisposed is false';
      }
    }
    return 'renderNode is null';
  }
}

@Entry
@Component
export struct CheckRanderNodeDisposed {
  @State text: string = '';
  private myNodeController: MyNodeController = new MyNodeController();

  build() {
    // ...
      Column({ space: 4 }) {
        NodeContainer(this.myNodeController);
        Button('RenderNode dispose')
          .onClick(() => {
            this.myNodeController.disposeRenderNode();
            this.text = '';
          })
          .width(200)
          .height(50);
        Button('RenderNode isDisposed')
          .onClick(() => {
            this.text = this.myNodeController.isDisposed();
          })
          .width(200)
          .height(50);
        Text(this.text)
          .fontSize(25);
      }
      .width('100%')
      .height('100%');

      // ...
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/WpEUnS8rRjemKOfiAK6WDw/en-us_image_0000002568764557.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061938Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=25E1A0299CC1AADF6093017F92402A5DF1FFB0D91F027FB1F783C281FA72961A)

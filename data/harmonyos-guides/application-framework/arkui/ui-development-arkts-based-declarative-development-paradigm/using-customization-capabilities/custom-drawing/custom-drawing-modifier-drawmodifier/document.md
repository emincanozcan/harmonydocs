# Custom Drawing Modifier (DrawModifier)

#### Overview

If the default drawing content of a component fails to meet your requirements, you can customize the component's drawing to achieve the desired effect. For example, you can create specially shaped buttons or icons that combine text and graphics. The custom drawing modifier **DrawModifier** is provided to enable freeform drawing for components.

#### Using the DrawModifier API

declare class DrawModifier {

  drawBehind?(drawContext: DrawContext): void;

  drawContent?(drawContext: DrawContext): void;

  drawFront?(drawContext: DrawContext): void;

  drawForeground?(drawContext: DrawContext): void;

  invalidate(): void;
}

The **DrawModifier** API allows you to define drawing methods at different layers of a component: foreground (**drawForeground**), content foreground (**drawFront**), content (**drawContent**), and content background (**drawBehind**). You need to override these methods and use the [Canvas](../drawing-custom-graphics-using-the-canvas-canvas/document.md) API to implement custom drawing. The following figure illustrates the layers of custom drawing.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/wqBFHJE8S5CM4Hp4_vJmxg/en-us_image_0000002568764573.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=EB0C92AD542149D2ADA0A78FF36195CF2A00BD7EA96F07D19D24270F2931B4E2)

**DrawModifier** also provides the **invalidate** method to trigger redrawing. This method cannot be overridden.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/qURn4gvEQ9yTb-qvCPqFmg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=A3DD0483F1E8A6D604A0A92AC1585476096633DF3B0B5AF547E55F95087DFEDC)

Each **DrawModifier** instance can be set for only one component. Repeated setting is not allowed.

The **drawContent** method replaces the component's original content drawing logic.

The **drawForeground** method is supported since API version 20.

For details about NDK-based custom drawing capabilities and examples, see [Custom Drawing](../../../../using-ndk-apis-to-build-uis/custom-drawing/document.md).

#### Custom Drawing Using drawFront, drawContent, and drawBehind

The **drawFront**, **drawContent**, and **drawBehind** APIs are used to customize the drawing of the **Text** component at the foreground, content, and background layers, respectively, allowing you to adjust the component's drawing effect as needed.

import { drawing } from '@kit.ArkGraphics2D';
import { AnimatorResult } from '@kit.ArkUI';
import { hilog } from '@kit.PerformanceAnalysisKit';

const LOG\_PRINT\_DOMAIN: number = 0xFF00;
const PREFIX: string = '\[Sample\]'

class MyFullDrawModifier extends DrawModifier {
  public scaleX: number = 1;
  public scaleY: number = 1;
  public uiContext: UIContext;

  constructor(uiContext: UIContext) {
    super();
    this.uiContext = uiContext;
  }

  // Override the drawBehind method to implement custom background drawing.
  drawBehind(context: DrawContext): void {
    const brush = new drawing.Brush();
    brush.setColor({
      alpha: 255,
      red: 161,
      green: 10,
      blue: 33
    });
    context.canvas.attachBrush(brush);
    const halfWidth = context.size.width / 2;
    const halfHeight = context.size.height / 2;
    context.canvas.drawRect({
      left: this.uiContext.vp2px(halfWidth - 50 \* this.scaleX),
      top: this.uiContext.vp2px(halfHeight - 50 \* this.scaleY),
      right: this.uiContext.vp2px(halfWidth + 50 \* this.scaleX),
      bottom: this.uiContext.vp2px(halfHeight + 50 \* this.scaleY)
    });
  }

  // Override the drawContent method to customize the content drawing.
  drawContent(context: DrawContext): void {
    const brush = new drawing.Brush();
    brush.setColor({
      alpha: 255,
      red: 23,
      green: 169,
      blue: 141
    });
    context.canvas.attachBrush(brush);
    const halfWidth = context.size.width / 2;
    const halfHeight = context.size.height / 2;
    context.canvas.drawRect({
      left: this.uiContext.vp2px(halfWidth - 30 \* this.scaleX),
      top: this.uiContext.vp2px(halfHeight - 30 \* this.scaleY),
      right: this.uiContext.vp2px(halfWidth + 30 \* this.scaleX),
      bottom: this.uiContext.vp2px(halfHeight + 30 \* this.scaleY)
    });
  }

  // Override the drawFront method to customize the content foreground drawing.
  drawFront(context: DrawContext): void {
    const brush = new drawing.Brush();
    brush.setColor({
      alpha: 255,
      red: 39,
      green: 135,
      blue: 217
    });
    context.canvas.attachBrush(brush);
    const halfWidth = context.size.width / 2;
    const halfHeight = context.size.height / 2;
    const radiusScale = (this.scaleX + this.scaleY) / 2;
    context.canvas.drawCircle(this.uiContext.vp2px(halfWidth), this.uiContext.vp2px(halfHeight),
      this.uiContext.vp2px(20 \* radiusScale));
  }
}

class MyFrontDrawModifier extends DrawModifier {
  public scaleX: number = 1;
  public scaleY: number = 1;
  public uiContext: UIContext;

  constructor(uiContext: UIContext) {
    super();
    this.uiContext = uiContext;
  }

  // Override the drawFront method to customize the content foreground drawing.
  drawFront(context: DrawContext): void {
    const brush = new drawing.Brush();
    brush.setColor({
      alpha: 255,
      red: 39,
      green: 135,
      blue: 217
    });
    context.canvas.attachBrush(brush);
    const halfWidth = context.size.width / 2;
    const halfHeight = context.size.height / 2;
    const radiusScale = (this.scaleX + this.scaleY) / 2;
    context.canvas.drawCircle(this.uiContext.vp2px(halfWidth), this.uiContext.vp2px(halfHeight),
      this.uiContext.vp2px(20 \* radiusScale));
  }
}

@Entry
@Component
struct DrawModifierExample {
  // Instantiate the foreground drawing class and pass the UIContext instance.
  private fullModifier: MyFullDrawModifier = new MyFullDrawModifier(this.getUIContext());
  private frontModifier: MyFrontDrawModifier = new MyFrontDrawModifier(this.getUIContext());
  private drawAnimator: AnimatorResult | undefined = undefined;
  @State modifier: DrawModifier = new MyFrontDrawModifier(this.getUIContext());
  private count = 0;

  create() {
    // Configure animation for drawing.
    let self = this;
    this.drawAnimator = this.getUIContext().createAnimator({
      duration: 1000,
      easing: 'ease',
      delay: 0,
      fill: 'forwards',
      direction: 'normal',
      iterations: 1,
      begin: 0,
      end: 2
    });
    this.drawAnimator.onFrame = (value: number) => {
      hilog.info(LOG\_PRINT\_DOMAIN, PREFIX, 'frame value = %{public}', value);
      const tempModifier = self.modifier as MyFullDrawModifier | MyFrontDrawModifier;
      tempModifier.scaleX = Math.abs(value - 1);
      tempModifier.scaleY = Math.abs(value - 1);
      self.modifier.invalidate();
    };
  }

  build() {
    Column() {
      Row() {
        // Replace $r('app.string.Modifier') with the resource file you use.
        Text($r('app.string.Modifier'))
          .width(100)
          .height(100)
          .margin(10)
          .backgroundColor(Color.Gray)
          .onClick(() => {
            // Adjust the current drawing size.
            const tempModifier = this.modifier as MyFullDrawModifier | MyFrontDrawModifier;
            tempModifier.scaleX -= 0.1;
            tempModifier.scaleY -= 0.1;
          })
          // Apply custom drawing by passing the custom DrawModifier instance.
          .drawModifier(this.modifier)
      }

      Row() {
        Button('create')
          .width(100)
          .height(100)
          .margin(10)
          .backgroundColor(0xFF2787D9)
          .onClick(() => {
            // Create an animation.
            this.create();
          })
        Button('play')
          .id('play')
          .width(100)
          .height(100)
          .margin(10)
          .backgroundColor(0xFF2787D9)
          .onClick(() => {
            // Play the animation.
            if (this.drawAnimator) {
              this.drawAnimator.play();
            }
          })
        Button('changeModifier')
          .width(100)
          .height(100)
          .margin(10)
          .backgroundColor(0xFF2787D9)
          .onClick(() => {
            // Switch between DrawModifier instances.
            this.count += 1;
            if (this.count % 2 === 1) {
              hilog.info(LOG\_PRINT\_DOMAIN, PREFIX, 'change to full modifier');
              this.modifier = this.fullModifier;
            } else {
              hilog.info(LOG\_PRINT\_DOMAIN, PREFIX, 'change to front modifier');
              this.modifier = this.frontModifier;
            }
          })
      }
    }
    .width('100%')
    .height('100%')
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/FN7Mv3ugQHiU8aWKBjx6JQ/en-us_image_0000002537764848.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=35E3C7DDEBB434DBF9F78EED246D886F88EAD6B91407EB7C4C8E34152C797E72)

#### Custom Drawing by Using drawForeground

The **drawForeground** API is used to implement custom drawing on the foreground layer of the **Column** component.

import { drawing } from '@kit.ArkGraphics2D';

class MyForegroundDrawModifier extends DrawModifier {
  public scaleX: number = 3;
  public scaleY: number = 3;
  public uiContext: UIContext;

  constructor(uiContext: UIContext) {
    super();
    this.uiContext = uiContext;
  }

  // Override the drawForeground method to customize foreground drawing.
  drawForeground(context: DrawContext): void {
    const brush = new drawing.Brush();
    brush.setColor({
      alpha: 255,
      red: 0,
      green: 50,
      blue: 100
    });
    context.canvas.attachBrush(brush);
    const halfWidth = context.size.width / 2;
    const halfHeight = context.size.height / 2;
    context.canvas.drawRect({
      left: this.uiContext.vp2px(halfWidth - 30 \* this.scaleX),
      top: this.uiContext.vp2px(halfHeight - 30 \* this.scaleY),
      right: this.uiContext.vp2px(halfWidth + 30 \* this.scaleX),
      bottom: this.uiContext.vp2px(halfHeight + 30 \* this.scaleY)
    });
  }
}

@Entry
@Component
struct DrawModifierExample {
  // Instantiate the foreground drawing class and pass the UIContext instance.
  private foregroundModifier: MyForegroundDrawModifier = new MyForegroundDrawModifier(this.getUIContext());

  build() {
    Column() {
      // Replace $r('app.string.TestNode') with the image resource file you use.
      Text($r('app.string.TestNode'))
        .fontSize(36)
        .width('100%')
        .height('100%')
        .textAlign(TextAlign.Center)
    }
    .margin(50)
    .width(280)
    .height(300)
    .backgroundColor(0x87CEEB)
    // Apply custom foreground drawing by passing the DrawModifier instance.
    .drawModifier(this.foregroundModifier)
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7/v3/hwu6I3lhR42c70cz3loWDQ/en-us_image_0000002537924788.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=445B900CFB4E0906DA6AB282E6CCADB67A0EDBF3C9B40A7020EFBE1D2F159297)

#### Adjusting the Transformation Matrix of the Custom Drawing Canvas

Since API version 12, you can override the default drawing behavior by implementing the [drawContent](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-attributes-draw-modifier#drawcontent) API of **DrawModifier**.

Use [concatMatrix](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-graphics-drawing-canvas#concatmatrix12) to adjust the transformation matrix of the custom drawing canvas.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/xLIao6XnRBC43DCvfXLLpg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=C4314A4EFD583F40FDB02861861E4C82A30E328CDC4E5E287C4ED5F449B6FBD1)

-   [getTotalMatrix](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-graphics-drawing-canvas#gettotalmatrix12) obtains the transformation matrix of the temporary command-recording canvas.
    
-   To apply transformations to the canvas, use [concatMatrix](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-graphics-drawing-canvas#concatmatrix12) instead of [setMatrix](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-graphics-drawing-canvas#setmatrix12). This is because **setMatrix** overwrites the existing transformation matrix inherited from the actual canvas.
    

**ArkTS API sample code**

import { DrawContext } from '@kit.ArkUI';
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
    green: 0,
    blue: 255
  });
  canvas.attachPen(pen);
  const brush = new drawing.Brush();
  brush.setColor({
    alpha: 255,
    red: 0,
    green: 0,
    blue: 255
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
    green: 0,
    blue: 255
  });
  canvas.attachPen(pen);
  const brush = new drawing.Brush();
  brush.setColor({
    alpha: 255,
    red: 0,
    green: 0,
    blue: 255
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

class MyDrawModifier1 extends DrawModifier {
  drawContent(drawContext: DrawContext): void {
    drawImage1(drawContext.canvas)
  }
}

class MyDrawModifier extends DrawModifier {
  drawContent(drawContext: DrawContext): void {
    drawImage(drawContext.canvas)
  }
}

@Entry
@Component
struct Index {
  myDrawModifier: MyDrawModifier = new MyDrawModifier();
  myDrawModifier1: MyDrawModifier = new MyDrawModifier1();

  build() {
    Row() {
      Column() {
        Stack().width(300).height(300).drawModifier(this.myDrawModifier).position({ x: 10, y: 10 })
      }
      .borderWidth(1)
      .height(200)
      .width('45%')

      Column() {
        Stack().width(300).height(300).drawModifier(this.myDrawModifier1).position({ x: 10, y: 10 })
      }
      .borderWidth(1)
      .height(200)
      .width('45%')
    }.height('100%')
    .width('100%').position({ x: 10, y: 10 })

  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/FmWRZXT6QLmDOUllO9V5uQ/en-us_image_0000002568684565.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061939Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=CEB02B2CFD8A7094D3492DF81FA01EAB48366BA34B06F45D15DE7283F12C1970)

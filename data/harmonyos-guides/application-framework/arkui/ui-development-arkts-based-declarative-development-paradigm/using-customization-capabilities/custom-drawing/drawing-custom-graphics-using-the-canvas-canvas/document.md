# Drawing Custom Graphics Using the Canvas (Canvas)

**Canvas** provides a canvas component for drawing custom graphics. You can use the **CanvasRenderingContext2D** and **OffscreenCanvasRenderingContext2D** objects to draw graphics on the **Canvas** component. The drawing objects can be basic shapes, text, and images.

#### Drawing Custom Graphics on the Canvas

You can draw custom graphics on the canvas in any of the following ways:

-   Use [CanvasRenderingContext2D](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-canvasrenderingcontext2d).

@Entry
@Component
struct CanvasExample1 {
  // Configure the parameters of the CanvasRenderingContext2D object, including whether to enable anti-aliasing. The value true indicates that anti-aliasing is enabled.
  private settings: RenderingContextSettings = new RenderingContextSettings(true);
  // Create a CanvasRenderingContext2D object by calling CanvasRenderingContext2D object in Canvas.
  private context: CanvasRenderingContext2D = new CanvasRenderingContext2D(this.settings);

  build() {
    Flex({ direction: FlexDirection.Column, alignItems: ItemAlign.Center, justifyContent: FlexAlign.Center }) {
      // Invoke the CanvasRenderingContext2D object in Canvas.
      Canvas(this.context)
        .width('100%')
        .height('100%')
        .backgroundColor('#F5DC62')
        .onReady(() => {
          // You can draw content here.
          this.context.strokeRect(50, 50, 200, 150);
        })
    }
    .width('100%')
    .height('100%')
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/po5wNjLWQkOYjqJ1VQi92Q/en-us_image_0000002568764565.jpg?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061938Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=4214BC217902466EF85471C66C35DE5D812F7E44D6FD65B075B2031C7D2425FC)

-   Drawing offscreen onto a canvas is a process where content to draw onto the canvas is first drawn in the buffer, and then converted into a picture, and finally the picture is drawn on the canvas. This process increases the drawing efficiency. Specifically, the implementation is as follows:
    
    1.  Use the **transferToImageBitmap** API to create an **ImageBitmap** object for the image that is recently rendered off the screen canvas.
    2.  Use the **transferFromImageBitmap** API of the **CanvasRenderingContext2D** object to display the given **ImageBitmap** object.
    
    For details, see [OffscreenCanvasRenderingContext2D](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-offscreencanvasrenderingcontext2d).
    

@Entry
@Component
struct CanvasExample2 {
  // Configure the parameters of the CanvasRenderingContext2D and OffscreenCanvasRenderingContext2D objects, including whether to enable anti-aliasing. The value true indicates that anti-aliasing is enabled.
  private settings: RenderingContextSettings = new RenderingContextSettings(true);
  private context: CanvasRenderingContext2D = new CanvasRenderingContext2D(this.settings);
  // Create an OffscreenCanvas object. width indicates the width of the offscreen canvas, and height indicates the height of the offscreen canvas. OffscreenCanvasRenderingContext2D handles offscreen graphics rendering.
  private offCanvas: OffscreenCanvas = new OffscreenCanvas(600, 600);

  build() {
    Flex({ direction: FlexDirection.Column, alignItems: ItemAlign.Center, justifyContent: FlexAlign.Center }) {
      Canvas(this.context)
        .width('100%')
        .height('100%')
        .backgroundColor('#F5DC62')
        .onReady(() => {
          let offContext = this.offCanvas.getContext('2d', this.settings);
          // You can draw content here.
          offContext.strokeRect(50, 50, 200, 150);
          // Draw the offscreen-rendered image on the common canvas.
          let image = this.offCanvas.transferToImageBitmap();
          this.context.transferFromImageBitmap(image);
        })
    }
    .width('100%')
    .height('100%')
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/GONw3y_vTGeAKPcEz1B4JA/en-us_image_0000002568764565.jpg?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061938Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=96074E6BFCA61B4E40C23975E974F8750D2DB300D915E6A88F9CD3CE6499F38D)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/EeEZ8PvgRce6h6Sc44OQPg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061938Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=7148A544828439EB9F25370BE48277B81C8E7381A0B68E969BEE1413FBAA1187)

The APIs called for drawing on the canvas through the **CanvasRenderingContext2D** and **OffscreenCanvasRenderingContext2D** objects are the same. Unless otherwise specified, the value unit of the parameters in these APIs is vp.

-   Before loading the Lottie animation on the canvas, download the Lottie as follows:

import lottie from '@ohos/lottie'

For details about the APIs, see [lottie](https://gitcode.com/openharmony-tpc/lottieArkTS).

#### Initializing the Canvas Component

**onReady(event: () => void)** is the event callback when the **Canvas** component initialization is complete. After this event is called, the determined width and height of the **Canvas** component can be obtained. The **CanvasRenderingContext2D** and **OffscreenCanvasRenderingContext2D** objects can then be used to call related APIs to draw graphics.

Canvas(this.context)
  .width('100%')
  .height('100%')
  .backgroundColor('#F5DC62')
  .onReady(() => {
    this.context.fillStyle = '#0097D4';
    this.context.fillRect(50, 50, 100, 100);
  })

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/IK60eERWQlKO6WRnsATcHw/en-us_image_0000002537764840.jpg?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061938Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=CBACB7DB6FCE7D47ECFB4E96047828FD3652030BD8D873B9FE823F50813E7AC5)

#### Canvas Component Drawing Modes

After **onReady()** is invoked, you can use the **Canvas** component for drawing. Alternatively, you can separately define the **Path2d** object to build an ideal path without the **Canvas** component and **onReady()** lifecycle callback, and then use the **Canvas** component for drawing after **onReady()** is invoked.

-   Use the **CanvasRenderingContext2D** object to call related APIs for drawing.

Canvas(this.context)
  .width('100%')
  .height('100%')
  .backgroundColor('#F5DC62')
  .onReady(() => {
    this.context.beginPath();
    this.context.moveTo(50, 50);
    this.context.lineTo(280, 160);
    this.context.stroke();
  })

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/7AIt1mGUStu5qTfQF33VJA/en-us_image_0000002537924780.jpg?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061938Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=8D8597831E0DCB1CB908C30CC8E813863726CCBAE2333D5AC9429D96C053A8EB)

-   Define an individual **path2d** object to build an ideal path, and then call the **stroke** or **fill** API of the **CanvasRenderingContext2D** and **OffscreenCanvasRenderingContext2D** objects to draw the path. For details, see [Path2D](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-components-canvas-path2d).

Canvas(this.context2)
  .width('100%')
  .height('100%')
  .backgroundColor('#F5DC62')
  .onReady(() => {
    let region = new Path2D();
    region.arc(100, 75, 50, 0, 6.28);
    this.context2.stroke(region);
  })

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/VWosfYi3RMqtCZvbDj9Anw/en-us_image_0000002568684557.jpg?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061938Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=764FF520BD612316E49D7AAA9F88FD5D87E6A97C957C0626FADDB61D11A22850)

#### Common Usage of the Canvas Component

**OffscreenCanvasRenderingContext2D** and **CanvasRenderingContext2D** provide a large number of attributes and methods, which can be used to draw text and graphics and process pixels. They are the core of the **Canvas** component. Common APIs include [fill](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-canvasrenderingcontext2d#fill), [clip](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-canvasrenderingcontext2d#clip), and [stroke](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-canvasrenderingcontext2d#stroke). In addition, attributes such as [fillStyle](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-canvasrenderingcontext2d#fillstyle), [globalAlpha](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-canvasrenderingcontext2d#globalalpha), and [strokeStyle](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-canvasrenderingcontext2d#strokestyle) are provided to spruce up the graphics. This topic describes typical usage of the canvas.

-   Drawing basic shapes
    
    You can draw a basic shape by calling APIs such as [arc](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-canvasrenderingcontext2d#arc), [ellipse](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-canvasrenderingcontext2d#ellipse), and [rect](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-canvasrenderingcontext2d#rect).
    

Canvas(this.context)
  .width('100%')
  .height('100%')
  .backgroundColor('#F5DC62')
  .onReady(() => {
    // Draw a rectangle.
    this.context.beginPath();
    this.context.rect(100, 50, 100, 100);
    this.context.stroke();
    // Draw a circle on the canvas.
    this.context.beginPath();
    this.context.arc(150, 250, 50, 0, 6.28);
    this.context.stroke();
    // Draw an oval on the canvas.
    this.context.beginPath();
    this.context.ellipse(150, 450, 50, 100, Math.PI \* 0.25, Math.PI \* 0, Math.PI \* 2);
    this.context.stroke();
  })

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/2HiQgYOmTWGaZGFdjWA84Q/en-us_image_0000002568764567.jpg?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061938Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=7F0EAF27619B48062AE54C708A412194763A4286361787E2EBEC2852F58CA0D0)

-   Drawing text
    
    You can use APIs such as [fillText](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-canvasrenderingcontext2d#filltext) and [strokeText](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-canvasrenderingcontext2d#stroketext) to draw text. In the example, the **font** attribute is set to a bold, 50 px high "sans-serif" font. The **fillText** API is used to draw the text "Hello World!" at the position (50, 100). In addition, the **strokeText** API is used to draw the outline of the text "Hello World!" at the position (50, 150) with a red stroke style and a line width of 2.
    

Canvas(this.context)
  .width('100%')
  .height('100%')
  .backgroundColor('#F5DC62')
  .onReady(() => {
    // Draw filled text on the canvas.
    this.context.font = '50px bolder sans-serif';
    this.context.fillText('Hello World!', 50, 100);
    // Draw a text stroke on the canvas.
    this.context.strokeStyle = '#ff0000';
    this.context.lineWidth = 2;
    this.context.font = '50px bolder sans-serif';
    this.context.strokeText('Hello World!', 50, 150);
  })

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/K1gY2A1pTuqBq88D_JPoNg/en-us_image_0000002537764842.jpg?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061938Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=073CF77A4C049331F5691212A68D9873995C805EF2A009C65CE045ED03068CA5)

-   Drawing a text border
    
    Use the [measureText](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-canvasrenderingcontext2d#measuretext) API to calculate the text width and height for precise border placement. In the example, **textBaseline** is set to **'top'**, the font is set to a 30-pixel "monospace" font, and the width and height of the text are measured using **measureText**. Then, the **fillText** API is called to draw the text "Hello World!" at (20, 100), and the **strokeRect** API is called to draw a border of the corresponding dimensions at the same position using the measured width and height. Next, the font is set to a bold 60-pixel "sans-serif" font, the width and height of the text are measured again using **measureText**, then the **fillText** API is called to draw the text "Hello World!" at (20, 150), and the **strokeRect** API is called to draw a border of the corresponding dimensions at the same position.
    

// xxx.ets
@Entry
@Component
struct CanvasComponentTextBorder {
  drawText: string = 'Hello World'
  private settings: RenderingContextSettings = new RenderingContextSettings(true);
  private context: CanvasRenderingContext2D = new CanvasRenderingContext2D(this.settings);

  build() {
    Flex({ direction: FlexDirection.Column, alignItems: ItemAlign.Center, justifyContent: FlexAlign.Center }) {
      Canvas(this.context)
        .width('100%')
        .height('100%')
        .backgroundColor('#F5DC62')
        .onReady(() => {
          // Set the horizontal alignment mode of the text to 'top'.
          this.context.textBaseline = 'top';
          // Set the font size to 30 px and the font family to monospace.
          this.context.font = '30px monospace';
          let textWidth = this.context.measureText(this.drawText).width;
          let textHeight = this.context.measureText(this.drawText).height;
          this.context.fillText(this.drawText, 20, 100);
          this.context.strokeRect(20, 100, textWidth, textHeight);
          // Set the font weight to bold, font size to 60 px, and font family to sans-serif.
          this.context.font = 'bold 60px sans-serif';
          textWidth = this.context.measureText(this.drawText).width;
          textHeight = this.context.measureText(this.drawText).height;
          this.context.fillText(this.drawText, 20, 150);
          this.context.strokeRect(20, 150, textWidth, textHeight);
        })
    }
    .width('100%')
    .height('100%')
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/4JJ1cXNIQ9OJh_BvDrM4Dw/en-us_image_0000002537924782.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061938Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=350B936258BEAD159C30D728D15E23B6902CED820C7807E8B22DBEF5F9B50725)

-   Drawing text with a custom font
    
    Obtain the application's global font manager instance via [getGlobalInstance](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-graphics-text#getglobalinstance), which is available since API version 20. Then, use the [loadFontSync](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-graphics-text#loadfontsync) API to load a custom font from the specified path, and set the font style for text drawing via the [font](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-canvasrenderingcontext2d#font) API. Subsequently, draw text using APIs such as [fillText](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-canvasrenderingcontext2d#filltext) and [strokeText](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-canvasrenderingcontext2d#stroketext).
    

import { text } from '@kit.ArkGraphics2D';

@Entry
@Component
struct CustomFont {
  private settings: RenderingContextSettings = new RenderingContextSettings(true);
  private context: CanvasRenderingContext2D = new CanvasRenderingContext2D(this.settings);

  build() {
    Flex({ direction: FlexDirection.Column, alignItems: ItemAlign.Center, justifyContent: FlexAlign.Center }) {
      Canvas(this.context)
        .width('100%')
        .height('100%')
        .backgroundColor('#F5DC62')
        .onReady(() => {
          // Load a custom font.
          let fontCollection = text.FontCollection.getGlobalInstance();
          fontCollection.loadFontSync('customFont', $rawfile('customFont.ttf'));
          this.context.font = '30vp customFont';
          this.context.fillText('Hello World!', 20, 50);
          this.context.strokeText('Hello World!', 20, 100);
        })
    }
    .width('100%')
    .height('100%')
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/U_faUGxvS6Gul7cVTvbp4A/en-us_image_0000002568684559.jpeg?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061938Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=1B605F12A95AB62D96C4E540452DC6CA6BA12F704C7712D32E727754073F1490)

-   Draw images and processes image pixel information.
    
    You can draw an image by calling APIs such as [drawImage](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-canvasrenderingcontext2d#drawimage) and [putImageData](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-canvasrenderingcontext2d#putimagedata). You can also process image pixel information by calling APIs such as [createImageData](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-canvasrenderingcontext2d#createimagedata), [getPixelMap](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-canvasrenderingcontext2d#getpixelmap), and [getImageData](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-canvasrenderingcontext2d#getimagedata).
    

@Entry
@Component
struct CanvasComponentDrawingPictureAndImagePixel {
  private settings: RenderingContextSettings = new RenderingContextSettings(true);
  private context: CanvasRenderingContext2D = new CanvasRenderingContext2D(this.settings);
  private offCanvas: OffscreenCanvas = new OffscreenCanvas(600, 600);
  // Replace "/common/images/image.png" with the image resource file you use.
  private img: ImageBitmap = new ImageBitmap('/common/images/image.png');

  build() {
    Flex({ direction: FlexDirection.Column, alignItems: ItemAlign.Center, justifyContent: FlexAlign.Center }) {
      Canvas(this.context)
        .width('100%')
        .height('100%')
        .backgroundColor('#F5DC62')
        .onReady(() => {
          let offContext = this.offCanvas.getContext('2d', this.settings);
          // Use the drawImage API to draw an image in the area with the width and height of 130 starting from (0, 0).
          offContext.drawImage(this.img, 0, 0, 130, 130);
          // Use the getImageData API to obtain the image data with the width and height of 130 starting from (50, 50).
          let imageData = offContext.getImageData(50, 50, 130, 130);
          // Use the putImageData API to draw the obtained image data in the area starting from (150, 150).
          offContext.putImageData(imageData, 150, 150);
          // Draw the offscreen drawing content to the canvas.
          let image = this.offCanvas.transferToImageBitmap();
          this.context.transferFromImageBitmap(image);
        })
    }
    .width('100%')
    .height('100%')
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/JQGk8EcbRn68AFLO0yU19w/en-us_image_0000002568764569.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061938Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=B8722759E50648D19DA662D776C97D2896950933F9AC741E0D4565DB95EA9977)

-   Other usage
    
    **Canvas** also provides other usage. For example, regarding [CanvasGradient](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-components-canvas-canvasgradient), you can create a linear gradient with [createLinearGradient](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-canvasrenderingcontext2d#createlineargradient) or create a radial gradient with [createRadialGradient](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-canvasrenderingcontext2d#createradialgradient), among others.
    

Canvas(this.context)
  .width('100%')
  .height('100%')
  .backgroundColor('#F5DC62')
  .onReady(() => {
    // Create a CanvasGradient object with radial gradient colors.
    let grad = this.context.createRadialGradient(200, 200, 50, 200, 200, 200);
    // Set the gradient color stop for the CanvasGradient object, including the offset and colors.
    grad.addColorStop(0.0, '#E87361');
    grad.addColorStop(0.5, '#FFFFF0');
    grad.addColorStop(1.0, '#BDDB69');
    // Fill the rectangle with the CanvasGradient object.
    this.context.fillStyle = grad;
    this.context.fillRect(0, 0, 400, 400);
  })

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/yRZ7BHthSJ6bVRF0kfCJ3w/en-us_image_0000002537764844.jpg?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061938Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=FD9224C8B5C559EA3AD296518C1DB6CC96244AC761D7420F7CC7E901BD039D91)

#### Driving Canvas Refresh with State Variables

State variables can trigger canvas refreshes. By listening for data changes with @Watch and binding it to a custom **draw()** method, the method bound by @Watch will execute the drawing logic, causing the canvas to refresh.

@Entry
@Component
struct CanvasContentUpdate {
  private settings: RenderingContextSettings = new RenderingContextSettings(true);
  private context: CanvasRenderingContext2D = new CanvasRenderingContext2D(this.settings);
  @State @Watch('draw')content: string = 'Hello World';

  draw() {
    this.context.clearRect(0, 0, 400, 200); // Clear the canvas content.
    this.context.fillText(this.content, 50, 100); // Redraw the canvas content.
  }

  build() {
    Column() {
      Canvas(this.context)
        .width('100%')
        .height('25%')
        .backgroundColor('rgb(39, 135, 217)')
        .onReady(() => {
          this.context.font = '65px sans-serif';
          this.context.fillText(this.content, 50, 100);
        })
      TextInput({
        text:$$this.content // When the content in the text input box is modified, the state variable update will drive the canvas refresh.
      })
        .fontSize(35)
    }
    .width('100%')
    .height('100%')
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/-xjtimXBT72pNWRGznoi9w/en-us_image_0000002537924784.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061938Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=FDA402155073B72F30C5F289E9E389EF200A9D35911A9553EFCF2922EAFE00FA)

#### Controlling Canvas Rendering Based on Component Visibility

To improve performance and avoid unnecessary rendering, you can listen for **Canvas** component visibility using the following approaches:

-   Using the [setOnVisibleAreaApproximateChange](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-uicommonevent#setonvisibleareaapproximatechange) API, available since API version 13
    
    import { ColorMetrics } from '@kit.ArkUI';
    
    @Entry
    @Component
    struct Page {
      private canvasContext: CanvasRenderingContext2D = new CanvasRenderingContext2D()
      private timerId: number = -1;
    
      drawRandomCircle(): void {
        let center: \[number, number\] = \[Math.random() \* 200 + 50, Math.random() \* 200 + 50\]
        let radius: number = Math.random() \* 20 + 10
        let color: ColorMetrics =
          ColorMetrics.rgba(Math.floor(Math.random() \* 255), Math.floor(Math.random() \* 255),
            Math.floor(Math.random() \* 255))
    
        // Clear the previous content and canvas state.
        this.canvasContext.reset()
    
        // Start drawing.
        this.canvasContext.fillStyle = color.color
        let path: Path2D = new Path2D()
        path.ellipse(center\[0\], center\[1\], radius, radius, 0, 0, Math.PI \* 2)
        this.canvasContext.fill(path)
      }
    
      build() {
        Flex({ direction: FlexDirection.Column, alignItems: ItemAlign.Center, justifyContent: FlexAlign.Center }) {
          Canvas(this.canvasContext)
            .width(300)
            .height(300)
            .onReady(() => {
              let frameNode = this.canvasContext.canvas;
              frameNode.commonEvent.setOnVisibleAreaApproximateChange({ ratios: \[0.0\] },
                (isVisible: boolean, currentRatio: number) => {
                // Canvas is not visible.
                if (!isVisible && currentRatio <= 0) {
                  clearInterval(this.timerId)
                  this.timerId = -2
                }
                // Canvas is visible.
                if (isVisible) {
                  if (this.timerId == -2) {
                    this.timerId = setInterval(() => {
                      this.drawRandomCircle()
                    }, 500)
                  }
                }
              })
            })
          Button("draw sth")
            .onClick(() => {
              if (this.timerId < 0) {
                this.timerId = setInterval(() => {
                  this.drawRandomCircle()
                }, 500)
              }
            })
        }
        .width('100%')
        .height('100%')
      }
    }
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/pfZqOjGCQi6lK-NDVInYVg/en-us_image_0000002568684561.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061938Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=13EF0EDB97DD6E4821D6AC0A527C425E6C5C9CD29BF768D9006A562853FCA6D7)
    
-   Using the [onVisibleAreaApproximateChange](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-component-visible-area-change-event#onvisibleareaapproximatechange17) API, available since API version 17
    
    import { ColorMetrics } from '@kit.ArkUI';
    
    @Entry
    @Component
    struct Page {
      private canvasContext: CanvasRenderingContext2D = new CanvasRenderingContext2D()
      private timerId: number = -1;
    
      drawRandomCircle(): void {
        let center: \[number, number\] = \[Math.random() \* 200 + 50, Math.random() \* 200 + 50\]
        let radius: number = Math.random() \* 20 + 10
        let color: ColorMetrics =
          ColorMetrics.rgba(Math.floor(Math.random() \* 255), Math.floor(Math.random() \* 255),
            Math.floor(Math.random() \* 255))
    
        // Clear the previous content and canvas state.
        this.canvasContext.reset()
    
        // Start drawing.
        this.canvasContext.fillStyle = color.color
        let path: Path2D = new Path2D()
        path.ellipse(center\[0\], center\[1\], radius, radius, 0, 0, Math.PI \* 2)
        this.canvasContext.fill(path)
      }
    
      build() {
        Flex({ direction: FlexDirection.Column, alignItems: ItemAlign.Center, justifyContent: FlexAlign.Center }) {
          Canvas(this.canvasContext)
            .width(300)
            .height(300)
            .onVisibleAreaApproximateChange({ ratios: \[0.0\] },
                (isVisible: boolean, currentRatio: number) => {
                  // Canvas is not visible.
                  if (!isVisible && currentRatio <= 0) {
                    clearInterval(this.timerId)
                    this.timerId = -2
                  }
                  // Canvas is visible.
                  if (isVisible) {
                    if (this.timerId == -2) {
                      this.timerId = setInterval(() => {
                        this.drawRandomCircle()
                      }, 500)
                    }
                  }
                })
          Button("draw sth")
            .onClick(() => {
              if (this.timerId < 0) {
                this.timerId = setInterval(() => {
                  this.drawRandomCircle()
                }, 500)
              }
            })
        }
        .width('100%')
        .height('100%')
      }
    }
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/-qxby9J4Tmqfo8v141DCpA/en-us_image_0000002568764571.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061938Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=DCC0233040D1766DD115DEFEF0C2CF73F0621062A8BA336901673F77E24E7EB2)
    

#### Example Scenario

-   Drawing regular basic shapes

@Entry
@Component
struct ClearRect {
  private settings: RenderingContextSettings = new RenderingContextSettings(true);
  private context: CanvasRenderingContext2D = new CanvasRenderingContext2D(this.settings);

  build() {
    Flex({ direction: FlexDirection.Column, alignItems: ItemAlign.Center, justifyContent: FlexAlign.Center }) {
      Canvas(this.context)
        .width('100%')
        .height('100%')
        .backgroundColor('#F5DC62')
        .onReady(() => {
          // Set the fill color to blue.
          this.context.fillStyle = '#0097D4';
          // Take (50, 50) as the upper left corner and draw a rectangle with the width and height of 200.
          this.context.fillRect(50, 50, 200, 200);
          // Use (70, 70) as the upper left corner and clear the area with the width of 150 and height of 100.
          this.context.clearRect(70, 70, 150, 100);
        })
    }
    .width('100%')
    .height('100%')
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/E4m45xNbRBuYVOMlAUuO3A/en-us_image_0000002537764846.jpg?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061938Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=8FFD46FB6093AF8930DCE2A1BFB7A122589D9634FFF45A30F2A8D259C7E9B75B)

-   Drawing custom graphics

@Entry
@Component
struct Path2d {
  private settings: RenderingContextSettings = new RenderingContextSettings(true);
  private context: CanvasRenderingContext2D = new CanvasRenderingContext2D(this.settings);

  build() {
    Row() {
      Column() {
        Canvas(this.context)
          .width('100%')
          .height('100%')
          .backgroundColor('#F5DC62')
          .onReady(() => {
            // Use the Path2D API to create a pentagon.
            let path = new Path2D();
            path.moveTo(150, 50);
            path.lineTo(50, 150);
            path.lineTo(100, 250);
            path.lineTo(200, 250);
            path.lineTo(250, 150);
            path.closePath();
            // Set the fill color to blue.
            this.context.fillStyle = '#0097D4';
            // Draw the pentagon described by Path2D in the canvas in fill mode.
            this.context.fill(path);
          })
      }
      .width('100%')
    }
    .height('100%')
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/Thd8kJX7RXqcoP7kkaTO9w/en-us_image_0000002537924786.jpg?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061938Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=963DFD231AD34DE59A9030378FCAB9786D115A9CB8FA66439470B19D5272BA67)

-   Drawing an interactive cursor
    
    You can set the cursor position using the [beginPath](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-canvasrenderingcontext2d#beginpath), [moveTo](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-canvasrenderingcontext2d#moveto), [lineTo](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-canvasrenderingcontext2d#lineto), and [arc](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-canvasrenderingcontext2d#arc) APIs, draw the cursor using the [stroke](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-canvasrenderingcontext2d#stroke) and [fill](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-canvasrenderingcontext2d#fill) APIs, and use @Watch to listen for the cursor press state and position changes, and bind a custom **drawCursor()** API. When the cursor is dragged, the method bound by @Watch executes the drawing logic, calculating and updating the cursor's color and position.
    

@Entry
@Component
struct CursorMoving {
  // Listen for press state changes to refresh the cursor color.
  @State @Watch('drawCursor') isTouchDown: boolean = false;
  // Listen for position changes to refresh the page.
  @State @Watch('drawCursor') cursorPosition: RectPosition = {
    x: 0,
    y: 0,
    width: 0,
    height: 0,
  };
  private settings: RenderingContextSettings = new RenderingContextSettings(true);
  private canvasContext: CanvasRenderingContext2D = new CanvasRenderingContext2D(this.settings);
  private sw: number = 360; // Fixed canvas width.
  private sh: number = 270; // Fixed canvas height.
  private cursorWH: number = 50; // Width and height of the cursor area.
  private dashedLineW: number = 7; // Width and height of the cursor.
  private arcRadius: number = 6; // Radius of the cursor circle center.
  private isReadyMove: boolean = false;
  private touchPosition: Position = {
    x: 0,
    y: 0,
  };
  private cursorCenterPosition: Position = {
    x: 0,
    y: 0,
  };

  build() {
    Column() {
      // Draw the cursor.
      Canvas(this.canvasContext)
        .width(this.sw)
        .height(this.sh)
        .backgroundColor('#D5D5D5')
        .onReady(() => {
          this.cursorPosition.x = (this.sw - this.cursorWH) / 2;
          this.cursorPosition.y = (this.sh - this.cursorWH) / 2;
          this.cursorPosition.width = this.cursorWH;
          this.cursorPosition.height = this.cursorWH;
          this.cursorCenterPosition = {
            x: this.cursorPosition.x + this.cursorPosition.width / 2,
            y: this.cursorPosition.y + this.cursorPosition.height / 2
          };
          this.drawCursor();
        })
        .onTouch(event => {
          if (event.type === TouchType.Down) {
            this.isReadyMove = this.isTouchCursorArea(event.touches\[0\]);
            if (this.isReadyMove) {
              this.isTouchDown = true;
            }

            this.touchPosition = {
              x: event.touches\[0\].displayX,
              y: event.touches\[0\].displayY
            };
          } else if (event.type === TouchType.Move) {
            if (this.isReadyMove) {
              let moveX = event.changedTouches\[0\].displayX - this.touchPosition.x;
              let moveY = event.changedTouches\[0\].displayY - this.touchPosition.y;
              this.touchPosition = {
                x: event.changedTouches\[0\].displayX,
                y: event.changedTouches\[0\].displayY
              };
              this.cursorPosition.x += moveX;
              this.cursorPosition.y += moveY;

              this.cursorCenterPosition = {
                x: this.cursorPosition.x + this.cursorPosition.width / 2,
                y: this.cursorPosition.y + this.cursorPosition.height / 2
              };
              // Define constraints for the position of the cursor area center.
              if (this.cursorCenterPosition.x < 0) {
                this.cursorPosition.x = -this.cursorPosition.width / 2;
              }
              if (this.cursorCenterPosition.y < 0) {
                this.cursorPosition.y = -this.cursorPosition.height / 2;
              }
              if (this.cursorCenterPosition.x > this.sw) {
                this.cursorPosition.x = this.sw - this.cursorPosition.width / 2;
              }
              if (this.cursorCenterPosition.y > this.sh) {
                this.cursorPosition.y = this.sh - this.cursorPosition.height / 2;
              }
            }
          } else {
            this.isTouchDown = false;
          }
        });
    }
    .height('100%')
    .width('100%')
    .justifyContent(FlexAlign.Center)
  }

  // Draw the cursor frame.
  drawCursor() {
    // Calculate the four points of the diamond.
    let positionL: Position = { x: this.cursorPosition.x, y: this.cursorPosition.y + this.cursorPosition.height / 2 };
    let positionT: Position = { x: this.cursorPosition.x + this.cursorPosition.width / 2, y: this.cursorPosition.y };
    let positionR: Position = {
      x: this.cursorPosition.x + this.cursorPosition.width,
      y: this.cursorPosition.y + this.cursorPosition.height / 2
    };
    let positionB: Position = {
      x: this.cursorPosition.x + this.cursorPosition.width / 2,
      y: this.cursorPosition.y + this.cursorPosition.height
    };
    let lineWidth = 2;
    this.canvasContext.clearRect(0, 0, this.sw, this.sh);
    this.canvasContext.lineWidth = lineWidth;
    this.canvasContext.strokeStyle = this.isTouchDown ? '#ff1a5cae' : '#ffffffff';

    // Draw the four corners.
    this.canvasContext.beginPath();
    this.canvasContext.moveTo(positionL.x + this.dashedLineW, positionL.y - this.dashedLineW);
    this.canvasContext.lineTo(positionL.x, positionL.y);
    this.canvasContext.lineTo(positionL.x + this.dashedLineW, positionL.y + this.dashedLineW);

    this.canvasContext.moveTo(positionT.x - this.dashedLineW, positionT.y + this.dashedLineW);
    this.canvasContext.lineTo(positionT.x, positionT.y);
    this.canvasContext.lineTo(positionT.x + this.dashedLineW, positionT.y + this.dashedLineW);

    this.canvasContext.moveTo(positionR.x - this.dashedLineW, positionR.y - this.dashedLineW);
    this.canvasContext.lineTo(positionR.x, positionR.y);
    this.canvasContext.lineTo(positionR.x - this.dashedLineW, positionR.y + this.dashedLineW);

    this.canvasContext.moveTo(positionB.x - this.dashedLineW, positionB.y - this.dashedLineW);
    this.canvasContext.lineTo(positionB.x, positionB.y);
    this.canvasContext.lineTo(positionB.x + this.dashedLineW, positionB.y - this.dashedLineW);

    this.canvasContext.stroke();

    // Draw the center circle.
    this.canvasContext.beginPath();
    this.canvasContext.strokeStyle = this.isTouchDown ? '#ff1a5cae' : '#ff9ba59b';
    this.canvasContext.fillStyle = this.isTouchDown ? '#ff1a5cae' : '#ff9ba59b';
    this.canvasContext.arc(this.cursorPosition.x + this.cursorPosition.width / 2,
      this.cursorPosition.y + this.cursorPosition.width / 2, this.arcRadius, 0, 2 \* Math.PI);
    this.canvasContext.fill();
    this.canvasContext.stroke();

    //Draw the four lines.
    this.canvasContext.beginPath();
    this.canvasContext.lineWidth = 0.7;
    this.canvasContext.moveTo(positionL.x, positionL.y);
    this.canvasContext.lineTo(0, positionL.y);

    this.canvasContext.moveTo(positionT.x, positionT.y);
    this.canvasContext.lineTo(positionT.x, 0);

    this.canvasContext.moveTo(positionR.x, positionR.y);
    this.canvasContext.lineTo(this.sw, positionR.y);

    this.canvasContext.moveTo(positionB.x, positionB.y);
    this.canvasContext.lineTo(positionB.x, this.sh);

    this.canvasContext.stroke();
  }

  // Check whether the click position is within the diamond.
  isTouchCursorArea(touch: TouchObject) {
    let tempLength = Math.sqrt((touch.x - this.cursorCenterPosition.x) \* (touch.x - this.cursorCenterPosition.x) +
      (touch.y - this.cursorCenterPosition.y) \* (touch.y - this.cursorCenterPosition.y));
    if (tempLength < (this.cursorWH / 2 / 1.414)) {
      return true;
    }
    return false;
  }
}

export interface RectPosition {
  x: number;
  y: number;
  height: number;
  width: number;
};

export interface Position {
  x: number;
  y: number;
};

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/rVURnWuVST2UKT89VsWR6A/en-us_image_0000002568684563.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061938Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=30B3A2AA8AD6C2246B2D3FC30930AAA2E7460D8D8921BA29E54A973E58ECA70E)

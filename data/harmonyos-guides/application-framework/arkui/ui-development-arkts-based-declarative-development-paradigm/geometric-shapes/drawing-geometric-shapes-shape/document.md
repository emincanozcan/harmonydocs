# Drawing Geometric Shapes (Shape)

The drawing components are used to draw graphs on the page. The **Shape** component serves as the parent container for all drawing components, and its attributes are common attributes supported by every drawing component. For details, see [Shape](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-drawing-components-shape).

#### Creating a Drawing Component

You can create a drawing component through either of the following approaches:

-   Using the **Shape** component as the parental container: This can implement SVG-like effects. The API syntax is as follows:
    
    Shape(value?: PixelMap)
    
    The optional **value** parameter specifies the drawing target. When it is provided, graphics are rendered to the specified **PixelMap** object. If it is omitted, drawing occurs in the current rendering target.
    
    Shape() {
      Rect().width(300).height(50)
    }
    
-   Using a standalone drawing component for a specific geometric shape. Seven shapes are supported: [Circle](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-drawing-components-circle), [Ellipse](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-drawing-components-ellipse), [Line](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-drawing-components-line), [Polyline](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-drawing-components-polyline), [Polygon](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-drawing-components-polygon), [Path](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-drawing-components-path), and [Rect](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-drawing-components-rect). The following uses the **Circle** API as an example:
    
    Circle(value?: { width?: string | number, height?: string | number })
    
    This API draws a circle where the diameter is determined by the smaller of the width and height values.
    
    Circle({ width: 150, height: 150 })
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/LzW-Jph4ROWJVmgNLdKwMA/en-us_image_0000002568764477.jpg?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061936Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=9C4017F1131C55CFCD7E9B057C30EE01B0DB158582DECF6871A2ECF1A8CFCA8E)
    

#### Shape Viewport

viewPort(value: { x?: number | string, y?: number | string, width?: number | string, height?: number | string })

Creates a viewport, which is a rectangle in the user space that maps to the view boundary established for the associated SVG element. Among the four optional parameters, **x** and **y** represent the coordinates of the upper left corner of the viewport, and **width** and **height** represent the size of the viewport.

The following examples demonstrate how to use **viewPort**:

-   Scaling graphics with **viewPort**:
    
    class Tmp {
      public x: number = 0;
      public y: number = 0;
      public width: number = 75;
      public height: number = 75;
    }
    
    class TmpOne {
      public x: number = 0;
      public y: number = 0;
      public width: number = 300;
      public height: number = 300;
    }
    
    @Entry
    @Component
    struct ViewPort1 {
      viep: Tmp = new Tmp();
      viep1: TmpOne = new TmpOne();
    
      build() {
        Column() {
          // Draw a circle whose width and height are both 75.
          // Replace $r('app.string.OriginalSizeCircle') with the actual resource file. In this example, the value in the resource file is "Original-size Circle component."
          Text($r('app.string.OriginalSizeCircle')).margin({ top: 20 })
          Circle({ width: 75, height: 75 }).fill('rgb(39, 135, 217)')
    
          Row({ space: 10 }) {
            Column() {
              // Create a Shape component with a 150 × 150 size and yellow background. Set the viewport to 75 x 75.
              // Fill the viewport with a blue rectangle and draw a 75-diameter circle in the viewport.
              // After the drawing is complete, the viewport is scaled up to match the component size.
              // Replace $r('app.string.EnlargedCircle') with the actual resource file. In this example, the value in the resource file is "Enlarged Circle component within the shape."
              Text($r('app.string.EnlargedCircle'))
              Shape() {
                Rect().width('100%').height('100%').fill('rgb(39, 135, 217)')
                Circle({ width: 75, height: 75 }).fill('rgb(213, 213, 213)')
              }
              .viewPort(this.viep)
              .width(150)
              .height(150)
              .backgroundColor('rgb(23, 169, 141)')
            }
    
            Column() {
              // Create a Shape component with a 150 × 150 size and yellow background. Set the viewport to 300 × 300.
              // Fill the viewport with a green rectangle and draw a 75-diameter circle in the viewport.
              // After the drawing is complete, the viewport is scaled down to match the component size.
              // Replace $r('app.string.ShrunkCircle') with the actual resource file. In this example, the value in the resource file is "Reduced Circle component within the shape."
              Text($r('app.string.ShrunkCircle'))
              Shape() {
                Rect().width('100%').height('100%').fill('rgb(213, 213, 213)')
                Circle({ width: 75, height: 75 }).fill('rgb(39, 135, 217)')
              }
              .viewPort(this.viep1)
              .width(150)
              .height(150)
              .backgroundColor('rgb(23, 169, 141)')
            }
          }
        }
      }
    }
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/B7KVj4dYT-GIBBqMGVwzQA/en-us_image_0000002537764752.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061936Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=7EC3A4BD0F49D2864507305BE58F12A26629197EC36985B61DFDD45586BD8A22)
    
-   Create a **Shape** component with a 300 × 300 size and yellow background. Set the viewport to 300 × 300. Fill the viewport with a blue rectangle and draw a 75-radius circle in the viewport.
    
    class TmpTwo {
      public x: number = 0;
      public y: number = 0;
      public width: number = 300;
      public height: number = 300;
    }
    
    @Entry
    @Component
    struct ViewPort2 {
      viep: TmpTwo = new TmpTwo();
    
      build() {
        Column() {
          Shape() {
            Rect().width('100%').height('100%').fill('#0097D4')
            Circle({ width: 150, height: 150 }).fill('#E87361')
          }
          .viewPort(this.viep)
          .width(300)
          .height(300)
          .backgroundColor('#F5DC62')
        }
      }
    }
    
    !\[viewport (2)\](figures/viewport (2).jpg)
    
-   Create a **Shape** component with a 300 × 300 size and yellow background. Set the viewport to 300 × 300. Fill the viewport with a blue rectangle and draw a 75-radius circle in the viewport. Then, apply a translation of 150 units right and 150 units down to the viewport.
    
    class TmpThree {
      public x: number = -150;
      public y: number = -150;
      public width: number = 300;
      public height: number = 300;
    }
    
    @Entry
    @Component
    struct ViewPort3 {
      viep: TmpThree = new TmpThree();
    
      build() {
        Column() {
          Shape() {
            Rect().width('100%').height('100%').fill('#0097D4')
            Circle({ width: 150, height: 150 }).fill('#E87361')
          }
          .viewPort(this.viep)
          .width(300)
          .height(300)
          .backgroundColor('#F5DC62')
        }
      }
    }
    
    !\[viewport (3)\](figures/viewport (3).jpg)
    

#### Setting Styles

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/czm384C-SM62cwg4DEBWpQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061936Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=C823E897BD777BE461F5BC579B92475E4923DD915A0ADE5B30932A746F743673)

The example uses the **commands** parameter to define the path. For detailed syntax rules of this parameter, see [SVG Path Syntax](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-drawing-components-path#svg-path-syntax).

You can customize the component style by setting various style attributes.

-   Use the [fill](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-drawing-components-path#fill) attribute to set the fill color of the component.
    
    Path()
      .width(100)
      .height(100)
      .commands('M150 0 L300 300 L0 300 Z')
      .fill('#E87361')
      .strokeWidth(0)
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/bPxl_vQYSd2VWjlOyiANDQ/en-us_image_0000002537924692.jpg?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061936Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=511F8A4305349E3E69FC913A9FF1E7FCFE38CC1B0DD9A626859EC7716C323AF8)
    
-   Use the [stroke](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-drawing-components-path#stroke) attribute to set the stroke color.
    
    Path()
      .width(100)
      .height(100)
      .fillOpacity(0)
      .commands('M150 0 L300 300 L0 300 Z')
      .stroke(Color.Red)
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/RG0VMq7SSZWZQ5yRGzBO8g/en-us_image_0000002568684469.jpg?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061936Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=C82814253343DF3365B8858D3F4DA29A61E129DFB614352069C8D3E1E68C1247)
    
-   Use the [strokeOpacity](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-drawing-components-path#strokeopacity) attribute to control stroke opacity.
    
    Path()
      .width(100)
      .height(100)
      .fillOpacity(0)
      .commands('M150 0 L300 300 L0 300 Z')
      .stroke(Color.Red)
      .strokeWidth(10)
      .strokeOpacity(0.2)
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/VW_I9ttURlmZydcKHGukbg/en-us_image_0000002568764479.jpg?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061936Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=15E87030899139B862EA5E001D28909F5C6611D9F33E1A6599ACCC2B4BA0985C)
    
-   Use [strokeLineJoin](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-drawing-components-polyline#strokelinejoin) to define the join style of the stroke. Available options include **Bevel**, **Miter**, and **Round**.
    
    Polyline()
      .width(100)
      .height(100)
      .fillOpacity(0)
      .stroke(Color.Red)
      .strokeWidth(8)
      .points(\[\[20, 0\], \[0, 100\], \[100, 90\]\])
      // Set the join style of the stroke to Round.
      .strokeLineJoin(LineJoinStyle.Round)
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/tT3HFLArSH6HL6JYnjUv5A/en-us_image_0000002537764754.jpg?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061936Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=13DAE0C494EFE78EE8DF3047E336FFD2055A8703730B17B694E6D91365B0EF9C)
    
-   Use [strokeMiterLimit](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-drawing-components-polyline#strokemiterlimit) to set the maximum ratio between the miter length and stroke width.
    
    The miter length represents the distance from the outer corner point to the inner corner point, while the stroke width is defined by the [strokeWidth](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-drawing-components-polyline#strokewidth) attribute.
    
    **strokeMiterLimit** requires values greater than or equal to 1 and takes effect when[strokeLineJoin](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-drawing-components-polyline#strokelinejoin) is set to **LineJoinStyle.Miter**.
    
    Polyline()
      .width(100)
      .height(100)
      .fillOpacity(0)
      .stroke(Color.Red)
      .strokeWidth(10)
      .points(\[\[20, 0\], \[20, 100\], \[100, 100\]\])
      // Set the join style of the stroke to Miter.
      .strokeLineJoin(LineJoinStyle.Miter)
      // Set the maximum ratio between the miter length and stroke width.
      .strokeMiterLimit(1/Math.sin(45))
    Polyline()
      .width(100)
      .height(100)
      .fillOpacity(0)
      .stroke(Color.Red)
      .strokeWidth(10)
      .points(\[\[20, 0\], \[20, 100\], \[100, 100\]\])
      .strokeLineJoin(LineJoinStyle.Miter)
      .strokeMiterLimit(1.42)
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/f97Dw16NTpOqf-qK8JXhJg/en-us_image_0000002537924694.jpg?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061936Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=8EAFA7442C6574EAE8EDF4747EEBB6389A8834D29A7CC3D2B41D0712EB6268C0)
    
-   Use [antiAlias](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-drawing-components-circle#antialias) to control whether to enable anti-aliasing. The default value is **true**, indicating that anti-aliasing is enabled.
    
    // Enable anti-aliasing.
    Circle()
      .width(150)
      .height(200)
      .fillOpacity(0)
      .strokeWidth(5)
      .stroke(Color.Black)
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/r4vHwMGJSmmOFJioif7vBQ/en-us_image_0000002568684471.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061936Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=92B9377CCAC2912EC54C282E9D94A04F03AF7B8AB2E4E44507D6A258C08835B9)
    
    // Disable anti-aliasing.
    Circle()
      .width(150)
      .height(200)
      .fillOpacity(0)
      .strokeWidth(5)
      .stroke(Color.Black)
      .antiAlias(false)
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/7xN2ADCmRu6TTE7c8BeJ6A/en-us_image_0000002568764481.jpg?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061936Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=811E8974C9064AF820D912C011FEAA821FAAFA149E13BC8A6DE0BD90A7A342D7)
    
-   Use [mesh](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-drawing-components-shape#mesh8) to set the mesh effect, applying localized image deformation.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/Ag8bfK_iQu-E_D_pnshQ0Q/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061936Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=15F0C9FA4616E159AA03530C235FF3783112788B58F6A7186658F701BC400F3E)
    
    The example uses the **commands** parameter to define the path. For detailed syntax rules of this parameter, see [SVG Path Syntax](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-drawing-components-path#svg-path-syntax).
    
    import { FrameNode, NodeController, RenderNode } from '@kit.ArkUI';
    import { image } from '@kit.ImageKit';
    import { drawing } from '@kit.ArkGraphics2D';
    
    let offCanvas: OffscreenCanvas = new OffscreenCanvas(150, 150);
    let ctx = offCanvas.getContext('2d');
    
    class DrawingRenderNode extends RenderNode {
      private verts\_: Array<number> = \[0, 0, 50, 0, 410, 0, 0, 180, 50, 180, 410, 180, 0, 360, 50, 360, 410, 360\];
    
      setVerts(verts: Array<number>): void {
        this.verts\_ = verts
      }
    
      async draw(context: DrawContext) {
        const canvas = context.canvas;
        let pixelMap = ctx.getPixelMap(0, 0, 150, 150);
        const brush = new drawing.Brush(); // Only brush is supported. There is no drawing effect when pen is used.
        canvas.attachBrush(brush);
        let verts: number\[\] = \[0, 0, 410, 0, 50, 0, 0, 180, 50, 180, 410, 180, 0, 360, 410, 360, 50, 360\];
        ; // 18
        canvas.drawPixelMapMesh(pixelMap, 2, 2, verts, 0, null, 0);
        canvas.detachBrush();
      }
    }
    
    const renderNode = new DrawingRenderNode();
    renderNode.frame = {
      x: 0,
      y: 0,
      width: 150,
      height: 150
    };
    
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
    struct Mesh {
      private myNodeController: MyNodeController = new MyNodeController();
      @State showShape: boolean = false;
      @State pixelMap: image.PixelMap | undefined = undefined;
      @State shapeWidth: number = 150;
      @State strokeWidth: number = 1;
      @State meshArray: Array<number> = \[0, 0, 50, 0, 410, 0, 0, 180, 50, 180, 410, 180, 0, 360, 50, 360, 410, 360\];
    
      aboutToAppear(): void {
        // Replace 'resources/base/media/image.png' with the image resource file you use.
        let img: ImageBitmap = new ImageBitmap('resources/base/media/image.png');
        ctx.drawImage(img, 0, 0, 100, 100);
        this.pixelMap = ctx.getPixelMap(0, 0, 150, 150);
      }
    
      build() {
        Column() {
          Image(this.pixelMap)
            .backgroundColor(Color.Blue)
            .width(150)
            .height(150)
            .onClick(() => {
              // Replace 'resources/base/media/image.png' with the image resource file you use.
              let img: ImageBitmap = new ImageBitmap('resources/base/media/image.png');
              ctx.drawImage(img, 0, 0, 100, 100);
              this.pixelMap = ctx.getPixelMap(1, 1, 150, 150);
              this.myNodeController.rebuild();
              this.strokeWidth += 1;
            })
    
          NodeContainer(this.myNodeController)
            .width(150)
            .height(150)
            .backgroundColor(Color.Grey)
            .onClick(() => {
              this.meshArray = \[0, 0, 50, 0, 410, 0, 0, 180, 50, 180, 410, 180, 0, 360, 50, 360, 410, 360, 0\];
            })
          Button('change mesh')
            .margin(5)
            .onClick(() => {
              this.meshArray = \[0, 0, 410, 0, 50, 0, 0, 180, 50, 180, 410, 180, 0, 360, 410, 360, 50, 360\];
            })
          Button('Show Shape')
            .margin(5)
            .onClick(() => {
              this.showShape = !this.showShape;
            })
    
          if (this.showShape) {
            Shape(this.pixelMap) {
              Path().width(150).height(60).commands('M0 0 L400 0 L400 150 Z')
            }
            .fillOpacity(0.2)
            .backgroundColor(Color.Grey)
            .width(this.shapeWidth)
            .height(150)
            .mesh(this.meshArray, 2, 2)
            .fill(0x317AF7)
            .stroke(0xEE8443)
            .strokeWidth(this.strokeWidth)
            .strokeLineJoin(LineJoinStyle.Miter)
            .strokeMiterLimit(5)
    
            Shape(this.pixelMap) {
              Path().width(150).height(60).commands('M0 0 L400 0 L400 150 Z')
            }
            .fillOpacity(0.2)
            .backgroundColor(Color.Grey)
            .width(this.shapeWidth)
            .height(150)
            .fill(0x317AF7)
            .stroke(0xEE8443)
            .strokeWidth(this.strokeWidth)
            .strokeLineJoin(LineJoinStyle.Miter)
            .strokeMiterLimit(5)
            .onDragStart(() => {
            })
    
            // The mesh attribute only takes effect when a PixelMap object is passed to the Shape component.
            Shape() {
              Path().width(150).height(60).commands('M0 0 L400 0 L400 150 Z')
            }
            .fillOpacity(0.2)
            .backgroundColor(Color.Grey)
            .width(this.shapeWidth)
            .height(150)
            .mesh(this.meshArray, 2, 2)
            .fill(0x317AF7)
            .stroke(0xEE8443)
            .strokeWidth(this.strokeWidth)
            .strokeLineJoin(LineJoinStyle.Miter)
            .strokeMiterLimit(5)
            .onClick(() => {
              this.pixelMap = undefined;
            })
          }
        }
      }
    }
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/F3QqnxlGTmWThiHPpayOxg/en-us_image_0000002537764756.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061936Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=E2DBAEEA7BF572FEDCF6CEB71C21E56EAC0436C493994BE08EFDE95C92005716)
    

#### Example Scenario

## Drawing a Closed Path

Draw a closed path at (-80, -5). The fill color is 0x317AF7, the stroke width is 3, the stroke color is red, and the stroke join style is miter (default value).

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/FL6_iN8aT0m5aEHpRu2GtQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061936Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=71F683132F889519ECC8453BAED471D950E06F480D6476AC8850931964E757B4)

The example uses the **commands** parameter to define the path. For detailed syntax rules of this parameter, see [SVG Path Syntax](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-drawing-components-path#svg-path-syntax).

@Entry
@Component
struct ShapeExample {
  build() {
    Column({ space: 10 }) {
      Shape() {
        Path().width(200).height(60).commands('M0 0 L400 0 L400 150 Z')
      }
      .viewPort({
        x: -80,
        y: -5,
        width: 500,
        height: 300
      })
      .fill('rgb(213, 213, 213)')
      .stroke('rgb(39, 135, 217)')
      .strokeWidth(3)
      .strokeLineJoin(LineJoinStyle.Miter)
      .strokeMiterLimit(5)
    }.width('100%').margin({ top: 15 })
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/U0VvcHYwS_WLlvapPLKidQ/en-us_image_0000002537924696.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061936Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=6BAB1FFFD4D924331C5CF95BCAA21D55A34033F3BCDB3CA9A3065E0A01FAA314)

## Drawing a Circle and Ring

Draw a circle with a diameter of 150, and a ring with a diameter of 150 and a red dotted border. If the width and height differ, the drawing component will use the shorter side as the actual diameter.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/HCedDSmsQj6oAM5RfXdleQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061936Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=ED368D34A9E99D93AC68F82EE85C907AF6C6DF86D7066FCD7B09521EE485F59C)

This example uses the **strokeDashArray** attribute to create a red dashed ring by specifying the pattern of dashes and gaps along the border. For details about **strokeDashArray**, see [strokeDashArray](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-drawing-components-shape#strokedasharray).

@Entry
@Component
struct CircleExample {
  build() {
    Column({ space: 10 }) {
      // Draw a circle whose diameter is 150.
      Circle({ width: 150, height: 150 })
      // Draw a ring with a diameter of 150 and a red dotted border.
      Circle()
        .width(150)
        .height(200)
        .fillOpacity(0)
        .strokeWidth(3)
        .stroke(Color.Red)
        .strokeDashArray(\[1, 2\])
    // ...
    }.width('100%')
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/L5SlE5-bSZqHwLXbJUyj4g/en-us_image_0000002568684473.jpg?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061936Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=430C653D8A844B5B64BCBE44B08E3D6F9B5A7AB3DBC560BF4E0F55F4C3F331E2)

## UI Visual Attribute Effects

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/Qa9FU2L3Si2XfhE1bOGgpw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061936Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=68D7D400539E0C5607C9E7249A742CB18DFD628F41B3F7EBE86B48783015838C)

Universal style attributes such as [backgroundColor](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-attributes-background) and [linearGradient](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-attributes-gradient-color) are applied to the component's background area, not its content area.

@Entry
@Component
struct CircleExample {
  build() {
    Column({ space: 10 }) {
    // ...
      // Draw a circle whose diameter is 150.
      Circle()
        .width(150)
        .height(200)
        .backgroundColor(Color.Pink) // This applies to 150 × 200 rectangular background, not the circular content area.
    }.width('100%')
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/MkNo3L-6TI2MdPN9cuhCGQ/en-us_image_0000002568764483.jpg?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061936Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=EA18CA6AF535E8D8EAAA5AEED50B1E15477DFB62F463DA986FEAD723196BCA95)

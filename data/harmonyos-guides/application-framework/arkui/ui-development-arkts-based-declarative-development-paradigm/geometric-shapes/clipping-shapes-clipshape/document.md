# Clipping Shapes (clipShape)

You can use the [clipShape](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-attributes-sharp-clipping#clipshape12) API to clip components into desired shapes. After this API is called, only the portion of the component covered by the shape will remain, while the rest will be removed. The clipping shape itself is invisible.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/extIlRrtROOMRM0M81I38w/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061936Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=961B3F41BAB7177BB455DFE1970904E239E380CB9FC51EB6E9CA85AE87FD492A)

Different shapes support different ranges of attributes. A path is one type of shape, along with others like ellipses and rectangles.

Path shapes do not support width and height settings. For details about attributes supported by each shape, see [@ohos.arkui.shape (Shape)](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-shape).

The [fill](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-shape#fill) attribute of shapes has no effect on the **clipShape** API.

#### Clipping an Image into a Circle

Clip an image into a circle using **CircleShape**.

// xxx.ets
import { CircleShape } from '@kit.ArkUI';

@Entry
@Component
struct ClipShapeExample {
  build() {
    Column({ space: 15 }) {
      // Clip the image using a circle with a diameter of 280 px.
      // Replace $r('app.media.background') with the actual resource file.
      Image($r('app.media.background'))
        .clipShape(new CircleShape({ width: '280px', height: '280px' }))
        .width('500px').height('280px')

      // Clip the image using a circle with a diameter of 350 px.
      // Replace $r('app.media.background') with the actual resource file.
      Image($r('app.media.background'))
        .clipShape(new CircleShape({ width: '350px', height: '350px' }))
        .width('500px').height('370px')
    }
    .width('100%')
    .margin({ top: 15 })
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/DNrUY2ziRwWLnyf92N-vfQ/en-us_image_0000002537764758.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061936Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=CBB2A13FF58B5AA36C373E1F993BBD1AAE8A057BC7D38EB6DAA5DBD4C4D07217)

#### Clipping an Image into an Ellipse

Clip an image into an ellipse using **EllipseShape**.

// xxx.ets
import { EllipseShape } from '@kit.ArkUI';

@Entry
@Component
struct ClipShapeExample {
  build() {
    Column({ space: 15 }) {
      // Replace $r('app.media.background') with the actual resource file.
      Image($r('app.media.background'))
        .clipShape(new EllipseShape({ width: '280px', height: '200px' }))
        .width('500px').height('400px')

      // Replace $r('app.media.background') with the actual resource file.
      Image($r('app.media.background'))
        .clipShape(new EllipseShape({ width: '380px', height: '280px' }))
        .width('500px').height('400px')
    }
    .width('100%')
    .margin({ top: 15 })
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/s9DhpFLIRfW6Q6vP1FsNIA/en-us_image_0000002537924698.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061936Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=73F3C68B66BAC682E17B439C75AF418811FAD367A06508EB6332D9FF932FC135)

#### Clipping an Image into a Rectangle

Clip an image into a rectangle using **RectShape**.

// xxx.ets
import { RectShape } from '@kit.ArkUI';

@Entry
@Component
struct ClipShapeExample {
  build() {
    Column({ space: 15 }) {
      // Replace $r('app.media.background') with the actual resource file.
      Image($r('app.media.background'))
        .clipShape(new RectShape({ width: '200px', height: '200px' }))
        .width('500px').height('400px')

      // Replace $r('app.media.background') with the actual resource file.
      Image($r('app.media.background'))
        .clipShape(new RectShape({ width: '380px', height: '280px' }))
        .width('500px').height('400px')
    }
    .width('100%')
    .margin({ top: 15 })
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/7De55_XJQ6SYDcP1nflp7w/en-us_image_0000002568684475.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061936Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=C0712FFB7043E458B221799402BA4B1DD253825A94EE719B1903C0686BE06DB2)

#### Clipping an Image into Custom Shapes

Clip an image into custom shapes using **PathShape**.

// xxx.ets
import { PathShape } from '@kit.ArkUI';

@Entry
@Component
struct ClipShapeExample {
  build() {
    Column({ space: 15 }) {
      Row() {
        // Replace $r('app.media.background') with the actual resource file.
        Image($r('app.media.background'))
          .clipShape(new PathShape({ commands: 'M0 0 H400 V200 H0 Z' }))
          .width('500px').height('300px')
      }
      .clip(true)
      .borderRadius(20)
    }
    .width('100%')
    .margin({ top: 15 })
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/fH_rGxQTRF6ZLzmkdEpgCQ/en-us_image_0000002568764485.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061936Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=36122A478E1B08151B93359FBC1C15068948AFE44B4A0F95FF4DAD7E3AF5CF59)

# @Type Decorator: Marking the Types of the Class Property

To avoid losing complex types of the properties when serializing classes, you can use the @Type Decorator to decorate class.

@Type is used to mark class properties. Used together with **PersistenceV2**, @Type can prevent class loss during serialization. Before reading this topic, you are advised to read [PersistenceV2](../../application-state-management/persistencev2-persisting-ui-states/document.md).

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/PHSJLv4WTFmC6Ybew_IqUQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061930Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=B1F63ADB9F548AE127058E6D800C365A162B90CF47D948FF4F8E3F968DBFE46B)

@Type is supported since API version 12.

This decorator can be used in atomic services since API version 12.

#### Overview

@Type marks class properties to avoid losing type information during class property serialization, facilitating class deserialization.

#### Decorator Description

| @Type Decorator | Description |
| :-- | :-- |
| Parameters | Type. |
| Allowed type | Object class and embedded types such as Array, Date, Map, and Set. |

#### Constraints

1.  @Type can be used only in classes decorated with [@ObservedV2](../observedv2-and-trace-decorators-observing-class-property-changes/document.md) and cannot be used in custom components.
    
    class Sample {
      private data: number = 0;
    }
    @ObservedV2
    class Info {
      @Type(Sample)
      @Trace public sample: Sample = new Sample(); // Correct usage
    }
    
     @Observed
     class Info2 {
       @Type(Sample)
       sample: Sample = new Sample(); // Incorrect usage. @Type cannot be used in the @Observed decorated class. Otherwise, an error is reported during compilation.
     }
     @ComponentV2
     struct Index {
       @Type(Sample)
       sample: Sample = new Sample(); // Incorrect usage. @Type cannot be used in the customized component. Otherwise, an error is reported during compilation.
       build() {
       }
     }
    
2.  Types such as **collections.Set** and **collections.Map** are not supported.
    
3.  Non-built-in types, such as [PixelMap](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-image-pixelmap), NativePointer, and [ArrayList](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arraylist), are not supported.
    
4.  Simple types such as **string**, **number**, and **boolean**, are not supported.
    
5.  Classes whose constructor functions contain parameters are not supported.
    

#### Use Cases

## Saving Data for Persistence

import { PersistenceV2, Type } from '@kit.ArkUI';

@ObservedV2
class SampleChild {
  @Trace childNumber: number = 1;
}

@ObservedV2
class Sample {
  // @Type is required for complex objects to ensure successful deserialization. If @Type is removed, deserialization fails.
  @Type(SampleChild)
  // If a class attribute does not have an initial value, it needs to be manually saved after being decorated with @Type. Otherwise, the persistence fails.
  // If a class attribute cannot be decorated with @Type, it must have an initial value to be persisted.
  @Trace sampleChild?: SampleChild = undefined;
}

@Entry
@ComponentV2
struct TestCase {
  @Local sample: Sample = PersistenceV2.connect(Sample, () => new Sample)!;

  build() {
    Column() {
      Text('childNumber value:' + this.sample.sampleChild?.childNumber)
        .onClick(() => {
          this.sample.sampleChild = new SampleChild();
          this.sample.sampleChild.childNumber = 2;
          PersistenceV2.save(Sample);
        })
        .fontSize(30)
    }
  }
}

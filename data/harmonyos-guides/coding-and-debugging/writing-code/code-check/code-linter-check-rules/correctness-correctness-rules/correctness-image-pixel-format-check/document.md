# @correctness/image-pixel-format-check

(Suggestion) Avoid using the RGB\_565 format when using [createPixelMap](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-image-f#imagecreatepixelmap8) on the **Image** component to prevent color banding.

#### Rule Configuration

// code-linter.json5
{
  "rules": {
    "@correctness/image-pixel-format-check": "warn"
  }
}

#### Options

This rule is not configurable.

#### Example of Correct Code

import image from '@ohos.multimedia.image';
const DEFAULT\_IMAGE\_WIDTH\_HEIGHT: number = 600;
const DEFAULT\_IMAGE\_BUFFER\_SIZE: number = DEFAULT\_IMAGE\_WIDTH\_HEIGHT \* DEFAULT\_IMAGE\_WIDTH\_HEIGHT \* 4;
export class AodFailTask {
  private async setImage(): Promise<void> {
    const color = new ArrayBuffer(DEFAULT\_IMAGE\_BUFFER\_SIZE);
    let opts: image.InitializationOptions = {
      editable: true,
      pixelFormat: image.PixelMapFormat.RGBA\_8888,
      size: { height: DEFAULT\_IMAGE\_WIDTH\_HEIGHT, width: DEFAULT\_IMAGE\_WIDTH\_HEIGHT }
    }
    const imageSrc = await image.createPixelMap(color, opts);
  }
  private async setImage1(): Promise<void> {
    const color = new ArrayBuffer(DEFAULT\_IMAGE\_BUFFER\_SIZE);
    let opts: image.InitializationOptions = {
      editable: true,
      pixelFormat: image.PixelMapFormat.RGBA\_8888,
      size: { height: DEFAULT\_IMAGE\_WIDTH\_HEIGHT, width: DEFAULT\_IMAGE\_WIDTH\_HEIGHT }
    }
    const imageSrc = await image.createPixelMap(color, opts);
  }
  
  private setImage2() {
    // Original image size
    let width: number = 100;
    let height: number = 100;
    let buffer: ArrayBuffer = new ArrayBuffer(width \* height \* 4);
    image.createPixelMap(buffer, {
      editable: false,
      pixelFormat: image.PixelMapFormat.RGBA\_8888,
      size: { height: height, width: width }
    })
  }
  
}

#### Example of Incorrect Code

import image from '@ohos.multimedia.image';
const DEFAULT\_IMAGE\_WIDTH\_HEIGHT: number = 600;
const DEFAULT\_IMAGE\_BUFFER\_SIZE: number = DEFAULT\_IMAGE\_WIDTH\_HEIGHT \* DEFAULT\_IMAGE\_WIDTH\_HEIGHT \* 4;
export class AodFailTask {
  private async setImage(): Promise<void> {
    const color = new ArrayBuffer(DEFAULT\_IMAGE\_BUFFER\_SIZE);
    let opts: image.InitializationOptions = {
      editable: true,
      pixelFormat: image.PixelMapFormat.RGB\_565,
      size: { height: DEFAULT\_IMAGE\_WIDTH\_HEIGHT, width: DEFAULT\_IMAGE\_WIDTH\_HEIGHT }
    }
    // warning
    const imageSrc = await image.createPixelMap(color, opts);
  }
  private async setImage1(): Promise<void> {
    const color = new ArrayBuffer(DEFAULT\_IMAGE\_BUFFER\_SIZE);
    let opts: image.InitializationOptions = {
      editable: true,
      pixelFormat: image.PixelMapFormat.RGB\_565,
      size: { height: DEFAULT\_IMAGE\_WIDTH\_HEIGHT, width: DEFAULT\_IMAGE\_WIDTH\_HEIGHT }
    }
    // warning
    const imageSrc = await image.createPixelMap(color, opts);
  }
  private setImage2() {
    // Original image size
    let width: number = 100;
    let height: number = 100;
    let buffer: ArrayBuffer = new ArrayBuffer(width \* height \* 4);
    // warning
    image.createPixelMap(buffer, {
      editable: false,
      pixelFormat: image.PixelMapFormat.RGB\_565,
      size: { height: height, width: width }
    })
  }
}

#### Rule Set

plugin:@correctness/all

For details about how to configure Code Linter check rules, see [Running Code Linter](../../../running-code-linter/document.md).

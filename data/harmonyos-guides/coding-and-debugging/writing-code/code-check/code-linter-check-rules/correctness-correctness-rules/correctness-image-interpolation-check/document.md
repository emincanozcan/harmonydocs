# @correctness/image-interpolation-check

(Suggestion) Avoid using the nearest-neighbor interpolation when using [interpolation](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-image#interpolation) of the **Image** component to prevent obvious aliasing.

#### Rule Configuration

// code-linter.json5
{
  "rules": {
    "@correctness/image-interpolation-check": "warn"
  }
}

#### Options

This rule is not configurable.

#### Example of Correct Code

const ADAPTIVE\_SCALE = 1.5;

@Component
export struct AppIcon {
  @State icon: string | PixelMap = '';
  @Prop iconSize: number = 1;
  private mInterpolation: ImageInterpolation = ImageInterpolation.None;

  aboutToAppear(): void {
    this.mInterpolation = ImageInterpolation.Medium;
  }

  @Builder
  overlayIcon() {
    Image(this.icon)
      .height(this.iconSize \* ADAPTIVE\_SCALE)
      .width(this.iconSize \* ADAPTIVE\_SCALE)
      .interpolation(ImageInterpolation.Medium)
  }

  @Builder
  overlayIcon1() {
    Image(this.icon)
      .height(this.iconSize \* ADAPTIVE\_SCALE)
      .width(this.iconSize \* ADAPTIVE\_SCALE)
      .interpolation(this.mInterpolation)
  }

  build() {
    Column() {
      this.overlayIcon();
      this.overlayIcon1();
      Image($r('app.media.pause'))
        .draggable(false)
        .interpolation(ImageInterpolation.Medium)
    }
  }
}

#### Example of Incorrect Code

const ADAPTIVE\_SCALE = 1.5;

@Component
export struct AppIcon {
  @State icon: string | PixelMap = '';
  @Prop iconSize: number = 1;
  private mInterpolation: ImageInterpolation = ImageInterpolation.Medium;

  aboutToAppear(): void {
    this.mInterpolation = ImageInterpolation.None;
  }

  @Builder
  overlayIcon() {
    Image(this.icon)
      .height(this.iconSize \* ADAPTIVE\_SCALE)
      .width(this.iconSize \* ADAPTIVE\_SCALE)
      // warning
      .interpolation(ImageInterpolation.None)
  }

  @Builder
  overlayIcon1() {
    Image(this.icon)
      .height(this.iconSize \* ADAPTIVE\_SCALE)
      .width(this.iconSize \* ADAPTIVE\_SCALE)
      // warning
      .interpolation(this.mInterpolation)
  }

  build() {
    Column() {
      this.overlayIcon();
      this.overlayIcon1();
      Image($r('app.media.pause'))
        .draggable(false)
        // warning
        .interpolation(ImageInterpolation.None)
    }
  }
}

#### Rule Set

plugin:@correctness/all

For details about how to configure Code Linter check rules, see [Running Code Linter](../../../running-code-linter/document.md).

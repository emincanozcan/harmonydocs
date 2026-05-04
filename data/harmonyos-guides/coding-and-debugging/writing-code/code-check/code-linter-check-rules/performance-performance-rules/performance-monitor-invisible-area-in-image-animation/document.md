# @performance/monitor-invisible-area-in-image-animation

Use **monitorInvisibleArea** with **ImageAnimator** to optimize frame animation performance. This ensures the animation pauses automatically when the component is no longer visible, reducing unnecessary system load caused by off-screen animations.

#### Rule Configuration

// code-linter.json5
{
  "rules": {
    "@performance/monitor-invisible-area-in-image-animation": "warn",
  }
}

#### Options

This rule is not configurable.

#### Example of Correct Code

@Entry
@Component
struct ImageAnimatorTest {
  @State message: string = 'hello world';
  build() {
    Column() {
      ImageAnimator()
        .images(\[\])
        .borderRadius(10)
        .monitorInvisibleArea(true)
      test1()
    }
    .width('100%')
  }
}
@Builder
function test1() {
  ImageAnimator()
    .monitorInvisibleArea(true)
}

#### Example of Incorrect Code

@Entry
@Component
struct ImageAnimatorTest {
  @State message: string = 'hello world';
  build() {
    Column() {
      ImageAnimator()
        .images(\[\])
        .borderRadius(10)
      test1()
    }
    .width('100%')
  }
}
@Builder
function test1() {
  ImageAnimator()
    .images(\[\])
    .borderRadius(10)
}

#### Rule Set

plugin:@performance/recommended
plugin:@performance/all

For details about how to configure Code Linter check rules, see [Running Code Linter](../../../running-code-linter/document.md).

# How do I determine the component occlusion status and proactively hide the occluded components?

You can use [onVisibleAreaChange](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-universal-component-visible-area-change-event#onvisibleareachange) in most cases. In some special cases, for example, when the overlapping layout is used or the sibling components are occluded in the linear layout, you need to manually calculate the occlusion relationship due to the limitation of **onVisibleAreaChange**. You are advised to register the listening callback through [UIInspector](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-uicontext-uiinspector) and use **getPositionToWindowWithTransform** and **getMeasuredSize** of [FrameNode](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-arkui-framenode) to obtain the position, width, and height information of the component.

Scenario 1: The element occlusion relationship of the page remains unchanged thereafter. You can determine the occlusion relationship during page layout: Listen to the **layout** callback of **UIInspector** to avoid frequent callback that consumes performance.

import { inspector, UIInspector } from '@kit.ArkUI';

@Entry
@Component
struct ComponentHide {
  uiInspector: UIInspector = this.getUIContext().getUIInspector();
  listener: inspector.ComponentObserver = this.uiInspector.createComponentObserver('inspectTarget');
  @State x: number = 170;
  @State button1Visibility: Visibility = Visibility.Visible;

  aboutToAppear(): void {
    let shouldShow: () => void = (): void => {
      let button1Info = this.getUIContext().getFrameNodeById('button1')?.getPositionToWindowWithTransform(); // vp
      let button1Size = this.getUIContext().getFrameNodeById('button1')?.getMeasuredSize(); // px
      let button1TopLeftX = this.getUIContext().vp2px(button1Info?.x); // The x-coordinate of the upper left corner of button1, with the unit of px
      let button1TopLeftY = this.getUIContext().vp2px(button1Info?.y); // The y-coordinate of the upper left corner of button1, with the unit of px
      let button1BottomRightX = button1TopLeftX + (button1Size?.width ?? 0); // The x-coordinate at the lower right corner of button1, with the unit of px
      let button1BottomRightY = button1TopLeftY + (button1Size?.height ?? 0); // The y-coordinate of the lower right corner of button1, with the unit of px

      let button2Info = this.getUIContext().getFrameNodeById('button2')?.getPositionToWindowWithTransform(); // vp
      let button2Size = this.getUIContext().getFrameNodeById('button2')?.getMeasuredSize(); // px
      let button2TopLeftX = this.getUIContext().vp2px(button2Info?.x); // The x-coordinate of the upper left corner of button2, with the unit of px
      let button2TopLeftY = this.getUIContext().vp2px(button2Info?.y); // The y-coordinate of the upper left corner of button2, with the unit of px
      let button2BottomRightX = button2TopLeftX + (button2Size?.width ?? 0); // The x-coordinate at the lower right corner of button2, with the unit being px
      let button2BottomRightY = button2TopLeftY + (button2Size?.height ?? 0); // The y-coordinate of the lower right corner of button2, with the unit of px

      let xOverlap = (button1TopLeftX < button2BottomRightX) && (button2TopLeftX < button1BottomRightX);
      let yOverlap = (button1TopLeftY < button2BottomRightY) && (button2TopLeftY < button1BottomRightY);
      if (xOverlap && yOverlap) {
        this.button1Visibility = Visibility.Hidden;
      } else {
        this.button1Visibility = Visibility.Visible;
      }
      this.listener.on('layout', shouldShow);
    }
  }

  build() {
    Column() {
      Column() {
        Button('button1')
          .position({ x: 200, y: 200 })
          .id('button1')
          .visibility(this.button1Visibility)
      }

      Column() {
        Button('button2')
          .position({ x: this.x, y: 200 })
          .onClick(() => {
            this.x = 200 - this.x; // If the component position changes, the layout will not be reconfigured and the registered shouldShow callback will not be called
          })
          .id('button2')
      }
    }
    .id('inspectTarget')
  }
}

Scenario 2: The element blocking relationship on the page will change. You can determine the occlusion relationship during page drawing: Listen to the **draw** callback of **UIInspector**. Frequent callback will occur.

import { inspector, UIInspector } from '@kit.ArkUI';

@Entry
@Component
struct ComponentHide {
  uiInspector: UIInspector = this.getUIContext().getUIInspector();
  listener: inspector.ComponentObserver = this.uiInspector.createComponentObserver('button2');
  @State x: number = 170;
  @State button1Visibility: Visibility = Visibility.Visible;

  aboutToAppear(): void {
    let shouldShow: () => void = (): void => {
      let button1Info = this.getUIContext().getFrameNodeById('button1')?.getPositionToWindowWithTransform(); // vp
      let button1Size = this.getUIContext().getFrameNodeById('button1')?.getMeasuredSize(); // px
      let button1TopLeftX = this.getUIContext().vp2px(button1Info?.x); // The x-coordinate of the upper left corner of button1, with the unit of px
      let button1TopLeftY = this.getUIContext().vp2px(button1Info?.y); // The y-coordinate of the upper left corner of button1, with the unit of px
      let button1BottomRightX = button1TopLeftX + (button1Size?.width ?? 0); // The x-coordinate at the lower right corner of button1, with the unit of px
      let button1BottomRightY = button1TopLeftY + (button1Size?.height ?? 0); // The y-coordinate of the lower right corner of button1, with the unit of px

      let button2Info = this.getUIContext().getFrameNodeById('button2')?.getPositionToWindowWithTransform(); // vp
      let button2Size = this.getUIContext().getFrameNodeById('button2')?.getMeasuredSize(); // px
      let button2TopLeftX = this.getUIContext().vp2px(button2Info?.x); // The x-coordinate of the upper left corner of button2, with the unit of px
      let button2TopLeftY = this.getUIContext().vp2px(button2Info?.y); // The y-coordinate of the upper left corner of button2, with the unit of px
      let button2BottomRightX = button2TopLeftX + (button2Size?.width ?? 0); // The x-coordinate at the lower right corner of button2, with the unit being px
      let button2BottomRightY = button2TopLeftY + (button2Size?.height ?? 0); // The y-coordinate of the lower right corner of button2, with the unit of px

      let xOverlap = (button1TopLeftX < button2BottomRightX) && (button2TopLeftX < button1BottomRightX);
      let yOverlap = (button1TopLeftY < button2BottomRightY) && (button2TopLeftY < button1BottomRightY);
      if (xOverlap && yOverlap) {
        this.button1Visibility = Visibility.Hidden;
      } else {
        this.button1Visibility = Visibility.Visible;
      }
      this.listener.on('draw', shouldShow); // The listener callbacks after the drawing is completed, with frequent calls, poor performance and high universality
    }
  }

  build() {
    Column() {
      Column() {
        Button('button1')
          .position({ x: 200, y: 200 })
          .id('button1')
          .visibility(this.button1Visibility)
      }

      Column() {
        Button('button2')
          .position({ x: this.x, y: 200 })
          .onClick(() => {
            this.x = 200 - this.x; // If the component position changes, the layout will not be reconfigured and the registered shouldShow callback will not be called
          })
          .id('button2')
      }
    }
    .id('inspectTarget')
  }
}

# How do I disable the click gesture of the Toggle component while dragging?

You can use the **isDragging** state variable to distinguish between dragging and tapping operations, and disable the **toggleIsOn** state change during dragging. The sample code is as follows:

import { hilog } from '@kit.PerformanceAnalysisKit';

@Entry
@Component
struct ToggleDrag {
  @State offsetX: number = 0;
  @State offsetY: number = 0;
  @State positionX: number = 0;
  @State positionY: number = 0;
  @State toggleIsOn: boolean = true;
  // Marks whether the current drag state is used to block click events
  private isDragging: boolean = false;

  build() {
    Flex({ direction: FlexDirection.Column, alignItems: ItemAlign.Center }) {
      Toggle({ type: ToggleType.Button, isOn: this.toggleIsOn }) {
        Text('Toggle')
      }
      .selectedColor(Color.Pink)
      // Onchange callback precedes onActionEnd
      .onChange((isOn: boolean) => {
        hilog.info(0x0000, 'TOGGLE\_DRAG', 'xxx %{public}s', \`onClick Toggle, isOn: ${isOn}\`);
        console.info('isDragging======' + this.isDragging);
        if (isOn === this.toggleIsOn) {
          return;
        } else {
          this.toggleIsOn = isOn;
        }
        if (this.isDragging) {
          this.toggleIsOn = !this.toggleIsOn;
        }
      })
      .translate({ x: this.offsetX, y: this.offsetY })
      .gesture(
        PanGesture()
          .onActionStart(() => {
            this.isDragging = true;
          })
          .onActionUpdate((event: GestureEvent) => {
            this.offsetX = this.positionX + event.offsetX;
            this.offsetY = this.positionY + event.offsetY;
          })
          .onActionEnd(() => {
            this.positionX = this.offsetX;
            this.positionY = this.offsetY;
            this.isDragging = false;
          })
      )
    }
  }
}

The figure below shows the preview.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/OaY34ScoR66Hc-4_G5e68Q/en-us_image_0000002229758509.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062554Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=5E108FE751D12C0ED32B0E08461993FC0A62647B325AFA2EAA4FE9F0FE9B0E05)

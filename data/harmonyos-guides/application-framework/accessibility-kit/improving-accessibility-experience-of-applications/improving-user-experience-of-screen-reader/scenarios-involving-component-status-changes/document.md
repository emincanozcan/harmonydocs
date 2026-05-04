# Scenarios Involving Component Status Changes

#### Development Examples

As shown in the following figure, the play/pause button has two states. The information annotated to the button should change along with the button state.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/swMZZJ6oTWec-tlAwTMTkQ/en-us_image_0000002495196572.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061919Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=06E71FF4539CBE79C49DF789C960EFE5DD88BEA3BBE649D0337C7BC55E2A1597)

import { PromptAction } from "@kit.ArkUI"

const RESOURCE\_STR\_PLAY = $r('app.media.play') // This is an image resource. Replace it with a local one.
const RESOURCE\_STR\_PAUSE = $r('app.media.pause') // This is an image resource. Replace it with a local one.

@Entry
@Component
export struct Rule\_2\_1\_11 {
  title: string = 'Rule 2.1.8'
  @State isPlaying: boolean = true
  uiContext: UIContext = this.getUIContext();
  promptAction: PromptAction = this.uiContext.getPromptAction();
  play() {
    // play audio file
  }

  pause() {
    // pause playing of audio file
  }

  build() {
    NavDestination() {
      Column() {
        Flex({
          direction: FlexDirection.Column,
          alignItems: ItemAlign.Center,
          justifyContent: FlexAlign.Center,
        }) {
          Row() {

            Image(this.isPlaying ? RESOURCE\_STR\_PAUSE : RESOURCE\_STR\_PLAY)
              .width(50)
              .height(50)
              .onClick(() => {
                this.promptAction.showToast({
                  message :this.isPlaying ? "Play" : "Pause"
                })
                this.isPlaying = !this.isPlaying
                if (this.isPlaying) {
                  this.play()
                } else {
                  this.pause()
                }
              })
              .accessibilityText(this.isPlaying ? 'Pause' : 'Play') // Set the annotation information of the accessibility framework.
          }
        }
        .width('100%')
        .height('100%')
        .backgroundColor(Color.White)
      }
    }.title(this.title)
  }
}

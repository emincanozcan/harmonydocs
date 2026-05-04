# Scenarios Involving Component Relocation

#### Scenario Design

To ensure that the information heard by visually impaired users is the same as that seen by other users, the component location to be moved must be broadcast in real time during component relocation. The broadcast of the new location will interrupt the broadcast of the old location. After the component is moved to a determined place, the information about the location is broadcast.

#### Development Examples

For example, when a web page bookmark is raised, the system notifies the user that the icon is raised. During the movement, the system announces that the icon is moved to a specific row and column based on the position to which the icon is to be placed. After the icon is placed, the system announces that the icon has been placed to a specific row and column. The application can call the proactive broadcast API to automatically broadcast the information.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/NwTRiCjHTIiod5p6dSChhQ/en-us_image_0000002527356229.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061919Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=30C81B471AF3C47C86B8F1A999DF6353BCA3114D1F59A0A6988E184CB0DCF945)

import accessibility from '@ohos.accessibility';

@Entry
@Component
export struct Rule\_2\_1\_11 {
  title: string = 'Rule 2.1.11';
  eventInfo: accessibility.EventInfo = ({
    type: 'announceForAccessibility',
    bundleName: 'com.example.pagesrouter',
    triggerAction: 'common',
    textAnnouncedForAccessibility: 'Move to row x, column y'
  });

  build() {
    NavDestination() {
      Column() {
        Blank()
        Button('button')
          .accessibilityText('Proactively broadcast')
          .align(Alignment.Center)
          .fontSize(20)
          .id('button1')
          .onClick(() => {
            accessibility.sendAccessibilityEvent(this.eventInfo).then(() => {
              console.info(\`Succeeded in send event, eventInfo is ${JSON.stringify(this.eventInfo)}\`);
            });
          })
        Blank()
      }
      .width('100%')
      .height('100%')
    }
    .title(this.title)
  }
}

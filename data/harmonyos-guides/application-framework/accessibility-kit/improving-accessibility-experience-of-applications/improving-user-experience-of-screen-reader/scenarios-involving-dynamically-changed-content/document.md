# Scenarios Involving Dynamically Changed Content

#### Scenario Design

After the important content on the UI changes dynamically, the changed content needs to be read aloud in real time. Specifically, when the content on the UI changes dynamically and it has a necessary prompt/notification/guidance function for the user, the changed content needs to be broadcasted using the proactive broadcast API provided by the Accessibility Kit.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/y8SqMwPBR5u6UV71amYiDQ/en-us_image_0000002495356462.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061919Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=40F3F72F925B4F0B48A932A86B4A1E27F3E97E3E145349BA2A653BA50F17AFF7)

Parameters of the proactive broadcast API are described as follows.

**Table 1** EventInfo
| 
Property

 | 

Type

 | 

Description

 | 

Example

 |
| :-- | :-- | :-- | :-- |
| 

type

 | 

EventType

 | 

Type of the proactive broadcast event

 | 

announceForAccessibility

 |
| 

bundleName

 | 

string

 | 

Target bundle name

 | 

Bundle name of the current application

 |
| 

triggerAction

 | 

Action

 | 

Action that triggers an event

 | 

Click or other operations have no impact.

 |
| 

textAnnouncedForAccessibility

 | 

string

 | 

Text for proactive broadcast

 | 

test123 text

 |

#### Development Examples

import accessibility from '@ohos.accessibility';

@Entry
@Component
export struct Rule\_2\_1\_7 {
  title: string = 'Rule 2.1.7';
  shortText: string = 'Button';
  longText: string = 'sendAccessibilityEvent';
  eventInfo: accessibility.EventInfo = ({
    type: 'announceForAccessibility',
    bundleName: 'com.example.pagesrouter',
    triggerAction: 'common',
    textAnnouncedForAccessibility: 'test123 text'
  });

  build() {
    NavDestination() {
      Column() {
        Blank()
        Button(this.shortText)
          .accessibilityText(this.longText)
          .align(Alignment.Center)
          .fontSize(20)
          .onClick(() => {
            accessibility.sendAccessibilityEvent(this.eventInfo).then(() => {
              console.info(\`test123 Succeeded in send event, eventInfo is ${JSON.stringify(this.eventInfo)}\`);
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

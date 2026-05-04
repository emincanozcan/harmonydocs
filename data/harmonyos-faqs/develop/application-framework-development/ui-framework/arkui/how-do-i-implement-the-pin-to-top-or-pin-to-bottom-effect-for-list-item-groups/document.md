# How do I implement the pin-to-top or pin-to-bottom effect for list item groups?

You can use the **sticky** attribute of the [List](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-list) component together with the **ListItemGroup** component. Specifically, set the **sticky** attribute to **StickyStyle.Header** or **StickyStyle.Footer**, depending on the desired effect. The code snippet is as follows:

// xxx.ets
@Entry
@Component
struct ListItemGroupExample {
  private timeTable: TimeTable\[\] = \[
    {
      title: 'Monday',
      projects: \['language', 'mathematics', 'English'\]
    },
    {
      title: 'Tuesday',
      projects: \['physics', 'chemistry', 'biology'\]
    },
    {
      title: 'Wednesday',
      projects: \['history', 'geography', 'politics'\]
    },
    {
      title: 'Thursday',
      projects: \['the fine arts', 'music', 'sport'\]
    }
  \]

  @Builder
  itemHead(text: string) {
    Text(text)
      .fontSize(20)
      .backgroundColor(0xAABBCC)
      .width("100%")
      .padding(10)
  }

  @Builder
  itemFoot(num: number) {
    Text('common' + num + "period")
      .fontSize(16)
      .backgroundColor(0xAABBCC)
      .width("100%")
      .padding(5)
  }

  build() {
    Column() {
      List({ space: 20 }) {
        ForEach(this.timeTable, (item: TimeTable) => {
          ListItemGroup({ header: this.itemHead(item.title), footer: this.itemFoot(item.projects.length) }) {
            ForEach(item.projects, (project: string) => {
              ListItem() {
                Text(project)
                  .width("100%")
                  .height(100)
                  .fontSize(20)
                  .textAlign(TextAlign.Center)
                  .backgroundColor(0xFFFFFF)
              }
            }, (item: string) => item)
          }
          .divider({ strokeWidth: 1, color: Color.Blue }) // The boundary line between each row
        })
      }
      .width('90%')
      .sticky(StickyStyle.Header | StickyStyle.Footer)
      .scrollBar(BarState.Off)
    }
    .width('100%')
    .height('100%')
    .backgroundColor(0xDCDCDC)
    .padding({ top: 5 })
  }
}

interface TimeTable {
  title: string;
  projects: string\[\];
}

The figure below shows the preview.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/61vPoN5ISr-FqTdt-Lpinw/en-us_image_0000002530800653.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062548Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=C4B83272BD773B1DB69EAEAE9DD5C5A17D14F9B8B2537DD26C7347BF0B28F44B)

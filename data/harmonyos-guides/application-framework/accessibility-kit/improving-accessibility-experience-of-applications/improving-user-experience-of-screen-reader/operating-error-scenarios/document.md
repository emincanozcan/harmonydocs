# Operating Error Scenarios

#### Scenario Design

For the operation errors (for example, network connection failure) or other warning information, you should use highlighted color to draw the user's attention and provide error messages and improvement methods in real time.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/QEuEVU7tQf6jGmqYRT_sPw/en-us_image_0000002495356458.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061919Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=8DAB1110B475D10EC8D01B5836F8CEBF617C49E5C216F44F5F9F27D49C46789E)

#### Development Examples

The following is an example of broadcasting a network disconnection.

@Entry
@Component
export struct Rule\_2\_1\_9 {
  title: string = 'Rule 2.1.9'

  build() {
    NavDestination() {
      Column() {
        Flex({
          direction: FlexDirection.Column,
          alignItems: ItemAlign.Center,
          justifyContent: FlexAlign.Center,
        }) {
          Row() {
            Text('Connection state').fontSize(30)
          }
          Row() {
            Radio({ value: 'Radio1', group: 'radioGroup' }).checked(true)
              .radioStyle({
                checkedBackgroundColor: Color.Red
              })
              .height(50)
              .width(50)
              .onChange((isChecked: boolean) => {
                console.log('Radio1 status is ' + isChecked)
              })
            Text('Connection interrupted').fontColor(Color.Red)
          }.width('80%')
          .accessibilityGroup(true) // Group the Radio and Text components as a single accessibility object.
        }
        .width('100%')
        .height('100%')
        .backgroundColor(Color.White)
      }
    }.title(this.title)
  }
}

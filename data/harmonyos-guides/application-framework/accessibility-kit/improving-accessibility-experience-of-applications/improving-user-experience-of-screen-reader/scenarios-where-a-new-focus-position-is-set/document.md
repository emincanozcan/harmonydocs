# Scenarios Where a New Focus Position Is Set

#### Scenario Design

If the component with the current focus disappears or is hidden, the focus needs to be set to a new position. Generally, the new focus should be on the next component located in the position of the original component, instead of the component located in front of the original component. The application can call the proactive focus API to focus on the specified component.

The following table lists the parameters of the proactive focus API.

<table><caption><b>Table 1 </b><strong>EventInfo</strong></caption><tbody><tr><th class="firstcol" id="mcps1.3.1.4.2.5.1.1" valign="top" width="25%"><p>Property</p></th><td class="cellrowborder" valign="top" width="25%"><p>Type</p></td><td class="cellrowborder" valign="top" width="25%"><p>Description</p></td><td class="cellrowborder" valign="top" width="25%"><p>Example</p></td></tr><tr><th class="firstcol" id="mcps1.3.1.4.2.5.2.1" valign="top" width="25%"><p>type</p></th><td class="cellrowborder" valign="top" width="25%"><p>EventType</p></td><td class="cellrowborder" valign="top" width="25%"><p>Type of the proactive focus event</p></td><td class="cellrowborder" valign="top" width="25%"><p>requestFocusForAccessibility</p></td></tr><tr><th class="firstcol" id="mcps1.3.1.4.2.5.3.1" valign="top" width="25%"><p>bundleName</p></th><td class="cellrowborder" valign="top" width="25%"><p>string</p></td><td class="cellrowborder" valign="top" width="25%"><p>Target bundle name</p></td><td class="cellrowborder" valign="top" width="25%"><p>Bundle name of the current application</p></td></tr><tr><th class="firstcol" id="mcps1.3.1.4.2.5.4.1" valign="top" width="25%"><p>triggerAction</p></th><td class="cellrowborder" valign="top" width="25%"><p>Action</p></td><td class="cellrowborder" valign="top" width="25%"><p>Action that triggers an event</p></td><td class="cellrowborder" valign="top" width="25%"><p>Click or other operations have no impact.</p></td></tr><tr><th class="firstcol" id="mcps1.3.1.4.2.5.5.1" valign="top" width="25%"><p>customId</p></th><td class="cellrowborder" valign="top" width="25%"><p>string</p></td><td class="cellrowborder" valign="top" width="25%"><p>Component ID</p></td><td class="cellrowborder" valign="top" width="25%"><p>abc345</p></td></tr></tbody></table>

#### Development Examples

import accessibility from '@ohos.accessibility';

@Entry
@Component
export struct Rule\_2\_1\_12 {
  title: string = 'Rule 2.1.12';
  eventInfo: accessibility.EventInfo = ({
    type: 'requestFocusForAccessibility',
    bundleName: 'com.example.pagesrouter',
    triggerAction: 'common',
    customId: 'button1'
  });

  build() {
    NavDestination() {
      Column() {
        Blank()
        Button('button1')
          .accessibilityText('Click to focus on button2')
          .align(Alignment.Center)
          .fontSize(20)
          .id('button1')
          .onClick(() => {
            this.eventInfo.customId = 'button2';
            accessibility.sendAccessibilityEvent(this.eventInfo).then(() => {
              console.info(\`Succeeded in send event, eventInfo is ${JSON.stringify(this.eventInfo)}\`);
            });
          })
        Blank().height('10px')
        Button('button2')
          .accessibilityText('Click to focus on button1')
          .align(Alignment.Center)
          .fontSize(20)
          .id('button2')
          .onClick(() => {
            this.eventInfo.customId = 'button1';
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

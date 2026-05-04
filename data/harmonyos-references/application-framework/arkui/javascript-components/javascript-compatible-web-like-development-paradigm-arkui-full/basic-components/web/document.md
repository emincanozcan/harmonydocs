# web

The **<web>** component displays web page content.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/B6eVnfFITf67Gn0Ot1WmUQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062256Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=3654235D5BE6555452916A82FCC573FEC4F6EC4E3F6797AF043EA99AB5BB43E9)

This component is supported since API version 6. Updates will be marked with a superscript to indicate their earliest API version.

#### Required Permissions

ohos.permission.INTERNET, required only for accessing online web pages.

#### Constraints

The **<web>** component does not follow the transition animation. A page allows only one **<web>** component.

#### Child Components

Not supported

#### Attributes

| Name | Type | Default Value | Mandatory | Description |
| :-- | :-- | :-- | :-- | :-- |
| src | string | \- | No | Address of the web page to be displayed. Make sure the website domain name uses the HTTPS protocol. |
| id | string | \- | No | Unique ID of the component. |

#### Styles

Universal style settings are not supported.

#### Events

Only the following events are supported.

| Name | Parameter | Description |
| :-- | :-- | :-- |
| pagestart | {url: string} | Triggered when web page loading starts. |
| pagefinish | {url: string} | Triggered when web page loading is completed. |
| error | {url: string, errorCode: number, description: string} | Triggered when an error occurs during web page loading or opening. |

#### Methods

The following methods are supported.

| Name | Parameter | Description |
| :-- | :-- | :-- |
| reload | \- | Reloads a page. |

#### Example

<!-- xxx.hml -->
<div style="height: 500px; width: 500px; flex-direction: column;">
    <button onclick="reloadWeb">click to reload</button>
    <web src="www.example.com" id="web" onpagestart="pageStart" onpagefinish="pageFinish" on:error="pageError"></web>
</div>

// xxx.js
export default {
    reloadWeb() {
        this.$element('web').reload()
    },

    pageStart: function(e) {
        console.info('web pageStart: ' + e.url)
    },

    pageFinish: function(e) {
        console.info('web pageFinish: ' + e.url)
    },

    pageError: function(e) {
        console.info('web pageError url: ' + e.url)
        console.info('web pageError errorCode: ' + e.errorCode)
        console.info('web pageError description: ' + e.description)
    }
}

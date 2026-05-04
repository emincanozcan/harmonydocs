# Supporting SmartFill for HTML5

This section describes how to implement SmartFill when an HTML5 file is loaded in web components within ArkWeb.

#### Prerequisites

-   The SmartFill function has been enabled on the user device. To enable the function, a user needs to go to **Settings** > **Privacy and security** > **SmartFill** on their device.
-   The device has been connected to the Internet and a HUAWEI ID has signed in on the device.
-   The app has integrated [SmartFill](../../introduction-to-smartfill/document.md#section1167564853816).

#### Display Effect

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/R63ME0wsTC6FLdYzuLOAiQ/en-us_image_0000002503412171.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062119Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=56CDC8A13907998D010EB6A7EE370828BDCDBF90515EDD84B8D09C39B78D5D75 "Click to enlarge")

#### Sample Code

-   Load the HTML5 file in [web components](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-web) within ArkWeb.

import { webview } from '@kit.ArkWeb';

@Entry
@Component
struct Index {
  controller: webview.WebviewController = new webview.WebviewController();
  build() {
    Column() {
      // Load the HTML5 file during component creation.
      Web({ src: $rawfile("autofill\_h5.html"), controller: this.controller })
    }
  }
}

-   The following is an example of loading **autofill\_h5.html**: Configure the [autocomplete](../mapping-between-html5-third-party-framework-configuration-items-and-harmonyos-co/document.md#section4813203065916) attribute for the input box (subnode of the form) to support SmartFill. In the code, include the form submission API link in **action**. After form submission and the page navigation information changes, if the conditions for saving recent forms are met, the corresponding pop-up will be displayed. The following is a configuration example:

<!DOCTYPE html>
<html>
<head>
    <meta content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=0;" name="viewport"/>
    <title>SmartFill H5 Test</title>
</head>
<body>
<h4>SmartFill H5 Test</h4>
<!--The link of the form submission interface must be configured for the value of the action tag.-->
<form method="POST" action="">
    <label for="nickname" style="width: 90px; display: inline-block; text-align: end;">Nickname:</label>
    <!--Smart fill is supported by configuring the autocomplete attribute.-->
    <input type="text" id="nickname" autocomplete="nickname"/><br/><br/>
    <label for="name" style="width: 90px; display: inline-block; text-align: end;">Name:</label>
    <input type="text" id="name" autocomplete="name"/><br/><br/>
    <label for="tel-national" style="width: 90px; display: inline-block; text-align: end;">Phone:</label>
    <input type="number" id="tel-national" autocomplete="tel-national"/><br/><br/>
    <label for="email" style="width: 90px; display: inline-block; text-align: end;">Email:</label>
    <input type="text" id="email" autocomplete="email"/><br/><br/>
    <label for="id-card-number" style="width: 90px; display: inline-block; text-align: end;">ID number:</label>
    <input type="number" id="id-card-number" autocomplete="id-card-number"/><br/><br/>
    <label for="street-address" style="width: 90px; display: inline-block; text-align: end;">Address with street information:</label>
    <input type="text" id="street-address" autocomplete="street-address"/><br/><br/>
    <div align="center">
        <button type="submit" style="width: 80px">Submit</button>
    </div>
</form>
</body>
</html>

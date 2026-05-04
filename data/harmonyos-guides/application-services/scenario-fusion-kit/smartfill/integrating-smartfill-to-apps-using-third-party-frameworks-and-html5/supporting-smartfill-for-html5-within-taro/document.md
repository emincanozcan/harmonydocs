# Supporting SmartFill for HTML5 Within Taro

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/2taVGMyuReiLg6jV_hSu5A/caution_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062119Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=AC08C94B5C64673438759C7193610DEBD6992064A2A19C2A8C950B701E6ED279)

Currently, only apps that use HarmonyOS-adapted third-party frameworks are supported.

Follow the official [Harmony Hybrid | Taro document](https://docs.taro.zone/en/docs/harmony-hybrid/) to set up the environment.

#### Prerequisites

-   A HarmonyOS app has been developed based on web.
-   The SmartFill function has been enabled on the user device. To enable the function, a user needs to go to **Settings** > **Privacy and security** > **SmartFill** on their device.
-   The device has been connected to the Internet and a HUAWEI ID has signed in on the device.
-   The app has integrated [SmartFill](../../introduction-to-smartfill/document.md#section1167564853816).

#### Preparations

Configure a HarmonyOS-adapted Taro development environment.

#### Display Effect

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/qdugTTUKQwmVEctP-p-KHA/en-us_image_0000002470492170.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062119Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=2D02F8B07893F09D77513AC59FD7ADA5AF8A0E047F7DDFC8087761A97024777E "Click to enlarge")

#### Sample Code

The sample code illustrates only the SmartFill integration part. You can modify the code based on your needs. Add the **nativeProps** section to the input component of Taro and set the [autocomplete](../mapping-between-html5-third-party-framework-configuration-items-and-harmonyos-co/document.md#section4813203065916) attribute in **nativeProps** to support SmartFill. After form submission and the page navigation information changes, if the conditions for saving recent forms are met, the corresponding pop-up will be displayed. (It is recommended that the HTML tag **<button>** be used for form submission.) Sample code:

import { View, Text, Input, Form } from "@tarojs/components";
import Taro, { useLoad } from "@tarojs/taro";
import "./index.scss";

export default function Demo() {
  useLoad(() => {
    console.info("Page loaded.");
  });
  function handleSubmit(e) {
    Taro.request({
      // Set the URL to the actual API URL.
      url: "",
      method: "POST",
    });
  }
  return (
    <Form onSubmit={handleSubmit}>
      <View className="native-form">
        <View className="form-item">
          <Text className="col-md-4">Nickname:</Text>
          <View className="col-md-6">
            <Input
              className="form-value"
              name="nickname"
              type="text"
              nativeProps={{ autocomplete: "nickname" }}
            ></Input>
          </View>
        </View>
        <View className="form-item">
          <Text className="col-md-4">Name:</Text>
          <View className="col-md-6">
            <Input
              className="form-value"
              name="name"
              type="text"
              nativeProps={{ autocomplete: "name" }}
            ></Input>
          </View>
        </View>
        <View className="form-item">
          <Text className="col-md-4">Phone:</Text>
          <View className="col-md-6">
            <Input
              className="form-value"
              name="tel"
              type="text"
              nativeProps={{ autocomplete: "tel-national" }}
            ></Input>
          </View>
        </View>
        <View className="form-item">
          <Text className="col-md-4">Email:</Text>
          <View className="col-md-6">
            <Input
              className="form-value"
              name="email"
              type="text"
              nativeProps={{ autocomplete: "email" }}
            ></Input>
          </View>
        </View>
        <View className="form-item">
          <Text className="col-md-4">ID card number:</Text>
          <View className="col-md-6">
            <Input
              className="form-value"
              name="idcard"
              type="text"
              nativeProps={{ autocomplete: "id-card-number" }}
            ></Input>
          </View>
        </View>
        <View className="form-item">
          <Text className="col-md-4">Address with street information:</Text>
          <View className="col-md-6">
            <Input
              className="form-value"
              name="street-address"
              type="text"
              nativeProps={{ autocomplete: "street-address" }}
            ></Input>
          </View>
        </View>
      </View>
      <View className="button">
        <button className="button">Submit</button>
      </View>
    </Form>
  );
}

The content of **index.scss** is as follows:

.form-item {
  display: flex;
  flex-wrap: wrap;
  flex-direction: row;
  align-items: center;
  justify-content: flex-start;
  margin-top: 20px;
  .col-md-4 {
    width: 30%;
    text-align: right;
    font-size: 32px;
  }
  .col-md-6 {
    width: 50%;
    .form-value {
      width: 100%;
      border-style: solid;
      border-width: 1px;
      border-color: #333333;
      font-size: 32px;
    }
  }
}
.button {
  width: 15%;
  background-color: #4caf50;
  border: none;
  color: white;
  padding: 16px 32px;
  text-align: center;
  text-decoration: none;
  display: inline-block;
  font-size: 24px;
  margin-left: 30%;
  margin-top: 20px;
}

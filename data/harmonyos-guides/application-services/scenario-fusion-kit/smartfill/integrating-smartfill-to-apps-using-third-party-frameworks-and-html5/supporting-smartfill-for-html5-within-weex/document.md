# Supporting SmartFill for HTML5 Within Weex

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/VCoN8_4WSlmSBubdlXrInA/caution_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062119Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=65BCF2285C98B40131520DB3A74860957AE50E9751CBC1273A498D033AF95545)

Currently, only apps that use HarmonyOS-adapted third-party frameworks are supported.

#### Prerequisites

-   The SmartFill function has been enabled on the user device. To enable the function, a user needs to go to **Settings** > **Privacy and security** > **SmartFill** on their device.
-   The device has been connected to the Internet and a HUAWEI ID has signed in on the device.
-   The app has integrated [SmartFill](../../introduction-to-smartfill/document.md#section1167564853816).

#### Preparations

Configure a HarmonyOS-adapted Weex project.

#### Display Effect

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/rWlumLGlQqOm08L12P8dfw/en-us_image_0000002503572071.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062119Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=C9A450F6F9D4E915A37A068BC020D36AE64050DDD834D8D2EB1E141E450122D1 "Click to enlarge")

#### Sample Code

Configure the [autocomplete](../mapping-between-html5-third-party-framework-configuration-items-and-harmonyos-co/document.md#section4813203065916) attribute for the input box (subnode of the form) to support SmartFill. In the code, include the form submission API link in **action**. After form submission and the page navigation information changes, if the conditions for saving recent forms are met, the corresponding pop-up will be displayed. Sample code:

<template>
  <div class="text-auto-fill">
    <text class="header">Weex H5 Test</text>
    <form action="">
      <div class="form-item">
        <label for="nickname" class="label">Nickname</label>
        <div class="input">
          <input id="nickname" type="text" class="form-value" name="nickname" autocomplete="nickname">
        </div>
      </div>
      <div class="form-item">
        <label for="name" class="label">Name</label>
        <div class="input">
          <input id="name" type="text" class="form-value" name="name" autocomplete="name">
        </div>
      </div>
      <div class="form-item">
        <label for="tel-national" class="label">Phone</label>
        <div class="input">
          <input id="tel-national" type="number" class="form-value" name="tel-national" autocomplete="tel-national">
        </div>
      </div>
      <div class="form-item">
        <label for="email" class="label">Email</label>
        <div class="input">
          <input id="email" type="text" class="form-value" name="email" autocomplete="email">
        </div>
      </div>
      <div class="form-item">
        <label for="id-card-number" class="label">ID card number</label>
        <div class="input">
          <input id="id-card-number" type="number" class="form-value" name="id-card-number" autocomplete="id-card-number">
        </div>
      </div>
      <div class="form-item">
        <label for="street-address" class="label">Address with street information</label>
        <div class="input">
          <input id="street-address" type="text" class="form-value" name="street-address" autocomplete="street-address">
        </div>
      </div>
      <div class="form-button">
        <button class="button" type="submit">Submit</button>
      </div>
    </form>
  </div>
</template>
<script>
export default {
  data() {
    return {};
  }
};
</script>
<style scoped>
.header {
  width: 100%;
  display: flex;
  justify-content: center;
  font-size: 40px;
}
.form-item {
  display: flex;
  flex-wrap: wrap;
  flex-direction: row; 
  align-items: center;
  justify-content: flex-start;
  margin-top: 20px;
  .label {
    width: 30%;
    line-height: 1.6;
    text-align: right;
  }
  .input {
    width: 50%;
    .form-value {
      width: 100%;
      line-height: 1.6;
      border-style: solid;
      border-width: 1px;
      border-color: #333333;
    }
  }
}
.form-button {
  width: 100%;
  margin-top: 20px;
  display: flex;
  align-items: center;
  .button {
    background-color:  blue;
    color: white;
    height: 47px;
    border: 0;
    font-size: 30px;
    border-radius: 15px;
    width: 200px;
    text-align: center;
  }
}
</style>

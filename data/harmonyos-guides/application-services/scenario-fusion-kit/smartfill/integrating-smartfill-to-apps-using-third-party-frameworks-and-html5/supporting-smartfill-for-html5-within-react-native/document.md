# Supporting SmartFill for HTML5 Within React Native

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/OVFtJCOISrajfM5O8f8M-w/caution_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062119Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=55D6438613020E8E1BCC8C313FF8753E5D2F4AB3ECD19B37255D2FED9FA3DFC3)

Currently, only apps that use HarmonyOS-adapted third-party frameworks are supported.

Follow the official [HarmonyOS-adapted React Native environment setup guide](https://gitcode.com/openharmony-sig/ohos_react_native/tree/master/docs/en) to set up the environment.

#### Prerequisites

-   The SmartFill function has been enabled on the user device. To enable the function, a user needs to go to **Settings** > **Privacy and security** > **SmartFill** on their device.
-   The device has been connected to the Internet and a HUAWEI ID has signed in on the device.
-   The app has integrated [SmartFill](../../introduction-to-smartfill/document.md#section1167564853816).

#### Preparations

Configure a HarmonyOS-adapted React Native project.

#### Input Box Display Effect of React Native

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/2n4wRU5EQZ6r3zPtfqwiIg/en-us_image_0000002470492182.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062119Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=418C06FB4F9C8B377AC58AFEE2508912485002D055805D990095387F6E079F71 "Click to enlarge")

#### Sample Code

For the TextInput component of React Native, you need to set [textContentType](../mapping-between-html5-third-party-framework-configuration-items-and-harmonyos-co/document.md#section182639485919) to support SmartFill. The sample code is as follows:

import React from 'react';
import { Text, TextInput, View, StyleSheet } from 'react-native';

const styles = StyleSheet.create({
  default: {
    borderWidth: StyleSheet.hairlineWidth,
    borderColor: '#0f0f0f',
    flex: 1,
    fontSize: 13,
    padding: 4,
    height: 80,
    width: 200,
  },
  labelContainer: {
    flexDirection: 'row',
    marginVertical: 2,
  },
  label: {
    width: 140,
    textAlign: 'right',
    marginRight: 10,
    paddingTop: 2,
    fontSize: 15,
  },
  inputContainer: {
    flex: 1,
  }
});
class WithLabel extends React.Component<$FlowFixMeProps> {
  render(): React.Node {
    return (
      <View style={styles.labelContainer}>
        <Text style={styles.label}>{this.props.label}</Text>
        <View style={styles.inputContainer}>{this.props.children}</View>
      </View>
    );
  }
}
const RNTesterApp = () => {
  return (
    <View style={{width: '100%', height: '100%'}}>
      <WithLabel label="NickName">
        <TextInput textContentType="nickname" style={styles.default} />
      </WithLabel>
      <WithLabel label="Name">
        <TextInput textContentType="name" style={styles.default} />
      </WithLabel>
      <WithLabel label="Phone">
        <TextInput textContentType="telephoneNumber" style={styles.default} />
      </WithLabel>
      <WithLabel label="Email">
        <TextInput textContentType="emailAddress" style={styles.default} />
      </WithLabel>
      <WithLabel label="ID number">
        <TextInput textContentType="idCardNumber" style={styles.default} />
      </WithLabel>
      <WithLabel label="Format Address">
        <TextInput textContentType="formatAddress" style={styles.default} />
      </WithLabel>
      <WithLabel label="Full Street Address">
        <TextInput textContentType="fullStreetAddress" style={styles.default}  />
      </WithLabel>
      <WithLabel label="Detail Info Without Street">
        <TextInput textContentType="detailInfoWithoutStreet" style={styles.default} />
      </WithLabel>
    </View>
  );
};
export default RNTesterApp;

#### HTML5 Page Input Box Display Effect of React Native

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/lFRZ-bNTSfy4supuUE5QFg/en-us_image_0000002470332186.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062119Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=B66F07E0E9DD962929DD61119EDFDE59F688292A828BC7018B6A98112E96FC4E "Click to enlarge")

For an HTML5 page loaded in the React Native framework, you can configure the [autocomplete](../mapping-between-html5-third-party-framework-configuration-items-and-harmonyos-co/document.md#section4813203065916) attribute for the input box (subnode of the form) to support SmartFill. The sample code is as follows:

import React from 'react';
import { View } from 'react-native';
import { WebView } from 'react-native-webview';

const RNTesterApp = () => {
  return (
    <View style={{width: '100%', height: '100%'}}>
      <WebView
        source={require('./autofill\_h5.html')}
        style={{flex: 1, paddingTop: 50}}
      />
    </View>
  );
};

export default RNTesterApp;

For details about how the implementation of **autofill\_h5.html**, please refer to the [sample code](../supporting-smartfill-for-html5/document.md#li5559949121818).

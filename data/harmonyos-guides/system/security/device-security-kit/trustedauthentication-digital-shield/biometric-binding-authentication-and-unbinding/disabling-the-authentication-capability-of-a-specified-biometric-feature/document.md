# Disabling the Authentication Capability of a Specified Biometric Feature

#### Use Cases

Users can disable the authentication capability of a specified biometric feature by specifying the biometric information.

#### Restrictions

Currently, this function is supported only on phones. The app server must be connected for device-cloud collaborative authentication.

#### Service Process

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/boUJJ-mbRGCkr6ydY56wLA/en-us_image_0000002514988431.jpg?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062007Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=502A7D20C1F6F83CD0ED7492B38394BAA6E9C66F1F476E5D2C25824F27F1D13D "Click to enlarge")

#### API Description

For details about the API, please refer to [API Reference](https://developer.huawei.com/consumer/en/doc/harmonyos-references/devicesecurity-arktsapi-errcode-trusted-auth).

| 
API

 | 

Description

 |
| :-- | :-- |
| 

[disableTrustedBioAuthentication](https://developer.huawei.com/consumer/en/doc/harmonyos-references/devicesecurity-trusted-auth-api#section129741528131215)(authID: bigint, authType: [AuthType](https://developer.huawei.com/consumer/en/doc/harmonyos-references/devicesecurity-trusted-auth-api#section58527274920)): Promise<void>

 | 

Disables the authentication capability of a specified biometric feature.

 |

#### Development Procedure

1.  Import the trustedAuthentication module and dependent modules.
    
    import { trustedAuthentication} from '@kit.DeviceSecurityKit';
    import { BusinessError} from '@kit.BasicServicesKit';
    import { hilog } from '@kit.PerformanceAnalysisKit';
    
2.  Send a request to the app server to check whether the account has enabled biometric authentication. You can initiate a request to disable the authentication capability of a specified biometric feature only after confirming that biometric authentication is enabled.
3.  Before initiating a request to disable the authentication capability of a specified biometric feature, retrieve the **authID** value obtained during [digital shield password setup](../../digital-shield-password-management/setting-the-digital-shield-password/document.md) from the server for the current account.
4.  Call the API provided by the digital shield service to disable the authentication capability of a specified biometric feature.
    
    const TAG = "TrustedAuthenticationJsTest";
    try {
     const authID: bigint = 1687413472599354502n;// In actual use, replace the value with the authID of the account obtained from the server.
     const authType = trustedAuthentication.AuthType.AUTH\_TYPE\_FACE; // Replace the value with the biometric feature to be unbound.
     const remainTimes = await trustedAuthentication.disableTrustedBioAuthentication(authID, authType);
    } catch (err) {
      let e: BusinessError = err as BusinessError;
      hilog.error(0x0000, TAG, 'disableTrustedBioAuthentication: %{public}d %{public}s', e.code, e.message);
    }
    
5.  After receiving the unbinding success result from the device, unbind the specified biometric feature information from the app server.

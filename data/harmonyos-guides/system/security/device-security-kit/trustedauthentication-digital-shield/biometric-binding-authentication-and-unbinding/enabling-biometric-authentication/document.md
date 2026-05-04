# Enabling Biometric Authentication

#### Use Cases

After a digital shield password is set and successfully authenticated, a user can bind their face or fingerprint information enrolled in the system to their account to enable biometric authentication. Then the user will be able to use the bound biometric features (face or fingerprint) to quickly authenticate their identity and complete transfer transactions.

#### Restrictions

Currently, this function is supported only on phones. The facial authentication function is supported only on devices that support **3D facial recognition**. Currently, only one fingerprint or face can be bound for payment authentication, and the app server must be used for device-cloud collaborative authentication. The API provided by User Authentication Kit for [obtaining supported authentication capabilities](../../../../user-authentication-kit/user-authentication-development/obtaining-supported-authentication-capabilities/document.md) can be used to check whether the device supports 3D facial recognition.

#### Service Process

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/oNVkTVvkQjOyDKvtaad8qg/en-us_image_0000002482788454.jpg?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062007Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=3E15B4217E8FB7CAF22D3F980FEE2E8463D64043BE3AAAF134AB99B15605CECB "Click to enlarge")

#### API Description

For details about the APIs, please refer to [API Reference](https://developer.huawei.com/consumer/en/doc/harmonyos-references/devicesecurity-trusted-auth-api).

| 
API

 | 

Description

 |
| :-- | :-- |
| 

[trustedAuthentication](https://developer.huawei.com/consumer/en/doc/harmonyos-references/devicesecurity-trusted-auth-api#section6763105845111)(challenge: Uint8Array, authID: bigint, label: TUILable): Promise<[AuthToken](https://developer.huawei.com/consumer/en/doc/harmonyos-references/devicesecurity-trusted-auth-api#section20919104010476)\>

 | 

Authenticates the digital shield password.

 |
| 

[getBiometricAuthToken](https://developer.huawei.com/consumer/en/doc/harmonyos-references/devicesecurity-trusted-auth-api#section627215120542)(operType: [OperateType](https://developer.huawei.com/consumer/en/doc/harmonyos-references/devicesecurity-trusted-auth-api#section14617053498), tuiAuthToken: Uint8Array, bioAuthToken: Uint8Array): Promise<AuthToken>

 | 

Obtains the **authToken** generated from biometric binding.

 |

#### Development Procedure

1.  Import the huks module, userAuth module, trustedAuthentication module, and dependent modules.
    
    import { resourceManager } from '@kit.LocalizationKit'
    import { huks } from '@kit.UniversalKeystoreKit';
    import { userAuth } from '@kit.UserAuthenticationKit';
    import { BusinessError } from '@kit.BasicServicesKit';
    import { trustedAuthentication } from '@kit.DeviceSecurityKit';
    import { cryptoFramework } from '@kit.CryptoArchitectureKit';
    import { hilog } from '@kit.PerformanceAnalysisKit';
    import { common } from '@kit.AbilityKit';
    
2.  Use the API provided by User Authentication Kit to [check whether the device has enrolled related credential information](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-useriam-userauth#userauthgetenrolledstate12).
3.  Initialize the signature session. For details, please refer to [Signing and Signature Verification](../../../../universal-keystore-kit/local-key-management/key-use/signing-and-signature-verification/signing-and-signature-verification-arkts/document.md) of Universal Keystore Kit.
4.  Call the digital shield password authentication API [trustedAuthentication](https://developer.huawei.com/consumer/en/doc/harmonyos-references/devicesecurity-trusted-auth-api#section6763105845111) to initiate a password authentication request before biometric authentication.
    
    async function PwdVerify(challenge: Uint8Array, context: common.UIAbilityContext):Promise<trustedAuthentication.AuthToken> {
      try {
        const authID: bigint = 11842183505170721246n;// In actual use, replace the value with the **authID** of the account obtained from the server.
        const resourceMgr: resourceManager.ResourceManager = context.resourceManager;
        const fileData : Uint8Array = await resourceMgr.getRawFileContent('test\_logo\_rgba.png'); // In actual use, replace the value with the name of the app logo image to be displayed on the TUI.
        const buffer = fileData.buffer;
        const label:trustedAuthentication.TUILable = {
          image: buffer as ArrayBuffer,
          title: "Digital Shield Password Authentication",
        }
        const result = await trustedAuthentication.trustedAuthentication(challenge, authID, label);
        return result;
      } catch (err) {  
        hilog.error(0x0000, 'testTag', \`Failed to trustedAuthentication, code:${err.code}, message:${err.message}\`);
        throw new Error('Password verify failed:' + (err as BusinessError).message);
      }
    }
    const rand = cryptoFramework.createRandom();
    const len: number = 32;
    const challenge: Uint8Array = rand?.generateRandomSync(len)?.data;// In actual use, replace the value with the challenge obtained from Universal Keystore Kit during session initialization.
    let context = this.getUIContext().getHostContext() as common.UIAbilityContext;
    const authToken: trustedAuthentication.AuthToken = await PwdVerify(challenge, context);
    
5.  Call the API provided by User Authentication Kit to start the biometric authentication control and [initiate authentication](../../../../user-authentication-kit/user-authentication-development/initiating-user-authentication/document.md).
6.  After the subscribed biometric authentication result is obtained, integrate the digital shield password authentication result and biometric authentication result, and initiate a biometric binding request.
    
    let tuiAuthToken = new Uint8Array(1024);// In actual use, replace the value with the **authToken** data obtained from password authentication in step 6.
    let bioAuthToken = new Uint8Array(1024);// In actual use, replace the value with the **authToken** data obtained from biometric authentication in step 7.
    let operType = trustedAuthentication.OperateType.OPERATE\_TYPE\_BIOMETRIC\_AUTH;
    trustedAuthentication.getBiometricAuthToken(operType, tuiAuthToken, bioAuthToken).then((newBioAuthToken) => {
      let authToken = newBioAuthToken.authToken as Uint8Array;
    });
    
7.  Sign the **authToken** data obtained from biometric binding by referring to [Signing and Signature Verification](../../../../universal-keystore-kit/local-key-management/key-use/signing-and-signature-verification/signing-and-signature-verification-arkts/document.md) of Universal Keystore Kit. Then end the session.
8.  The app can perform signature verification on the biometric feature obtained from the signature, and bind the biometric credential information to the account information on the app server.

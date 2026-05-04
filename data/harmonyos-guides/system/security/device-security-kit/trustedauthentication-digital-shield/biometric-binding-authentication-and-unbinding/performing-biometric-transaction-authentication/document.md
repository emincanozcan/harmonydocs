# Performing Biometric Transaction Authentication

#### Use Cases

After enabling biometric authentication, a user can complete transaction authentication using the bound biometric features (face or fingerprint).

#### Restrictions

Currently, this function is supported only on phones. Only one fingerprint or face can be bound for payment authentication, and the app server must be used for device-cloud collaborative authentication.

#### Service Process

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/TYzuA8MGQpOBqvM7yd58hg/en-us_image_0000002514988425.jpg?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062007Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=B29068F9F5179FFAD5E9B020B87F023CBAD7E3A9B32B7DFED3B0A4F8E46D51DD "Click to enlarge")

#### API Description

For details about the APIs, please refer to [API Reference](https://developer.huawei.com/consumer/en/doc/harmonyos-references/devicesecurity-arktsapi-errcode-trusted-auth).

| 
API

 | 

Description

 |
| :-- | :-- |
| 

[procContentAuthentication](https://developer.huawei.com/consumer/en/doc/harmonyos-references/devicesecurity-trusted-auth-api#section1381398185415)(challenge: Uint8Array, authID: bigint, authMsg: AuthReqParams, label: TUILable): Promise<AuthToken>

 | 

Processes transaction information.

 |
| 

[getBiometricAuthToken](https://developer.huawei.com/consumer/en/doc/harmonyos-references/devicesecurity-trusted-auth-api#section627215120542)(operType: OperateType, tuiAuthToken: Uint8Array, bioAuthToken: Uint8Array): Promise<AuthToken>

 | 

Obtains the **authToken** corresponding to biometric transaction authentication.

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
    
2.  Send a request to the app server to check whether the account has enabled biometric authentication. You can initiate biometric transaction authentication only after confirming that biometric authentication is enabled.
3.  Before initiating biometric transaction authentication, retrieve the **authID** value obtained during [digital shield password setup](../../digital-shield-password-management/setting-the-digital-shield-password/document.md) from the server for the current account.
4.  Initialize the signature session. For details, please refer to [Signing and Signature Verification](../../../../universal-keystore-kit/local-key-management/key-use/signing-and-signature-verification/signing-and-signature-verification-arkts/document.md) of Universal Keystore Kit.
5.  Call the transaction information processing API [procContentAuthentication](https://developer.huawei.com/consumer/en/doc/harmonyos-references/devicesecurity-trusted-auth-api#section1381398185415) of the digital shield service to apply for transaction information confirmation before initiating biometric authentication.
    
    async function FaceAuthContent(challenge: Uint8Array, context: common.UIAbilityContext):Promise<trustedAuthentication.AuthToken> {
      try {
        const authID: bigint = 11842183505170721246n; // In actual use, replace the value with the **authID** of the account obtained from the server.
        const resourceMgr: resourceManager.ResourceManager = context.resourceManager;
        const fileData : Uint8Array = await resourceMgr.getRawFileContent('test\_logo\_rgba.png'); // In actual use, replace the value with the name of the app logo image to be displayed on the TUI.
        const reqParams:trustedAuthentication.AuthReqParams = {
          reqType: trustedAuthentication.AuthType.AUTH\_TYPE\_FACE,
          authContent: \["User: John xx", "Account: 95588180804408xxxx", "Transaction amount: 1000000000"\], // Replace the value with the actual transaction information. Each element in the array occupies one line in the transaction information on the screen.
        }
        const buffer = fileData.buffer;
        const label:trustedAuthentication.TUILable = {
          image: buffer as ArrayBuffer,
          title: "Facial Recognition-based Transaction Authentication",
        }
        const result = await trustedAuthentication.procContentAuthentication(challenge, authID, reqParams, label);
        return result;
      } catch (err) {  
        hilog.error(0x0000, 'testTag', \`Failed to procContentAuthentication, code:${err.code}, message:${err.message}\`);
        throw new Error('Content verify by face failed:' + (err as BusinessError).message);
      }
    }
    const rand = cryptoFramework.createRandom();
    const len: number = 32;
    const challenge: Uint8Array = rand?.generateRandomSync(len)?.data; // In actual use, replace the value with the challenge obtained from Universal Keystore Kit during session initialization.
    let context = this.getUIContext().getHostContext() as common.UIAbilityContext;
    const authToken: trustedAuthentication.AuthToken = await FaceAuthContent(challenge, context);
    
6.  Call the API provided by User Authentication Kit to start the biometric authentication control and [initiate authentication](../../../../user-authentication-kit/user-authentication-development/initiating-user-authentication/document.md).
7.  After the subscribed biometric authentication result is obtained, integrate the transaction information confirmation result and biometric authentication result, and initiate a biometric transaction authentication request.
    
    let tuiAuthToken = new Uint8Array(1024);// In actual use, replace the value with the **authToken** data obtained from transaction information confirmation in step 5.
    let bioAuthToken = new Uint8Array(1024);// In actual use, replace the value with the **authToken** data obtained from biometric authentication in step 6.
    let operType = trustedAuthentication.OperateType.OPERATE\_TYPE\_CONTENT\_AUTH;
    trustedAuthentication.getBiometricAuthToken(operType, tuiAuthToken, bioAuthToken).then((newBioAuthToken) => {
      let authToken = newBioAuthToken.authToken as Uint8Array;
    });
    
8.  Sign the returned **authToken** data and plaintext transaction information by referring to [Signing and Signature Verification](../../../../universal-keystore-kit/local-key-management/key-use/signing-and-signature-verification/signing-and-signature-verification-arkts/document.md) of Universal Keystore Kit. Then end the session.
9.  After the transaction information signature is verified successfully, compare the biometric credential ID used for the current transaction authentication with the bound biometric credential on the app server to ensure that they are the same.

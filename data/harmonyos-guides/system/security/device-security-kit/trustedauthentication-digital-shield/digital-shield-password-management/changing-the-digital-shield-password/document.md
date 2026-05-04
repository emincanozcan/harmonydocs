# Changing the Digital Shield Password

#### Use Cases

After activating the digital shield, users can change the digital shield password after successful authentication using the old password.

#### Restrictions

Currently, this function is supported only on phones.

#### Service Process

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/uYnh6snESEyC7cWEqOrtwA/en-us_image_0000002515108421.jpg?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062007Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=DF9F3236D85C6702913E74A0032F96D401E505E5E2C80DA804DAD8C8F10EB35F "Click to enlarge")

#### API Description

For details about the API, please refer to [API Reference](https://developer.huawei.com/consumer/en/doc/harmonyos-references/devicesecurity-trusted-auth-api).

| 
API

 | 

Description

 |
| :-- | :-- |
| 

[modifyTrustedAuthenticationPwd](https://developer.huawei.com/consumer/en/doc/harmonyos-references/devicesecurity-trusted-auth-api#section1794633020274)(challenge: Uint8Array, pwdInfo: PasswordInfo, authID: bigint, label: TUILable): Promise<AuthToken>

 | 

Changes the digital shield password.

 |

#### Development Procedure

1.  Import the huks module, trustedAuthentication module, and dependent modules.
    
    import { resourceManager } from '@kit.LocalizationKit'
    import { huks } from '@kit.UniversalKeystoreKit';
    import { BusinessError } from '@kit.BasicServicesKit';
    import { trustedAuthentication } from '@kit.DeviceSecurityKit';
    import { cryptoFramework } from '@kit.CryptoArchitectureKit';
    import { hilog } from '@kit.PerformanceAnalysisKit';
    import { common } from '@kit.AbilityKit';
    
2.  Before changing the password, retrieve the **authID** value obtained during [digital shield password setup](../setting-the-digital-shield-password/document.md) from the server for the current account.
3.  Initialize the signature session. For details, please refer to [Signing and Signature Verification](../../../../universal-keystore-kit/local-key-management/key-use/signing-and-signature-verification/signing-and-signature-verification-arkts/document.md) of Universal Keystore Kit.
4.  Call the password change API of the digital shield service to initiate a digital shield password change request.
    
    // Change the digital shield password.
    async function ModifyPwd(challenge: Uint8Array, context: common.UIAbilityContext):Promise<trustedAuthentication.AuthToken> {
     try {
       const passwordInfo: trustedAuthentication.PasswordInfo = {
         pwdType: trustedAuthentication.PasswordType.PASSWORD\_TYPE\_DIGITAL,
         pwdMaxLength: 10,
         pwdMinLength: 6,
         maxAuthFailCount: 6,
       };
       const authID: bigint = 1687413472599354502n;// In actual use, replace the value with the authID of the account obtained from the server.
       const resourceMgr: resourceManager.ResourceManager = context.resourceManager;
       const fileData : Uint8Array = await resourceMgr.getRawFileContent('test\_logo\_rgba.png'); // In actual use, replace the value with the name of the app logo image to be displayed on the TUI.
       const buffer = fileData.buffer;
       const label:trustedAuthentication.TUILable = {
         image: buffer as ArrayBuffer,
         title: "Change Password",
       }
       const authToken = await trustedAuthentication.modifyTrustedAuthenticationPwd(challenge, passwordInfo, authID, label);
       return authToken;
     } catch (err) {
       hilog.error(0x0000, 'testTag', \`Failed to modifyTrustedAuthenticationPwd, code:${err.code}, message:${err.message}\`);
       throw new Error('Modify password failed:' + (err as BusinessError).message);
     }
    }
    const rand = cryptoFramework.createRandom();
    const len: number = 32;
    const challenge: Uint8Array = rand?.generateRandomSync(len)?.data;// In actual use, replace the value with the challenge obtained from Universal Keystore Kit during session initialization.
    let context = this.getUIContext().getHostContext() as common.UIAbilityContext;
    const authToken: trustedAuthentication.AuthToken = await ModifyPwd(challenge, context);
    
5.  Sign the **authToken** data obtained from password change by referring to [Signing and Signature Verification](../../../../universal-keystore-kit/local-key-management/key-use/signing-and-signature-verification/signing-and-signature-verification-arkts/document.md) of Universal Keystore Kit. Then end the session.

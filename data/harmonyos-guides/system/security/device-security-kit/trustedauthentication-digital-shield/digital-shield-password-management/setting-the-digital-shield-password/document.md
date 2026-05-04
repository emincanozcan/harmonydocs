# Setting the Digital Shield Password

#### Use Cases

When activating the digital shield service for the first time, a user needs to set a dedicated password on the TUI. The password will be used for security verification during transaction authentication.

#### Restrictions

Currently, this function is supported only on phones.

#### Service Process

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/nnSx2wngQkSIi7qkTLCYHg/en-us_image_0000002514988423.jpg?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062007Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=066D264D7083551FC2E3B48384F19C07EDAB22D1CA65EF8DE7074AC49886B9F8 "Click to enlarge")

#### API Description

For details about the API, please refer to [API Reference](https://developer.huawei.com/consumer/en/doc/harmonyos-references/devicesecurity-trusted-auth-api).

| 
API

 | 

Description

 |
| :-- | :-- |
| 

[enableTrustedAuthentication](https://developer.huawei.com/consumer/en/doc/harmonyos-references/devicesecurity-trusted-auth-api#section1817011732511)(challenge: Uint8Array, pwdInfo: PasswordInfo, label: TUILable): Promise<AuthInfo>

 | 

Creates a digital shield password.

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
    
2.  Use the specified key alias and key property set to generate a key. For details, please refer to [Generating a Key](../../../../universal-keystore-kit/local-key-management/key-generation-and-import/key-generation/generating-a-key-arkts/document.md) of Universal Keystore Kit.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/JzrSTrRAQ3GSp-gal7QxLg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062007Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=F5E4FE5BC93DCCC0CB57598138E42BC13EF77F82C9440082992BB0AD145702E5)
    
    When specifying options for the key authentication type **tag: huks.HuksTag.HUKS\_TAG\_USER\_AUTH\_TYPE** in the key property set during key creation, you must include **huks.HuksUserAuthType.HUKS\_USER\_AUTH\_TYPE\_TUI\_PIN**. Other options can be customized based on service requirements.
    
    // Key property set example.
    let properties: Array<huks.HuksParam> = \[{
      tag: huks.HuksTag.HUKS\_TAG\_ALGORITHM,
      value: huks.HuksKeyAlg.HUKS\_ALG\_ECC
    }, {
      tag: huks.HuksTag.HUKS\_TAG\_PURPOSE,
      value: huks.HuksKeyPurpose.HUKS\_KEY\_PURPOSE\_SIGN | huks.HuksKeyPurpose.HUKS\_KEY\_PURPOSE\_VERIFY
    }, {
      tag: huks.HuksTag.HUKS\_TAG\_KEY\_SIZE,
      value: huks.HuksKeySize.HUKS\_ECC\_KEY\_SIZE\_256,
    }, {
      tag: huks.HuksTag.HUKS\_TAG\_DIGEST,
      value: huks.HuksKeyDigest.HUKS\_DIGEST\_SHA256
    },
    {
      tag: huks.HuksTag.HUKS\_TAG\_KEY\_AUTH\_PURPOSE,
      value: huks.HuksKeyPurpose.HUKS\_KEY\_PURPOSE\_SIGN
    },
    // Specify the key authentication type: TUI\_PIN/fingerprint/face.
    {
      tag: huks.HuksTag.HUKS\_TAG\_USER\_AUTH\_TYPE,
      value: huks.HuksUserAuthType.HUKS\_USER\_AUTH\_TYPE\_TUI\_PIN | huks.HuksUserAuthType.HUKS\_USER\_AUTH\_TYPE\_FINGERPRINT | huks.HuksUserAuthType.HUKS\_USER\_AUTH\_TYPE\_FACE
    },
    // Specify the key-based security authorization type (expiration type). The authorization becomes invalid after a new biometric feature (fingerprint) is enrolled.
    {
      tag: huks.HuksTag.HUKS\_TAG\_KEY\_AUTH\_ACCESS\_TYPE,
      value: huks.HuksAuthAccessType.HUKS\_AUTH\_ACCESS\_ALWAYS\_VALID
    },
    // Use the default challenge type.
    {
      tag: huks.HuksTag.HUKS\_TAG\_CHALLENGE\_TYPE,
      value: huks.HuksChallengeType.HUKS\_CHALLENGE\_TYPE\_NORMAL
    }\];
    
3.  Initialize the signature session. For details, please refer to [Signing and Signature Verification](../../../../universal-keystore-kit/local-key-management/key-use/signing-and-signature-verification/signing-and-signature-verification-arkts/document.md) of Universal Keystore Kit.
4.  Call the password setting API to initiate a digital shield password creation request.
    
    // Set the digital shield password.
    async function SetPwd(challenge: Uint8Array, context: common.UIAbilityContext):Promise<trustedAuthentication.AuthInfo> {
      try {
       // Customize property parameters for the digital shield password.
       const passwordInfo: trustedAuthentication.PasswordInfo = {
         pwdType: trustedAuthentication.PasswordType.PASSWORD\_TYPE\_DIGITAL,
         pwdMaxLength: 10,
         pwdMinLength: 6,
         maxAuthFailCount: 6
       };
    
       const resourceMgr: resourceManager.ResourceManager = context.resourceManager;
       const fileData : Uint8Array = await resourceMgr.getRawFileContent('test\_logo\_rgba.png');// In actual use, replace the value with the name of the app logo image to be displayed on the TUI.
       const buffer = fileData.buffer;
       const label:trustedAuthentication.TUILable = {
         image: buffer as ArrayBuffer,
         title: "Enable Digital Shield",
       }
       const authInfo = await trustedAuthentication.enableTrustedAuthentication(challenge, passwordInfo, label);
       return authInfo;
      } catch (err) {
       hilog.error(0x0000, 'testTag', \`Failed to enableTrustedAuthentication, code:${err.code}, message:${err.message}\`);
       throw new Error('Enable trusted authentication failed:' + (err as BusinessError).message);
      }
    }
    const rand = cryptoFramework.createRandom();
    const len: number = 32;
    const challenge: Uint8Array = rand?.generateRandomSync(len)?.data;// In actual use, replace the value with the challenge obtained from Universal Keystore Kit during session initialization.
    let context = this.getUIContext().getHostContext() as common.UIAbilityContext;
    let authInfo: trustedAuthentication.AuthInfo = await SetPwd(challenge, context);
    
5.  Sign the **authToken** data obtained from password setting by referring to [Signing and Signature Verification](../../../../universal-keystore-kit/local-key-management/key-use/signing-and-signature-verification/signing-and-signature-verification-arkts/document.md) of Universal Keystore Kit. Then end the session.

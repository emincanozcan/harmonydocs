# Disabling the Digital Shield Service

#### Use Cases

When a user no longer needs to use the digital shield, they can disable the digital shield through password authentication. If a user forgets the password or the number of consecutive password authentication failures reaches the upper limit, the digital shield password will be locked. When the digital shield is reactivated, the app will disable the initially activated digital shield without password authentication and create a new digital shield password through operations in [Setting the Digital Shield Password](../setting-the-digital-shield-password/document.md).

#### Restrictions

Currently, this function is supported only on phones.

#### Service Process

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/pg1gJZasTqaujJSI1yGWaw/en-us_image_0000002514988439.jpg?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062007Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=B480CBA2A2455508F815C5181D076CAC549BA2B76FCB5130CA7F3542A4906EC1 "Click to enlarge")

If password authentication is not required in a request to disable the digital shield, the entire process will not involve Universal Keystore Kit. The challenge generated randomly will be used to disable the digital shield.

#### API Description

For details about the API, please refer to [API Reference](https://developer.huawei.com/consumer/en/doc/harmonyos-references/devicesecurity-trusted-auth-api).

| 
API

 | 

Description

 |
| :-- | :-- |
| 

[disableTrustedAuthentication](https://developer.huawei.com/consumer/en/doc/harmonyos-references/devicesecurity-trusted-auth-api#section10828741113612)(challenge: Uint8Array, needAuth: boolean, authID: bigint, label: TUILable): Promise<AuthToken>

 | 

Disables the digital shield service.

 |

#### Development Procedure

## Disabling the Digital Shield Service with Password Authentication

1.  Import the huks module, trustedAuthentication module, and dependent modules.
    
    import { resourceManager } from '@kit.LocalizationKit'
    import { huks } from '@kit.UniversalKeystoreKit';
    import { BusinessError } from '@kit.BasicServicesKit';
    import { trustedAuthentication } from '@kit.DeviceSecurityKit';
    import { cryptoFramework } from '@kit.CryptoArchitectureKit';
    import { hilog } from '@kit.PerformanceAnalysisKit';
    import { common } from '@kit.AbilityKit';
    
2.  Before disabling the digital shield, retrieve the **authID** value obtained during [digital shield password setup](../setting-the-digital-shield-password/document.md) from the server for the current account.
3.  Initialize the signature session. For details, please refer to [Signing and Signature Verification](../../../../universal-keystore-kit/local-key-management/key-use/signing-and-signature-verification/signing-and-signature-verification-arkts/document.md) of Universal Keystore Kit.
4.  Call the API for disabling the digital shield service to initiate a digital shield disabling request.
    
    // Disable the digital shield service.
    async function DisablePwd(challenge: Uint8Array, context: common.UIAbilityContext):Promise<trustedAuthentication.AuthToken> {
     try {
       const authID: bigint = 1687413472599354502n;// In actual use, replace the value with the authID of the account obtained from the server.
       const resourceMgr: resourceManager.ResourceManager = context.resourceManager;
       const fileData : Uint8Array = await resourceMgr.getRawFileContent('test\_logo\_rgba.png'); // In actual use, replace the value with the name of the app logo image to be displayed on the TUI.
       const buffer = fileData.buffer;
       const label:trustedAuthentication.TUILable = {
         image: buffer as ArrayBuffer,
         title: "Disable Digital Shield",
       }
       const authToken = await trustedAuthentication.disableTrustedAuthentication(challenge, true, authID, label);
       return authToken;
     } catch (err) {
       hilog.error(0x0000, 'testTag', \`Failed to disableTrustedAuthentication, code:${err.code}, message:${err.message}\`);
       throw new Error('Close trusted authentication failed:' + (err as BusinessError).message);
     }
    }
    const rand = cryptoFramework.createRandom();
    const len: number = 32;
    const challenge: Uint8Array = rand?.generateRandomSync(len)?.data;// In actual use, replace the value with the challenge obtained from Universal Keystore Kit during session initialization.
    let context = this.getUIContext().getHostContext() as common.UIAbilityContext;
    const authToken: trustedAuthentication.AuthToken = await DisablePwd(challenge, context);
    
5.  Sign the **authToken** data obtained from digital shield disabling by referring to [Signing and Signature Verification](../../../../universal-keystore-kit/local-key-management/key-use/signing-and-signature-verification/signing-and-signature-verification-arkts/document.md) of Universal Keystore Kit. Then end the session.

## Disabling the Digital Shield Service Without Password Authentication

Use the 32-byte random number generated by the cryptoFramework as the challenge and directly call the API for disabling the digital shield service. The generated **authToken** information is not authenticated by password and cannot be used for signature verification.

// Disable the digital shield service.
async function DisablePwd(challenge: Uint8Array):Promise<trustedAuthentication.AuthToken> {
 try {
   const authID: bigint = 1687413472599354502n;// In actual use, replace the value with the **authID** of the account obtained from the server.
   let emptyBuffer = new ArrayBuffer(0);
   const label:trustedAuthentication.TUILable = {
     image: emptyBuffer,
     title: "",
   }
   const authToken = await trustedAuthentication.disableTrustedAuthentication(challenge, false, authID, label);
   return authToken;
 } catch (err) {
   hilog.error(0x0000, 'testTag', \`Failed to disableTrustedAuthentication, code:${err.code}, message:${err.message}\`);
   throw new Error('Close trusted authentication failed:' + (err as BusinessError).message);
 }
}
const rand = cryptoFramework.createRandom();
const len: number = 32;
const challenge: Uint8Array = rand?.generateRandomSync(len)?.data;// The challenge used here is a 32-byte random number generated using the cryptoFramework.
const authToken: trustedAuthentication.AuthToken = await DisablePwd(challenge);

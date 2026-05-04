# Obtaining the Enterprise Recovery Key for Decrypting Hard Drive Data

#### Use Case

Enterprise Data Guard Kit allows apps to obtain an enterprise recovery key. After successful configuration of the enterprise public key certificate, the enterprise recovery key can be directly obtained to decrypt hard drive data that has been encrypted.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/BnYG32OhQamvcNwQfAQouQ/caution_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062009Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=EC75631680B16B471F5FAEC407608E1BB76D048ABF85CD73E8BAB17C6145ACA8)

An enterprise recovery key can only be obtained once. After it is obtained, it can be decrypted and stored on a device that holds the enterprise private key. If an enterprise recovery key needs to be obtained again, you need to [delete the recovery key](../deleting-an-enterprise-recovery-key/document.md) first and then perform the export.

#### API Description

For details about these APIs, please refer to the [API Reference](https://developer.huawei.com/consumer/en/doc/harmonyos-references/dataguard-recoverykey).

| 
API

 | 

Description

 |
| :-- | :-- |
| 

[getEnterpriseRecoveryKey](https://developer.huawei.com/consumer/en/doc/harmonyos-references/dataguard-recoverykey#en-us_topic_0000001983615174_section169300420817)(userId: number): Promise<[EnterpriseRecoveryKeyInfo](https://developer.huawei.com/consumer/en/doc/harmonyos-references/dataguard-recoverykey#en-us_topic_0000001983615174_section35870815206)\>

 | 

Obtains an enterprise recovery key using a promise.

 |

#### Development Procedure

1.  Import the required modules.
    
    import { recoveryKey } from '@kit.EnterpriseDataGuardKit';
    import { BusinessError, osAccount } from '@kit.BasicServicesKit';
    
2.  Call the [getEnterpriseRecoveryKey](https://developer.huawei.com/consumer/en/doc/harmonyos-references/dataguard-recoverykey#en-us_topic_0000001983615174_section169300420817) API, pass the ID of the user whose enterprise recovery key needs to be obtained, and obtain the enterprise recovery key.
    
    async function testGetEnterpriseRecoveryKey() {
      try {
        let accountManager: osAccount.AccountManager = osAccount.getAccountManager();
        let userId: number = await accountManager.getOsAccountLocalId();
        recoveryKey.getEnterpriseRecoveryKey(userId).then((info: recoveryKey.EnterpriseRecoveryKeyInfo) => {
          console.info(\`Succeeded in getting enterprise recovery key.\`);
        }).catch((error: BusinessError) => {
          console.error(\`Failed to get enterprise recovery key. Code: ${error.code}, message: ${error.message}\`);
        });
      } catch (e) {
        console.error(\`Failed to testGetEnterpriseRecoveryKey. Code: ${e.code}, message: ${e.message}\`);
      }
    }

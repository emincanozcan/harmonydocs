# Obtaining the Enterprise Recovery Key for Resetting the Lock Screen Password

#### Use Case

Enterprise Data Guard Kit allows enterprise users to obtain the enterprise recovery key to reset the lock screen password when they forget it.

#### API Description

For details about these APIs, please refer to the [API Reference](https://developer.huawei.com/consumer/en/doc/harmonyos-references/dataguard-recoverykey).

| 
API

 | 

Description

 |
| :-- | :-- |
| 

[verifyUserIdentityEnterprise](https://developer.huawei.com/consumer/en/doc/harmonyos-references/dataguard-recoverykey#section1894251193414)(userId: number, userType: number, pinCode: string): Promise<void>

 | 

Verifies the lock screen password using a promise.

 |
| 

[getEnterpriseRecoveryKeyForResettingPin](https://developer.huawei.com/consumer/en/doc/harmonyos-references/dataguard-recoverykey#section391875210343)(userId: number, userType: number): Promise<[EnterpriseRecoveryKeyInfo](https://developer.huawei.com/consumer/en/doc/harmonyos-references/dataguard-recoverykey#en-us_topic_0000001983615174_section35870815206)\>

 | 

Obtains the enterprise recovery key used to reset the lock screen password using a promise.

 |

#### Development Procedure

1.  Import the required modules.
    
    import { buffer } from '@kit.ArkTS';
    import { BusinessError, osAccount } from '@kit.BasicServicesKit';
    import { recoveryKey } from '@kit.EnterpriseDataGuardKit';
    
2.  Call the [verifyUserIdentityEnterprise](https://developer.huawei.com/consumer/en/doc/harmonyos-references/dataguard-recoverykey#section1894251193414) API and pass the user ID, user type, and lock screen password to verify the lock screen password. Then call the [getEnterpriseRecoveryKeyForResettingPin](https://developer.huawei.com/consumer/en/doc/harmonyos-references/dataguard-recoverykey#section391875210343) API within 30 seconds to obtain the enterprise recovery key for resetting the lock screen password.
    
    /\*\*
     \* @param pinCode Lock screen password entered by the user.
     \*/
    async function getEnterpriseRecoveryKeyByPin(pinCode: string) {
      try {
        let accountManager: osAccount.AccountManager = osAccount.getAccountManager();
        let userId: number = await accountManager.getOsAccountLocalId();
        let accountType: osAccount.OsAccountType = await accountManager.getOsAccountType();
        console.info(\`getOsAccountType,userId: ${userId}, accountType: ${accountType}\`);
    
        let userType: number = accountType.valueOf();
        recoveryKey.verifyUserIdentityEnterprise(userId, userType, pinCode).then(() => {
          console.info(\`Succeeded in verifying user identity.\`);
          recoveryKey.getEnterpriseRecoveryKeyForResettingPin(userId, userType)
            .then((info: recoveryKey.EnterpriseRecoveryKeyInfo) => {
              console.info(\`Succeeded in getting enterprise recovery key for resetting pin.\`);
              console.info(\`EnterpriseRecoveryKeyInfo enterpriseRecoveryKey: ${buffer.from(info.enterpriseRecoveryKey)
                .toString('hex')}\`);
              console.info(\`EnterpriseRecoveryKeyInfo exportPublicKey: ${buffer.from(info.exportPublicKey)
                .toString('hex')}\`);
              console.info(\`EnterpriseRecoveryKeyInfo iv: ${buffer.from(info.iv).toString('hex')}\`);
              console.info(\`EnterpriseRecoveryKeyInfo tag: ${buffer.from(info.tag).toString('hex')}\`);
            })
            .catch((err: BusinessError) => {
              console.error(\`Failed to get enterprise recovery key for resetting pin. Code: ${err.code}, message: ${err.message}\`);
            })
        }).catch((error: BusinessError) => {
          console.error(\`Failed to verified user identity. Code: ${error.code}, message: ${error.message}\`);
        })
      } catch (e) {
        console.error(\`Failed to getEnterpriseRecoveryKeyByPin. Code: ${e.code}, message: ${e.message}\`);
      }
    }

# Checking Whether System Service Processes Are Restricted from Accessing Background User Data

#### Use Cases

Starting from 6.0.1(21), the capability of checking whether system service processes are restricted from accessing background user data is supported.

Apps can leverage this capability to check the access restrictions on system service processes.

#### API Description

For details about the API, please refer to [getRestrictedAccessBackgroundUserdataStatus](https://developer.huawei.com/consumer/en/doc/harmonyos-references/enterprisespace-spacemanager#section4269102713541).

| 
API

 | 

Description

 |
| :-- | :-- |
| 

[getRestrictedAccessBackgroundUserdataStatus](https://developer.huawei.com/consumer/en/doc/harmonyos-references/enterprisespace-spacemanager#section4269102713541)(userData: [UserDataEnum](https://developer.huawei.com/consumer/en/doc/harmonyos-references/enterprisespace-spacemanager#section8847145144416)): Promise<boolean>

 | 

Checks whether system service processes are restricted from accessing background user data. This API returns the result asynchronously through a promise.

 |

#### Development Procedure

1.  Import the Enterprise Space Kit module.
    
    import { spaceManager } from '@kit.EnterpriseSpaceKit';
    
2.  Call the [getRestrictedAccessBackgroundUserdataStatus](https://developer.huawei.com/consumer/en/doc/harmonyos-references/enterprisespace-spacemanager#section4269102713541) API to check whether system service processes are restricted from accessing background user data, and check the output.
    
    const userData: spaceManager.UserDataEnum = spaceManager.UserDataEnum.ENTERPRISE;
    try {
      const status: boolean = await spaceManager.getRestrictedAccessBackgroundUserdataStatus(userData);
      console.info(\`Succeeded in getting restricted access background user data status. status: ${status}\`);
    } catch (err) {
      console.error(\`Failed to get restricted access background user data status. Code: ${err.code}, message: ${err.message}\`);
    }

# Obtaining the List of System Service Processes Restricted from Accessing Background User Data

#### Use Cases

From 6.0.1(21), the capability of obtaining the list of system service processes that are restricted from accessing background user data is supported.

Enterprise Space Kit allows apps to obtain the system service processes added by the [addRestrictedAccessBackgroundUserdataProcessList](https://developer.huawei.com/consumer/en/doc/harmonyos-references/enterprisespace-spacemanager#section1674601141) API.

#### API Description

For details about the API, please refer to [getRestrictedAccessBackgroundUserdataProcessList](https://developer.huawei.com/consumer/en/doc/harmonyos-references/enterprisespace-spacemanager#section1362244814574).

| 
API

 | 

Description

 |
| :-- | :-- |
| 

[getRestrictedAccessBackgroundUserdataProcessList](https://developer.huawei.com/consumer/en/doc/harmonyos-references/enterprisespace-spacemanager#section1362244814574)(userData: [UserDataEnum](https://developer.huawei.com/consumer/en/doc/harmonyos-references/enterprisespace-spacemanager#section8847145144416)): Promise<ProcessConfigInfo\[\]>

 | 

Obtains the list of system service processes that are restricted from accessing background user data. This API returns the result asynchronously through a promise.

 |

#### Development Procedure

1.  Import the Enterprise Space Kit module.
    
    import { spaceManager } from '@kit.EnterpriseSpaceKit';
    
2.  Call the [getRestrictedAccessBackgroundUserdataProcessList](https://developer.huawei.com/consumer/en/doc/harmonyos-references/enterprisespace-spacemanager#section1362244814574) API to obtain the list of system service processes that are restricted from accessing background user data, and check the output.
    
    const userData: spaceManager.UserDataEnum = spaceManager.UserDataEnum.ENTERPRISE;
    try {
      const processConfigInfos: spaceManager.ProcessConfigInfo\[\] = await spaceManager.getRestrictedAccessBackgroundUserdataProcessList(userData);
      console.info(\`Succeeded in getting restricted access background user data process list. process config infos: ${JSON.stringify(processConfigInfos)}\`);
    } catch (err) {
      console.error(\`Failed to get restricted access background user data process list. Code: ${err.code}, message: ${err.message}\`);
    }

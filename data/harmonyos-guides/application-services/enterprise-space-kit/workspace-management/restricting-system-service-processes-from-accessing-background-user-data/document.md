# Restricting System Service Processes from Accessing Background User Data

#### Use Cases

Starting from 6.0.1(21), the capability of restricting system service processes from accessing background user data is supported.

Apps can leverage this capability to enforce access control when necessary. For example, in a scenario where an enterprise workspace is in the foreground while a personal space is in the background, the app can set access control for the personal space, restricting system service processes from accessing the background user data.

#### API Description

For details about the API, please refer to [setRestrictedAccessBackgroundUserdata](https://developer.huawei.com/consumer/en/doc/harmonyos-references/enterprisespace-spacemanager#section16390141073315).

| 
API

 | 

Description

 |
| :-- | :-- |
| 

[setRestrictedAccessBackgroundUserdata](https://developer.huawei.com/consumer/en/doc/harmonyos-references/enterprisespace-spacemanager#section16390141073315)(userData: [UserDataEnum](https://developer.huawei.com/consumer/en/doc/harmonyos-references/enterprisespace-spacemanager#section8847145144416), enable: boolean): Promise<void>

 | 

Sets whether to restrict system service processes from accessing background user data. This API returns the result asynchronously through a promise.

 |

#### Development Procedure

1.  Import the Enterprise Space Kit module.
    
    import { spaceManager } from '@kit.EnterpriseSpaceKit';
    
2.  Call the [setRestrictedAccessBackgroundUserdata](https://developer.huawei.com/consumer/en/doc/harmonyos-references/enterprisespace-spacemanager#section16390141073315) API to restrict system service processes from accessing background user data, and check the output.
    
    const userData: spaceManager.UserDataEnum = spaceManager.UserDataEnum.ENTERPRISE;
    const enable: boolean = false;
    try {
      await spaceManager.setRestrictedAccessBackgroundUserdata(userData, enable)
      console.info(\`Succeeded in setting restricted access background user data. userData: ${userData}, enable: ${enable}\`);
    } catch (err) {
      console.error(\`Failed to set restricted access background user data. Code: ${err.code}, message: ${err.message}\`);
    }

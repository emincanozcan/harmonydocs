# Adding a Restricted User Data Path List for a System Service Process

#### Use Cases

Starting from 6.0.1(21), the capability of adding a list of user data paths that a system service process is restricted from accessing is supported.

Apps can leverage this capability to add user data paths inaccessible to a system service process.

#### API Description

For details about the API, please refer to [addRestrictedAccessBackgroundUserdataProcessList](https://developer.huawei.com/consumer/en/doc/harmonyos-references/enterprisespace-spacemanager#section1674601141).

| 
API

 | 

Description

 |
| :-- | :-- |
| 

[addRestrictedAccessBackgroundUserdataProcessList](https://developer.huawei.com/consumer/en/doc/harmonyos-references/enterprisespace-spacemanager#section1674601141)(userData: [UserDataEnum](https://developer.huawei.com/consumer/en/doc/harmonyos-references/enterprisespace-spacemanager#section8847145144416), processName: string, disallowPaths ?: string\[\]): Promise<void>

 | 

Adds a list of user data paths that a system service process is restricted from accessing. This API returns the result asynchronously through a promise.

 |

#### Development Procedure

1.  Import the Enterprise Space Kit module.
    
    import { spaceManager } from '@kit.EnterpriseSpaceKit';
    
2.  Call the [addRestrictedAccessBackgroundUserdataProcessList](https://developer.huawei.com/consumer/en/doc/harmonyos-references/enterprisespace-spacemanager#section1674601141) API to add a list of user data paths that a system service process is restricted from accessing, and check the output.
    
    const userData: spaceManager.UserDataEnum = spaceManager.UserDataEnum.ENTERPRISE;
    const processName: string = 'testSa';
    const disallowPaths: string\[\] = \['/data/service', '/data/app'\];
    try {
      await spaceManager.addRestrictedAccessBackgroundUserdataProcessList(userData, processName, disallowPaths);
      console.info(\`Succeeded in adding restricted access background user data process list\`);
    } catch (err) {
      console.error(\`Failed to add restricted access background user data process list. Code: ${err.code}, message: ${err.message}\`);
    }

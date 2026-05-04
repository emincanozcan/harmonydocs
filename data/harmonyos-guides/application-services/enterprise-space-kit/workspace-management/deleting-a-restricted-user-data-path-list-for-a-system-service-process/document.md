# Deleting a Restricted User Data Path List for a System Service Process

#### Use Cases

Starting from 6.0.1(21), the capability of deleting the list of user data paths that a system service process is restricted from accessing is supported.

Apps can leverage this capability to delete user data paths inaccessible to a system service process.

#### API Description

For details about the API, please refer to [deleteRestrictedAccessBackgroundUserdataProcessList](https://developer.huawei.com/consumer/en/doc/harmonyos-references/enterprisespace-spacemanager#section815011291814).

| 
API

 | 

Description

 |
| :-- | :-- |
| 

[deleteRestrictedAccessBackgroundUserdataProcessList](https://developer.huawei.com/consumer/en/doc/harmonyos-references/enterprisespace-spacemanager#section815011291814)(userData: [UserDataEnum](https://developer.huawei.com/consumer/en/doc/harmonyos-references/enterprisespace-spacemanager#section8847145144416)), processName: string): Promise<void>

 | 

Deletes the list of user data paths that a system service process is restricted from accessing. This API returns the result asynchronously through a promise.

 |

#### Development Procedure

1.  Import the Enterprise Space Kit module.
    
    import { spaceManager } from '@kit.EnterpriseSpaceKit';
    
2.  Call the [deleteRestrictedAccessBackgroundUserdataProcessList](https://developer.huawei.com/consumer/en/doc/harmonyos-references/enterprisespace-spacemanager#section815011291814) API to delete the list of user data paths that a system service process is restricted from accessing, and check the output.
    
    const userData: spaceManager.UserDataEnum = spaceManager.UserDataEnum.ENTERPRISE;
    const processName: string = 'testSa';
    try {
      await spaceManager.deleteRestrictedAccessBackgroundUserdataProcessList(userData, processName);
      console.info(\`Succeeded in deleting restricted access background user data process list\`);
    } catch (err) {
      console.error(\`Failed to delete restricted access background user data process list. Code: ${err.code}, message: ${err.message}\`);
    }

# Configuring a Unidirectional or Bidirectional Inter-workspace Data Transfer Policy

#### Use Cases

Enterprise Space Kit supports the configuration of unidirectional or bidirectional inter-workspace data transfer policies on the HEM. During workspace initialization, you can call the API to configure an inter-workspace data transfer policy. To be specific, a unidirectional data transfer policy allows data file transfer only from a personal workspace to an enterprise workspace, while a bidirectional data transfer policy allows data file transfer between personal workspaces and enterprise workspaces.

#### API Description

For details about the API, please refer to [policyPush](https://developer.huawei.com/consumer/en/doc/harmonyos-references/enterprisespace-spacedatatransfer#section153991131799).

| 
API

 | 

Description

 |
| :-- | :-- |
| 

[policyPush](https://developer.huawei.com/consumer/en/doc/harmonyos-references/enterprisespace-spacedatatransfer#section153991131799)(policyContext: string): void

 | 

Configures a unidirectional or bidirectional inter-workspace data transfer policy.

 |

#### Development Procedure

1.  Import the Enterprise Space Kit module.
    
    import { fileTransfer } from '@kit.EnterpriseSpaceKit';
    
2.  Call the [policyPush](https://developer.huawei.com/consumer/en/doc/harmonyos-references/enterprisespace-spacedatatransfer#section153991131799) API to configure a unidirectional or bidirectional inter-workspace data transfer policy, and check the output.
    
    const policyContext: string =
      '{\\'config\\': {\\'inEnable\\': \\'1\\', \\'incoming\_check\\': {\\'data\_list\\': {\\'allow\\': \\'result == 1\\', \\'order\\': \\'0\\', \\'approval\\': \\'result == 2\\', \\'forbidden\\': \\'result == 3\\', \\'encryption\\': \\'result == 4\\', \\'check\_point\\': \\'Test\\', \\'check\_sequence\\': \\'1\\', \\'check\_point\_name\\': \\'TestName\\'}}, \\'outEnable\\': \\'1\\', \\'outgoing\_check\\': {\\'data\_list\\': {\\'allow\\': \\'result == 1\\', \\'order\\': \\'0\\', \\'approval\\': \\'result == 2\\', \\'forbidden\\': \\'result == 3\\', \\'encryption\\': \\'result == 4\\', \\'check\_point\\': \\'Test\\', \\'check\_sequence\\': \\'1\\', \\'check\_point\_name\\': \\'TestName\\'}}, \\'checkpoint\_config\\': {\\'data\_list\\': {\\'check\_point\_name\\': \\'TestName\\', \\'bundle\_name\\': \\'com.example.test\\', \\'ability\_name\\': \\'EntryAbility\\', \\'fun\_code\\': \\'1\\', \\'send\_param\\': \\'\\', \\'recv\_msg\\': \\'\\'}}}}';
    try {
      fileTransfer.policyPush(policyContext);
      console.info(\`Succeeded in pushing policy\`);
    } catch (err) {
      console.error(\`Failed to push policy. Code: ${err.code}, message: ${err.message}\`);
    }

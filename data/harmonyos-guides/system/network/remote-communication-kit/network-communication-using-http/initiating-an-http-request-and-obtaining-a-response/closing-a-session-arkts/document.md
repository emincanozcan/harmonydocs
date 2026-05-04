# Closing a Session (ArkTS)

When an HTTP request is completed (data has been successfully sent and acknowledged) or the communication attempt has failed due to timeout or other errors, you need to call relevant methods to close the session or release resources. This is primarily to:

-   Free up resources, such as memory, network bandwidth, and processor time, allocated during communication for data transmission and reception. Once communication is complete, these resources should be promptly released.
-   Clear all involved internal states when a session is closed, including caches and connection flags. By doing this, you can avoid potential issues such as resource leaks and state conflicts, ensuring system stability.
-   Improve performance by releasing resources promptly. For example, quick release of network bandwidth can reduce latency and enhance the efficiency of future communications.
-   Recover from communication errors more quickly to prevent resource locks or deadlocks.

Promptly closing sessions and releasing associated resources upon request completion is crucial for maintaining system health and efficiency. This not only optimizes resource utilization but also enhances system stability and reliability.

#### Constraints

The session closing capability supports phones, 2-in-1 devices, tablets, wearables, and (since 5.1.1(19)) TVs.

#### API Description

For details about the APIs, please refer to the [API Reference](https://developer.huawei.com/consumer/en/doc/harmonyos-references/remote-communication-rcp#section1044116613331).

| 
API

 | 

Description

 |
| :-- | :-- |
| 

close(): void

 | 

Closes a session. No value is returned.

 |

#### Example

1.  Import required modules.
    
    import { rcp } from '@kit.RemoteCommunicationKit';
    import { BusinessError } from '@kit.BasicServicesKit';
    
2.  Create a session, initiate a request, and close the session.
    
    // 1. Create a session.
    const session = rcp.createSession();
    // 2. Create a **Request** object, and replace **http://www.example.com** with the URL to be requested as required.
    let req = new rcp.Request("http://www.example.com/fetch", "GET");
    // 3. Initiate a request using FETCH.
    session.fetch(req).then((response) => {
      // 4. Process the response. The following is an example, which only displays the response.
      console.info(\`Response succeeded: ${response}\`);
    }).catch((err: BusinessError) => {
      // 5. Process the result error.
      console.error(\`Response err: Code is ${JSON.stringify(err.code)}, message is ${JSON.stringify(err)}\`);
    });
    session.close();

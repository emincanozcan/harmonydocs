# Canceling Network Requests (ArkTS)

In the framework of Remote Communication Kit, you can call the **session.cancel** method to cancel all ongoing requests or a specific one by passing the target request as an argument. This feature offers granular control over the execution of network requests for you.

#### Constraints

The network request cancellation capability supports phones, 2-in-1 devices, tablets, wearables, and (since 5.1.1(19)) TVs.

#### API Description

For details about the APIs, please refer to the [API Reference](https://developer.huawei.com/consumer/en/doc/harmonyos-references/remote-communication-rcp#section14571174220320).

| 
API

 | 

Description

 |
| :-- | :-- |
| 

cancel(requestToCancel?: [Request](https://developer.huawei.com/consumer/en/doc/harmonyos-references/remote-communication-rcp#section10768169134510)| [Request](https://developer.huawei.com/consumer/en/doc/harmonyos-references/remote-communication-rcp#section10768169134510)\[\]): void

 | 

-   Cancels a specified network request by passing the target request as an argument. No value is returned in this case.
-   Cancels all network requests, without the need to pass any parameter. No value is returned in this case.

 |

#### Example

1.  Import required modules.
    
    import { rcp } from '@kit.RemoteCommunicationKit';
    import { BusinessError } from '@kit.BasicServicesKit';
    
2.  Create a session, create two requests, send the requests separately, and cancel the requests.
    
    -   Cancel a specified request.
        
        // Create a session.
        const session = rcp.createSession();
        // Create request1 and request2.
        let request1 = new rcp.Request("https://www.example.com");
        let request2 = new rcp.Request("https://www.example.com");
        
        // Initiate the requests one by one.
        session.fetch(request1).then((response: rcp.Response) => {
          console.info(\`The response1 code is ${response.statusCode}\`);
        }).catch((err: BusinessError) => {
          console.error(\`Request1 error code is ${JSON.stringify(err.code)}, error message is ${JSON.stringify(err)}\`);
        })
        
        session.fetch(request2).then((response: rcp.Response) => {
          console.info(\`The response2 code is ${response.statusCode}\`);
        }).catch((err: BusinessError) => {
          console.error(\`Request2 error code is ${JSON.stringify(err.code)}, error message is ${JSON.stringify(err)}\`);
        })
        
        // Cancel request1 and request2 separately.
        session.cancel(request1);
        session.cancel(request2);
        
    -   Cancel all requests.
        
        // Create a session.
        const session = rcp.createSession();
        // Create request1 and request2.
        let request1 = new rcp.Request("https://www.example.com");
        let request2 = new rcp.Request("https://www.example.com");
        
        // Initiate the requests one by one.
        session.fetch(request1).then((response: rcp.Response) => {
          console.info(\`The response1 code is ${response.statusCode}\`);
        }).catch((err: BusinessError) => {
          console.error(\`Request1 error code is ${JSON.stringify(err.code)}, error message is ${JSON.stringify(err)}\`);
        })
        
        session.fetch(request2).then((response: rcp.Response) => {
          console.info(\`The response2 code is ${response.statusCode}\`);
        }).catch((err: BusinessError) => {
          console.error(\`Request2 error code is ${JSON.stringify(err.code)}, error message is ${JSON.stringify(err)}\`);
        })
        // Cancel all requests.
        session.cancel();

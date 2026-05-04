# Performance Maintenance and Test Based on TracingConfiguration

#### Constraints

The performance maintenance and test capability supports phones, 2-in-1 devices, tablets, wearables, and (since 5.1.1(19)) TVs.

#### Capturing Details About HTTP Request/Response Streams

During performance maintenance and testing, you can use [TracingConfiguration](https://developer.huawei.com/consumer/en/doc/harmonyos-references/remote-communication-rcp#section557714186379) to collect detailed tracing information about HTTP requests for your app In [TracingConfiguration](https://developer.huawei.com/consumer/en/doc/harmonyos-references/remote-communication-rcp#section557714186379), you can set four parameters: **verbose** (whether to enable details tracing), **infoToCollect** (type of events to be collected), **collectTimeInfo** (whether to collect time-related information), and **httpEventsHandler** (callback of the response handler for a specific operation during an HTTP request or response).

The following describes how to obtain detailed information such as data receiving time, request header receiving time, and data transmission completion time of an HTTP request/response.

1.  Import required modules. In this example, the following modules are imported as Remote Communication Kit is used to initiate network requests and handle response success and failure:
    
    import { rcp } from '@kit.RemoteCommunicationKit';
    import { BusinessError } from '@kit.BasicServicesKit';
    
2.  In [HttpEventsHandler](https://developer.huawei.com/consumer/en/doc/harmonyos-references/remote-communication-rcp#section87603011401), set **onDataReceive** (callback used when a part of the HTTP response body is received), **onHeaderReceive** (callback used to process the received headers during the response), and **onDataEnd** (callback triggered when data transmission is complete).
    
    // Define a custom response handler.
    const customHttpEventsHandler: rcp.HttpEventsHandler = {
      onDataReceive: (incomingData: ArrayBuffer) => {
        // Custom logic for processing incoming data.
        console.info('Received data:', JSON.stringify(incomingData));
        return incomingData.byteLength;
      },
      onHeaderReceive: (headers: rcp.RequestHeaders) => {
        // Custom logic for processing response headers.
        console.info('Received headers:', JSON.stringify(headers));
      },
      onDataEnd: () => {
        // Custom logic for processing data transfer completion.
        console.info('Data transfer complete');
      }
    };
    
3.  Set **verbose** in the **tracingConfig** object to **true**, indicating that detailed tracing is enabled. In the **infoToCollect** object of the **tracingConfig** object, set the values of **incomingData**, **outgoingData**, **incomingHeader**, and **outgoingHeader** to **true**.
    
    // Configure tracing settings.
    const tracingConfig: rcp.TracingConfiguration = {
      verbose: true,
      infoToCollect: {
        incomingHeader: true, // Collect header transfer-in events.
        outgoingHeader: true, // Collect header transfer-out events.
        incomingData: true, // Collect data transfer-in events.
        outgoingData: true // Collect data transfer-out events.
      },
      collectTimeInfo: true,
      httpEventsHandler: customHttpEventsHandler
    };
    const securityConfig: rcp.SecurityConfiguration = {
      tlsOptions: {
        tlsVersion: 'TlsV1.3'
      }
    };
    
4.  Call **rcp.createSession()** to pass **tracingConfig** and create a communication session object.
    
    // Create a communication session object and pass related configurations.
    const session = rcp.createSession({ requestConfiguration: { tracing: tracingConfig, security: securityConfig } });
    session.get('http://developer.huawei.com').then((response) => {
      console.info(\`Request succeeded, message is ${JSON.stringify(response)}\`);
    }).catch((err: BusinessError) => {
      console.error(\`err: err code is ${err.code}, err message is ${JSON.stringify(err)}\`);
    });
    

#### Time Points in the HTTP Request Process

In the process of performance maintenance and testing, the time points of HTTP request processing are crucial. With the detailed fields provided by **TimeInfo**, the request process can be precisely controlled. You can either directly refer to the time points or calculate durations between specified time points as required to improve testing efficiency.

Next, we will use a figure, a timeline, and a code example to provide a detailed analysis of the key time points in the request process.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/4RU124QERTOO6tF4KrsyzA/en-us_image_0000002282446270.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062018Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=B78030A512D2DC887C98C9CD72571604F0AC95F7E5531B3522A07DC0C8DFC89A "Click to enlarge")

The figure shows the general HTTP request process, covering some key time points. The following timeline will help you better understand the process.

## TimeInfo

Request initiation (time 0) -> nameLookupTimeMs (DNS resolution) -> connectTimeMs (connection establishment) -> tlsHandshakeTimeMs (TLS handshake) -> data request arriving at the server (preTransferTimeMs) -> first packet received from the server (startTransferTimeMs).

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/tFac-NpzSNGQROkCA2dBCg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062018Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=BAE1C8DC3897541E78FC56B912A7724FD4744DF2AB5A57E05885E1DD656A962C)

All time points are measured from the request initiation (0). For example, if **tlsHandshakeTimeMs** is 150.1ms, it means that the time taken from the request initiation (time 0) until the completion of the TLS handshake is 150.1 milliseconds.

Methods for calculating the durations of key phases in network requests are as follows:

-   First packet delivery duration: startTransferTimeMs – preTransferTimeMs
-   TLS handshake duration (excluding the connection setup time): tlsHandshakeTimeMs – connectTimeMs
-   Duration for receiving the remaining data: totalTimeMs – startTransferTimeMs

## Sample Code

The following code will record the preceding three key phases, so you can adjust your app performance based on the obtained time information to ensure user experience.

import { rcp } from '@kit.RemoteCommunicationKit';
import { BusinessError } from '@kit.BasicServicesKit';

// 1. Create a session and define the request URL.
const session = rcp.createSession();
const requestURL = "https://www.example.com";

// 2. To track and analyze the time consumed for each phase during a request, enable this switch.
const configuration: rcp.Configuration = {
  tracing: {
    collectTimeInfo: true
  }
}

// 3. Create a request.
const request = new rcp.Request(requestURL, "GET");
request.configuration = configuration;

// 4. Use FETCH to initiate a network request carrying the configuration.
session.fetch(request).then((response: rcp.Response) => {
// Parameters in timeInfo may be undefined. Therefore, before performing calculation based on any two parameters, add the logic to determine whether the parameters are undefined.
  if (!response.timeInfo) {
    console.error(\`timeInfo is undefined ${response.timeInfo}\`);
    return;
  }
  let remainderDataTime = response.timeInfo?.totalTimeMs - response.timeInfo?.startTransferTimeMs;
  let firstPackageTime = response.timeInfo?.startTransferTimeMs - response.timeInfo?.preTransferTimeMs;
  let TLSTime = response.timeInfo?.tlsHandshakeTimeMs - response.timeInfo?.connectTimeMs;
  
  console.info(\`First packet delivery duration${firstPackageTime}\`);
  console.info(\`TLS handshake duration (excluding the connection setup time)${TLSTime}\`);
  console.info(\`Duration for receiving the remaining data${remainderDataTime}\`);
}).catch((err: BusinessError) => {
  console.error(\`Response err, the err is ${JSON.stringify(err)}\`);
})

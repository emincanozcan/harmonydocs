# Closing a Session (C++)

When a remote communication request is completed (data has been successfully sent and acknowledged) or the communication attempt has failed due to timeout or other errors, you need to call relevant methods to close the session or release resources. This is primarily to:

-   Free up resources, such as memory, network bandwidth, and processor time, allocated during communication for data transmission and reception. Once communication is complete, these resources should be promptly released for other tasks or communications.
-   Clear all involved internal states when a session is closed, including caches and connection flags. By doing this, you can avoid potential issues such as resource leaks and state conflicts, ensuring system stability.
-   Improve performance by releasing resources promptly. For example, quick release of network bandwidth can reduce latency and enhance the efficiency of future communications.
-   Recover from communication errors more quickly to prevent resource locks or deadlocks.

Promptly closing sessions and releasing associated resources upon request completion is crucial for maintaining system health and efficiency. This not only optimizes resource utilization but also enhances system stability and reliability.

#### Constraints

The session closing capability supports phones, 2-in-1 devices, tablets, wearables, and (since 5.1.1(19)) TVs.

#### API Description

For details about the APIs, please refer to the [API Reference](https://developer.huawei.com/consumer/en/doc/harmonyos-references/remote-communication-overview#gaf659dbbb59360b9c587fb4081b52dd14).

| 
API

 | 

Description

 |
| :-- | :-- |
| 

uint32\_t HMS\_Rcp\_CloseSession([Rcp\_Session](https://developer.huawei.com/consumer/en/doc/harmonyos-references/remote-communication-overview#ga4f3a7d39c18fe6fdf01c52759213ddcd) \*\*session);

 | 

Closes a session.

 |

#### Example

1.  Import required modules on CPP.
    
    #include "RemoteCommunicationKit/rcp.h"
    #include <stdio.h>
    #include <unistd.h>
    
2.  Add the following library to **CMakeLists.txt**. (For details, please refer to [Preparations for C API Development](../../../preparations/document.md#section2095732915253).)
    
    librcp\_c.so
    
3.  Create a session, initiate a request, and close the session. Replace **http://www.example.com** with the URL to be requested as required. After the response is returned, destroy the request and close the session.
    
    void ResponseCallback(void \*usrCtx, Rcp\_Response \*response, uint32\_t errCode) {
        (void \*)usrCtx;
        if (response != NULL) {
            printf("Response status: %d\\n", response->statusCode);
        } else {
            printf("Fetch failed: errCode: %u\\n", errCode);
        }
        if (response != NULL) {
            response->destroyResponse(response);
        }
    }
    
    int main() {
        const char \*kHttpServerAddress = "http://www.example.com";
        Rcp\_Request \*request = HMS\_Rcp\_CreateRequest(kHttpServerAddress);
        request->method = RCP\_METHOD\_GET;
        uint32\_t errCode = 0;
        // Create a session.
        Rcp\_Session \*session = HMS\_Rcp\_CreateSession(NULL, &errCode);
        // Configure the request callback.
        Rcp\_ResponseCallbackObject responseCallback = {ResponseCallback, NULL};
        // Initiate a FETCH request.
        errCode = HMS\_Rcp\_Fetch(session, request, &responseCallback);
        // Wait for the asynchronous callback result. You can process the callback result based on your needs.
        usleep(1000 \* 1000 \* 3);
        printf("Fetch completed, errCode: %u\\n", errCode);
        // Cancel ongoing requests before closing the session.
        errCode = HMS\_Rcp\_CancelSession(session);
        // Close the session.
        errCode = HMS\_Rcp\_CloseSession(&session);
        // Destroy the request.
        HMS\_Rcp\_DestroyRequest(request);
        return 0;
    }

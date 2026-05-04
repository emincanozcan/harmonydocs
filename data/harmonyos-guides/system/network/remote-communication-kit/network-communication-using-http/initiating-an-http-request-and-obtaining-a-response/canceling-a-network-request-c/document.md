# Canceling a Network Request (C++)

In the framework of Remote Communication Kit, you can cancel all ongoing requests or call the **HMS\_Rcp\_CancelRequest** method to cancel a specific network request. This feature offers granular control over the execution of network requests for you. To sum up, you can flexibly use the **HMS\_Rcp\_CancelRequest** method to both optimize use of network resources and improve user experience of your app.

#### Constraints

The network request cancellation capability supports phones, 2-in-1 devices, tablets, wearables, and (since 5.1.1(19)) TVs.

#### API Description

For details about the APIs, please refer to the [API Reference](https://developer.huawei.com/consumer/en/doc/harmonyos-references/remote-communication-overview#gae7974f60c9b17a16e853befd391b7f81).

| 
API

 | 

Description

 |
| :-- | :-- |
| 

uint32\_t HMS\_Rcp\_CancelRequest([Rcp\_Session](https://developer.huawei.com/consumer/en/doc/harmonyos-references/remote-communication-overview#ga4f3a7d39c18fe6fdf01c52759213ddcd) \*session, const [Rcp\_Request](https://developer.huawei.com/consumer/en/doc/harmonyos-references/remote-communication-overview#ga98dde966841135537e05053bf4da4d5b) \*request);

 | 

Cancels a specified request or all ongoing requests in a session. No value is returned.

 |

#### Example

1.  Import required modules on CPP.
    
    #include "RemoteCommunicationKit/rcp.h"
    #include <stdio.h>
    
2.  Add the following library to **CMakeLists.txt**. (For details, please refer to [Preparations for C API Development](../../../preparations/document.md#section2095732915253).)
    
    librcp\_c.so
    
3.  Create a session, initiate a FETCH request, and call **HMS\_Rcp\_CancelRequest** to cancel the request. Destroy the request and close the session. Replace **http://www.example.com** with the URL to be requested as required.
    
    void ResponseCallback(void \*usrCtx, Rcp\_Response \*response, uint32\_t errCode)
    {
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
        const char \*kHttpServerAddress = "http://www.example.com/delete";
        Rcp\_Request \*request = HMS\_Rcp\_CreateRequest(kHttpServerAddress);
        request->method = RCP\_METHOD\_DELETE;
        uint32\_t errCode = 0;
        // Create a session.
        Rcp\_Session \*session = HMS\_Rcp\_CreateSession(NULL, &errCode);
        // Configure the request callback.
        Rcp\_ResponseCallbackObject responseCallback = {ResponseCallback, NULL};
        // Initiate a FETCH request.
        errCode = HMS\_Rcp\_Fetch(session, request, &responseCallback);
        // Cancel the request and process errCode.
        errCode = HMS\_Rcp\_CancelRequest(session, request);
        // Cancel ongoing requests before closing the session.
        errCode = HMS\_Rcp\_CancelSession(session);
        // Destroy the request.
        HMS\_Rcp\_DestroyRequest(request);
        // Close the session.
        errCode = HMS\_Rcp\_CloseSession(&session);
        // Process errCode.
        return 0;
    }

# Sending a Network Request (C++)

#### Constraints

The network request sending capability supports phones, 2-in-1 devices, tablets, wearables, and (since 5.1.1(19)) TVs.

#### Sending a Network Request Using fetchsync

Your app can send a synchronous HTTP request, where you can set information such as the request header and request body, and obtain an HTTP response from the server. This capability is used to obtain resources and supports interceptor-based request and response processing.

## API Description

For details about the APIs, please refer to the [API Reference](https://developer.huawei.com/consumer/en/doc/harmonyos-references/remote-communication-overview#ga48a83535a4658e9872ded4b0dd8c812f).

| 
API

 | 

Description

 |
| :-- | :-- |
| 

[Rcp\_Response](https://developer.huawei.com/consumer/en/doc/harmonyos-references/remote-communication-overview#gaefca0869b44c6d31f91db0b3476f7863) \*HMS\_Rcp\_FetchSync([Rcp\_Session](https://developer.huawei.com/consumer/en/doc/harmonyos-references/remote-communication-overview#ga4f3a7d39c18fe6fdf01c52759213ddcd) \*session, [Rcp\_Request](https://developer.huawei.com/consumer/en/doc/harmonyos-references/remote-communication-overview#ga98dde966841135537e05053bf4da4d5b) \*request, uint32\_t \*errCode);

 | 

Sends an HTTP request and directly obtains an HTTP response from the server.

 |

## Example

1.  Import required modules on CPP.
    
    #include "RemoteCommunicationKit/rcp.h"
    #include <stdio.h>
    
2.  Add the following library to **CMakeLists.txt**. (For details, please refer to [Preparations for C API Development](../../../preparations/document.md#section2095732915253).)
    
    librcp\_c.so
    
3.  Create a **Request** object. Replace **http://www.example.com** with the URL to be requested as required. (This code block should be inserted into the main function or other function sections for execution.)
    
    const char \*kHttpServerAddress = "http://www.example.com";
    Rcp\_Request \*request = HMS\_Rcp\_CreateRequest(kHttpServerAddress);
    
4.  Create a session. (This code block should be inserted into the main function or other function sections for execution.)
    
    uint32\_t errCode = 0;
    Rcp\_Session \*session = HMS\_Rcp\_CreateSession(NULL, &errCode);
    
5.  Initiate a request and process the returned result. (This code block should be inserted into the main function or other function sections for execution.)
    
    Rcp\_Response \*response = HMS\_Rcp\_FetchSync(session, request, &errCode);
    if (response != NULL) {
        printf("Response status: %d\\n", response->statusCode);
    } else {
        printf("Fetch failed: errCode: %u\\n", errCode);
    }
    
6.  Destroy the response and request, and close the session. (This code block should be inserted into the main function or other function sections for execution.)
    
    // Destroy the request.
    HMS\_Rcp\_DestroyRequest(request);
    // Process and destroy the response.
    if (response != NULL) {
        response->destroyResponse(response);
    }
    // Close the session.
    errCode = HMS\_Rcp\_CloseSession(&session);
    // Process errCode.
    

#### Sending an Asynchronous Network Request Using FETCH

Your app can send an asynchronous HTTP request, where you can set information such as the request header and request body, and obtain an HTTP response from the server. This capability is used to obtain resources and supports interceptor-based request and response processing.

## API Description

For details about the APIs, please refer to the [API Reference](https://developer.huawei.com/consumer/en/doc/harmonyos-references/remote-communication-overview#ga7ea546b69b9ea60ea4716ee64e8b04cb).

| 
API

 | 

Description

 |
| :-- | :-- |
| 

uint32\_t HMS\_Rcp\_Fetch([Rcp\_Session](https://developer.huawei.com/consumer/en/doc/harmonyos-references/remote-communication-overview#ga4f3a7d39c18fe6fdf01c52759213ddcd) \*session, [Rcp\_Request](https://developer.huawei.com/consumer/en/doc/harmonyos-references/remote-communication-overview#ga98dde966841135537e05053bf4da4d5b) \*request, const [Rcp\_ResponseCallbackObject](https://developer.huawei.com/consumer/en/doc/harmonyos-references/remote-communication-overview#ga815137188d22749aff74afef7387860a) \*responseCallback);

 | 

Sends an HTTP request and obtains an HTTP response from the server. This API returns the result asynchronously through **responseCallback**.

 |

## Example

1.  Import required modules on CPP.
    
    #include "RemoteCommunicationKit/rcp.h"
    #include <cstring>
    #include <stdio.h>
    #include <unistd.h>
    
2.  Add the following library to **CMakeLists.txt**. (For details, please refer to [Preparations for C API Development](../../../preparations/document.md#section2095732915253).)
    
    librcp\_c.so
    
3.  Create a **Request** object. Replace **http://www.example.com** with the URL to be requested as required. (For details, please refer to step 5.)
    
    const char \*kHttpServerAddress = "http://www.example.com";
    Rcp\_Request \*request = HMS\_Rcp\_CreateRequest(kHttpServerAddress);
    
4.  Create a session. (For details, please refer to step 5.)
    
    uint32\_t errCode = 0;
    Rcp\_Session \*session = HMS\_Rcp\_CreateSession(NULL, &errCode);
    
5.  Initiate a request, process the response, and close the session.
    
    // Response processing callback for an asynchronous request. The callback needs to be customized.
    void ResponseCallback(void \*usrCtx, Rcp\_Response \*response, uint32\_t errCode)
    {
        (void \*)usrCtx;
        if (response != NULL) {
            printf("Response status: %d\\n", response->statusCode);
        } else {
            printf("Fetch failed: errCode: %u\\n", errCode);
        }
        // Destroy the response.
        if (response != NULL) {
            response->destroyResponse(response);
        }
    }
    
    int main() {
        const char \*kHttpServerAddress = "http://www.example.com";
        // Request configuration.
        Rcp\_Configuration config;
        // Initialize parameters.
        (void)memset(&config, 0, sizeof(Rcp\_Configuration));
        // Reconfigure automatic redirection.
        config.transferConfiguration.autoRedirect = true;
        // Reconfigure request timeout parameters.
        config.transferConfiguration.timeout.transferMs = 1000 \* 10;
        config.transferConfiguration.timeout.connectMs = 1000 \* 10;
        Rcp\_Request \*request = HMS\_Rcp\_CreateRequest(kHttpServerAddress);
        request->method = RCP\_METHOD\_GET;
        request->configuration = &config;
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
        // Destroy the request.
        HMS\_Rcp\_DestroyRequest(request);
        // Close the session.
        errCode = HMS\_Rcp\_CloseSession(&session);
        // Process errCode.
        return 0;
    }
    

#### Sending a Network Request Using GET

Your app can send an HTTP GET request carrying default HTTP parameters and obtain an HTTP response from the server. Then the asynchronous callback method is used to enhance the responsiveness and efficiency of your app. Such requests are usually used to obtain data from the server.

## Example

1.  Import required modules on CPP.
    
    #include "RemoteCommunicationKit/rcp.h"
    #include <cstring>
    #include <stdio.h>
    #include <unistd.h>
    
2.  Add the following library to **CMakeLists.txt**. (For details, please refer to [Preparations for C API Development](../../../preparations/document.md#section2095732915253).)
    
    librcp\_c.so
    
3.  Create a session and initiate a GET request. Replace **http://www.example.com** with the URL to be requested as required. After the response is returned, destroy the request and close the session.
    
    void ResponseCallback(void \*usrCtx, Rcp\_Response \*response, uint32\_t errCode)
    {
        (void \*)usrCtx;
        if (response != NULL) {
            printf("Response status: %d\\n", response->statusCode);
        } else {
            printf("Fetch failed: errCode: %u\\n", errCode);
        }
        // Destroy the response.
        if (response != NULL) {
            response->destroyResponse(response);
        }
    }
    
    int main() {
        const char \*kHttpServerAddress = "http://www.example.com";
        // Request configuration.
        Rcp\_Configuration config;
        // Initialize parameters.
        (void)memset(&config, 0, sizeof(Rcp\_Configuration));
        // Reconfigure automatic redirection.
        config.transferConfiguration.autoRedirect = true;
        // Reconfigure request timeout parameters.
        config.transferConfiguration.timeout.transferMs = 1000 \* 10;
        config.transferConfiguration.timeout.connectMs = 1000 \* 10;
        Rcp\_Request \*request = HMS\_Rcp\_CreateRequest(kHttpServerAddress);
        request->method = RCP\_METHOD\_GET;
        request->configuration = &config;
        uint32\_t errCode = 0;
        // Create a session.
        Rcp\_Session \*session = HMS\_Rcp\_CreateSession(NULL, &errCode);
        // Configure the request callback.
        Rcp\_ResponseCallbackObject responseCallback = {ResponseCallback, NULL};
        // Initiate a request.
        errCode = HMS\_Rcp\_Fetch(session, request, &responseCallback);
        // Wait for the asynchronous callback result. You can process the callback result based on your needs.
        usleep(1000 \* 1000 \* 3);
        printf("Fetch completed, errCode: %u\\n", errCode);
        // Cancel ongoing requests before closing the session.
        errCode = HMS\_Rcp\_CancelSession(session);
        // Destroy the request.
        HMS\_Rcp\_DestroyRequest(request);
        // Close the session.
        errCode = HMS\_Rcp\_CloseSession(&session);
        // Process errCode.
        return 0;
    }
    

#### Sending a Network Request Using POST

Your app can send an HTTP POST request carrying default HTTP parameters and obtain an HTTP response from the server. The result will be returned asynchronously. This capability is used to submit data to the server. Unlike a GET request, in a POST request, the request body carries parameters. Such requests can be used to create resources, submit form data, or execute specific operations.

## Example

1.  Import required modules on CPP.
    
    #include "RemoteCommunicationKit/rcp.h"
    #include <cstdlib>
    #include <cstring>
    #include <stdio.h>
    #include <unistd.h>
    
2.  Add the following library to **CMakeLists.txt**. (For details, please refer to [Preparations for C API Development](../../../preparations/document.md#section2095732915253).)
    
    librcp\_c.so
    
3.  Create a session and initiate a POST request. Replace **http://www.example.com** with the URL to be requested as required. After the response is returned, destroy the request and close the session.
    
    void ResponseCallback(void \*usrCtx, Rcp\_Response \*response, uint32\_t errCode)
    {
        (void \*)usrCtx;
        if (response != NULL) {
            printf("Response status: %d\\n", response->statusCode);
        } else {
            printf("Fetch failed: errCode: %u\\n", errCode);
        }
        // Destroy the response.
        if (response != NULL) {
            response->destroyResponse(response);
        }
    }
    
    int main() {
        const char \*kHttpServerAddress = "http://www.example.com";
        const char \*content = "content";
        Rcp\_Request \*request = HMS\_Rcp\_CreateRequest(kHttpServerAddress);
        // Set request parameters.
        request->method = RCP\_METHOD\_POST;
        request->content = (Rcp\_RequestContent \*)calloc(1, sizeof(Rcp\_RequestContent));
        request->content->type = RCP\_CONTENT\_TYPE\_STRING;
        request->content->data.contentStr.buffer = content;
        request->content->data.contentStr.length = strlen(content);
        // Request configuration.
        Rcp\_Configuration config;
        // Initialize parameters.
        (void)memset(&config, 0, sizeof(Rcp\_Configuration));
        // Reconfigure automatic redirection.
        config.transferConfiguration.autoRedirect = true;
        // Reconfigure request timeout parameters.
        config.transferConfiguration.timeout.transferMs = 1000 \* 10;
        config.transferConfiguration.timeout.connectMs = 1000 \* 10;
        request->configuration = &config;
        uint32\_t errCode = 0;
        // Create a session.
        Rcp\_Session \*session = HMS\_Rcp\_CreateSession(NULL, &errCode);
        // Configure the request callback.
        Rcp\_ResponseCallbackObject responseCallback = {ResponseCallback, NULL};
        // Initiate a request.
        errCode = HMS\_Rcp\_Fetch(session, request, &responseCallback);
        // Wait for the asynchronous callback result. You can process the callback result based on your needs.
        usleep(1000 \* 1000 \* 3);
        printf("Fetch completed, errCode: %u\\n", errCode);
        // Destroy the request.
        HMS\_Rcp\_DestroyRequest(request);
        // Clear request->content.
        free(request->content);
        // Close the session.
        errCode = HMS\_Rcp\_CloseSession(&session);
        // Process errCode.
        return 0;
    }
    

#### Sending a Network Request Using PUT

Your app can send an HTTP PUT request carrying default HTTP parameters and obtain an HTTP response from the server. The result will be returned asynchronously. Such requests are usually used to update resources on the server by sending new content of a resource to a specified URL to replace all content of the resource on the server.

## Example

1.  Import required modules on CPP.
    
    #include "RemoteCommunicationKit/rcp.h"
    #include <cstdlib>
    #include <cstring>
    #include <stdio.h>
    #include <unistd.h>
    
2.  Add the following library to **CMakeLists.txt**. (For details, please refer to [Preparations for C API Development](../../../preparations/document.md#section2095732915253).)
    
    librcp\_c.so
    
3.  Create a session and initiate a PUT request. Replace **http://www.example.com** with the URL to be requested as required. After the response is returned, destroy the request and close the session.
    
    void ResponseCallback(void \*usrCtx, Rcp\_Response \*response, uint32\_t errCode)
    {
        (void \*)usrCtx;
        if (response != NULL) {
            printf("Response status: %d\\n", response->statusCode);
        } else {
            printf("Fetch failed: errCode: %u\\n", errCode);
        }
        // Destroy the response.
        if (response != NULL) {
            response->destroyResponse(response);
        }
    }
    
    int main() {
        const char \*kHttpServerAddress = "http://www.example.com";
        const char \*content = "content";
        // Create a request and set request parameters.
        Rcp\_Request \*request = HMS\_Rcp\_CreateRequest(kHttpServerAddress);
        request->method = RCP\_METHOD\_PUT;
        request->content = (Rcp\_RequestContent \*)calloc(1, sizeof(Rcp\_RequestContent));
        request->content->type = RCP\_CONTENT\_TYPE\_STRING;
        request->content->data.contentStr.buffer = content;
        request->content->data.contentStr.length = strlen(content);
        // Request configuration.
        Rcp\_Configuration config;
        // Initialize parameters.
        (void)memset(&config, 0, sizeof(Rcp\_Configuration));
        // Reconfigure automatic redirection.
        config.transferConfiguration.autoRedirect = true;
        // Reconfigure request timeout parameters.
        config.transferConfiguration.timeout.transferMs = 1000 \* 10;
        config.transferConfiguration.timeout.connectMs = 1000 \* 10;
        request->configuration = &config;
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
        // Destroy the request.
        HMS\_Rcp\_DestroyRequest(request);
        // Close the session.
        errCode = HMS\_Rcp\_CloseSession(&session);
        // Process errCode.
        // Clear the request content.
        free(request->content);
        return 0;
    }
    

#### Sending a Network Request Using HEAD

Your app can send an HTTP HEAD request carrying default HTTP parameters and obtain an HTTP response from the server. The result will be returned asynchronously. The HEAD method is similar to the GET method, except that the response to a HEAD request contains only the header. The request obtains resource metadata, such as the file size and modification date.

## Example

1.  Import required modules on CPP.
    
    #include "RemoteCommunicationKit/rcp.h"
    #include <cstring>
    #include <stdio.h>
    #include <unistd.h>
    
2.  Add the following library to **CMakeLists.txt**. (For details, please refer to [Preparations for C API Development](../../../preparations/document.md#section2095732915253).)
    
    librcp\_c.so
    
3.  Create a session and initiate a HEAD request. Replace **http://www.example.com** with the URL to be requested as required. After the response is returned, destroy the request and close the session.
    
    void ResponseCallback(void \*usrCtx, Rcp\_Response \*response, uint32\_t errCode)
    {
        (void \*)usrCtx;
        if (response != NULL) {
            printf("Response status: %d\\n", response->statusCode);
        } else {
            printf("Fetch failed: errCode: %u\\n", errCode);
        }
        // Destroy the response.
        if (response != NULL) {
            response->destroyResponse(response);
        }
    }
    
    int main() {
        const char \*kHttpServerAddress = "http://www.example.com/head";
        Rcp\_Request \*request = HMS\_Rcp\_CreateRequest(kHttpServerAddress);
        request->method = RCP\_METHOD\_HEAD;
        // Request configuration.
        Rcp\_Configuration config;
        // Initialize parameters.
        (void)memset(&config, 0, sizeof(Rcp\_Configuration));
        // Reconfigure automatic redirection.
        config.transferConfiguration.autoRedirect = true;
        // Reconfigure request timeout parameters.
        config.transferConfiguration.timeout.transferMs = 1000 \* 10;
        config.transferConfiguration.timeout.connectMs = 1000 \* 10;
        request->configuration = &config;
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
        // Destroy the request.
        HMS\_Rcp\_DestroyRequest(request);
        // Close the session.
        errCode = HMS\_Rcp\_CloseSession(&session);
        // Process errCode.
        return 0;
    }
    

#### Sending a Network Request Using DELETE

Your app can send an HTTP DELETE request carrying default HTTP parameters to delete a resource from the server by specifying the resource URL and obtain an HTTP response from the server. The result will be returned asynchronously.

## Example

1.  Import required modules on CPP.
    
    #include "RemoteCommunicationKit/rcp.h"
    #include <cstring>
    #include <stdio.h>
    #include <unistd.h>
    
2.  Add the following library to **CMakeLists.txt**. (For details, please refer to [Preparations for C API Development](../../../preparations/document.md#section2095732915253).)
    
    librcp\_c.so
    
3.  Create a session and initiate a DELETE request. Replace **http://www.example.com** with the URL to be requested as required. After the response is returned, destroy the request and close the session.
    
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
        // Request configuration.
        Rcp\_Configuration config;
        // Initialize parameters.
        (void)memset(&config, 0, sizeof(Rcp\_Configuration));
        // Reconfigure automatic redirection.
        config.transferConfiguration.autoRedirect = true;
        // Reconfigure request timeout parameters.
        config.transferConfiguration.timeout.transferMs = 1000 \* 10;
        config.transferConfiguration.timeout.connectMs = 1000 \* 10;
        request->configuration = &config;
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
        // Destroy the request.
        HMS\_Rcp\_DestroyRequest(request);
        // Close the session.
        errCode = HMS\_Rcp\_CloseSession(&session);
        // Process errCode.
        return 0;
    }

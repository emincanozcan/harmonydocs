# Cache Sharing Between Sessions

The function of cache sharing between sessions is supported since version 6.0.0(20).

Data is isolated across sessions. When a service scenario requires cross-session sharing of cached data, you can leverage either of the following standard approaches to achieve this:

-   By referencing the same HTTP response cache instance, different sessions can directly access data within the shared cache pool.
-   By configuring a shared cache storage path, each session can read from and write to the same storage location, thereby enabling cross-session sharing and interaction of cached data.

#### Constraints

The function of cache sharing between sessions supports phones, 2-in-1 devices, tablets, wearables, and TVs.

#### Referencing the Same HTTP Response Cache Instance

Create a [ResponseCache](https://developer.huawei.com/consumer/en/doc/harmonyos-references/remote-communication-rcp#section1124718239340) instance and reference it across sessions to enable cache sharing.

1.  Import the required module.
    
    import { rcp } from '@kit.RemoteCommunicationKit';
    
2.  Create a [ResponseCache](https://developer.huawei.com/consumer/en/doc/harmonyos-references/remote-communication-rcp#section1124718239340) instance. In the following code, **pathToFolder** indicates the file path for storing cache records. Replace **/path/dir** with the sandbox path for storing HTTP response cache records.
    
    const responseCache = new rcp.ResponseCache({
      persistent: {
        kind: 'file-system',
        pathToFolder: "/path/dir" // Set the path based on your service needs.
      }
    });
    
3.  Create session A and session B. Reference the **responseCache** instance in both session A and session B.
    
    const sessionA: rcp.Session = rcp.createSession({
      requestConfiguration: {
        cache: responseCache
      }
    });
    const sessionB: rcp.Session = rcp.createSession({
      requestConfiguration: {
        cache: responseCache
      }
    });
    
4.  Initiate the first request using session A. Replace **https://www.example.com** with the actual URL that supports the HTTP caching protocol. This request retrieves data from the server. You can check the cache status to determine whether the retrieved data is successfully cached. In this example, the cache record count changes to 1.
    
    const responseA = await sessionA.get('https://www.example.com');
    console.info(\`Request succeeded, message is ${JSON.stringify(responseA)}\`);
    let cacheState = await responseCache.getState();
    console.info(\`The current number of cache entries is: ${cacheState.count}\`);
    
5.  Initiate the second request using session B. Replace **https://www.example.com** with the actual URL that supports the HTTP caching protocol. This request directly retrieves data from the cache. At this point, you can check the cache status, and you will find that the cache hit count changes to 1.
    
    const responseB = await sessionB.get('https://www.example.com');
    console.info(\`Request succeeded, message is ${JSON.stringify(responseB)}\`);
    cacheState = await responseCache.getState();
    console.info(\`The current cache hit count is: ${cacheState.hitCount}\`);
    

#### Using the Same Cache Storage Path

Create multiple [ResponseCache](https://developer.huawei.com/consumer/en/doc/harmonyos-references/remote-communication-rcp#section1124718239340) instances that use the same cache storage path and reference these difference **ResponseCache** instances in different sessions so that the sessions can share cache data.

1.  Import the required module.
    
    import { rcp } from '@kit.RemoteCommunicationKit';
    
2.  Create the **ResponseCacheA** and **ResponseCacheB** instances that use the same cache storage path. In the following code, **pathToFolder** indicates the file path for storing HTTP response cache records. Replace **/path/dir** with the sandbox path for storing HTTP response cache records.
    
    const responseCacheA = new rcp.ResponseCache({
      persistent: {
        kind: 'file-system',
        pathToFolder: "/path/dir" // Set the path based on your service needs.
      }
    });
    const responseCacheB = new rcp.ResponseCache({
      persistent: {
        kind: 'file-system',
        pathToFolder: "/path/dir" // Set the path based on your service needs.
      }
    });
    
3.  Create session A and session B. Reference the **responseCacheA** instance in session A and reference the **responseCacheB** instance in session B.
    
    const sessionA: rcp.Session = rcp.createSession({
      requestConfiguration: {
        cache: responseCacheA
      }
    });
    const sessionB: rcp.Session = rcp.createSession({
      requestConfiguration: {
        cache: responseCacheB
      }
    });
    
4.  Initiate the first request using session A. Replace **https://www.example.com** with the actual URL that supports the HTTP caching protocol. This request retrieves data from the server. You can check the cache status of the **responseCacheA** instance to determine whether the retrieved data is successfully cached. In this example, the cache record count changes to 1.
    
    const responseA = await sessionA.get('https://www.example.com');
    console.info(\`Request succeeded, message is ${JSON.stringify(responseA)}\`);
    let cacheState = await responseCacheA.getState();
    console.info(\`The current number of cache entries is: ${cacheState.count}\`);
    
5.  Initiate the second request using session B. Replace **https://www.example.com** with the actual URL that supports the HTTP caching protocol. This request directly retrieves data from the cache. At this point, you can check the cache status of the **responseCacheB** instance, and you will find that both the cache record count and cache hit count change to 1.
    
    const responseB = await sessionB.get('https://www.example.com');
    console.info(\`Request succeeded, message is ${JSON.stringify(responseB)}\`);
    cacheState = await responseCacheB.getState();
    console.info(\`The current number of cache entries is: ${cacheState.count}\`);
    console.info(\`The current cache hit count is: ${cacheState.hitCount}\`);

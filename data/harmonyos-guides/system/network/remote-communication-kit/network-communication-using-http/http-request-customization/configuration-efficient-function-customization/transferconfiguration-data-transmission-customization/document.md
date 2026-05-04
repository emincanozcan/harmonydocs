# TransferConfiguration: Data Transmission Customization

#### Use Case

In the framework of Remote Communication Kit, you can use **TransferConfiguration** to implement dynamic adjustment and refined management on data transmission for HTTP requests. **TransferConfiguration** provides configuration options for key functions such as automatic redirection policies and timeout settings. You can configure these options flexibly to customize data transmission policies based on your service needs for a more efficient and reliable data transmission experience.

#### Constraints

The data transmission customization capability supports phones, 2-in-1 devices, tablets, wearables, and (since 5.1.1(19)) TVs.

#### Example

The following describes how to use **TransferConfiguration** in the scenario of retries upon timeout.

## Retry upon Timeout

1.  Import required modules.
    
    import { rcp } from '@kit.RemoteCommunicationKit';
    import { BusinessError } from '@kit.BasicServicesKit';
    
2.  Define session configurations, create a session, and define log functions.
    
    // Define log functions.
    const logI = console.info
    const logE = console.error
    
    // Define session configurations.
    const sessionConfig: rcp.SessionConfiguration = {
      requestConfiguration: {
        transfer: {
          timeout: {
            connectMs: 3000,
            transferMs: 6000
          }
        }
      }
    };
    
    // Create a session.
    const session = rcp.createSession(sessionConfig);
    
3.  Define an asynchronous function that uses recursion to implement retries. If a request fails, it will be retried up to the specified retry limit. Upon the last retry, the request will be sent after a 3-second delay (adjustable as needed).
    
    async function retryRequest(url: string, retryCount: number, attempt: number): Promise<rcp.Response | undefined> {
      return new Promise((resolve, reject) => {
        // Upon the last retry, send the request after a specified period of time.
        const delay = attempt === retryCount - 1 ? 3000 : 0; // If it is the last retry, send the request after a 3-second delay; otherwise, send the request immediately.
        setTimeout(() => {
          session.get(url)
            .then(response => {
              if (response.statusCode === 200) { 
                logI(\`Request successful on attempt ${attempt}.\`); // Record the request success information.
                resolve(response); // Resolve the promise (successful request).
              } else {
                logE(\`Request failed on attempt ${attempt}, statusCode: ${response.statusCode}\`); // Record the request failure information.
                if (attempt < retryCount) { // If the retry limit is not reached,
                  retryRequest(url, retryCount, attempt + 1); // Perform the next retry.
                } else { // If the retry limit is reached,
                  logE(\`All retries failed.\`); // Record all retry failure information.
                  reject(new Error('All retries failed')); // All retry attempts have failed; promise rejected.
                }
              }
            })
            .catch((err: BusinessError) => { // This catch block handles errors that occur during the request.
              logE(\`Request error on attempt ${attempt}, error: ${JSON.stringify(err)}\`); // Record request error information.
              if (attempt < retryCount) { // If the retry limit is not reached,
                retryRequest(url, retryCount, attempt + 1); // Perform the next retry.
              } else { // If the retry limit is reached,
                logE(\`All retries failed.\`); // Record all retry failure information.
                reject(new Error('All retries failed')); // All retry attempts have failed; promise rejected.
              }
            });
        }, delay); // Send the request after a specified delay.
      });
    }
    
4.  Call the **retryRequest** method to implement the retry logic of network requests.
    
    // Define the URL.
    const URL = 'https://www.example.com'
    
    // Define the retry limit. In this case, the value is **3**.
    const retryCount = 3
    // Define the number of retries that have been performed. The initial value is **1**.
    const attempt = 1
    
    // Call the **retryRequest** function to send a network request. The input parameters include the request URL, retry limit, and number of retries that have been performed. The result is stored in the response variable.
    const response = retryRequest(URL, retryCount, attempt);
    // Call the **then** method to process the success response.
    response.then((res) => {
      // If the result code is not **200**, the request fails.
      if (res?.statusCode != 200) {
        // Record a log, indicating that the retry fails due to timeout.
        logI(\`Timeout retry failed\`);
        return;
      }
      // Record a log. If the result code is **200**, the request is successful.
      logI(\`Timeout retry succeeded, print result: ${res}\`);
    }).catch((err: BusinessError) => {
      // Record a log, indicating a response error, and record error information.
      logE(\`Response error, the error message is: ${JSON.stringify(err)}\`);
    })

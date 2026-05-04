# Implementing the Function of Suspending/Resuming Requests and Resumable Transfer

#### Constraints

The capability of suspending/resuming requests and resuming transfer supports phones, 2-in-1 devices, tablets, wearables, and (since 5.1.1(19)) TVs.

#### Request Suspension and Resumption

## Use Case

Remote Communication Kit provides robust capabilities for implementing request suspension and resumption. This feature applies for both request sending and receiving processes.

## Example

1.  Import required modules.
    
    import { rcp } from '@kit.RemoteCommunicationKit';
    import { util } from '@kit.ArkTS';
    
2.  Define the debugging information interface, debugging information source type, and debugging information serialization function to serialize debugging information into a **StringifiedDebugInfo** array. The function first retrieves the debugging information based on the type of **infoSource**, then uses **TextDecoder** to decode the **data** field of the debugging information into a string, and returns an array containing the decoded debugging information.
    
    const HTTP\_SERVER\_POST: string = "https://example.org/anything";
    // Define the debugging information interface.
    interface StringifiedDebugInfo {
      type: rcp.DebugEvent;
      data: string;
    };
    // Define the debugging information source type.
    type DebugInfoSource = undefined | rcp.DebugInfo\[\] | rcp.Response;
    
    // Define the debugging information serialization function.
    function debugInfoStringify(infoSource: DebugInfoSource): StringifiedDebugInfo\[\] {
      const debugInfo = Array.isArray(infoSource)
        ? (infoSource as rcp.DebugInfo\[\])
        : (infoSource as rcp.Response).debugInfo;
    
      if (!debugInfo) {
        return \[\];
      }
    
      const decoder = util.TextDecoder.create('utf-8');
      return debugInfo.map((i: rcp.DebugInfo): StringifiedDebugInfo => {
        return {
          type: i.type,
          data: decoder.decodeToString(new Uint8Array(i.data)).trim(),
        };
      });
    }
    
3.  Obtain sending suspension and resumption events from the debugging information.
    
    function getSendPausedEvents(debugInfo: DebugInfoSource) {
      return debugInfoStringify(debugInfo).filter((i) => i.data.startsWith('\[\[RCP\]\]: Pause sending'));
    }
    
    function getSendResumedEvents(debugInfo: DebugInfoSource) {
      return debugInfoStringify(debugInfo).filter((i) => i.data.startsWith('\[\[RCP\]\]: Resume sending'));
    }
    
4.  Define the function for initiating requests.
    
    const SendingPauseByTimeout = async (done: Function): Promise<void> => {
      const session = rcp.createSession();
      const request = new rcp.Request(HTTP\_SERVER\_POST);
      // Define the sending suspension policy. Set **kind** to **timeout** and **timeoutMs** to **1**, in milliseconds.
      const sendPolicy: rcp.SendingPausePolicy = {
        kind: 'timeout',
        timeoutMs: 1,
      };
      // Define the suspension policy. The **sending** field references the **sendPolicy** parameter defined above.
      const pausePolicy: rcp.PausePolicy = {
        sending: sendPolicy,
      };
      // Define request configurations, including the transmission policy and tracing information.
      request.configuration = {
        transfer: {
          pausePolicy: pausePolicy,
        },
        tracing: {
          infoToCollect: {
            textual: true,
          },
        },
      };
      // Define the request body data.
      const data = 'TestData';
      // Set the request header. The **Content-Length** field indicates the length of the request body.
      request.headers = {
        'Content-Length': data.length.toString(),
      };
      // Define a Boolean flag to control the generation of the request body.
      let isReadCompleted = false;
      // Set the request method to POST.
      request.method = 'POST';
      // Define the function for generating the request body content. If **read** returns **true**, an empty ArrayBuffer is returned. Otherwise, an ArrayBuffer containing the request body data is generated.
      request.content = (maxSize) => {
        if (isReadCompleted) {
          return new ArrayBuffer(0);
        }
        isReadCompleted = true;
        const buffer = new ArrayBuffer(data.length);
        util.TextEncoder.create('utf-8').encodeIntoUint8Array(data, new Uint8Array(buffer));
        return buffer;
      };
    
      // Send a request and wait for the response.
      const response = await session.fetch(request)
    
      // Obtain sending suspension and resumption events from the response debugging information.
      const pausedEvents = getSendPausedEvents(response);
      const resumedEvents = getSendResumedEvents(response);
    
      // Close the session.
      session.close();
      // Execute the callback function.
      done();
    }
    

#### Resumable Transfer

## Use Case

In situations where data requests need to be resumed, users can define the **from** and **to** attributes of the [TransferRange](https://developer.huawei.com/consumer/en/doc/harmonyos-references/remote-communication-rcp#section838945575618) object to control the range of data to be extracted. Downloaded content can be accurately extracted and appended to the target file, ensuring data integrity and consistency, and enabling you to flexibly manage and resume downloads.

## Example

1.  Import required modules.
    
    import { rcp } from '@kit.RemoteCommunicationKit';
    import { BusinessError } from '@kit.BasicServicesKit';
    
2.  Create a session, define the request URL, create a request, and define a variable to record the total size of the file to be downloaded.
    
    // Create a session.
    let session: rcp.Session | null = rcp.createSession();
    // Define the server URL.
    const kHttpServerAddress = "http://www.example.com/fetch";
    // Create a request.
    const request = new rcp.Request(kHttpServerAddress, "GET");
    // Define a variable to record the size of the file to be downloaded.
    let totalSize = 0;
    // Define a variable that stores the last transfer position.
    let lastTransferPosition = 0;
    
3.  Write a function to obtain the size of the file to be downloaded. There are multiple methods to obtain the size. You can choose one based on your needs. In this example, the total size of the file to be downloaded is obtained from the **content-range** field in the header of the response data.
    
    /\*\*
     \* Obtain the size of the file to be downloaded.
     \*
     \* @returns File size.
     \*/
    async function getTotalSize(): Promise<number> {
      request.transferRange = { from: 0, to: 1 };
      let totalSize = 0;
      try {
        let rep = await session?.fetch(request);
        if (rep) {
          // Obtain the file size from the **content-range** field in the response header.
          let contentRange = rep.headers\['content-range'\];
          let sizeStr = contentRange ? contentRange.substring(contentRange.indexOf('\\/') + 1, contentRange.length) : '0';
          totalSize = Number(sizeStr);
        }
      } catch (err) {
        console.error(\`getTotalSize err: code is ${err.code}, message is ${JSON.stringify(err)}\`);
      }
      console.info(\`getTotalSize totalSize: ${totalSize.toString()}\`);
      return totalSize;
    }
    
4.  Write a function for downloading a file based on the transfer range.
    
    /\*\*
     \* Download a file based on the transfer range.
     \*
     \* @param from - Start position of the transfer range.
     \* @param to - End position of the transfer range.
     \*/
    function downloadTransfer(from: number, to: number) {
      // Set the requested data transfer range.
      request.transferRange = { from: from, to: to };
      session?.fetch(request).then((rep) => {
        if (rep.body) {
          // Process the response. You can save the file to a local position.
          console.info(\`Response succeeded: ${JSON.stringify(rep.headers)}\`);
          // Start position of the next transfer = End position of the last transfer + Range transmitted this time
          lastTransferPosition += rep.body.byteLength;
          if (lastTransferPosition < totalSize) {
            // Calculate the end position of the next transfer range.
            const nextTo = Math.min(lastTransferPosition + 100, totalSize);
            // Recursively call the API to continue downloading the next segment of data.
            downloadTransfer(lastTransferPosition, nextTo);
          } else {
            console.info("Response succeeded, completed.");
          }
        }
      }).catch((err: BusinessError) => {
        console.error(\`Continue transfer error: code is ${err.code}, message is ${err.message}\`);
      });
    }
    
5.  Start downloading data.
    
    /\*\*
     \* Download started.
     \*/
    async function startDownload() {
      if (!session) {
        session = rcp.createSession();
      }
      // Reset the transfer position to zero.
      lastTransferPosition = 0;
      // Obtain the total size of the file to be downloaded.
      totalSize = await getTotalSize();
      // Calculate the end position of the transfer range.
      const nextTo = Math.min(lastTransferPosition + 100, totalSize);
      // Start downloading.
      downloadTransfer(lastTransferPosition, nextTo);
    }
    
6.  Suspend data download.
    
    /\*\*
     \* Download suspended.
     \*/
    function pauseDownload() {
      // Cancel the download request.
      session?.cancel(request);
    }
    
7.  Resume data download.
    
    /\*\*
     \* Download resumed.
     \*/
    function resumeDownload() {
      // Calculate the end position of the transfer range.
      const nextTo = Math.min(lastTransferPosition + 100, totalSize);
      // Start downloading.
      downloadTransfer(lastTransferPosition, nextTo);
    }
    
8.  Stop data download.
    
    /\*\*
     \* Download stopped.
     \*/
    function stopDownload() {
      // Cancel the download request.
      session?.cancel(request);
      // Close the session.
      session?.close();
      session = null;
    }

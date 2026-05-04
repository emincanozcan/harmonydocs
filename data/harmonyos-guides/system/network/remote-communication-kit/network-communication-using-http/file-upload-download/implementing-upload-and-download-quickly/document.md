# Implementing Upload and Download Quickly

Remote Communication Kit can work with Core File Kit to quickly upload and download files, directories, and objects. In the process, Remote Communication Kit provides APIs for remote connection and data transmission, and Core File Kit offers APIs for performing operations such as read and write files. They work together to implement quick upload and download of files.

#### Constraints

The file upload/download capability supports phones, 2-in-1 devices, tablets, wearables, and (since 5.1.1(19)) TVs.

#### Implementing the Download Function

1.  Import required modules. In this example, besides the modules for request initiation and response processing, the **fileIo** module of **CoreFileKit** is also required.
    
    import { rcp } from '@kit.RemoteCommunicationKit';
    import { BusinessError } from '@kit.BasicServicesKit';
    import { fileIo } from '@kit.CoreFileKit';
    
2.  Define the download path and create related configurations. To also access app files, please refer to [Application Files](../../../../../../application-framework/core-file-kit/application-files/document.md).
    
    // Path for storing the downloaded file. This is only an example. Change it to the actual path.
    const DOWNLOAD\_TO\_PATH = \`/data/storage/el2/base/haps/entry/files\`;
    // Create a security configuration object, in which, set **remoteValidation** to **skip**, indicating that remote verification will be skipped.
    const securityConfig: rcp.SecurityConfiguration = {
      remoteValidation: 'skip'
    }
    
    // Create a download configuration object, in which, set **kind** to **folder**, indicating that the download target is a folder, and set **path** to the previously defined **DOWNLOAD\_TO\_PATH**.
    let downloadToFile: rcp.DownloadToFile = {
      kind: 'folder',
      path: DOWNLOAD\_TO\_PATH
    }
    
    // Create an HTTP session and customize request configurations including the transmission timeout configuration and security configuration.
    const session = rcp.createSession({
      requestConfiguration: {
        transfer: { timeout: { connectMs: 6000, transferMs: 6000, inactivityMs: 6000 } },
        security: securityConfig
      }
    })
    
3.  Check whether the target path exists. If so, delete the path to ensure that the downloaded file does not overwrite the existing file. Then, initiate a request and use the created session to download the content at the URL **https://example.com.png** to the specified local path. If the download is successful, display a success message; otherwise, display an error message.
    
    // Check whether the target path exists.
    if (fileIo.accessSync(DOWNLOAD\_TO\_PATH)) {
      fileIo.rmdirSync(DOWNLOAD\_TO\_PATH);
    }
    // Initiate a request to download the target. In this example, **https://example.com.png** is an example image URL.
    session.downloadToFile('https://example.com.png', downloadToFile)
      .then((response: rcp.Response) => {
        console.info(\`Successfully received the response, statusCode: ${JSON.stringify(response.statusCode)}\`);
      }).catch((err: BusinessError) => {
      console.error(\`Failed, the error message is ${JSON.stringify(err)}\`)
    })
    

#### Implementing the Upload Function

1.  Import required modules. In this example, besides the modules for request initiation and response processing, the **fileIo** module of **CoreFileKit** is also required.
    
    import { rcp } from '@kit.RemoteCommunicationKit';
    import { BusinessError } from '@kit.BasicServicesKit';
    import { fileIo } from '@kit.CoreFileKit';
    
2.  Define an object named **SESSION\_CONFIG** to configure the request session. The configuration covers transmission timeout and security settings (such as remote authentication and TLS version).
    
    let SESSION\_CONFIG: rcp.SessionConfiguration = {
      requestConfiguration: {
        transfer: {
          timeout: {
            connectMs: 6000
          }
        },
        security: {
          remoteValidation: 'skip',
          tlsOptions: {
            tlsVersion: 'TlsV1.3'
          }
        }
      }
    }
    
3.  Define the **FdReadFile** class to read the file to which the file descriptor points. The **read** method asynchronously reads the specified ArrayBuffer and returns the number of bytes that are actually read.
    
    class FdReadFile {
      readonly fd: number;
    
      constructor(fd: number) {
        this.fd = fd;
      }
    
      async read(buffer: ArrayBuffer): Promise<number> {
        return fileIo.read(this.fd, buffer);
      }
    }
    
4.  Create a session and open a file in read-only mode. The **fileIo.openSync** method returns a file descriptor. If the file fails to be opened, error information will be returned.
    
    const session = rcp.createSession(SESSION\_CONFIG);
    const file = fileIo.openSync('/data/storage/el1/bundle/entry\_test/resources/resfile/upload\_file.txt',
      fileIo.OpenMode.READ\_ONLY);
    if (!file) {
      console.error('fileIo.openSync failed');
      return;
    }
    
5.  Create an **FdReadFile** instance, and allocate a buffer to read the file. The **read** method is executed asynchronously. You need to wait for the reading to finish.
    
    const fdReadFile = new FdReadFile(file.fd);
    const buffer = new ArrayBuffer(1024 \* 1024); // Assume that the file size is 1 MB.
    await fdReadFile.read(buffer);
    
6.  Use the **uploadFromFile** method of the session to upload a file to the specified URL. The **UploadFromFile** function accepts a file descriptor. When the upload either succeeds or fails, the corresponding information will be displayed.
    
    await session.uploadFromFile('https://httpbin.org/anything', new rcp.UploadFromFile(fdReadFile))
      .then((response: rcp.Response) => {
        console.info(\`Upload succeeded: ${response}\`)
      })
      .catch((err: BusinessError) => {
        console.error(\`Upload failed: ${JSON.stringify(err)}\`)
      });
    
7.  Close the file and session, and release resources.
    
    fileIo.closeSync(file.fd);
    session.close();

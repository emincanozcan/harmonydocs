# SecurityConfiguration: Secure Transmission Customization

#### Use Case

In software development, security is crucial. Remote Communication Kit provides [SecurityConfiguration](https://developer.huawei.com/consumer/en/doc/harmonyos-references/remote-communication-rcp#section1597118916425) for customizing secure transmission for your app, ensuring robust security. Configuring and using **SecurityConfiguration** correctly can significantly reduce the risk of app attacks. This following will detail how to use certificate verification to enhance security.

**Table 1**
| 
Certificate Verification Method

 | 

Related Parameters

 |
| :-- | :-- |
| 

remoteValidation: The client verifies the server certificate.

 | 

**'system'**: Use the system default certificate.

 | 

**'skip'**: Skip certificate verification.

 | 

**CertificateAuthority**: The **content** parameter specifies the certificate content, the **filePath** parameter specifies the certificate path, and the **folderPath** parameter specifies the certificate directory.

 | 

**ValidationCallback**: custom certificate.

 |
| 

certificate: The server verifies the client certificate.

 | 

**ClientCertificate** (client certificate verification): The **content**, **filePath**, **type**, **key**, and **keyPassword** parameters specify the certificate content, certificate path, certificate type, private key, and private key password, respectively.

 |

#### Constraints

The secure transmission customization capability supports phones, 2-in-1 devices, tablets, wearables, and (since 5.1.1(19)) TVs.

#### Client Verifying the Server Certificate

## 1\. Using the System Default Certificate

1.  Import the required module.
    
    import { rcp } from '@kit.RemoteCommunicationKit';
    
2.  Use **'system'** in **remoteValidation**, indicating that the system's default CA is used.
    
    async function TestRcp() {
      const session = rcp.createSession();
      const request = new rcp.Request('https://example.com'); // Replace the URL with the actual one.
      request.configuration = {
        security: {
          remoteValidation: 'system',
        }
      }
      try {
        const response = await session.fetch(request);
        console.info(\`response statusCode: ${JSON.stringify(response.statusCode)}\`);
        console.info(\`response: ${JSON.stringify(response.toString())}\`);
      } catch (err) {
        console.error(\`response err: ${JSON.stringify(err)}\`);
      } finally {
        session.close();
      }
    }
    

## 2\. Skipping Certificate Verification

1.  Import the required module.
    
    import { rcp } from '@kit.RemoteCommunicationKit';
    
2.  Use **'skip'** in **remoteValidation** to skip certificate verification.
    
    async function TestRcp() {
      const session = rcp.createSession();
      const request = new rcp.Request('https://example.com'); // Replace the URL with the actual one.
      request.configuration = {
        security: {
          remoteValidation: 'skip',
        }
      }
      try {
        const response = await session.fetch(request);
        console.info(\`response statusCode: ${JSON.stringify(response.statusCode)}\`);
        console.info(\`response: ${JSON.stringify(response.toString())}\`);
      } catch (err) {
        console.error(\`response err: ${JSON.stringify(err)}\`);
      } finally {
        session.close();
      }
    }
    

## 3\. Using a String to Specify the Certificate Content

1.  Import the required module.
    
    import { rcp } from '@kit.RemoteCommunicationKit';
    
2.  Set **content** in **remoteValidation** to define the certificate content of the string type.
    
    const PEM\_CA = '-----BEGIN CERTIFICATE-----\\n' +
      'MIICPzCCAcWgAwIBAgIQBVVWvPJepDU1w6QP1atFcjAKBggqhkjOPQQDAzBhMQswCQYDVQQGEwJV\\n' +
      'UzEVMBMGA1UEChMMRGlnaUNlcnQgSW5jMRkwFwYDVQQLExB3d3cuZGlnaWNlcnQuY29tMSAwHgYD\\n' +
      'VQQDExdEaWdpQ2VydCBHbG9iYWwgUm9vdCBHMzAeFw0xMzA4MDExMjAwMDBaFw0zODAxMTUxMjAw\\n' +
      'MDBaMGExCzAJBgNVBAYTAlVTMRUwEwYDVQQKEwxEaWdpQ2VydCBJbmMxGTAXBgNVBAsTEHd3dy5k\\n' +
      'aWdpY2VydC5jb20xIDAeBgNVBAMTF0RpZ2lDZXJ0IEdsb2JhbCBSb290IEczMHYwEAYHKoZIzj0C\\n' +
      'AQYFK4EEACIDYgAE3afZu4q4C/sLfyHS8L6+c/MzXRq8NOrexpu80JX28MzQC7phW1FGfp4tn+6O\\n' +
      'YwwX7Adw9c+ELkCDnOg/QW07rdOkFFk2eJ0DQ+4QE2xy3q6Ip6FrtUPOZ9wj/wMco+I+o0IwQDAP\\n' +
      'BgNVHRMBAf8EBTADAQH/MA4GA1UdDwEB/wQEAwIBhjAdBgNVHQ4EFgQUs9tIpPmhxdiuNkHMEWNp\\n' +
      'Yim8S8YwCgYIKoZIzj0EAwMDaAAwZQIxAK288mw/EkrRLTnDCgmXc/SINoyIJ7vmiI1Qhadj+Z4y\\n' +
      '3maTD/HMsQmP3Wyr+mt/oAIwOWZbwmSNuJ5Q3KjVSaLtx9zRSX8XAbjIho9OjIgrqJqpisXRAL34\\n' +
      'VOKa5Vt8sycX\\n' +
      '-----END CERTIFICATE-----';
    
    async function TestRcp() {
      const session = rcp.createSession();
      const request = new rcp.Request('https://example.com'); // Replace the URL with the actual one.
      request.configuration = {
        security: {
          remoteValidation: {
            content: PEM\_CA,
          }
        }
      }
      try {
        const response = await session.fetch(request);
        console.info(\`response statusCode: ${JSON.stringify(response.statusCode)}\`);
        console.info(\`response: ${JSON.stringify(response.toString())}\`);
      } catch (err) {
        console.error(\`response err: ${JSON.stringify(err)}\`);
      } finally {
        session.close();
      }
    }
    

## 4\. Using Binary Data to Specify the Certificate Content

1.  Import required modules.
    
    import { rcp } from '@kit.RemoteCommunicationKit';
    import { util } from '@kit.ArkTS';
    
2.  Set **content** in **remoteValidation** to define the certificate content of the ArrayBuffer type.
    
    const PEM\_CA = '-----BEGIN CERTIFICATE-----\\n' +
      'MIICPzCCAcWgAwIBAgIQBVVWvPJepDU1w6QP1atFcjAKBggqhkjOPQQDAzBhMQswCQYDVQQGEwJV\\n' +
      'UzEVMBMGA1UEChMMRGlnaUNlcnQgSW5jMRkwFwYDVQQLExB3d3cuZGlnaWNlcnQuY29tMSAwHgYD\\n' +
      'VQQDExdEaWdpQ2VydCBHbG9iYWwgUm9vdCBHMzAeFw0xMzA4MDExMjAwMDBaFw0zODAxMTUxMjAw\\n' +
      'MDBaMGExCzAJBgNVBAYTAlVTMRUwEwYDVQQKEwxEaWdpQ2VydCBJbmMxGTAXBgNVBAsTEHd3dy5k\\n' +
      'aWdpY2VydC5jb20xIDAeBgNVBAMTF0RpZ2lDZXJ0IEdsb2JhbCBSb290IEczMHYwEAYHKoZIzj0C\\n' +
      'AQYFK4EEACIDYgAE3afZu4q4C/sLfyHS8L6+c/MzXRq8NOrexpu80JX28MzQC7phW1FGfp4tn+6O\\n' +
      'YwwX7Adw9c+ELkCDnOg/QW07rdOkFFk2eJ0DQ+4QE2xy3q6Ip6FrtUPOZ9wj/wMco+I+o0IwQDAP\\n' +
      'BgNVHRMBAf8EBTADAQH/MA4GA1UdDwEB/wQEAwIBhjAdBgNVHQ4EFgQUs9tIpPmhxdiuNkHMEWNp\\n' +
      'Yim8S8YwCgYIKoZIzj0EAwMDaAAwZQIxAK288mw/EkrRLTnDCgmXc/SINoyIJ7vmiI1Qhadj+Z4y\\n' +
      '3maTD/HMsQmP3Wyr+mt/oAIwOWZbwmSNuJ5Q3KjVSaLtx9zRSX8XAbjIho9OjIgrqJqpisXRAL34\\n' +
      'VOKa5Vt8sycX\\n' +
      '-----END CERTIFICATE-----';
    
    async function TestRcp() {
      const session = rcp.createSession();
      const request = new rcp.Request('https://example.com'); // Replace the URL with the actual one.
      const buffer = new ArrayBuffer(PEM\_CA.length);
      util.TextEncoder.create('utf-8').encodeIntoUint8Array(PEM\_CA, new Uint8Array(buffer));
      request.configuration = {
        security: {
          remoteValidation: {
            content: buffer,
          }
        }
      }
      try {
        const response = await session.fetch(request);
        console.info(\`response statusCode: ${JSON.stringify(response.statusCode)}\`);
        console.info(\`response: ${JSON.stringify(response.toString())}\`);
      } catch (err) {
        console.error(\`response err: ${JSON.stringify(err)}\`);
      } finally {
        session.close();
      }
    }
    

## 5\. Using a File to Specify the Certificate Content

1.  Import the required module.
    
    import { rcp } from '@kit.RemoteCommunicationKit';
    
2.  Prepare the certificate file. In this example, assume that the certificate is _example.pem_. Then use the OpenSSL to generate the target file.
    
    openssl x509 -subject\_hash -in ./example.pem
    
    The command output is as follows. The first line is the target file name, with **.0** used as the file name extension. Other content is the file content. The final file will be output as **dd8e9d41.0**. If you are using Windows, you may need to press **Enter** for the OpenSSL to exit.
    
    dd8e9d41
    -----BEGIN CERTIFICATE-----
    MIICPzCCAcWgAwIBAgIQBVVWvPJepDU1w6QP1atFcjAKBggqhkjOPQQDAzBhMQsw
    CQYDVQQGEwJVUzEVMBMGA1UEChMMRGlnaUNlcnQgSW5jMRkwFwYDVQQLExB3d3cu
    ZGlnaWNlcnQuY29tMSAwHgYDVQQDExdEaWdpQ2VydCBHbG9iYWwgUm9vdCBHMzAe
    Fw0xMzA4MDExMjAwMDBaFw0zODAxMTUxMjAwMDBaMGExCzAJBgNVBAYTAlVTMRUw
    EwYDVQQKEwxEaWdpQ2VydCBJbmMxGTAXBgNVBAsTEHd3dy5kaWdpY2VydC5jb20x
    IDAeBgNVBAMTF0RpZ2lDZXJ0IEdsb2JhbCBSb290IEczMHYwEAYHKoZIzj0CAQYF
    K4EEACIDYgAE3afZu4q4C/sLfyHS8L6+c/MzXRq8NOrexpu80JX28MzQC7phW1FG
    fp4tn+6OYwwX7Adw9c+ELkCDnOg/QW07rdOkFFk2eJ0DQ+4QE2xy3q6Ip6FrtUPO
    Z9wj/wMco+I+o0IwQDAPBgNVHRMBAf8EBTADAQH/MA4GA1UdDwEB/wQEAwIBhjAd
    BgNVHQ4EFgQUs9tIpPmhxdiuNkHMEWNpYim8S8YwCgYIKoZIzj0EAwMDaAAwZQIx
    AK288mw/EkrRLTnDCgmXc/SINoyIJ7vmiI1Qhadj+Z4y3maTD/HMsQmP3Wyr+mt/
    oAIwOWZbwmSNuJ5Q3KjVSaLtx9zRSX8XAbjIho9OjIgrqJqpisXRAL34VOKa5Vt8
    sycX
    -----END CERTIFICATE-----
    
3.  Specify the certificate path by setting **filePath** in **remoteValidation**. For details about the file path, please refer to [Application Files](../../../../../../../application-framework/core-file-kit/application-files/document.md).
    
    async function TestRcp() {
      const session = rcp.createSession();
      const request = new rcp.Request('https://example.com'); // Replace the URL with the actual one.
      request.configuration = {
        security: {
          remoteValidation: {
            filePath: '/data/storage/el1/bundle/entry/resources/resfile/dd8e9d41.0', // Replace the file path with the actual sandbox path of the certificate.
          }
        }
      }
      try {
        const response = await session.fetch(request);
        console.info(\`response statusCode: ${JSON.stringify(response.statusCode)}\`);
        console.info(\`response: ${JSON.stringify(response.toString())}\`);
      } catch (err) {
        console.error(\`response err: ${JSON.stringify(err)}\`);
      } finally {
        session.close();
      }
    }
    

## 6\. Using a File Directory to Specify the Certificate

1.  Import the required module.
    
    import { rcp } from '@kit.RemoteCommunicationKit';
    
2.  Set **folderPath** in **remoteValidation** to specify the sandbox directory where the certificate is located. For details about the file path, please refer to [Application Files](../../../../../../../application-framework/core-file-kit/application-files/document.md). For the format and content of the certificate file in the directory, see step 2 in example 5.
    
    async function TestRcp() {
      const session = rcp.createSession();
      const request = new rcp.Request('https://example.com'); // Replace the URL with the actual one.
      request.configuration = {
        security: {
          remoteValidation: {
            folderPath: '/data/storage/el1/bundle/entry/resources/resfile/', // Replace the file path with the actual sandbox directory where the certificate is located.
          }
        }
      }
      try {
        const response = await session.fetch(request);
        console.info(\`response statusCode: ${JSON.stringify(response.statusCode)}\`);
        console.info(\`response: ${JSON.stringify(response.toString())}\`);
      } catch (err) {
        console.error(\`response err: ${JSON.stringify(err)}\`);
      } finally {
        session.close();
      }
    }
    

## 7\. Customizing Certificate Verification

1.  Import required modules.
    
    import { rcp } from '@kit.RemoteCommunicationKit';
    import { networkSecurity } from '@kit.NetworkKit';
    
2.  Check whether the certificate date is valid.
    
    function makeItTwoChar(s: string): string {
      if (s.length === 1) {
        return '0' + s;
      }
      return s;
    }
    function getASNDateString(): string {
      const date = new Date();
      let dateStr = date.getFullYear().toString().slice(2);
      dateStr += makeItTwoChar((date.getMonth() + 1).toString());
      dateStr += makeItTwoChar(date.getDate().toString());
      dateStr += makeItTwoChar(date.getHours().toString());
      dateStr += makeItTwoChar(date.getMinutes().toString());
      dateStr += makeItTwoChar(date.getSeconds().toString());
      return dateStr + 'Z';
    }
    
3.  Customize the certificate verification logic.
    
    async function ValidationRemoteServer(context: rcp.ValidationContext): Promise<boolean> {
      // If no certificate is returned from the server, the verification fails.
      let length = context.pemCerts.length;
      if (length <= 0) {
        return Promise.reject();
      }
      // In this example, the last certificate is the root certificate. Change it based on your service needs.
      const firstCaBlob: networkSecurity.CertBlob = {
        type: networkSecurity.CertType.CERT\_TYPE\_PEM,
        data: context.pemCerts\[length - 1\],
      }
      // If the second parameter of **certVerificationSync** is not set, the default CA (**/etc/security/certificates**) is used.
      if (networkSecurity.certVerificationSync(firstCaBlob) !== 0) {
        return Promise.reject();
      }
      // Add verification logic, for example, logic for validating the date.
      for (const x of context.x509Certs) {
        let dateStr = getASNDateString();
        try {
          x.checkValidityWithDate(dateStr);
        } catch (e) {
          return Promise.reject();
        }
      }
    
      // Verification successful.
      return Promise.resolve(true);
    }
    
4.  Configure the defined custom certificate validator in the configuration and use FETCH to initiate a request.
    
    async function TestRcp() {
      const session = rcp.createSession();
      const request = new rcp.Request('https://example.com'); // Replace the URL with the actual one.
      request.configuration = {
        security: {
          remoteValidation: ValidationRemoteServer,
        }
      }
      try {
        const response = await session.fetch(request);
        console.info(\`response statusCode: ${JSON.stringify(response.statusCode)}\`);
        console.info(\`response: ${JSON.stringify(response.toString())}\`);
      } catch (err) {
        console.error(\`response err: ${JSON.stringify(err)}\`);
      } finally {
        session.close();
      }
    }
    

#### Server Verifying the Client Certificate

## 1\. Verifying a PEM Certificate

1.  Import the required module.
    
    import { rcp } from '@kit.RemoteCommunicationKit';
    
2.  Certificates and related data are usually obtained from CAs. In the sample code, a self-signed certificate issued by OpenSSL is used as an example. During actual development, use a valid certificate. Run the following commands to generate the certificate and key. Each of the following commands performs a specific function: generating a private key, creating a certificate signature request file, generating the certificate, and converting it to PEM format.
    
    openssl genrsa -out cert.key 2048
    openssl req -new -key cert.key -out cert.csr
    openssl x509 -req -in cert.csr -out cert.crt -signkey cert.key -CAcreateserial -days 3650
    openssl x509 -in cert.crt -out cert.pem -outform PEM
    
3.  In **certificate**, set **filePath** to specify the certificate path (or set **content** to specify the certificate content), set **type** to **PEM** to specify the certificate type, and set **key** and **keyPassword** to specify the private key and password of the certificate. For details about the file path, please refer to [Application Files](../../../../../../../application-framework/core-file-kit/application-files/document.md).
    
    async function TestRcp() {
      const session = rcp.createSession();
      const request = new rcp.Request('https://example.com'); // Replace the URL with the actual one.
      request.configuration = {
        security: {
          certificate: {
            filePath: '/data/storage/el1/bundle/entry/resources/resfile/cert.pem', // Use the **content** field to specify the certificate content.
            type: 'PEM',
            key: '/data/storage/el1/bundle/entry/resources/resfile/cert.key', // Certificate private key. Replace it with the actual one. This field is optional.
            keyPassword: 'keyPassword', // Password of the certificate private key. Replace it with the actual one. This field is optional. In this example, this field does not take effect.
          }
        }
      };
      try {
        const response = await session.fetch(request);
        console.info(\`response statusCode: ${JSON.stringify(response.statusCode)}\`);
        console.info(\`response: ${JSON.stringify(response.toString())}\`);
      } catch (err) {
        console.error(\`response err: ${JSON.stringify(err)}\`);
      } finally {
        session.close();
      }
    }
    

## 2\. Verifying a DER Certificate

1.  Import the required module.
    
    import { rcp } from '@kit.RemoteCommunicationKit';
    
2.  In **certificate**, set **filePath** to specify the certificate path (or set **content** to specify the certificate content), set **type** to **DER** to specify the certificate type, and set **key** and **keyPassword** to specify the private key and password of the certificate. Run the **openssl x509 -in cert.pem -outform der -out cert.der** command to convert the PEM file in the preceding example to a DER file. For details about the file path, please refer to [Application Files](../../../../../../../application-framework/core-file-kit/application-files/document.md).
    
    async function TestRcp() {
      const session = rcp.createSession();
      const request = new rcp.Request('https://example.com'); // Replace the URL with the actual one.
      request.configuration = {
        security: {
          certificate: {
            filePath: '/data/storage/el1/bundle/entry/resources/resfile/cert.der', // Use the **content** field to specify the certificate content.
            type: 'DER',
            key: '/data/storage/el1/bundle/entry/resources/resfile/cert.key', // Certificate private key. Replace it with the actual one. This field is optional.
            keyPassword: 'keyPassword', // Password of the certificate private key. Replace it with the actual one. This field is optional. In this example, this field does not take effect.
          }
        }
      };
      try {
        const response = await session.fetch(request);
        console.info(\`response statusCode: ${JSON.stringify(response.statusCode)}\`);
        console.info(\`response: ${JSON.stringify(response.toString())}\`);
      } catch (err) {
        console.error(\`response err: ${JSON.stringify(err)}\`);
      } finally {
        session.close();
      }
    }
    

## 3\. Verifying a P12 Certificate

1.  Import the required module.
    
    import { rcp } from '@kit.RemoteCommunicationKit';
    
2.  In **certificate**, set **filePath** to specify the certificate path (or set **content** to specify the certificate content), set **type** to **P12** to specify the certificate type, and set **keyPassword** to specify the private key password of the certificate. Run the **openssl pkcs12 -export -out cert.p12 -inkey cert.key -in cert.pem** command to convert the PEM file in the preceding example to a P12 certificate and set the password to **1234**. For details about the file path, please refer to [Application Files](../../../../../../../application-framework/core-file-kit/application-files/document.md).
    
    async function TestRcp() {
      const session = rcp.createSession();
      const request = new rcp.Request('https://example.com'); // Replace the URL with the actual one.
      request.configuration = {
        security: {
          certificate: {
            filePath: '/data/storage/el1/bundle/entry/resources/resfile/cert.p12', // Use the **content** field to specify the certificate content.
            type: 'P12', // The P12 certificate already contains the private key. You do not need to use the **key** field to specify one.
            keyPassword: '1234', // Password of the certificate private key. Replace it with the actual one. This field is optional.
          }
        }
      };
      try {
        const response = await session.fetch(request);
        console.info(\`response statusCode: ${JSON.stringify(response.statusCode)}\`);
        console.info(\`response: ${JSON.stringify(response.toString())}\`);
      } catch (err) {
        console.error(\`response err: ${JSON.stringify(err)}\`);
      } finally {
        session.close();
      }
    }
    

#### Pinning a Certificate

Certificate pinning allows you to define the scope of trusted certificates. This is achieved by comparing the Base64-encoded SHA256 hash of a certificate's public key, ensuring only trusted certificates are accepted.

-   You can run the following OpenSSL command to obtain the public key of a certificate. In the command, **example.pem** indicates the PEM certificate of the server. Replace it with the actual one.
    
    openssl x509 -in example.pem -noout -pubkey | openssl asn1parse -noout -inform pem -out example.public.key
    

-   You can run the following OpenSSL command to calculate the Base64-encoded SHA256 hash of a certificate's public key. In the command, **example.public.key** indicates the public key of the certificate generated in the previous step.
    
    openssl dgst -sha256 -binary example.public.key | openssl enc -base64
    

1.  Import the required module.
    
    import { rcp } from '@kit.RemoteCommunicationKit';
    
2.  Configure the SHA256 hash of the public key for trusted certificates in **certificatePinning**.
    
    const TEST\_URL = 'https://example.com'; // Repalce the URL with the actual one.
    
    const RIGHT\_EXAMPLE\_PUBLIC\_KEY\_SHA256\_HASH = \[
      'iMMpIJdSf5VlClHaxZReyhaLxLsmZMMNAiA2pMR8/M4=', // Replace the string with the actual one.
      'qBRjZmOmkSNJL0p70zek7odSIzqs/muR4Jk9xYyCP+E=', // Replace the string with the actual one.
    \];
    
    async function TestRcp() {
      const session = rcp.createSession();
      const request = new rcp.Request(TEST\_URL);
      request.configuration = {
        security: {
          certificatePinning: \[
            {
              kind: 'public-key',
              publicKeyHash: RIGHT\_EXAMPLE\_PUBLIC\_KEY\_SHA256\_HASH\[0\],
              hashAlgorithm: 'SHA-256'
            },
            {
              kind: 'public-key',
              publicKeyHash: RIGHT\_EXAMPLE\_PUBLIC\_KEY\_SHA256\_HASH\[1\],
              hashAlgorithm: 'SHA-256'
            },
          \]
        }
      };
      try {
        const response = await session.fetch(request);
        console.info('Test certificate pinning ' + response.statusCode);
      } catch (e) {
        console.error('Test certificate pinning ' + JSON.stringify(e));
      } finally {
        session.close();
      }
    }

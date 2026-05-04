# Transmission Performance Optimization Based on Configuration

#### Constraints

The capability of transmission performance optimization based on configuration supports phones, 2-in-1 devices, tablets, wearables, and (since 5.1.1(19)) TVs.

#### Request Preprocessing Phase

-   A high-concurrency network framework based on session abstraction is available.
-   Multiple sessions can be created.
-   Requests can be canceled dynamically.
-   Sessions can be closed.
-   Resources in a session are independent of each other.
-   Apps can achieve optimal network performance based on sessions.
    
    const session1 = rcp.createSession({
      requestConfiguration: {
        transfer: {
          timeout: {
            connectMs: 5000,
            transferMs: 5000
          }
        }
      }
    });
    
    const request1 = new rcp.Request('https://example.com');
    const request2 = new rcp.Request('https://example.com');
    session1.fetch(request1).then((response) => {
      console.info(\`Request1 succeeded, message is ${JSON.stringify(response)}\`);
    }).catch((err: BusinessError) => {
      console.error(\`err1: err code is ${err.code}, err message is ${JSON.stringify(err)}\`);
    });
    session1.fetch(request2).then((response) => {
      console.info(\`Request2 succeeded, message is ${JSON.stringify(response)}\`);
      session1.close();
    }).catch((err: BusinessError) => {
      console.error(\`err2: err code is ${err.code}, err message is ${JSON.stringify(err)}\`);
      session1.close();
    });
    session1.cancel(request1); // Cancel request1.
    

#### DNS Phase

An app can [customize DNS request rules](../../network-communication-using-http/http-request-customization/configuration-efficient-function-customization/dnsconfiguration-dns-customization/document.md#section5676104731714), such as by specifying DNS servers and rewriting DNS resolution functions, to achieve the best DNS performance.

// Customize the DNS resolution function.
const session = rcp.createSession();
const request = new rcp.Request('https://example.com');
request.configuration = {
  dns: {
    dnsRules: (host: string, port: number): rcp.IpAddress\[\] => {
      if (host === 'example.com') {
        return \['7.128.8.45', '7.128.8.46'\];
      }
      return \[\];
    }
  }
};
session.fetch(request).then((response) => {
  console.info(\`Request succeeded, message is ${JSON.stringify(response)}\`);
}).catch((err: BusinessError) => {
  console.error(\`err: err code is ${err.code}, err message is ${JSON.stringify(err)}\`);
});

// Customize a DNS server.
const session = rcp.createSession();
const request = new rcp.Request('https://example.com');
request.configuration = {
  dns: {
    dnsRules: \[
      {
        ip: '7.128.8.45',
        port: 53,
      },
    \]
  }
};
session.fetch(request).then((response) => {
  console.info(\`Request succeeded, message is ${JSON.stringify(response)}\`);
}).catch((err: BusinessError) => {
  console.error(\`err: err code is ${err.code}, err message is ${JSON.stringify(err)}\`);
});

#### Connection Phase

You can dynamically adjust the connection pool size based on resource characteristics.

const session = rcp.createSession({
  connectionConfiguration: {
    maxConnectionsPerHost: 16,
    maxTotalConnections: 1024,
  }
});
for (let i = 0; i < 1024; ++i) {
  session.get('https://example' + i.toString() + '.com/image.png').then((response) => {
    console.info(\`Request succeeded, message is ${JSON.stringify(response)}\`);
  }).catch((err: BusinessError) => {
    console.error(\`err: err code is ${err.code}, err message is ${JSON.stringify(err)}\`);
  });
}

#### HTTP Request Phase

-   A response body can be returned in chunks to save memory.
-   A response can be directly written to a file to save memory.
-   A request body can be uploaded in chunks to save memory.
    
    // Write the response body directly to the file.
    const session = rcp.createSession();
    try {
      const response = await session.get('https://example.com/video.mp4', {
        kind: 'file',
        file: './video.mp4',
      });
      console.info(\`Request succeeded, message is ${JSON.stringify(response)}\`);
    } catch (err) {
      console.error(\`err: err code is ${err.code}, err message is ${JSON.stringify(err)}\`);
    } finally {
      session.close();
    }
    
    // Upload data by chunks.
    const session = rcp.createSession();
    try {
      const response = await session.post('https://example.com/video.mp4', (maxSize: number) => {
        return new ArrayBuffer(maxSize);
      });
      console.info(\`Request succeeded, message is ${JSON.stringify(response)}\`);
    } catch (err) {
      console.error(\`err: err code is ${err.code}, err message is ${JSON.stringify(err)}\`);
    } finally {
      session.close();
    }
    

#### HTTP Response Phase

Obtain the time consumed at each phase of the response to dynamically determine the network quality, and adjust requests accordingly (for example, request resources of different qualities and reduce the number of cached resources). For details, please refer to [Time Points in the HTTP Request Process](../performance-maintenance-and-test-based-on-tracingconfiguration/document.md#section143821143125014).

// Obtain the consumed time of each phase.
const session = rcp.createSession();
try {
  const response = await session.get('https://example.com');
  console.info(response.timeInfo?.nameLookupTimeMs.toString());
  console.info(response.timeInfo?.connectTimeMs.toString());
  console.info(response.timeInfo?.tlsHandshakeTimeMs.toString());
  console.info(response.timeInfo?.preTransferTimeMs.toString());
  console.info(response.timeInfo?.startTransferTimeMs.toString());
  console.info(response.timeInfo?.totalTimeMs.toString());
  console.info(response.timeInfo?.redirectTimeMs.toString());
} catch (err) {
  console.error(\`err: err code is ${err.code}, err message is ${JSON.stringify(err)}\`);
} finally {
  session.close();
}

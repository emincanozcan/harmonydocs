# DnsConfiguration: DNS Customization

#### Use Case

In the framework of Remote Communication Kit, the kit provides a highly customizable Domain Name System (DNS) request rule service. Using the service, you can adjust DNS query behavior based on your needs. In addition, user-defined DNS server settings are supported. You can choose and configure the most suitable DNS server according to specific network environments or security requirements. Through these functions, your app can not only achieve highly efficient network management, but also enhance network security, ensuring the stability and security of data transmission. In **DnsConfiguration**, you can set **dnsRules** and **dnsOverHttps** to implement these functions.

-   dnsRules (DNS rule configuration)
    
    [DnsServers](https://developer.huawei.com/consumer/en/doc/harmonyos-references/remote-communication-rcp#section520311317520): specifies custom DNS servers to provide the resolution service.
    
    [StaticDnsRules](https://developer.huawei.com/consumer/en/doc/harmonyos-references/remote-communication-rcp#section8646352103418): adds static DNS rules when the default DNS cannot resolve some domain names. After static DNS rules are added, if the **hostname** matches, the specified address is preferentially used.
    
    [DynamicDnsRule](https://developer.huawei.com/consumer/en/doc/harmonyos-references/remote-communication-rcp#section8160554134811): adds dynamic DNS rules. **DynamicDnsRules** is a function that returns an IP address based on the **hostname** and port number. If this function is used, the IP address returned by the function is used preferentially.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/AjBxujAXSHyz25YaWiqPuQ/caution_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062018Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=401CEEA0429552627FF980B1D3A37C567C23A34F228E86CDF9048F44F7BF6B6D)
    
    If multiple static or dynamic DNS rules are configured for a single domain name, Remote Communication Kit will cycle through the servers based on the defined rules.
    
-   dnsOverHttps
    
    [DnsOverHttpsConfiguration](https://developer.huawei.com/consumer/en/doc/harmonyos-references/remote-communication-rcp#section13705867403): configures DNS over HTTPS (DOH). The encrypted HTTPS protocol is used for DNS resolution requests to prevent the DNS resolution requests of users in the original DNS protocol from being eavesdropped or modified, protecting user privacy. If this parameter is set, DNS-resolved addresses will be used by priority.
    

#### Constraints

The DNS customization capability supports phones, 2-in-1 devices, tablets, wearables, and (since 5.1.1(19)) TVs.

#### Example

The following uses the examples of customizing a DNS server and rewriting the DNS resolution function to illustrate how to customize DNS to achieve the best DNS performance experience.

## Customizing a DNS Server

1.  Import required modules.
    
    import { rcp } from '@kit.RemoteCommunicationKit';
    import { BusinessError } from '@kit.BasicServicesKit';
    
2.  Create a new session object and a request. The session is used to manage subsequent network requests. In addition, you need to define a specific request in which the target URL is specified.
    
    const session = rcp.createSession();
    // Change the URL to the actual one based on your needs.
    const request = new rcp.Request('https://example.com');
    
3.  Set the DNS rule for requests. You can change the IP address and port number based on your needs.
    
    request.configuration = {
      dns: {
        dnsRules: \[
          {
            ip: 'x.xxx.x.xx', // IP address of the DNS server.
            port: 53, // Port number of the DNS server.
          },
        \]
      }
    };
    
4.  Use FETCH to initiate a network request and handle the response on success or failure. The following is just an example, and the processing of success or failure should be implemented based on your service needs.
    
    session.fetch(request).then((response: rcp.Response) => {
      console.info(\`The response is ${JSON.stringify(response)}\`); // Process the success response.
      // Close the session.
      session.close();
    }).catch((err: BusinessError) => {
      console.error(\`The error is ${JSON.stringify(err)}\`); // Process the error.
      // Close the session.
      session.close();
    })
    

## Customizing a DNS Resolution Function

1.  Import required modules.
    
    import { rcp } from '@kit.RemoteCommunicationKit';
    import { BusinessError } from '@kit.BasicServicesKit';
    
2.  Create a new session object and a request. The session is used to manage subsequent network requests. In addition, you need to define a specific request in which the target URL is specified.
    
    const session = rcp.createSession();
    // Define the request URL. (Change the value in the example based on your needs.)
    const requestURL = 'https://example.com';
    const request = new rcp.Request(requestURL);
    
3.  Set the DNS resolution rule. The following is only a simple example, and you need to configure the processing logic based on your service needs.
    
    request.configuration = {
      dns: {
        dnsRules: (host: string, port: number): rcp.IpAddress\[\] => {
          if (host === 'example.com') {
            return \['x.xxx.x.xx', 'x.xxx.x.xx'\]; // Configure this information based on your service needs.
          }
          return \[\];
        }
      }
    };
    
4.  Use FETCH to initiate a network request and handle the response on success or failure. The following is just an example, and the processing of success or failure should be implemented based on your service needs.
    
    session.fetch(request).then((response: rcp.Response) => {
      // Process the success response.
      console.info(\`The response is ${JSON.stringify(response)}\`);
      // Close the session.
      session.close();
    }).catch((err: BusinessError) => {
      // Process the error.
      console.error(\`The error is ${JSON.stringify(err)}\`);
      // Close the session.
      session.close();
    })

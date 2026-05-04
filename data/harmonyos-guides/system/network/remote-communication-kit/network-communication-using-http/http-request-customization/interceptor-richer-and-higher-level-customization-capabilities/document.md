# Interceptor: Richer and Higher-Level Customization Capabilities

Interceptors can be used to modify HTTP requests and responses. You can create an interceptor chain by customizing a group of interceptors to modify your network requests and responses. Remote Communication Kit provides the interceptor capability. You can add the **interceptors** parameter to [SessionConfiguration](https://developer.huawei.com/consumer/en/doc/harmonyos-references/remote-communication-rcp#section18613443123412) and pass the customized interceptor settings to intercept HTTP requests and responses as needed.

#### Constraints

The powerful and higher-level interceptor customization capability supports phones, 2-in-1 devices, tablets, wearables, and (since 5.1.1(19)) TVs.

#### How an Interceptor Works

Before an HTTP request sent by a client reaches the target server, an interceptor can be used to modify the request. As shown in the figure below, a chain of interceptors is defined, including the **RequestUrlChangeInterceptor** (hereinafter referred to as interceptor 1) and **ResponseHeaderRemoveInterceptor** (hereinafter referred to as interceptor 2). Interceptor 1 intercepts a request and then adjusts the size of the requested resource by modifying the URL in the HTTP request when the network quality is poor. Then, the request passes through interceptor 2 and finally reaches the Internet. Before the response returned by the target server reaches the client, interceptor 2 intercepts the response and checks and modifies the request header. Then, the response passes through interceptor 1, and finally, the client receives the response.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/eACM9wiaRkKhmRrwhGqgvA/en-us_image_0000002317038953.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062018Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=65A48F023BACE25BB16CC3F2B9965B6AE4AEB5588C73C57944E2FEA9A064C7E4 "Click to enlarge")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/I-KhopyWS6innIRr2BUOug/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062018Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=5AD2C62213279EDB946A5D9D572BD20532E89FE87C8B0CDA1CC2ED1F77DFC4CF)

**RequestUrlChangeInterceptor** and **ResponseHeaderRemoveInterceptor** are both custom interceptors. You need to implement their internal logic by coding.

#### Defining and Using Interceptors

This section describes how to customize interceptors **RequestUrlChangeInterceptor** and **ResponseHeaderRemoveInterceptor** in [Interceptor](https://developer.huawei.com/consumer/en/doc/harmonyos-references/remote-communication-rcp#section1385412349596). You can customize the processing logic in the [intercept()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/remote-communication-rcp#section527252111410) method to modify requests and responses based on your service needs. The following uses a scenario where the network quality is poor as an example.

1.  Import required modules. In this example, the following modules are imported as Remote Communication Kit is used to initiate network requests and handle response success and failure:
    
    import { rcp } from '@kit.RemoteCommunicationKit';
    import { url } from '@kit.ArkTS';
    import { BusinessError } from '@kit.BasicServicesKit';
    
2.  Define two interceptors. In **RequestUrlChangeInterceptor**, when the network quality is poor, modify the URL path in the request to request a smaller image for a better user experience. In the code, **isNetWorkFast** in **NetworkQualityProvider** is used to simulate the quality of the network. This is only a simulated example, and you need to implement the logic based on your own needs.
    
    // Simulate the scenario where the network quality is poor.
    export class NetworkQualityProvider {
      isNetworkFast: boolean = true
    
      public constructor(isNetworkFast: boolean) {
        this.isNetworkFast = isNetworkFast
      }
    }
    
    // Define RequestUrlChangeInterceptor.
    export class RequestUrlChangeInterceptor implements rcp.Interceptor {
      private readonly networkQualityProvider: NetworkQualityProvider;
    
      constructor(networkQualityProvider: NetworkQualityProvider) {
        this.networkQualityProvider = networkQualityProvider;
      }
    
      // Customize the request processing logic.
      async intercept(context: rcp.RequestContext, next: rcp.RequestHandler): Promise<rcp.Response> {
        if (context.request.method === 'GET' && !this.networkQualityProvider.isNetworkFast) {
          console.info('\[RequestUrlChangeInterceptor\]: Slow network is detected');
          const parts = context.request.url.pathname.split('.');
          if (parts.length === 2) {
            const changed = url.URL.parseURL(context.request.url.href);
            changed.pathname = parts\[0\] + '\_small.' + parts\[1\];
            console.info(\`\[RequestUrlChangeInterceptor\]: Replace URL from "${context.request.url.href}" to "${changed}"\`);
            AppStorage.setOrCreate('ReplacedInfo',
              \`\[RequestUrlChangeInterceptor\]: Replace URL from "${context.request.url.href}" to "${changed}"\`);
            context.request.url = changed;
          }
        } else {
          console.info('\[RequestUrlChangeInterceptor\]: Network is fast');
        }
        return next.handle(context);
      }
    }
    
    // Define ResponseHeaderRemoveInterceptor.
    export class ResponseHeaderRemoveInterceptor implements rcp.Interceptor {
      // Customize the response processing logic.
      async intercept(context: rcp.RequestContext, next: rcp.RequestHandler): Promise<rcp.Response> {
        const response = await next.handle(context);
        const toReturn: rcp.Response = {
          request: response.request,
          statusCode: response.statusCode,
          httpVersion: response.httpVersion,
          headers: {
            'content-range': response.headers\['content-range'\]
          },
          effectiveUrl: response.effectiveUrl,
          timeInfo: response.timeInfo,
          toJSON: () => null
        };
        console.info('\[ResponseHeaderRemoveInterceptor\]: Response was modified');
        return toReturn;
      }
    }
    
3.  Add defined interceptors to requests and responses using the [SessionConfiguration](https://developer.huawei.com/consumer/en/doc/harmonyos-references/remote-communication-rcp#section18613443123412) object of Remote Communication Kit.
    
    function httpRequest(networkStateSimulator: NetworkQualityProvider) {
      const sessionConfig: rcp.SessionConfiguration = {
        interceptors: \[
          new RequestUrlChangeInterceptor(networkStateSimulator),
          new ResponseHeaderRemoveInterceptor()
        \],
        requestConfiguration: {
          security: {
            tlsOptions: {
              tlsVersion: 'TlsV1.3'
            }
          }
        }
      };
      const session = rcp.createSession(sessionConfig);
    }

# How do I integrate the third-party library curl and use it to send HTTP data requests?

You can port curl to HarmonyOS and use libcurl (C++ library of curl) in your development. For details about how to port curl to HarmonyOS, see **Reference**.

The procedure is as follows:

1.  Place the curl library (**libcurl.so**) in the **entry/libs/arm64-v8a/** directory of the native project, and place the **include** directory that contains the header files generated after the porting in the **entry/src/main/cpp** directory.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/5fZCk-F1TuaMkcKylVPQvg/en-us_image_0000002194158760.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062545Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=3B54E98FE8F8F5F50ABC607D6A8109D489873F49F8FB4807E97A77663792F552 "Click to enlarge")
    
2.  In the **CMakeLists.txt** file, link the curl library.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/xYmJxVvdQIS1XqvL4A1FIg/en-us_image_0000002194158764.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062545Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=CABA8D4EEA7D6F1B5D92586053E691DAE626DF6AC23EAA0EF810AB41705F3638 "Click to enlarge")
    
3.  Include the header file **curl.h** to the **.cpp** file.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/wx73gvEnRuu8nQ-5dID0OQ/en-us_image_0000002229758629.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062545Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=27FBCE2CA2D8978311D650D5A7BCCAF7A3412F69C289AD075223EE92013D0F4D "Click to enlarge")
    
    Sample code:
    
    #include "curl/curl.h"
    
    // ...
    
    // Get request and post request data response functions
    size\_t ReqReply(void \*ptr, size\_t size, size\_t nmemb, void \*userdata) {
        string \*str = reinterpret\_cast<string \*>(userdata);
        (\*str).append((char \*)ptr, size \* nmemb);
        return size \* nmemb;
    }
    
    // http GET Request configuration
    CURLcode CurlGetReq(const std::string &url, std::string &response) {
        // Curl initialization
        CURL \*curl = curl\_easy\_init();
        // Curl return value
        CURLcode res;
        if (curl) {
            // Set the request header for Curl
            struct curl\_slist \*headers = NULL;
            headers = curl\_slist\_append(headers, "Content-Type:application/json");
            curl\_easy\_setopt(curl, CURLOPT\_HTTPHEADER, headers);
    
            // Set the URL address for the request
            curl\_easy\_setopt(curl, CURLOPT\_URL, url.c\_str());
    
            // Receive response header data, 0 represents not receiving, 1 represents receiving
            curl\_easy\_setopt(curl, CURLOPT\_HEADER, 1);
    
            // Set data receiving function
            curl\_easy\_setopt(curl, CURLOPT\_WRITEFUNCTION, ReqReply);
            curl\_easy\_setopt(curl, CURLOPT\_WRITEDATA, (void \*)&response);
    
            // Set to not use any signal/alarm handlers
            curl\_easy\_setopt(curl, CURLOPT\_NOSIGNAL, 1);
    
            // Set timeout period
            curl\_easy\_setopt(curl, CURLOPT\_CONNECTTIMEOUT, 10);
            curl\_easy\_setopt(curl, CURLOPT\_TIMEOUT, 10);
    
            // Open request
            res = curl\_easy\_perform(curl);
        }
        // Release curl
        curl\_easy\_cleanup(curl);
        return res;
    }
    
    
    static napi\_value NatReq(napi\_env env, napi\_callback\_info info) {
        string getUrlStr = "http://app.huawei.com";
        string getResponseStr;
        auto res = CurlGetReq(getUrlStr, getResponseStr);
        if (res == CURLE\_OK) {
            OH\_LOG\_Print(LOG\_APP, LOG\_INFO, 0xFF00, "pure", "response: \\n%{public}s", getResponseStr.c\_str());
        }
    
        // ...
    }
    

Result:

The website information obtained is consistent with that obtained using the curl commands in the device.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/vqm7npUeQK2l4zhib_yRUw/en-us_image_0000002229604137.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062545Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=9F0C642D090FD217E6790B4CC8968C5ACAEC89A3BFDB7228CB33A0412B5C700B "Click to enlarge")

**Reference**

[Building an NDK Project with CMake](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/build-with-ndk-cmake)

[Using the lycium Tool to Quickly Compile Third-Party Libraries](https://developer.huawei.com/consumer/en/doc/best-practices/bpta-lycium-adapts-to-harmonyos)

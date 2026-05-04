# Single-Node Deployment

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/346dby7AQ5-aYwyffT4OcA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062137Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=65F786A30AFBD8442AF242C6585F5D25D672EF5F5EEAFD05E5570BF11080D5F9)

You cannot install and start ohpm-repo as the **root** user on Linux or macOS. Install and run it as a non-root user.

#### Installing the ohpm-repo Tool

1.  Ensure that Node.js 18.x is installed and that environment variables are properly configured. For details about how to install Node.js, visit the [Node.js website](https://nodejs.org/download/release/latest/).
    
2.  Download the ohpm-repo tool package from the [Download Center](https://developer.huawei.com/consumer/en/download/ohpm-repo).
    
3.  Decompress the ohpm-repo tool package.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/HrW7dBz6Tl6qyafuUqjbYw/en-us_image_0000002532668719.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062137Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=0D057E28523E945395AA67BE522389A7244D82DC9C21FF2A955A3247B8EE38AD)
    

4.  Set the path of the **bin** directory in the directory where the ohpm-repo tool package is decompressed to the [system environment variable](../../faqs/document.md#section24117279211) **path**, and run the following command to query the version number:
    
    ohpm-repo -v
    
    If the version number (for example, 2.0.0) is displayed, the installation package is decompressed properly. If an error is reported, rectify the fault by referring to [FAQs](../../faqs/document.md#section82-%E6%89%A7%E8%A1%8C%E5%91%BD%E4%BB%A4-ohpm-repo-command%E6%8A%A5%E9%94%99-ohpm-repo-%E4%B8%8D%E5%AD%98%E5%9C%A8%E6%88%96%E8%80%85-command-%E5%91%BD%E4%BB%A4%E4%B8%8D%E5%AD%98%E5%9C%A8).
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/wGLUpTQeQza1WpFZbGezGw/caution_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062137Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=54C020F3E61F13109769EA702A73C4C4523CDDC2BF47591B118360B21D61A12D)
    
    For Linux and macOS, you are advised to use Bash.
    
5.  Go to the **conf** directory in the ohpm-repo decompression directory and modify the **config.yaml** configuration file.
    -   Check the **[listen](../../setting-the-configuration-file/document.md#en-us_topic_0000001745376470_listen)** configuration. The default value is **localhost:8088**, indicating that only the local IP address can be listened on. If you want other hosts to access the system using the IP address or domain name, you are advised to change the value of **listen** to the IP address of the host where ohpm-repo is deployed.
        
        listen: <_IP address of the host where ohpm-repo is deployed_\>:8088
        
    -   Check the **[deploy\_root](../../setting-the-configuration-file/document.md#en-us_topic_0000001745376470_deploy_root)** configuration. If it is not configured, the default address is used. Do not set this path to the root directory where ohpm-repo is decompressed.
    -   **filedb** is used for the data storage module **db**.
        
        db:
          type: filedb
          config:
            path: ./db
        
    -   **fs** is used for the file storage module **store**.
        
        store:
          type: fs
          config:
            path: ./storage
            #server: http://localhost:8088
        
    -   Check whether [store.config.server](../../setting-the-configuration-file/document.md#en-us_topic_0000001745376470_store) is configured, which specifies the download address of the ohpm-repo repository content. If it is not configured, the default value is used. For details, see [server: the address for downloading the repository content](../../setting-the-configuration-file/document.md#en-us_topic_0000001745376470_li922300957171146). You must set this parameter if the value of **host** in **[listen](../../setting-the-configuration-file/document.md#en-us_topic_0000001745376470_listen)** is **0.0.0.0** and the local host has multiple network interfaces. In such cases, you are advised to change the value of **host** to the specific IP address/domain name of the local host. For example, if the value of **listen** is **0.0.0.0:8088**, set **server** to **http://<_IP address/domain name of the deployment host_\>:8088**.
        
        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/2HFNc46bTfCmlNUTrwZwlg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062137Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=4295C1A64E0E09329C9F17A27EDFECBE17693209CAD15A51445848B7E76DA0E9)
        
        -   If a reverse proxy server is configured for the ohpm-repo service, set **[store.config.server](../../setting-the-configuration-file/document.md#en-us_topic_0000001745376470_store)** to the IP address or domain name of the reverse proxy server and [use\_reverse\_proxy](../../setting-the-configuration-file/document.md#section1074004784011) to **true**.
        -   For details about the configurations in the **config.yaml** file, see [Configuration File](../../setting-the-configuration-file/document.md).
        
6.  Go to the **bin** directory where the ohpm-repo tool package is decompressed and run the **install** command:
    
    ohpm-repo install 
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/Pj36X5NCSJGsh0W4sgVcSw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062137Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=A6C370D82A9EDDD9AF4DAE76609A413E534801520CC97E2EF7DF0DAD5467C53F)
    
    If the **\--config** parameter is not configured, the **config.yaml** configuration file in the **conf** directory under the ohpm-repo root directory is used by default.
    
    If the startup is successful, the following information is displayed in the log:
    
    PS D:\\> ohpm-repo install
    \[2025-08-26T14:29:15.153\] \[WARN\] default - "listen" protocol is set to 'http' in "config.yaml" file, which is insecure, advise to use the more secure 'https' protocol instead.
    \[2025-08-26T14:29:15.178\] \[INFO\] default - initialize encryption component successfully.
    \[2025-08-26T14:29:15.179\] \[INFO\] default - initialize "file database" successfully.
    \[2025-08-26T14:29:15.184\] \[INFO\] default - initialize "file storage" successfully.
    …
    \[2025-08-26T14:29:15.194\] \[INFO\] console - install successfully.
    \[2025-08-26T14:29:15.195\] \[INFO\] default - "deploy\_root" environment variables: "OHPM\_REPO\_DEPLOY\_ROOT = C:\\Users\\xxx\\AppData\\Roaming\\Huawei\\ohpm-repo".
    
7.  After the installation is successful, you must promptly reload environment variables based on the displayed information. The update method varies with the operating system — Windows or Linux/macOS.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/6FMmZ9_1QQS5wdNL7f6rvQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062137Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=066A55332D4F1902909CE93A562DDDDEFA42A2544D508177E42843EA1E0EE988)
    
    -   Windows: Close the current window and open a new window.
    -   Linux or macOS: Run the reload command in the CLI. If the shell is Bash, run the _**source ~/.bashrc**_ or **_. ~/.bashrc_** command. If the shell is Zsh, run the **_source ~/.zshrc_** or **_. ~/.zshrc_** command.
    

#### Starting ohpm-repo

Run the **start** command to start ohpm-repo.

ohpm-repo start 

If the startup is successful, the following information is displayed in the log:

PS D:\\> ohpm-repo start
\[2025-08-26T14:31:22.209\] \[WARN\] default - "listen" protocol is set to 'http' in "config.yaml" file, which is insecure, advise to use the more secure 'https' protocol instead.
\[2025-08-26T14:31:22.211\] \[INFO\] default - config file path: "C:\\Users\\xxx\\AppData\\Roaming\\Huawei\\ohpm-repo\\conf\\config.yaml".
\[2025-08-26T14:31:22.216\] \[INFO\] default - initialize "file database" successfully.
\[2025-08-26T14:31:22.217\] \[INFO\] default - initialize "file storage" successfully.
\[2025-08-26T14:31:22.237\] \[INFO\] console - http address - localhost:8088 - ohpm-repo/5.1.5.

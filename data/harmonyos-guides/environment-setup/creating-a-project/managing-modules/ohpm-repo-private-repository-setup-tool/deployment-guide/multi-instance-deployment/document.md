# Multi-Instance Deployment

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/hFkrURDDRzmE_1nogRfeYw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062137Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=C03EA65AED60614E12C56C7DFAB30F1C3519209539E679B5A3625E736B8E3C26)

-   You cannot install and start ohpm-repo as the **root** user on Linux or macOS. Install and run it as a non-root user.
-   The multi-instance deployment mode is supported only when the **db** storage is MySQL and the **store** storage is SFTP or **custom**. In this section of multi-instance deployment, the **db** storage is MySQL and the **store** storage is SFTP.

#### Environment Setup

1.  Prepare the MySQL database service.
2.  Prepare at least one SFTP storage service. ohpm-repo can connect to a maximum of three SFTP services.
3.  Install Node.js 18._x_.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/_Kc4ekIXRPufhLbuEyn9-w/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062137Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=23185C49722DC75350A09E67D4B78D17EF3E9B7E5992AEE3FCE2AC8B35836FF5)

-   Ensure that the SFTP service port can be accessed by external devices.
-   Specify the same storage root directory for the read and write users of the SFTP service.

#### Installing the ohpm-repo Tool

1.  Decompress the ohpm-repo tool package.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/zuLQ2gZwSRiDx6P98D6OiA/en-us_image_0000002500908898.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062137Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=35C3C347DBA3A36FEA692B197DDBDE71E0283E916FA446829443FDE54A3EB936)
    
2.  Set the path of the **bin** directory in the directory where the ohpm-repo tool package is decompressed to the [system environment variable](../../faqs/document.md#section24117279211) **path**, and run the following command to query the version number:
    
    ohpm-repo -v
    
    If the version number (for example, 2.0.0) is displayed, the installation package is decompressed properly. If an error is reported, rectify the fault by referring to [FAQs](../../faqs/document.md#section82-%E6%89%A7%E8%A1%8C%E5%91%BD%E4%BB%A4-ohpm-repo-command%E6%8A%A5%E9%94%99-ohpm-repo-%E4%B8%8D%E5%AD%98%E5%9C%A8%E6%88%96%E8%80%85-command-%E5%91%BD%E4%BB%A4%E4%B8%8D%E5%AD%98%E5%9C%A8).
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/F6SyV4ObTD6tAVDUSZ6CiA/caution_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062137Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=4AB50CD050D0EF46C52E1E0B62A3286564718935E64F016917F73BA1E37242B2)
    
    For Linux and macOS, you are advised to use Bash.
    
3.  Go to the **conf** directory in the ohpm-repo decompression directory and modify the **config.yaml** configuration file.
    -   Check the **[listen](../../setting-the-configuration-file/document.md#en-us_topic_0000001745376470_listen)** configuration. The default value is **localhost:8088**, indicating that only the local IP address can be listened on. If you want other hosts to access the system using the IP address or domain name, you are advised to change the value of **listen** to the IP address of the host where ohpm-repo is deployed.
        
        listen: <_IP address of the host where ohpm-repo is deployed_\>:8088
        
    -   Check the **[deploy\_root](../../setting-the-configuration-file/document.md#en-us_topic_0000001745376470_deploy_root)** configuration. If it is not configured, the default address is used. Do not set this path to the root directory where ohpm-repo is decompressed.
    -   MySQL is used for the data storage module **db**.
        
        db:                         
          type: mysql
          config:
            host: "localhost"
            port: 3306
            username: "tctAdmin"
            password: "password"
            database: "repo"
        
    -   SFTP is used for the file storage module **store**. A maximum of three SFTP configurations can be set.
        
        store:                               
          type: sftp                         
          config:
            location:
              -      
                name: test\_one\_sftp          
                host: "localhost"           
                port: 22                     
                read\_username: "read"   
                read\_password: "password" 
                write\_username: "write"   
                write\_password: "password" 
                path: /source22 
              -  
                name: test\_two\_sftp
                host: "localhost"
                port: 24
                read\_username: "read"
                read\_password: "password"
                write\_username: "write"
                write\_password: "password"
                path: /source24
            #server: http://localhost:8088
        
        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/2gq6j-kUQWixvuTF5RE1Lg/caution_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062137Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=55B9466DE2F30F75B1631AB774EB01D41131FEBAECCE621F21998D7DE32CB431)
        
        1\. The storage path of the ohpm-repo file is **<_Storage root directory configured for the SFTP server_\> +<_[Path](../../setting-the-configuration-file/document.md#en-us_topic_0000001745376470_li1275312401171146) configured in the store_\>**. The value of **path** must be a relative path and must start with a slash (/). For example, if the storage root directory of the SFTP server is **/user/sftp/data** and the [path](../../setting-the-configuration-file/document.md#en-us_topic_0000001745376470_li1275312401171146) configured in **store** is **/source**, the final storage path of the ohpm-repo file is **/user/sftp/data/source**.
        
        2\. When ohpm-repo is deployed in multi-instance mode, a reverse proxy server must be configured to forward client requests to multiple ohpm-repo instance servers. Therefore, **[store.config.server](../../setting-the-configuration-file/document.md#en-us_topic_0000001745376470_store)** must be manually set to the domain name or IP address of the reverse proxy server and **[use\_reverse\_proxy](../../setting-the-configuration-file/document.md#section1074004784011)** must be set to **true**.
        

4.  Go to the **bin** directory where the ohpm-repo tool package is decompressed and run the **install** command:
    
    ohpm-repo install 
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/jM-oKajfTnqM6WzHR8MD7w/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062137Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=0B600B0684C13C3A3C2490B8C6A7B16F5FE73C964D62C61EBF1FF54FA64EF289)
    
    If the **\--config** parameter is not configured, the **config.yaml** configuration file in the **conf** directory under the ohpm-repo decompression directory is used by default.
    
    If the installation is successful, the following information is displayed in the log:
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3/v3/pqJ1nV_oSdmJxFSL7-SG-Q/en-us_image_0000002532668805.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062137Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=4B703B1A352F2DF3F137770DC7DD658191F477DCB9613893E7CB67DF19FA24EC "Click to enlarge")
    
5.  After the installation is successful, you must reload environment variables based on the displayed information. The reload method varies with the operating system — Windows or Linux/macOS.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/Kg3ROTcXTD-9HLeYLc8HVg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062137Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=5E52F4BA96C233F1832BF6900C000AE6935CA94D166EB87BB2EE7363C0B524B8)
    
    -   Windows: Close the current window and open a new window.
    -   Linux or macOS: Run the reload command in the CLI. If the shell is Bash, run the **_source ~/.bashrc_** or **_. ~/.bashrc_** command. If the shell is Zsh, run the **_source ~/.zshrc_** or **_. ~/.zshrc_** command.
    

#### Deploying the First Node

Go to the **bin** directory where the ohpm-repo tool package is decompressed and run the following command to start ohpm-repo:

ohpm-repo start 

If the startup is successful, the following information is displayed in the log:

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/CQX86rKBQ52x4FyVzxTHiw/en-us_image_0000002501068736.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062137Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=BE2F63D503FC5BF9272743233C9CEDCE8CB809FC85AD848D04F59839EE619139 "Click to enlarge")

#### Packaging and Deployment

Packaging and deployment commands are provided to help you deploy multiple instances more easily.

## Packaging

Run the **ohpm-repo pack <_deploy\_root_\>** command on the host where the multi-instance configuration is implemented and the ohpm-repo service instance is started for the first time.

ohpm-repo pack D:\\ohpm-repo

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/lW7jE0D2RMi0C-FoUPXDhQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062137Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=0399D7391BF262E7013CF609995072010A962C55F94214361D38B3482EAAF4AD)

This command is used to package and back up the **<_deploy\_root_\>/conf** and **<_deploy\_root_\>/meta** directories of ohpm-repo and generate compressed packages in the CLI working directory.

If the packaging is successful, the following information is displayed in the log:

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/j39AqjnDS_2B-uwdwdL4AA/en-us_image_0000002532668801.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062137Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=5502F5F6B8890613A92AA77701AFA71553CB9E2E36AACF3E9B1D177D17E0024F "Click to enlarge")

## Deployment

Copy the package of the **pack** command to another computer. After decompression of the ohpm-repo tool package, run the **ohpm-repo deploy <_file\_path_\>** command to deploy a new instance.

ohpm-repo deploy D:\\ohpm-repo\\bin\\pack\_1695805599689.zip --deploy\_root D:\\new-ohpm-repo\\ohpm-repo-deploy

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/bFYdtyRAQBqqI4CXhY0pbQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062137Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=88AACF0EAD97992D121A890B71DF71CF411367C41142A97592922E21E2C2E075)

-   **_<file\_path>_**: specifies the path of the backup package.
-   **\--deploy\_root**: specifies the deployment root directory, which is used to store files generated when ohpm-repo is started. The default value is **<_home directory of the existing user_\>/ohpm-repo**.

If the deployment is successful, the following information is displayed in the log:

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/q3SpNW7LRN-5BfVSt__fHA/en-us_image_0000002532748763.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062137Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=DF1522A59B5667F5A4FE026D81AECAB1E364A8CC85781933B9C4DC9C80037849 "Click to enlarge")

After the deployment is successful, run the **ohpm-repo start** command to start ohpm-repo.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d/v3/DlSsUeuLQCmK0t476sPOfQ/en-us_image_0000002500908892.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062137Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=59010FAD725CCD4E759FF26C43443EB07778B309C2DE5967C9EF5181E66C2979 "Click to enlarge")

#### (Optional) Configuring Automatic Restart

Configure the automatic restart function for the ohpm-repo instance.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/R_vn7HTbQNqBhiV1-OczmA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062137Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=5E5BE9FCBED5CE3A6066FF8E71B730C0AD0430318A02CF5FC92D64318B6850BA)

Before the configuration, add the **bin** directory of the ohpm-repo tool to the [system environment variable](../../faqs/document.md#section24117279211) **path**.

## Linux

1.  Create the startup script **run-repo.sh** in the **bin** directory of the ohpm-repo tool.
    
    touch run-repo.sh
    
2.  Add the following content to the file, save the file, and close it:
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/UVuegOB-QjujPeTp4jKZFQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062137Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=391FFA20D67BA549106F17E57353CA60267F541F88C5532C23E23DFE7814E9C0)
    
    If the MySQL or SFTP service and ohpm-repo are deployed on the same server, place the commands for starting MySQL and SFTP before the **ohpm-repo start** command.
    
    #!/bin/bash
    ohpm-repo start
    
3.  Set the script as an executable file.
    
    chmod +x run-repo.sh
    
4.  Use the Linux scheduled task tool crontab to restart the automatic execution script. Edit the crontab configuration of the current user.
    
    crontab -e
    
5.  Write the following content to the crontab configuration of the current user, save the file, and close it:
    
    @reboot /bin/sh run-repo.sh >/dev/null 2>&1
    

**run-repo.sh** indicates the path of the script to be executed. **\>/dev/null 2>&1** indicates that the output is redirected to an empty device, that is, no information is output.

After the configuration, each time the system is started, the commands in the **run-repo.sh** script are automatically executed.

## Windows

1.  Create the **run-repo.bat** file and add the following content to the file:
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/h788zVYHTEuDV2oKVeXY7A/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062137Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=09287B0474668EFBA0135F76E557D43336E920FFCCB97D73E7F0F74FDF78F413)
    
    If the MySQL or SFTP service and ohpm-repo are deployed on the same server, place the commands for starting MySQL and SFTP before the **ohpm-repo start** command.
    
    @echo off
    call ohpm-repo start
    exit
    
2.  Press **Win+R**, type **shell:startup**, and press **Enter**. The startup file dialog box is displayed. Cut the **run-repo.bat** file and paste it to the startup folder.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/pdp_ulcPTy2wlGi-zUezNA/en-us_image_0000002501068742.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062137Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=1FCCF4066DB1B47538092355B6156F29B5DA0DD49F25B41590BD15CA436A1B2A "Click to enlarge")
    

After the configuration, each time the system is started, the commands in the **run-repo.bat** script are automatically executed.

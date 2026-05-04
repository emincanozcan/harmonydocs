# Version Upgrade from 1.0.1 to 2._X_._X_ or 5._X_._X_

This section describes the procedure for upgrading to 2._X_._X_ as an example, which is the same as that for upgrading to 5._X_._X_.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/qWbY4fqESIebShVN2OFXNQ/notice_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062138Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=2B815E978CA6A16D73C5DE38A47C3F19340BFE23AD593ED3E1C87E1B868FD899)

Before the upgrade, back up the historical data in the ohpm-repo tool to prevent data loss caused by misoperations during upgrade. The following data needs to be backed up: data in the ohpm-repo deployment root directory [<deploy\_root>](#li10435216234), metadata in **db**, and third-party package data in **store**. For details, see [Data Backup](../../data-backup/document.md).

1.  Stop the ohpm-repo service of the earlier version: If the ohpm-repo service of the earlier version is still running, stop it before the upgrade. Go to the **bin** directory in the directory where the ohpm-repo tool package of version 1.0.1 is decompressed and run the **stop** command.
    
    ohpm-repo stop
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/kuWsUrX2SdOrlAsqfT66fg/caution_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062138Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=277B1585F5139709EA74442D91C85144853C86847F3EB53324BA9C04132C6039)
    
    To use ohpm-repo in another directory, add the path to the **bin** folder in the directory where the ohpm-repo tool package of the target version is decompressed to the [system environment variable](../../../faqs/document.md#section24117279211) **path**.
    

2.  Download the ohpm-repo tool package of version 2._X_._X_ and decompress it to an empty folder.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/HKWnpnBYRAqtH2E35Qgx1w/en-us_image_0000002500908800.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062138Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=600323C960639D01BB272BA4EE0D903222F8C09C86F2B6755424D81DADE2BA95)
    

3.  After installation, go to the **bin** directory in the directory where the ohpm-repo tool package is decompressed and run the following command:
    
    ohpm-repo -v
    
    If the version number 2._X_._X_ is displayed, the decompression is successful.
    

4.  Extract the configuration file information from version 1.0.1 to the configuration file of version 2._X_._X_ due to significant differences between their configuration files. For detailed operations, see the following information:
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/3RFIcj6MTpS2PFijM80ZlA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062138Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=1BB7C06BF4E904849D2F93573A835EE5ADE6F00442CE4A4256EC6F0D1A697C06)
    
    -   Skip this step if ohpm-repo 1.0.1 uses the default configuration file and default configuration options.
    -   The configuration file of version 1.0.1 is saved at **<_deploy\_root_\>/conf/config.yaml**, and that of version 2._X_._X_ is saved at **<_ohpm-repo version 2.X.X decompression directory_\>/conf/config.yaml**.
    -   **<_deploy\_root_\>**: root directory for deploying ohpm-repo
        1.  Windows: **~/AppData/Roaming/Huawei/ohpm-repo**
        2.  Others: **~/ohpm-repo**
    
    -   **[listen](../../../setting-the-configuration-file/document.md#en-us_topic_0000001745376470_listen)**: Copy the **listen** value of the earlier version to the configuration file of the new version. If the **listen** value of the earlier version was specified using the **start** command, you must manually enter it in the configuration file. For the new version, the **listen** value cannot be specified using commands.
    -   **[https](../../../setting-the-configuration-file/document.md#en-us_topic_0000001745376470_https)**: If the protocol configured for **listen** is HTTPS, copy the values of **https.key** and **https.cert** from the earlier version to **https\_key** and **https\_cert** in the new version.
        
        \# Earlier version 1.0.1
        https:
          key: ./ssl/server.key     
          cert: ./ssl/server.crt
        
        # New version 2._X_._X_
        https\_key: ./ssl/server.key       
        https\_cert: ./ssl/server.crt  
        
    -   **[server](../../../setting-the-configuration-file/document.md#en-us_topic_0000001745376470_server)**: The server of the earlier version has eight parameters. Copy their values to the numeric limit section module of the new version and replace the corresponding numbers with these values.
        
        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/Pm8w5vQaSdq-pM1ZLDCM5w/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062138Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=C9CFC916DAD994580DF3F05822507F89ECA4BD0A5ED353C813D89E24E59BD7BB)
        
        -   The **api\_timeout** parameter is introduced since version 1.1.0
        -   During version upgrade, the parameter information changes. For details, see the **_<Decompression directory>_/conf/config.yaml** file.
        
        \# Earlier version 1.0.1
        server:
          max\_package\_size: 10
          max\_extract\_size: 50
          max\_extract\_file\_num: 10240
          user\_rate\_limit: 100
          fetch\_timeout: 60
          keep\_alive\_timeout: 60
          upload\_lock\_hour: 24
          upload\_max\_times: 100     
        
        # New version 2._X_._X_
        max\_package\_size: 10
        max\_extract\_size: 50
        max\_extract\_file\_num: 10240
        user\_rate\_limit: 100
        fetch\_timeout: 60
        keep\_alive\_timeout: 60
        api\_timeout: 60
        upload\_lock\_hour: 24
        upload\_max\_times: 100     
        
    -   **[db](../../../setting-the-configuration-file/document.md#en-us_topic_0000001745376470_db)**: The earlier version supports only fileDB local storage, but not MySQL. Therefore, use the template whose **db.type** is **filedb** in the new version and copy the value of **db.plugin\_config.path** in the earlier version to **db.config.path** in the new version.
        
        \# Earlier version 1.0.1
        db:
          plugin\_name: ohpm-repo-plugin-filedb
          plugin\_config:
            path: ./db  
        
        # New version 2._X_._X_
        db:
          type: filedb
          config:
            path: ./db     
        
    -   **[store](../../../setting-the-configuration-file/document.md#en-us_topic_0000001745376470_store)**: The earlier version supports only local storage, but not SFTP. Therefore, use the template whose **store.type** is **fs** in the new version, and copy the values of **store.plugin\_config.path** and **store.plugin\_config.server** in the earlier version to **store.config.path** and **store.config.server** in the new version.
        
        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/wajduduQSom6TNbyXmNfsA/caution_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062138Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=47AB6F52BE1D2AF4489F2A58B5147EFA6083121298FBD800AF9C212D2288EE2E)
        
        In ohpm-repo 2.0.0, the default value of **listen** has been changed to **0.0.0.0:8088**. If the value of **host** in **listen** is set to **0.0.0.0**, the **store.config.server** field cannot be omitted and **must be** set to a detailed address, for example, **http://localhost:8088**.
        
        _\# Earlier version 1.0.1_
        _store:_
          _plugin\_name: ohpm-repo-plugin-fs_
          _plugin\_config:_
            _path: ./storage_
            _#server: http://localhost:8088_
        
        _\# New version 2.X.X_
        _store:_
          _type: fs_
          _config:_
            _path: ./storage_
            _#server: http://localhost:8088_
        
    -   **[uplink](../../../setting-the-configuration-file/document.md#en-us_topic_0000001745376470_uplink)**: Copy the values of **uplink.store\_path** and **uplink.cache\_time** in the earlier version to **uplink\_store\_path** and **uplink\_cache\_time** in the new version.
        
        \# Earlier version 1.0.1
        uplink:
          store\_path: ./uplink
          cache\_time: 168
          
        # New version 2._X_._X_
        uplink\_store\_path: ./uplink
        uplink\_cache\_time: 168
        
5.  (Optional) If the new version uses the new deployment directory **<_new\_deploy\_root_\>**, you must manually migrate data.
    
    -   Perform Steps 1 to 4 to decompress and copy configuration information.
    -   Check whether the specified new deployment directory **<_new\_deploy\_root_\>** exists. If the directory does not exist, create it. The new deployment directory must exist and be empty.
    -   Copy all files in the [<deploy\_root>](#li10435216234) directory of the earlier version to the **<_new\_deploy\_root_\>** directory of the new version.
    -   Open the root directory where the ohpm-repo package of the new version is decompressed, go to the **conf** directory, and modify the value of **deploy\_root** in the **config.yaml** file to the new deployment directory **<_new\_deploy\_root_\>**.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/E0PAZLMoTHGOdwVx2TUphg/caution_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062138Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=2BE7E00E8A68A1B8CEF73DE9A85AA2A39EBFB8AF6B113DED71B228E32B5EA3EB)
    
    When the new deployment directory is used, the meta file in the deployment directory of the earlier version must be migrated to the deployment directory of the new version. Otherwise, the data encrypted using the meta encryption component cannot be correctly decrypted.
    
6.  Go to the **bin** directory in the directory where the ohpm-repo tool package is decompressed after copying and replacing the configuration file information, and run the following command to start the service of the new version:
    -   Run the **install** command:
        
        ohpm-repo install
        
        Below is an output example:
        
        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/N31qWCCCQTCsebNCN7ESKA/en-us_image_0000002501068652.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062138Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=BB0F142A462EA3904C8A2E45EAB00D21B810D3956B5D4843892F6BE47CE98786 "Click to enlarge")
        
    -   After installation, reload environment variables as prompted. The reload methods vary with the operating system (Windows or Linux/macOS):
        
        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/EBi1cEzPQrmdiyuNFyq05g/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062138Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=E70DCDF42F39DF7C61060251B3C903DA77C1356F566579D21F67613A4BD25BE4)
        
        -   Windows: Close the current window and open a new window.
            
        -   Linux or macOS: Run the _**source ~/.bashrc**_ or **_. ~/.bashrc_** command on the CLI.
            
        
    -   Run the **start** command.
        
        ohpm-repo start
        
        Below is an output example:
        
        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/0OhVWYLLSZqeUuvAdcPtAA/en-us_image_0000002532748661.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062138Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=611E8BAE12343000AEC67D5B2DD9833033E270E947A14F4FA785872C68D3568F "Click to enlarge")
        
        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/HHOE2GtRQDqgP68oAPxtsQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062138Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=A941DAFD252400737FBDB6BD7C7A2F6A997F1A41A6CA79D5D2A5E94788E1E499)
        
        If you have accessed the ohpm-repo page before the upgrade, refresh the page after the upgrade.

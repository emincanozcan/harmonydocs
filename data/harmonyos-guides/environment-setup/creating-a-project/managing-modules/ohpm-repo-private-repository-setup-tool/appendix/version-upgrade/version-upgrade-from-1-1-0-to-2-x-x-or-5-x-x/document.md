# Version Upgrade from 1.1.0 to 2._X_._X_ or 5._X_._X_

This section describes the procedure for upgrading to 2._X_._X_ as an example, which is the same as that for upgrading to 5._X_._X_.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/-xwRTmmeTUC0GTMHfmcKbQ/notice_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062138Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=74882CC9F145E57350A6BE37057012B3497130A31EC68305F0E2281511DAEA58)

Before the upgrade, back up the historical data in the ohpm-repo tool to prevent data loss caused by misoperations during upgrade. The following data needs to be backed up: data in the ohpm-repo deployment root directory [<deploy\_root>](#li10435216234), metadata in **db**, and third-party package data in **store**. For details, see [Data Backup](../../data-backup/document.md).

1.  Stop the ohpm-repo service of the earlier version: If the ohpm-repo service of the earlier version is still running, stop it before the upgrade. Go to the **bin** directory in the directory where the ohpm-repo tool package of version 1.1.0 is decompressed and run the **stop** command.
    
    ohpm-repo stop
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/6fs-jM1oTSqDYZUkiIQEuw/caution_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062138Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=54E9F6D8EE24607D25F44E3369CC5714C88D59CC98B0C623C51824F6A306F887)
    
    -   If multiple instances are deployed, stop the ohpm-repo service on all hosts before the upgrade.
    -   To use ohpm-repo in another directory, add the path to the **bin** folder in the directory where the ohpm-repo tool package of the target version is decompressed to the [system environment variable](../../../faqs/document.md#section24117279211) **path**.
    

2.  Download the ohpm-repo tool package of version 2._X_._X_ and decompress it to an empty folder.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/wWhE8T3_S5ufaN25yCutLQ/en-us_image_0000002532748681.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062138Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=5D3CE0EFE5048FE541D118AFE16B7FD3EB9A79F124EA0BC78D78C196F6375BA8)
    
3.  After installation, go to the **bin** directory in the directory where the ohpm-repo tool package is decompressed and run the following command:
    
    ohpm-repo -v
    
    If the version number 2._X_._X_ is displayed, the decompression is successful.
    
4.  Extract the configuration file information from version 1.1.0 to the configuration file of version 2._X_._X_ due to significant differences between their configuration files. For detailed operations, see the following information:
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/lLTXqWpNQdOi3YRWqm2u1A/caution_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062138Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=203F1938464172F71DC01FAD51100922BA78CA0BB391902B3FFEA3DA2F5E3931)
    
    -   Skip this step if ohpm-repo 1.1.0 uses the default configuration file and default configuration options.
    -   The configuration file of version 1.1.0 is saved at **<_deploy\_root_\>/conf/config.yaml**, and that of version 2._X_._X_ is saved at **<_ohpm-repo version 2.X.X decompression directory_\>/conf/config.yaml**.
    -   **<_deploy\_root_\>** is the directory for deploying ohpm-repo. You can view the directory in the **.deploy\_root** file in the directory where the ohpm-repo tool package of version 1.1.0 is decompressed.
    
    -   **[listen](../../../setting-the-configuration-file/document.md#en-us_topic_0000001745376470_listen)**: Copy the **listen** value of the earlier version to the configuration file of the new version. If the **listen** value of the earlier version was specified using the **start** command, you must manually enter it in the configuration file. For the new version, the **listen** value cannot be specified using commands.
    -   **[https](../../../setting-the-configuration-file/document.md#en-us_topic_0000001745376470_https)**: If the protocol configured for **listen** is HTTPS, copy the values of **https.key** and **https.cert** in the earlier version to **https\_key** and **https\_cert** in the new version.
        
        \# Earlier version 1.1.0
        https:
          key: ./ssl/server.key     
          cert: ./ssl/server.crt
        # New version 2._X_._X_
        https\_key: ./ssl/server.key       
        https\_cert: ./ssl/server.crt      
        
    -   **[deploy\_root](../../../setting-the-configuration-file/document.md#en-us_topic_0000001745376470_deploy_root)**: Open the **.deploy\_root** file in the directory where the ohpm-repo tool package of version 1.1.0 is decompressed and copy the path information in the file to the configuration item **deploy\_root** in the configuration file of the new version.
        
        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/z6qwesuIRAiTlS056O9uUg/caution_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062138Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=0F3B30BA22CEDA82931C412C73C752A447FBCC6EC76BA369BC3152579088D17B)
        
        If the **_deploy\_root_** directory for deploying ohpm-repo of version 1.1.0 uses the default path, skip this step.
        
        -   **<_deploy\_root_\>**: directory for deploying ohpm-repo
            1.  Default path for Windows: **~/AppData/Roaming/Huawei/ohpm-repo**
            2.  Default path for other systems: **~/ohpm-repo**
        
    -   **[server](../../../setting-the-configuration-file/document.md#en-us_topic_0000001745376470_server)**: The server of the earlier version has nine parameters. Copy their values to the numeric limit section module of the new version and replace the corresponding values.
        
        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/oM0kkKBgTP2L4pgSBtu4Sg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062138Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=8141BFC2B163E648343E3EF90E5E01EC421F013FBE3E472EF5A4F57AFE358E70)
        
        -   The **api\_timeout** parameter is introduced since version 1.1.0
        -   During version upgrade, the parameter information changes. For details, see the **_<Decompression directory>_/conf/config.yaml** file.
        
        \# Earlier version 1.1.0
        server:
          max\_package\_size: 10
          max\_extract\_size: 50
          max\_extract\_file\_num: 10240
          user\_rate\_limit: 100
          fetch\_timeout: 60
          keep\_alive\_timeout: 60
          api\_timeout: 60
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
        
    -   **[db](../../../setting-the-configuration-file/document.md#en-us_topic_0000001745376470_db)**: If data is stored in a local disk, copy the value of **db.plugin\_config.path** in the earlier version to **db.config.path** in the new version. If data is stored in MySQL, copy the values configured in **db.plugin\_config** in the earlier version to **db.config** in the new version.
        
        _\# Earlier version 1.1.0: local storage_
        _db:_
          _plugin\_name: ohpm-repo-plugin-filedb_
          _plugin\_config:_
            _path: ./db_  
        _\# New version 2.X.X: local storage_
        _db:_
          _type: filedb_
          _config:_
            _path: ./db_     
        
        _\# Earlier version 1.1.0: MySQL storage_
        _db:_
          _plugin\_name: ohpm-repo-plugin-mysqlDB_
          _plugin\_config:_
            _host: "localhost"_
            _port: 3306_
            _username: "root"_
            _password: "password"_
            _database: "repo"_
        _\# New version 2.X.X: MySQL storage_
        _db:_
          _type: mysql_
          _config:_
            _host: "localhost"_
            _port: 3306_
            _username: "root"_
            _password: "password"_
            _database: "repo"_
        
    -   **[store](../../../setting-the-configuration-file/document.md#en-us_topic_0000001745376470_store)**: If the file is stored in a local disk, copy the values of **store.plugin\_config.path** and **store.plugin\_config.server** in the earlier version to **store.config.path** and **store.config.server** in the new version. If the file is stored in SFTP, copy the values configured in **store.plugin\_config** in the earlier version to **store.config** in the new version.
        
        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/-zTvu6YkQrWkXaCxHh0O4Q/caution_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062138Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=EC4CE42A1CC0ADACD9695CD6CFFEBC3D514073F4609D51F791CEA12A709F6BED)
        
        In ohpm-repo 2.0.0, the default value of **listen** has been changed to **0.0.0.0:8088**. If the value of **host** in **listen** is set to **0.0.0.0**, the **store.config.server** field cannot be omitted and **must be** set to a detailed address, for example, **http://localhost:8088**.
        
        _\# Earlier version 1.1.0: local storage_
        _store:_
          _plugin\_name: ohpm-repo-plugin-fs_
          _plugin\_config:_
            _path: ./storage_
            _#server: http://localhost:8088_
        _\# New version 2.X.X: local storage_
        _store:_
          _type: fs_
          _config:_
            _path: ./storage_
            _#server: http://localhost:8088_    
        
        _\# Earlier version 1.1.0: SFTP storage_
        _store:_
          _plugin\_name: ohpm-repo-plugin-sftp_
          _plugin\_config:_
            _location:_
              _-_
                _name: test\_one\_sftp_
                _host: "localhost"_
                _port: 22_
                _read\_username: "read"_
                _read\_password: "encrypted\_password"_
                _write\_username: "write"_
                _write\_password: "encrypted\_password"_
                _path: /source22_
              _-_
                _name: test\_two\_sftp_
                _host: "localhost"_
                _port: 24_
                _read\_username: "read"_
                _read\_password: "encrypted\_password"_
                _write\_username: "write"_
                _write\_password: "encrypted\_password"_
                _path: /source24_
            _#server: http://localhost:8088_
        
        _\# New version 2.X.X: SFTP storage_
        _store:_
          _type: sftp_
          _config:_
            _location:_
              _-_
                _name: test\_one\_sftp_
                _host: "localhost"_
                _port: 22_
                _read\_username: "read"_
                _read\_password: "password"_
                _write\_username: "write"_
                _write\_password: "password"_
                _path: /source22_
              _-_
                _name: test\_two\_sftp_
                _host: "localhost"_
                _port: 24_
                _read\_username: "read"_
                _read\_password: "password"_
                _write\_username: "write"_
                _write\_password: "password"_
                _path: /source24_
            _#server: http://localhost:8088_
        
    -   **[uplink](../../../setting-the-configuration-file/document.md#en-us_topic_0000001745376470_uplink)**: Copy the values of **uplink.store\_path** and **uplink.cache\_time** in the earlier version to **uplink\_store\_path** and **uplink\_cache\_time** in the new version.
        
        \# Earlier version 1.1.0
        uplink:
        store\_path: ./uplink
        cache\_time: 168
        
        # New version 2._X_._X_
        uplink\_store\_path: ./uplink
        uplink\_cache\_time: 168
        
    -   **[logs](../../../setting-the-configuration-file/document.md#en-us_topic_0000001745376470_logs)**: Copy the value of **logs\_path** in the earlier version to **logs\_path** in the new version.
    -   **[loglevel](../../../setting-the-configuration-file/document.md#en-us_topic_0000001745376470_loglevel)**: Copy the values of **loglevel.run**, **loglevel.operate**, and **loglevel.access** in the earlier version to **loglevel\_run**, **loglevel\_operate**, and **loglevel\_access** in the new version.
        
        \# Earlier version 1.1.0
        loglevel:
          run: info
          operate: info
          access: info
        
        # New version 2._X_._X_
        loglevel\_run: info
        loglevel\_operate: info
        loglevel\_access: info
        
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/Kez_apl_QVCrrHM0FK2-yw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062138Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=1AB87A4F81CC4E879DBE344B11AE0FF38B6BA682D550AA6AA225B1A6C61B9294)
    
    In the configuration file of the new version, parameters such as [deploy\_root](../../../setting-the-configuration-file/document.md#en-us_topic_0000001745376470_deploy_root) and [logs\_path](../../../setting-the-configuration-file/document.md#en-us_topic_0000001745376470_logs) are added. You can retain the default values of these parameters during the upgrade.
    
5.  (Optional) If the new version uses the new deployment directory **<_new\_deploy\_root_\>**, you must manually migrate data.
    
    -   Perform Steps 1 to 4 to decompress the package and copy and replace the configuration file information.
    -   Check whether the specified new deployment directory **<_new\_deploy\_root_\>** exists. If the directory does not exist, create it. The new deployment directory must exist and be empty.
    -   Copy all files in the [<deploy\_root>](#li194741894251) directory of the earlier version to the directory of the new version.
    -   Open the root directory where the ohpm-repo package of the new version is decompressed, go to the **conf** directory, and modify the value of **deploy\_root** in the **config.yaml** file to the new deployment directory **<_new\_deploy\_root_\>**.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/ohZEjhwkRTWbn8bCZLvYpw/caution_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062138Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=0C27414933D63CB269BDD51C4406D4EB23C61B5431284055DD91177060E8F0FF)
    
    When the new deployment directory is used, the meta file in the deployment directory of the earlier version must be migrated to the deployment directory of the new version. Otherwise, the data encrypted using the meta encryption component cannot be correctly decrypted.
    
6.  Go to the **bin** directory in the directory where the ohpm-repo tool package is decompressed after copying and replacing the configuration file information, and run the following command to start the service of the new version:
    
    -   Run the **install** command:
        
        _ohpm-repo install_
        
        Below is an output example:
        
        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/9jvT8sFpR7qxAxCGrEjSKA/en-us_image_0000002501068672.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062138Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=D5DEEACEAF0757737294F45716E112F793EA11487444365EB6AD070EFBA55E39 "Click to enlarge")
        
    -   After installation, reload environment variables as prompted. The reload methods vary with the operating system (Windows or Linux/macOS):
        -   Windows: Close the current window and open a new window.
            
        -   Linux or macOS: Run the _**source ~/.bashrc**_ or **_. ~/.bashrc_** command on the CLI.
            
    -   Run the **start** command:
        
        _ohpm-repo start_
        
        Below is an output example:
        
        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/3F_QMfvIQLa21f1QeS5e-Q/en-us_image_0000002532668725.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062138Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=178CEE528B2E43CC273F97D628A99C1AB70D5AD3F5B46522C599092F9D94320A "Click to enlarge")
        
7.  Perform quick upgrade for multi-instance deployment hosts.
    
    In multi-instance deployment, you can upgrade one host, and then copy the configuration file to other hosts for quick upgrade. The procedure is as follows:
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/aq8M762TQO2KlINlD_1EYQ/caution_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062138Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=CF0324B7D5B1FC7060D700D7C1454313921909B99317B12918712E8C19234935)
    
    This method requires that all configuration options except the root directory **deploy\_root** be the same on the hosts where multiple instances are deployed.
    
    -   Perform Steps 1 to 5 on the first host to upgrade the version, and then copy the **config.yaml** configuration file in the **conf** directory under the decompression directory of the new version.
    -   Add the copied configuration file of the new version to other hosts to be upgraded.
    -   Stop the services of the earlier version on the hosts to be upgraded.
        
        Stop the services of the earlier version.
        
        _ohpm-repo stop_
        
        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/-qHL55gWTUqFOu1_wxK8Gg/caution_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062138Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=4614A43C91ED125777F23E654D9BD239C0C691C7584AC8846CD4A6CDA5B3B02E)
        
        To use ohpm-repo in another directory, add the path to the **bin** folder in the directory where the ohpm-repo tool package of the target version is decompressed to the [system environment variable](../../../faqs/document.md#section24117279211) **path**.
        
    -   Download and decompress the ohpm-repo tool package of version 2._X_._X_.
        
        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/Chs6sNt8Ro2UEWFd_W72yw/en-us_image_0000002500908820.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062138Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=1C76C949931CD4B0B91A27CCD20DBF209E8ECE079E8302C3A4EBC61D7AFC228E)
        
    -   Go to the **bin** directory in the directory where the ohpm-repo tool package is decompressed and run the following command to check the version:
        
          ohpm-repo -v
        
        If the version number 2._X_._X_ is displayed, the installation is successful.
        
    -   Copy the configuration file of the new version and use it to replace the configuration file in the **conf** directory under the directory where the ohpm-repo tool package of 2._X_._X_ is decompressed.
    -   Retain the deployment directory of the old configuration file. Open the **.deploy\_root** file in the directory where the ohpm-repo tool package of version 1.1.0 is decompressed, and copy the path information in the file to the **deploy\_root** configuration option in the configuration file of the new version.
    -   Go to the **bin** directory in the directory where the ohpm-repo tool package is decompressed and run the following command to start ohpm-repo services of the new version:
        1.  Run the **install** command:
            
            _ohpm-repo install_
            
            Below is an output example:
            
            ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/nIMJZHIiR0yV_nflBDiYtA/en-us_image_0000002532748677.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062138Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=DF2F15A923B7C0B2551393633AA86B5A9BE36309BD52DF426B152B3843E16BE3 "Click to enlarge")
            
        2.  After installation, reload environment variables as prompted. The reload methods vary with the operating system (Windows or Linux/macOS):
            
            ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/ujinEG2BSJ2iv0Qv9Z-rNw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062138Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=FDB865457B1E84905A7B20C233FFF20C0081D5056CF45BA9BA3EE12DFD7A7C93)
            
            -   Windows: Close the current window and open a new window.
                
            -   Linux or macOS: Run the _**source ~/.bashrc**_ or _**. ~/.bashrc**_ command on the CLI.
                
            
        3.  Run the **start** command.
            
            _ohpm-repo start_
            
            Below is an output example:
            
            ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/k81JcheyRS2YKT4S4KinDA/en-us_image_0000002532748689.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062138Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=12D7AC2BAC8CB862349521DE9AAE270A23B3C699EFBE0760D1209379C384A3AE "Click to enlarge")
            
            ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/Gf_WKRncSW-8rIHLUyAGsw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062138Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=2A7C719BD21A9C6767AA9C986CE8043A54A76EABBCEEB822AA1F977511003D64)
            
            If you have accessed the ohpm-repo page before the upgrade, refresh the page after the upgrade.

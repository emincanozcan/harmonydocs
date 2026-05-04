# Version Upgrade for ohpm-repo 2._X_._X_ or 5._X_._X_

This section describes the procedure for upgrading ohpm-repo 2._X_._X_ or 5._X_._X_ to a later version.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/ZvA-ye6BT4q9e0zWRFK8Og/notice_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062138Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=82EFBB625CC866534C23E3C2EFF226D99F41D84E6012671691B508CD00238310)

1\. Before the upgrade, back up the historical data in the ohpm-repo tool to prevent data loss caused by misoperations during upgrade. The following data needs to be backed up: data in the ohpm-repo deployment root directory [<deploy\_root>](../version-upgrade-from-1-1-0-to-2-x-x-or-5-x-x/document.md#li10435216234), metadata in **db**, and third-party package data in **store**. For details, see [Data Backup](../../data-backup/document.md).

2\. If you want to change the storage mode of the metadata in **db** and third-party packages in **store**, see [Data Migration](../../data-migration/document.md) after the upgrade.

1.  Stop the ohpm-repo service of the earlier version. If the ohpm-repo service of the earlier version is still running, stop it before the upgrade.
    
    ohpm-repo stop
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/q0rQbhGaSmqQwZDTuCRChA/caution_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062138Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=2B7C38BAB275207ABD177C835E721C4B29F8BB341FA617E835DEDA3F2904F419)
    
    -   If multiple instances are deployed, stop the ohpm-repo service on all hosts before the upgrade.
    -   To use ohpm-repo in another directory, add the path to the **bin** folder in the directory where the ohpm-repo tool package of the target version is decompressed to the [system environment variable](../../../faqs/document.md#section24117279211) **path**.
    
2.  Download the ohpm-repo tool package of the new version and decompress it to an empty folder.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/1XV9flFrSN2MrRY3zqW-rw/en-us_image_0000002501068766.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062138Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=1DD3FE42FEAC6E8FFA23D7F59092B889131C0964DEC49B396C672A833789EDB8)
    
3.  After installation, go to the **bin** directory in the directory where the ohpm-repo tool package is decompressed and run the following command:
    
    ohpm-repo -v
    
    If the new version number is displayed, the decompression is successful.
    
4.  Copy the configuration file of the earlier version to the new version if both versions are 2._X_._X_ or 5._X_._X_.
    
    -   Find the configuration file of ohpm-repo of the earlier version. If no configuration file is specified in the earlier version, use the default configuration file: **_decompression root directory of ohpm-repo of the earlier version_/conf/config.yaml**.
    -   Copy the configuration file of the earlier version to the **conf** folder in the ohpm-repo decompression directory of the new version to overwrite the default configuration file of the new version.
    
5.  (Optional) If the new version uses the new deployment directory **<_new\_deploy\_root_\>**, you must manually migrate data.
    
    -   Perform Steps 1 to 4 to decompress the ohpm-repo package and copy and replace the configuration information.
    -   Check whether the specified new deployment directory **<_new\_deploy\_root_\>** exists. If the directory does not exist, create it. The new deployment directory must exist and be empty.
    -   Copy all files in the **<deploy\_root>** directory of the earlier version to the directory of the new version.
    -   Open the root directory where the ohpm-repo package of the new version is decompressed, go to the **conf** directory, and modify the value of **deploy\_root** in the **config.yaml** file to the new deployment directory **<_new\_deploy\_root_\>**.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/S8c9OsYZRHyoo2AI_4Nvcw/caution_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062138Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=0A69D22EBAAE246F91EB46EA3D99AD852D8594627F9E81B54B7DCB75DC41F3FB)
    
    When the new deployment directory is used, the meta file in the deployment directory of the earlier version must be migrated to the deployment directory of the new version. Otherwise, the data encrypted using the meta encryption component cannot be correctly decrypted.
    

6.  Go to the **bin** directory in the directory where the ohpm-repo tool package is decompressed after copying and replacing the configuration file information, and run the following command to start the service of the new version:
    
    -   Run the **install** command:
        
        _ohpm-repo install_
        
        Below is an output example:
        
        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/9bCLaTZiTgeiK0jlJHNEwA/en-us_image_0000002500908922.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062138Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=E1A966F17313336929082B98300A12C58165F43A225A3EF6138411BD3357E3D5 "Click to enlarge")
        
    -   After installation, reload environment variables as prompted. The reload methods vary with the operating system (Windows or Linux/macOS):
        -   Windows: Close the current window and open a new window.
            
        -   Linux/macOS:
            
            -   For versions earlier than 5.0.1, run the **_source ~/.bashrc_** or **_.~/.bashrc_** command on the CLI.
                
            -   For 5.0.1 and later versions:
                
                Run the reload command on the CLI. If the shell is Bash, run the _**source ~/.bashrc**_ or _**. ~/.bashrc**_ command. If the shell is Zsh, run the _**source ~/.zshrc**_ or _**.~/.zshrc**_ command.
                
    -   Run the **start** command:
        
        _ohpm-repo start_
        
        Below is an output example:
        
        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/m9YVSedcQmueE3Ld8zrVYQ/en-us_image_0000002532748791.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062138Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=E6F7732E031CD312A9AA28FEA4053754EBD0FE802DAD0FF9348E3EE8E4E714BA "Click to enlarge")
        
        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/wcB3WaCkQiOwpWjL1LaMVQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062138Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=EC821A749516C399A37D4C9869CF29FF2DDAD218C34C33846D485E86FA14E7D7)
        
        If you have accessed the ohpm-repo page before the upgrade, refresh the page after the upgrade.
        
    
7.  Quick upgrade for multi-instance deployment hosts: In multi-instance deployment, perform Steps 1 to 6 to quickly upgrade other hosts.

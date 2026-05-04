# How do I package multiple HAPs from different projects into a single App Pack?

1.  Build each HAP module from the respective projects using the **Build Hap** menu in DevEco Studio. Obtain the unsigned HAP and **pack.info** file from the **outputs** folder.
2.  Merge the **pack.info** files of all modules to create an application-level **pack.info** file with content in the following format:
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7/v3/GY29we4_S-a5CL2StyrROg/en-us_image_0000002344840905.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062537Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=EFF54AAB6122AFE535CC1CE0AA0DA0DC7DE4CBC96EA206278EF312821A99E851)
    
    In **summary.app**, include the unique configuration for the entire package. In **summary.modules** and **packages**, enter the first values from the corresponding module-level **pack.info** files.
    
3.  Go to the **lib** folder of the SDK toolchain and run the following command for packing: java -jar app\_packing\_tool.jar --mode app --force true --pack-info-path \[path\_to\_pack.inf\] --hap-path \[comma\_separated\_list\_of\_hap\_files\] --out-path \[output\_path\_with\_.app\_extension\]
4.  Go to the **lib** folder of the SDK toolchain and run the following command to sign the App Pack: java -jar hap-sign-tool.jar sign-app -mode localSign --keystoreFile \[p12\_signature\_file\] --keystorePwd \[keystore\_password\] --keyAlias \[key\_alias\] --keyPwd \[key\_password\] --signAlg \[signing\_algorithm\] --profileFile \[p7b\_signature\_file\] --appCertFile \[CER\_signature\_file\] --inFile \[path\_to\_unsigned\_App\_package\] --outFile \[path\_to\_signed\_app\_pack\]

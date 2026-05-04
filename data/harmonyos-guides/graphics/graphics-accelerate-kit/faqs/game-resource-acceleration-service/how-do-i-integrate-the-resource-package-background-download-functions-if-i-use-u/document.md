# How Do I Integrate the Resource Package Background Download Functions If I Use Unity Addressables in My Game?

The Addressables resource loading mechanism determines whether resource packages have been downloaded based on Addressables cache files. If a resource package has not been downloaded, the resource package background download functions can be used to download the resource package to the cache directory of Addressables. The integration procedure is as follows:

-   In [onDownloadContentRequest](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-extensionability#section1643305731014) for game resource package download:
    1.  Download the Addressables resource index hash file from the remote server and compare it with the local Addressables hash file.
    2.  If the hash values are different, it indicates the presence of resources for hot update. Prepare for the resource update by downloading the Addressables resource index file **catalog.json** from the remote server.
    3.  Parse the key fields in the remote **catalog.json** file and local **catalog.json** file based on the catalog parsing rules (as implemented in **ContentCatalogData.cs** within the Addressables source code), compare these fields, and then obtain the list of resource packages to be downloaded.
    4.  Convert the list of resource packages to be downloaded into the [AssetDownloadConfig](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-assetdownloadmanager#en-us_topic_0000002214513333_en-us_topic_0000002137922672_section14401125712) object and return it to the system.
    5.  Save the **catalog.json**, **catalog.hash**, and **GroupData.json** files to the Addressables target directory. The following directory is for your reference:
        
        /data/app/el2/<USERID>/base/<PACKAGENAME>/haps/entry/files/com.unity.addressables
        
-   In [onBackgroundDownloadSucceeded](https://developer.huawei.com/consumer/en/doc/harmonyos-references/graphics-accelerate-extensionability#section7400025191119) for game resource package download:
    
    Move downloaded resource files to the Addressables cache directory. The cache directory is as follows:
    
    // Cache directory: {Cache root directory}/{Resource name}/{Resource hash value}
    /data/app/el2/<USERID>/base/<PACKAGENAME>/haps/entry/files/TuanjieCache/Shared/feda8eb785f66e8cbfd86bda86dd111e/d73e91fc7611459d41ea88e823492c08

# Export of Metadata from the Central Repository of the OpenHarmony Third-Party Library to ohpm-repo

You can run the **export\_pkginfo** and **batch\_download** commands to export all packages from the central repository of the OpenHarmony third-party library in batch, and run the **batch\_publish** command to upload the exported library to the deployed ohpm-repo instance in batch.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/2DGmKD7vRdeHL3v-Zj9nVQ/caution_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062138Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=92F7F94FC69ED3A518D643F57B4F8DDCF63ABD235D79069AC54FE98DAEDE2D44)

Ensure that you have run the **ohpm-repo install** and **ohpm-repo start** commands before running the following commands.

#### Obtaining the List of All Released Packages

Run the [export\_pkginfo](../../related-commands/data-migration-commands/ohpm-repo-export-pkginfo/document.md) command to export the list of packages released in the OpenHarmony Third-Party Library Repository.

ohpm-repo export\_pkginfo --public-registry <_Registry address of the central repository of OpenHarmony third-party libraries_\> --http-proxy <_Optional proxy address_\>

Command output:

PS C:\\Users\\xxxxx\\Desktop> ohpm-repo export\_pkginfo  --public-registry https://ohpm.openharmony.cn/ohpm/
...
\[xxxx-xx-xxTxx:51:46.664\] \[INFO\] DEFAULT - Export 912 packages names success: save to "C:\\Users\\xxxxx\\Desktop\\pkgInfo\_1712069506662.json".

// The pkgInfo\_1712069506662.json file contains the list of packages of the public repository.
{
  "packageNameArray": \[
    "@ohos/lottie-turbo@1.0.0",
    "@ohos/lottie-turbo@1.0.0-rc.0",
    "@ohos/lottie-turbo@1.0.0-rc.1",
    ...
  \]
}

#### Downloading Third-Party Packages in Batch

Run the [batch\_download](../../related-commands/data-migration-commands/ohpm-repo-batch-download/document.md) command to download all packages recorded in the **pkgInfo\_xxx.json** file generated in the previous step.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/DSajpvgfROW8VtkJ94OL8w/notice_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062138Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=42A286A25A9D8C8262E048C6340F9D9A422D337C4B7CA60FAC8F9E9C8E8B572D)

If you only need to download some packages from the central repository, you can manually modify the **pkgInfo\_xxx.json** file to specify the packages to be downloaded.

ohpm-repo batch\_download <_pkgInfo\_xxx.json address_\> --public-registry <_Registry address of the central repository of OpenHarmony third-party libraries_\> --http-proxy <_Proxy address_\> --not-use-proxy <_No proxy is used_\>

Command output:

PS C:\\Users\\xxxxx\\Desktop> ohpm-repo batch\_download C:\\Users\\xxxxx\\Desktop\\pkgInfo\_1712069506662.json --public-registry https://ohpm.openharmony.cn/ohpm/
...
\[2024-04-02T23:16:59.217\] \[INFO\] default - A total of 912 package(s) successfully obtain download url.
\[2024-04-02T23:16:59.217\] \[INFO\] default - A total of 912 package(s) are successfully downloaded.
\[2024-04-02T23:16:59.217\] \[INFO\] default - A total of 912 package(s) are converted successfully.
\[2024-04-02T23:16:59.217\] \[INFO\] default - Packing the .zip file. . .
\[2024-04-02T23:16:59.475\] \[INFO\] default - save the .zip file to : "C:\\Users\\xxxxx\\Desktop\\batch\_download\_1712071006796.zip".

#### Batch Upload

Run the **batch\_publish** command to upload all packages in the **batch\_download\__xxx_.zip** package generated in the previous step to ohpm-repo in batch.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/Cm5srQ6dRmGCFxRCmdk2jg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062138Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=4F8902E72917EC79E2D3A7DC00C76D0EB295EE36330B677C5B984D7BD5DC569C)

1.  The **batch\_download\__xxx_.zip** file contains the **pkgInfo.json** file, which records the file name, package name, organization, uploader, and tag of each package. The **pkgInfo.json** file is used to specify a user in the ohpm-repo database as the actual uploader of a package during batch upload and upload the tag of the package at the same time.
2.  If a package in the OpenHarmony Third-Party Library Repository belongs to an organization (for example, A), and the ohpm-repo database has a designated uploader, but organization A does not exist in the ohpm-repo instance, the actual uploader of the package is regarded as empty after the **batch\_download** command is executed and the system prompts the user to create organization A. During batch upload, a message is displayed, indicating that organization A does not exist in the ohpm-repo instance. The user needs to manually create organization A. To automatically add the organization, use the optional parameter **\--force** in the **batch\_publish** command to select an administrator as the owner of organization A and upload the package after organization A is automatically created.
3.  Since ohpm-repo 5.3.0, multiple repositories can be configured for batch upload. The **batch\_publish** command will, by default, publish packages downloaded via **batch\_download** to a repository named **ohpm** within ohpm-repo. If the **ohpm** repository does not exist, an error is reported. In this case, use the **\--target-repo** option of **batch\_publish** to specify a target repository.

ohpm-repo batch\_publish <batch\_download\_xxx.zip file address > --force

Command output:

PS C:\\Users\\xxxxx\\Desktop> ohpm-repo batch\_publish C:\\Users\\xxxxx\\Desktop\\batch\_download\_1712071006796.zip --force
...
\[xxxx-xx-xxTxx:50:29.100\] \[INFO\] default - all 912 package(s) are successfully published
\[xxxx-xx-xxTxx:50:29.101\] \[WARN\] default - You are using "filedb" to store data. If you have already started a repository service, please run \`ohpm-repo restart\` to restart the service.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/E8-6PLRTSSyDZQfLH-JMZw/caution_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062138Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=D02676FFB2F32A344FAE49A29EB400C91485967969134486993F627821791BF9)

If the data storage type of the ohpm-repo instance is **filedb**, run the **ohpm-repo restart** command to restart the ohpm-repo service so that data in the cache of the ohpm-repo instance can be refreshed. This operation will affect users who are using the ohpm-repo service. Notify them in advance.

# ohpm-repo export\_pkginfo

Exports the list of packages released in ohpm-repo or in the central repository of OpenHarmony third-party libraries.

#### Command Format

ohpm-repo export\_pkginfo \[option\]

#### Description

Exports all released package names or the package names that match the entered regular expression to the **pkgInfo\_xxx.json** file in the current directory.

#### Options

## \--public-registry

-   Default value: none
-   Type: URL

Append **\--public-registry <_string_\>** to the **export\_pkginfo** command to specify the registry address of the OpenHarmony Third-Party Library Repository to obtain the list of released packages.

## \--http-proxy

-   Default value: none
-   Type: string

Append **\--http-proxy <_string_\>** to the **export\_pkginfo** command to set a proxy for the configured **\--public-registry** address when a request is initiated.

## \--filter

-   Default value: none

-   Type: string

Configure **\--filter _<string>_** after the **export\_pkginfo** command to export the list of packages that match the specified regular expression based on the full package names.

The naming rule of a third-party package is as follows: **@<**_Organization name_**\>/<**_Package name_**\>@<**_Version number_**\>**.

## \--repos

-   Default value: none

-   Type: string

Since ohpm-repo 5.3.0, multiple repositories can be configured. Append **\--repos <_string_\>** to the **export\_pkginfo** command to export the package list of the specified repositories in ohpm-repo. Multiple repositories are separated by commas (,), for example, **export\_pkginfo --repos one,two**, which exports a list of packages that meet the requirements in repositories **one** and **two**. If this parameter is not set, the list of packages that meet the requirements in all repositories is exported by default.

#### Example

Run the following command to export the list of released packages from ohpm-repo:

ohpm-repo export\_pkginfo

The following is an output example:

PS D:\\> ohpm-repo export\_pkginfo
...
\[2025-08-09T17:56:15.319\] \[INFO\] default - export matched packages success: save to "D:\\pkgInfo\_1754733375315.json".

// The pkgInfo\_1754733375315.json file records the package list of all repositories in ohpm-repo.
{
  "ohpm": \[
    "@ohos/test@1.0.0",
    "@ohos/test-two@1.0.0"
  \],
  "one": \[
    "@ohos/test-three@1.0.0",
    "@ohos/test-four@1.0.0"
  \],
  "two": \[
    "@ohos/test-five@1.0.0",
    "@ohos/test-six@1.0.0"
  \]
}

Run the following command to export the list of released packages from the central repository of OpenHarmony third-party libraries:

ohpm-repo export\_pkginfo --public-registry <_Registry address of the central repository of OpenHarmony third-party libraries_\> --http-proxy <_Proxy address_\>

The following is an output example:

PS D:\\> ohpm-repo export\_pkginfo  --public-registry https://ohpm.openharmony.cn/ohpm/
...
\[2024-04-02T22:51:46.664\] \[INFO\] DEFAULT - Export 912 packages names success: save to "D:\\pkgInfo\_1754734313921.json".

// The pkgInfo\_1754734313921.json file records the package list of the public repository.
{
  "packageNameArray": \[
    "@ohos/lottie-turbo@1.0.0",
    "@ohos/lottie-turbo@1.0.0-rc.0",
    "@ohos/lottie-turbo@1.0.0-rc.1",
    ...
  \]
}

Run the following command to export the list of all released packages whose name is **pack1** and version is **1.1** (the version number can be **1.1.1**, **1.1.2**, **1.1.3**, or the like) from the local storage of ohpm-repo:

ohpm-repo export\_pkginfo --filter "^pack1@1\\.1(\\.\[0-9\]+)\*$"

Run the following command to export the list of released packages of all versions named **lottie** that belong to group **ohos** from the public repository configured by **public-registry** in ohpm-repo:

ohpm-repo export\_pkginfo --public-registry https://ohpm.openharmony.cn/ohpm/ --filter "^@ohos/lottie.\*" 

Run the following command to export the list of all packages in the repository named **one** from the local storage of ohpm-repo:

ohpm-repo export\_pkginfo --repos one

The following is an output example:

PS D:\\> ohpm-repo export\_pkginfo --repos one
...
\[2025-08-09T18:28:17.602\] \[INFO\] default - export all packages success: save to "D:\\pkgInfo\_1754735297601.json".

// The pkgInfo\_1754735297601.json file records the package list of repository one in ohpm-repo.
{
  "one": \[
    "@ohos/test-three@1.0.0",
    "@ohos/test-four@1.0.0"
  \]
}

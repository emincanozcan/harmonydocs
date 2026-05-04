# ohpm-repo encrypt\_password

Encrypts the entered password.

#### Command Format

ohpm-repo encrypt\_password \[options\]

#### Description

Encrypts the data read from the standard input using the specified encryption component and outputs the ciphertext in the standard output.

#### Options

## crypto\_path

-   Type: string
-   Mandatory parameter

You must append the **\--crypto\_path <string>** parameter to the **encrypt\_password** command to specify the path of the encryption component. If the specified path contains a valid encryption component, it is used to encrypt the entered password. If the path points to an empty directory, a new encryption component is generated in that directory and then used for encryption.

#### Example

Run the following command:

ohpm-repo encrypt\_password --crypto\_path D:\\encryptPath

Below is an output example:

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/3OwhZZOCQ4GXv_wKENWqnQ/en-us_image_0000002532668689.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062137Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=603087314CD030AFD4D5A728B28724B63EBF4B26B93D0DF1E7F2CA9F5EF56809)

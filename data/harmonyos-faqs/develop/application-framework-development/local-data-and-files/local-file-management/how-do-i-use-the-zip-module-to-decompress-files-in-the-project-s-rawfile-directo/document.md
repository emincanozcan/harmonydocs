# How do I use the zip module to decompress files in the project's rawfile directory to the sandbox directory of an application?

1.  Use **getRawFileContent()** to obtain the file content in **rawfile** in a byte array.
2.  Obtain the application sandbox directory through the **context** object.
3.  Use **file.write** to write the byte array of the **rawfile** file to the sandbox directory.
4.  Use the **zlib.decompressfile** API to decompress the files in the sandbox directory.

Note: Since the rawfile directory is protected by the system, using **fileio.copyFile** directly may result in permission errors. Use the byte stream method described in this section.

**Reference**

[getRawFileContent](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-resource-manager#getrawfilecontent9), [Obtaining the Application Sandbox Directory](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-file-fs#guidelines), [fs.write](https://developer.huawei.com/consumer/en/doc/harmonyos-references-V14/js-apis-file-fs-V14#fswrite), [zlib.decompressFile](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-zlib#zlibdecompressfile9)

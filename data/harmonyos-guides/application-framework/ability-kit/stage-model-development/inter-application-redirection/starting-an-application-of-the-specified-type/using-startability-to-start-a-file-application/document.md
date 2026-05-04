# Using startAbility to Start a File Application

#### When to Use

You can call [startAbility](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-inner-application-uiabilitycontext#startability) to search for an installed application that meets the requirements to open a specific file.

For example, when a browser downloads a PDF file, this API can be called to select a file application to open the PDF file. You must set the file URI (specified by [uri](#key-api-parameters)) and type (specified by [type](#key-api-parameters)) and other fields in the request so that the system can identify the file to open. Then the system directly starts an application to open the file or displays a dialog box for users to select an application to open the file.

**Figure 1** Example of opening a file

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/RaiI30q2QcKb3MvUffGXHQ/en-us_image_0000002568764089.jpeg?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061916Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=4C988C3903C8C2CD5B9661F143E319A3A20507821675B5944BF194C6628A6D74)

#### Key API Parameters

You can call [startAbility](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-inner-application-uiabilitycontext#startability) to start an installed vertical application to open a file.

**Table 1** Description of [want](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-want) in startAbility

| Parameter | Type | Mandatory | Description |
| :-- | :-- | :-- | :-- |
| uri | string | Yes | 
URI of the file to open. This parameter is used together with **type**.

The URI format is file://bundleName/path.

\- **file**: indicates a file URI.

\- **bundleName**: specifies the owner of the file.

\- **path**: specifies the application sandbox path of the file.

 |
| type | string | No | 

Type of the file to open. [UTD](../../../../../arkdata/unified-data-definition/utds-arkts/document.md) is recommended, for example, **'general.plain-text'** and **'general.image'**. The [MIME type](https://www.iana.org/assignments/media-types/media-types.xhtml?utm_source=ld246.com) is also supported, for example, **'text/xml'** and **'image/\*'**.

**NOTE**

1\. The **type** field is optional. If it is not passed, the system attempts to match the file type based on the URI suffix. If it is passed, ensure that it is the same as the file type specified in the URI. Otherwise, no proper application can be matched. For details about the mappings between file name extensions and file types, see [Prebuilt UTDs](../../../../../arkdata/unified-data-definition/prebuilt-utds/document.md).

2\. **\*/\*** is not supported.

 |
| parameters | Record<string, Object> | No | Custom parameters that are defined by the system and assigned values by developers as required. For details, see Table 2. |
| flags | number | No | Processing mode. For details, see Table 3. |
| action | string | Yes | Operation to execute. For file opening scenarios, use the fixed value **'ohos.want.action.viewData'**, which indicates a view operation. |

**Table 2** Description of [parameters](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-wantconstant#params)

| Parameter | Type | Description |
| :-- | :-- | :-- |
| ability.params.stream | string | File URIs to be authorized to the target application. This parameter is used when the file to open depends on other files. For example, opening a local HTML file depends on other local resource files. The value must be an array of file URIs of the string type. For details about how to obtain the file URI, see the **uri** parameter in Table 1. |
| ohos.ability.params.showDefaultPicker | boolean | 
Whether to forcibly display the dialog box for selecting the file opening mode. The default value is **false**.

\- **false**: The display of the dialog box is determined by the system policy or default application settings.

\- **true**: Such a dialog box is always displayed.

 |
| showCaller | boolean | 

Whether the caller itself is displayed in the application selection dialog for opening files when it is successfully matched as the target application. The default value is **false**.

\- **false**: no

\- **true**: yes

 |

**Table 3** Description of [flags](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-wantconstant#flags)

| Parameter | Value | Description |
| :-- | :-- | :-- |
| FLAG\_AUTH\_READ\_URI\_PERMISSION | 0x00000001 | Grants the permission to read the URI. |
| FLAG\_AUTH\_WRITE\_URI\_PERMISSION | 0x00000002 | Grants the permission to write data to the URI. |

#### How to Develop

## Procedure for the Caller Application

1.  Import the required modules.
    
    // xxx.ets
    import { fileUri } from '@kit.CoreFileKit';
    import { UIAbility, Want, common, wantConstant } from '@kit.AbilityKit';
    import { BusinessError } from '@kit.BasicServicesKit';
    import { window } from '@kit.ArkUI';
    
2.  Obtain the [application file paths](../../../stage-model-application-components/context-stage-model/document.md#obtaining-application-file-paths).
    
    // xxx.ets
    // Assume that the bundle name is com.example.demo.
    export default class EntryAbility extends UIAbility {
        onWindowStageCreate(windowStage: window.WindowStage) {
            // Obtain the application sandbox path of the file.
            let filePath = this.context.filesDir + '/test1.txt';
            // Convert the application sandbox path into a URI.
            let uri = fileUri.getUriFromPath(filePath);
            // The obtained URI is file://com.example.demo/data/storage/el2/base/files/test.txt.
        }
        // ...
    }
    
3.  Construct request data.
    
    // xxx.ets
    export default class EntryAbility extends UIAbility {
        onWindowStageCreate(windowStage: window.WindowStage) {
            // Obtain the application sandbox path of the file.
            let filePath = this.context.filesDir + '/test.txt';
            // Convert the application sandbox path into a URI.
            let uri = fileUri.getUriFromPath(filePath);
            // Construct the request data.
            let want: Want = {
            action: 'ohos.want.action.viewData', // Action of viewing data. The value is fixed at this value in the file opening scenario.
            uri: uri,
            type: 'general.plain-text', // Type of the file to open.
            // Grant the read and write permissions on the file to the target application.
            flags: wantConstant.Flags.FLAG\_AUTH\_WRITE\_URI\_PERMISSION | wantConstant.Flags.FLAG\_AUTH\_READ\_URI\_PERMISSION
            };
        }
        // ...
    }
    
4.  Call the API to start the target application.
    
    // xxx.ets
    export default class EntryAbility extends UIAbility {
        onWindowStageCreate(windowStage: window.WindowStage) {
            // Obtain the application sandbox path of the file.
            let filePath = this.context.filesDir + '/test.txt';
            // Convert the application sandbox path into a URI.
            let uri = fileUri.getUriFromPath(filePath);
            // Construct the request data.
            let want: Want = {
            action: 'ohos.want.action.viewData', // Action of viewing data. The value is fixed at this value in the file opening scenario.
            uri: uri,
            type: 'general.plain-text', // Type of the file to open.
            // Grant the read and write permissions on the file to the target application.
            flags: wantConstant.Flags.FLAG\_AUTH\_WRITE\_URI\_PERMISSION | wantConstant.Flags.FLAG\_AUTH\_READ\_URI\_PERMISSION
            };
            // Call startAbility.
            this.context.startAbility(want)
            .then(() => {
                console.info('Succeed to invoke startAbility.');
            })
            .catch((err: BusinessError) => {
                console.error(\`Failed to invoke startAbility, code: ${err.code}, message: ${err.message}\`);
            });
        }
        // ...
    }
    

## Procedure for the Target Application

1.  Declare the capability to open files.
    
    Applications that are able to open files must declare the file opening capability in the [module.json5](../../../../../../getting-started/development-fundamentals/application-configuration-files-in-stage-model/module-json5-configuration-file/document.md) file. The **uris** field indicates the type of the URIs, and the **scheme** field is fixed at **file**. The **type** field indicates the type of file that can be opened. For details, see [UTDs](../../../../../arkdata/unified-data-definition/utds-arkts/document.md) (recommended) or [MIME type](https://www.iana.org/assignments/media-types/media-types.xhtml?utm_source=ld246.com). In the following example, the file type is .txt.
    
    {
    "module": {
        // ...
        "abilities": \[
        {
            // ...
            "skills": \[
            {
                "actions": \[
                "ohos.want.action.viewData" // Mandatory. Declare the data processing capability.
                \],
                "uris": \[
                {
                    // Declare the capability of opening local files whose URIs start with file://.
                    "scheme": "file", // Mandatory. Declare that the scheme type is file.
                    "type": "general.plain-text", // Mandatory. Specify the type of file that can be opened.
                    "linkFeature": "FileOpen" // Mandatory and case sensitive. Specify that the URI is used to open files.
                }
                // ...
                \]
                // ...
            }
            \]
        }
        \]
    }
    }
    
2.  Process the file.
    
    After the target application is started and obtains the URI of the file to open from the [want](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-app-ability-want) information, it opens the file and obtains the corresponding file object for reading and writing.
    
    // xxx.ets
    import { fileIo } from '@kit.CoreFileKit';
    import { Want, AbilityConstant, UIAbility } from '@kit.AbilityKit';
    import { BusinessError } from '@kit.BasicServicesKit';
    
    export default class EntryAbility extends UIAbility {
        onCreate(want: Want, launchParam: AbilityConstant.LaunchParam) {
            // Obtain the uri field from the want information.
            let uri = want.uri;
            if (uri == null || uri == undefined) {
                console.info('uri is invalid');
                return;
            }
            try {
                // Perform operations on the URI of the file as required. For example, open the URI to obtain the file object in read/write mode.
                let file = fileIo.openSync(uri, fileIo.OpenMode.READ\_WRITE);
                console.info('Succeed to open file.');
            } catch (err) {
                let error: BusinessError = err as BusinessError;
                console.error(\`Failed to open file openSync, code: ${error.code}, message: ${error.message}\`);
            }
        }
    }

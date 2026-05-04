# Configuration

Since version 5.1.3, ohpm-repo supports custom metadata validation rules, allowing you to create customized validation rules for specific fields in **oh-package.json5** via plugins.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/YYfUdyLEQRa0w1AQiPpSpw/caution_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062139Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=44C8DCAED1A42C5B850F697A28A8FB2F96FCB14E394FC5EE21B567C5FA7E7144)

The custom metadata validation rule plugin enhances the existing metadata validation rules rather than replacing them. For details about the original validation rules, see [oh-package.json5](../../../../../../../command-line-tools/using-ohpm/oh-package-json5/document.md).

#### Preparations

1.  Download and decompress the ohpm-repo tool installation package (version 5.1.3 or higher).
2.  Create the three mandatory template files [checkField.ts](../template-files/document.md#section14072085013), [CustomExtensionValidationConfig.json](../template-files/document.md#section1076523392), and [tsconfig.json](../template-files/document.md#section1613602518915) as instructed in [Template Files](../template-files/document.md).
3.  Move the [tsconfig.json](../template-files/document.md#section1613602518915) file to the root directory of the decompressed ohpm-repo package. You are advised to move the [checkField.ts](../template-files/document.md#section14072085013) and [CustomExtensionValidationConfig.json](../template-files/document.md#section1076523392) files to the **plugins/fieldCheckPlugin** folder in the root directory of the decompressed ohpm-repo package.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/DHkuxUndT6abIY2R-CATMQ/en-us_image_0000002500908766.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062139Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=DBFB9D858621B1C69FFC1622F92539A27FEE6694D6BF019194AA1FC50A6E518F)
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/lsfsrFCGTg-6UFBJoh8Qkw/en-us_image_0000002532668663.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062139Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=485E9401FEA3A1FFBBCF7464304B061C58E7BE9F4672EC8E5369CFDE689CC9FB "Click to enlarge")
    

#### Developing the Custom Validation Rule Function File checkField.ts

Open the [checkField.ts](../template-files/document.md#section14072085013) template file (the default file name is **checkField**, but it can be customized) and create a validation function with the same name as the file (for example, only one function named **checkField** allowed in the **checkField.ts** file) to implement the **ValidationExtensionRule** API for custom validation rules. If multiple validation rules need to be defined, you must create a dedicated validation function file for each rule.

// The ValidationExtensionRule API is defined as follows.
export interface ValidationExtensionRule {
 (fieldData: FieldDataType, userInfo: UserBasicInfo): void; 
}

1.  Input parameters: two fixed input parameters are included.
    -   **fieldData**: value of the field in the **oh-package.json5** file. The value can be a Boolean, string, string array, object, or object array.
    -   **userInfo**: information about the user who published the third-party package, including:
        -   **userInfo.userName**: user name of the account for publishing the third-party package. The value is a string.
        -   **userInfo.userRole**: user role of the account for publishing the third-party package. The value is a string. The value **1** indicates an administrator account, and **0** indicates a regular user (default value is **0** when [custom authentication plugins](../../authentication-plug-in-customization/document.md) are used).
2.  Return value: Returns **void** if the validation succeeds; throws an error with a reason if the validation fails.

The validation function must reference the **UserBasicInfo** and **FieldDataType** types, as well as the **ValidationExtensionRule** API. To handle errors, basic functions such as logging and exception handling must be used, with accurate function reference paths. For details about how to use the relevant utility classes and methods, see the [checkField.ts](../template-files/document.md#section14072085013) template file. The storage paths are as follows:

-   **FieldDataType** and **ValidationExtensionRule**: **FieldDataType** indicates the field information type, and **ValidationExtensionRule** indicates the API of the rule function. The address is **<_Root directory where the ohpm-repo package is decompressed_\>/libs/service/validator/validationExtensionRule/ValidationExtensionRule.js**.
-   **UserBasicInfo**: user information type. The address is **<_Root directory where the ohpm-repo package is decompressed_\>/libs/service/validator/validationExtensionRule/type.js**.
-   **CustomValidateError**: error throwing class. The address is **<_Root directory where the ohpm-repo package is decompressed_\>/libs/service/validator/CustomValidateError.js**.
-   **OhpmLazyLogger**: log printing class. The address is **/libs/packages/log** in the root directory where the ohpm-repo package is decompressed.

#### Configuring Custom Validation Rules in CustomExtensionValidationConfig.json

After developing the custom validation rule functions, configure the required validation rules for fields in **oh-package.json5** that need enhanced validation in the template file [CustomExtensionValidationConfig.json](../template-files/document.md#section1076523392) (The file name cannot be customized).

\[
  {
    "attrName": "<Name of the field to be validated 1>",
    "configs": \[
      {
        "ruleType": "Rule type. If this parameter is not set, the default value CustomFunction is used.",
        "description": "<Rule description>",
        "ruleContent": "<Rule content>"
      },
      {
        "ruleType": "Rule type. If this parameter is not set, the default value CustomFunction is used.",
        "description": "<Rule description>",
        "ruleContent": "<Rule content>"
      }
    \]
  },
  {
    "attrName": "<Name of the field to be validated 2>",
    "configs": \[
      {
        "ruleType": "Rule type. If this parameter is not set, the default value CustomFunction is used.",
        "description": "<Rule description>",
        "ruleContent": "<Rule content>"
      },
      {
        "ruleType": "Rule type. If this parameter is not set, the default value CustomFunction is used.",
        "description": "<Rule description>",
        "ruleContent": "<Rule content>"
      }
    \]
  }
\]

-   **attrName**: name of the field to be validated, which supports all fields in the module-level **oh-package.json5** file and custom fields (for example, custom field A added to the third-party package's **oh-package.json5** can be validated).
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/ddqgZ9TxQ8aTjVbEFUIorQ/caution_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062139Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=12CD4A66FD8F3B78B451761C45DF6F895D85572D17A5E9307600044AFA973B87)
    
    The **author** field in **oh-package.json5** is split into three independent fields for validation: **author.name**, **author.email**, and **author.url**. The value of **attrName** must be unique. Otherwise, an error is reported.
    
-   **configs**: rule configuration for the field to be verified. One **attrName** corresponds to one **configs**. **configs** can contain multiple **config** entries with each corresponding to an independent rule. **config** involves three parameters:
    -   **ruleType**: rule type of the field. The value is a string and can be one of the following: **"CustomFunction"** (default; used when this parameter is not set), **"NotNull"**, **"LengthLimit"**, **"ListItemLengthLimit"**, **"MapEntry"**, or **"RegExp"**. If **CustomFunction** is used, you must compile a custom validation rule function file. The other five rule types take effect immediately upon configuration, as their functionalities are already implemented by the system.
        -   **CustomFunction**: custom function rule.
        -   **NotNull**: non-empty rule.
        -   **LengthLimit**: string length limit.
        -   **ListItemLengthLimit**: length limit for a single string in the character string array.
        -   **MapEntry**: object data validation rule. You can verify keys and values according to different rules.
        -   **RegExp**: rule that defines the regular expression pattern for string validation.
    -   **description**: (string) functional description of the rule. The content of this field is not validated.
    -   **ruleContent**: rule content. The format must match the **ruleType** configuration.

#### Six Field Validation Rules in CustomExtensionValidationConfig.json

ohpm-repo provides six field validation capabilities based on different **ruleType** values.

1.  Custom validation function: **CustomFunction**
    
    -   Rule configuration:
        
        \[
          {
            "attrName": "<Name of the field to be validated in oh-package.json5>",
            "configs": \[
              {
                "ruleType": "CustomFunction",
               "description": "Custom rule validation",
                "ruleContent": "<Name of the custom rule function>"
              }
            \]
          }
        \]
        
        -   If **ruleType** is not set, the default value **CustomFunction** is used.
        -   **ruleContent** indicates the name of the custom rule function (for example, for the **checkField.ts** file, the value of this parameter is **checkField**). The value must be a string.
    
2.  Non-empty validation: **NotNull**
    -   Rule configuration:
        
        \[
          {
            "attrName": "<Name of the field to be validated in oh-package.json5>",
            "configs": \[
              {
                "ruleType": "NotNull",
               "description": "non-empty validation",
                "ruleContent": ""
              }
            \]
          }
        \]
        
        -   When the **NotNull** rule is configured for the field, ohpm-repo will validate whether the field is empty or has a length of 0. **ruleContent** must be an empty string.

3.  Length validation: **LengthLimit**
    
    -   Rule configuration:
        
        \[
          {
            "attrName": "<Name of the field to be validated in oh-package.json5>",
            "configs": \[
              {
                "ruleType": "LengthLimit",
                "description": "String length validation",
                "ruleContent": {
                  "minLength": <Minimum length>,
                  "maxLength": <Maximum length>
                }
              }
            \]
          }
        \]
        
    
    -   The field value must be a string. Taking the **name** field as an example, its length can be constrained by specifying a range \[**minLength**, **maxLength**\], where both values are integers. Either **minLength** or **maxLength** can be configured independently. Both values must be non-negative, and **maxLength** must be greater than or equal to **minLength**.

4.  Array length validation: **ListItemLengthLimit**
    
    -   Rule configuration:
        
        \[
          {
            "attrName": "<Name of the field to be validated in oh-package.json5>",
            "configs": \[
              {
                "ruleType": "ListItemLengthLimit",
                "description": "Length validation for individual strings in an array",
                "ruleContent": {
                  "maxLength": <Maximum length>,
                  "minLength": <Minimum length>
                }
              }
            \]
          }
        \]
        
    
    -   The field value must be a string array. Taking the **keywords** field as an example, constrain the length of individual strings in an array by specifying a range \[**minLength**, **maxLength**\], where both values are integers. Either **minLength** or **maxLength** can be configured independently. Both values must be non-negative, and **maxLength** must be greater than or equal to **minLength**.

5.  Map object type validation: **MapEntry**
    
    -   Rule configuration:
        
        \[
          {
            "attrName": "<Name of the field to be validated in oh-package.json5>",
            "configs": \[
              {
                "ruleType": "MapEntry",
                "description": "Character validation for individual key-value pairs in a Map",
                "ruleContent": {
                  "keyRuleConfig": {
                    "ruleType": <key validation rule type>,
                    "ruleContent": <key validation rule content>
                  },
                  "valueRuleConfig": {
                    "ruleType": <value validation rule type>,
                    "ruleContent": <value validation rule content>
                  }
                }
              }
            \]
          }
        \]
        
    
    -   The field must be of the object type, for example, the **dependencies** field. Each key-value pair in the object will be validated separately, and both **key** and **value** rules must be configured.
        -   **keyRuleConfig**: contains two parameters that define validation rules for keys, **ruleType** and **ruleContent**, with the same specifications as [ruleType](#li278918315598) and [ruleContent](#li157891933595) in [configs](#li1678919385917).
        -   **valueRuleConfig**: contains two parameters that define validation rules for values, **ruleType** and **ruleContent**, with the same specifications as [ruleType](#li278918315598) and [ruleContent](#li157891933595) in [configs](#li1678919385917).

6.  Regular expression validation: **RegExp**
    
    -   Rule configuration:
        
        \[
          {
            "attrName": "<Name of the field to be validated in oh-package.json5>",
            "configs": \[
              {
                "ruleType": "RegExp",
                "description": "Regular expression validation for strings",
                "ruleContent": <Regular expression>
              }
            \]
          }
        \]
        
    
    -   The field must be of the string type, for example, the **name** field. To restrict the field content via regular expression matching, **ruleContent** must be a valid regular expression.

#### Enabling Custom Rule Configuration

To ensure that ohpm-repo can correctly load custom validation rules, you need to modify the **config.yaml** configuration file to enable custom metadata rule validation. This involves modifying the **field\_check\_plugin** configuration.

field\_check\_plugin:
  config\_file\_path:  plugins/fieldCheckPlugin/CustomExtensionValidationConfig.json
  check\_func\_dir: plugins/fieldCheckPlugin                                       

Parameter description:

-   **config\_file\_path**: path of the field validation configuration file. The value can be an absolute path or a relative path. The baseline of the relative path is the root directory where ohpm-repo is decompressed. You are advised to save the file to the **plugins/fieldCheckPlugin** directory of the software package. The default value is **plugins/fieldCheckPlugin/CustomExtensionValidationConfig.json**.
-   **check\_func\_dir**: directory where the field validation function file is stored. The value can be an absolute path or a relative path. The base path of the relative path is the root directory where ohpm-repo is decompressed. You are advised to set the directory to the **plugins/fieldCheckPlugin** folder. The default value is **plugins/fieldCheckPlugin**.

#### Using Custom Rule Validation

1.  Install the necessary npm package.
    
    Use the CLI tool to install the **typescript** and **@types/node** packages in the root directory where ohpm-repo is decompressed.
    
    $ npm i typescript
    $ npm i @types/node
    
2.  Compile the custom rule function file.
    
    For example, if **checkField.ts** (function name can be customized) is located in the **plugins/fieldCheckPlugin** folder in the root directory where ohpm-repo is installed, execute the following compilation command in the root directory where ohpm-repo is installed after writing the rule function:
    
    $ tsc 
    
    After the command is executed successfully, the compiled **checkField.js** file is generated in the **plugins/outDir** folder in the root directory where ohpm-repo is decompressed.
    
    If **checkField.ts** is not stored in **plugins/fieldCheckPlugin**, modify the **include** and **outDir** parameters in the [tsconfig.json](../template-files/document.md#section1613602518915) file. The **include** parameter specifies the storage directory of the plugin code to be compiled, and the **outDir** parameter specifies the storage location of the compiled file. After the modification, run the **tsc** command in the root directory where ohpm-repo is decompressed using the CLI.
    
    // Default configuration in the tsconfig.json file
    // By default, the custom rule function file is stored in ./plugins/fieldCheckPlugin, and the compiled file is stored in ./plugins/outDir.
     "include": "plugins/fieldCheckPlugin/\*"          // Location of the plugin file
     "outDir": "./plugins/outDir"                     // Location of the compiled file
    
3.  Specify the location for storing the compiled file.
    
    The compiled **checkField.js** must be in the same-level directory as **checkField.ts**; otherwise, compilation errors will occur. By default, **checkField.js** is output to the **./plugins/outDir** directory. Copy **checkField.js** to the same-level directory as **checkField.ts** (**./plugins/fieldCheckPlugin**). You can delete **checkField.ts** after ohpm-repo is successfully started.
    
4.  Start the ohpm-repo service.
    
    After completing the above steps, deploy and start the service by running the [install](../../../related-commands/ohpm-repo-install/document.md) and [start](../../../related-commands/ohpm-repo-start/document.md) commands.
    
5.  Validate third-party packages with custom rules during publishing.
    
    Publish third-party packages via the ohpm CLI tool or the ohpm-repo management page. During the publishing process, package metadata will be validated against custom rules. If validation fails, modify the **oh-package.json** file according to the error message and republish.

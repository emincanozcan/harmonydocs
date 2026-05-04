# Using AVImageGenerator to Extract Video Images at a Specified Time (ArkTS)

You can use the [AVImageGenerator](../../../about-this-kit/document.md#avimagegenerator) to obtain the thumbnail of a video at the specified time from the raw media asset.

The full process of obtaining the video thumbnail includes creating an AVImageGenerator instance, setting resources, obtaining the thumbnail, and releasing the instance.

#### How to Develop

Read [AVImageGenerator](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-media-avimagegenerator) for the API reference.

1.  Use [createAVImageGenerator()](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-media-f#mediacreateavimagegenerator12-1) to create an instance.
    
    import { media } from '@kit.MediaKit';
    let avImageGenerator: media.AVImageGenerator = await media.createAVImageGenerator();
    
2.  Set resources. Specifically, set the **fdSrc** property (indicating the file descriptor).
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/rhxnZbgmSXC76BW6o_XBkg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062043Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=F533B2A165A81264741F6A1F34F114D93A3FE4F0194C2770E7C7D968C2AEB80D)
    
    You need to check the resource validity and set **fdSrc** based on the actual situation.
    
    -   You can use **ResourceManager.getRawFd** to obtain the FD of a file packed in the HAP file. For details, see [ResourceManager API Reference](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-apis-resource-manager#getrawfd9).
        
    -   You can also access the resource through the application sandbox path (ensure that the resource is available). For details, see [Obtaining Application File Paths](../../../../../application-framework/ability-kit/stage-model-development/stage-model-application-components/context-stage-model/document.md#obtaining-application-file-paths). For details about the application sandbox and how to push files to the application sandbox directory, see [File Management](../../../../../application-framework/core-file-kit/application-files/application-sandbox/document.md).
        
    -   If different AVImageGenerator or [AVMetadataExtractor](https://developer.huawei.com/consumer/en/doc/harmonyos-references/arkts-apis-media-avmetadataextractor) instances need to operate the same resource, the file descriptor needs to be opened for multiple times. Therefore, do not share a file descriptor.
        
    
    import { common } from '@kit.AbilityKit';
    // Obtain the context of the ability to which the current component belongs and obtain the application file path through the context.
    let context = this.getUIContext().getHostContext() as common.UIAbilityContext;
    // Set fdSrc. H264\_AAC.mp4 is a preset resource in the rawfile directory. Replace it with the actual one.
    avImageGenerator.fdSrc = await context.resourceManager.getRawFd('H264\_AAC.mp4');
    
3.  Obtain the thumbnail at the specified time. Specifically, call **fetchFrameByTime()** to obtain a PixelMap object, which can be used for image display.
    
    import { image } from '@kit.ImageKit';
    
    // Declare a pixelMap object, which is used for image display.
    @State pixelMap: image.PixelMap | undefined = undefined;
    
    // Initialize input parameters.
    let timeUs = 0; // Timestamp in the video where the thumbnail should be captured.
    let queryOption = media.AVImageQueryOptions.AV\_IMAGE\_QUERY\_NEXT\_SYNC; // AV\_IMAGE\_QUERY\_NEXT\_SYNC means that the key frame at or after the specified timestamp is selected.
    // Parameters for the output thumbnail format.
    let param: media.PixelMapParams = {
      width : 300, // Width of the output thumbnail.
      height : 300 // Height of the output thumbnail.
    };
    
    // Obtain the thumbnail (promise mode).
    this.pixelMap = await avImageGenerator.fetchFrameByTime(timeUs, queryOption, param);
    
4.  Call **release()** to release the AVImageGenerator instance.
    
    // Release the instance (promise mode).
    avImageGenerator.release();
    

#### Running the Sample Project

Refer to the sample project to obtain the video thumbnail at a specified time.

1.  Create a project, download the [sample project](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/AVImageGenerator/AVImageGeneratorArkTS), and copy its resources to the corresponding directories.
    
    AVImageGeneratorArkTS
    entry/src/main/ets/
    └── pages
        └── Index.ets (Thumbnail retrieval UI)
    entry/src/main/resources/
    ├── base
    │   ├── element
    │   │   ├── color.json
    │   │   ├── float.json
    │   │   └── string.json
    │   └── media
    │
    └── rawfile
        └── H264\_AAC.mp4 (Video resource)
    
2.  Compile and run the project.

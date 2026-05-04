# Progress Indicator (Progress)

The **Progress** component is used to provide an indicator that shows the progress of an operation. For details, see [Progress](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-progress).

#### Creating a Progress Indicator

You can create a progress indicator by calling the following API:

Progress(options: {value: number, total?: number, type?: ProgressType})

In this API, **value** indicates the initial progress, **total** indicates the total progress, and **type** indicates the style of the progress indicator.

Progress({ value: 24, total: 100, type: ProgressType.Linear }) // Create a linear progress indicator whose total progress is 100 and initial progress is 24.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/LSDkd470R9W3aQYE_DRcEQ/en-us_image_0000002537924656.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061935Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=F7E9D2B13B2F6A8349B45F052F1ABEDAB618487B75C0B5895D98170339502F4B)

#### Setting the Progress Indicator Style

Progress indicators come in five styles. When creating a progress indicator, you can specify its style by setting the **ProgressType** parameter to any of the following: **ProgressType.Linear** (linear style), **ProgressType.Ring** (indeterminate ring style), **ProgressType.ScaleRing** (determinate ring style), **ProgressType.Eclipse** (eclipse style), and **ProgressType.Capsule** (capsule style).

-   Linear style (default style)
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/f4umGvHzR5GiKfdBgjXBsg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061935Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=A2B80D7D7E9A220BDA51659B57720CF3CF88AD693BDC1FD39460AA47E3F2EE3E)
    
    Since API version 9, the progress indicator adaptively switches to the vertical layout if its height is greater than the width and remains the horizontal layout if the height is equal to the width.
    
    Progress({ value: 20, total: 100, type: ProgressType.Linear }).width(200).height(50)
    Progress({ value: 20, total: 100, type: ProgressType.Linear }).width(50).height(200)
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/1X4wnmOYRZu0Y588yvewOg/en-us_image_0000002568684433.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061935Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=4273F5C7EAE809255E130C1909D48A1732DF35D0F7A15B0297878DA9AA1D0C63)
    
-   Indeterminate ring style
    
    // The progress indicator in the indeterminate ring style on the left: Retain its default settings for the foreground color (blue gradient) and stroke width (2.0 vp).
    Progress({ value: 40, total: 150, type: ProgressType.Ring }).width(100).height(100)
    // The right progress indicator in the indeterminate ring style on the right.
    Progress({ value: 40, total: 150, type: ProgressType.Ring }).width(100).height(100)
      .color(Color.Grey)    // Set the foreground color to gray.
      .style({ strokeWidth: 15})    // Set the stroke width to 15.0 vp.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/KRo5QUcNTBiiIuKrOUWITg/en-us_image_0000002568764443.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061935Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=7AAAB072893DC2780F7A25B0B440EABA72A8712EE16C46B24F1D99DA619CAB4F)
    
-   Determinate ring style
    
    Progress({ value: 20, total: 150, type: ProgressType.ScaleRing }).width(100).height(100)
      .backgroundColor(Color.Black)
      .style({ scaleCount: 20, scaleWidth: 5 })    // Set the total number of scales to 20 and the scale width to 5 vp.
    Progress({ value: 20, total: 150, type: ProgressType.ScaleRing }).width(100).height(100)
      .backgroundColor(Color.Black)
      .style({ strokeWidth: 15, scaleCount: 20, scaleWidth: 5 })    // Set the stroke width to 15, the total number of scales to 20, and the scale width to 5 vp.
    Progress({ value: 20, total: 150, type: ProgressType.ScaleRing }).width(100).height(100)
      .backgroundColor(Color.Black)
      .style({ strokeWidth: 15, scaleCount: 20, scaleWidth: 3 })    // Set the stroke width to 15, the total number of scales to 20, and the scale width to 3 vp.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/iP2aZQbaSxym7SOZh26FtQ/en-us_image_0000002537764718.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061935Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=19F8173F8B6B3C1589A943B034A9864E2FC8837A790E74EBBFCA246810BF3EC1)
    
-   Eclipse style
    
    // The progress indicator in the eclipse style on the left: Retain its default settings for the foreground color (blue).
    Progress({ value: 10, total: 150, type: ProgressType.Eclipse }).width(100).height(100)
    // The progress indicator in the eclipse style on the right: Set its foreground color to gray.
    Progress({ value: 20, total: 150, type: ProgressType.Eclipse }).color(Color.Grey).width(100).height(100)
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/wqv5XXbXSm25AN0_iMadVA/en-us_image_0000002537924658.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061935Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=B916657ADC69F3C55E39654A24AB49F051CE8AE6ADFED684D6EA6A215B7D9D4E)
    
-   Capsule style
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/Y0D3KPsKTHaf5qSsxkqHOw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061935Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=A769412D50B912BF44DBBF2475A45C51C167DACD6CBF137F9903882AF2C3C500)
    
    -   At both ends, the progress indicator in the capsule style works in a same manner as that in the eclipse style.
        
    -   In the middle part of the capsule, the progress indicator works in a same manner as the linear style.
        
    -   If the height is greater than the width, the progress indicator adaptively switches to the vertical layout.
        
    
    Progress({ value: 10, total: 150, type: ProgressType.Capsule }).width(100).height(50)
    Progress({ value: 20, total: 150, type: ProgressType.Capsule }).width(50).height(100).color(Color.Grey)
    Progress({ value: 50, total: 150, type: ProgressType.Capsule }).width(50).height(100).color(Color.Blue).backgroundColor(Color.Black)
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/fLifKlpRTQCU2IrbI3w7AA/en-us_image_0000002568684435.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061935Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=2EABDB7F521A381E1157D447407E52F69A826FAD5F565B10E80739142B7B36C5)
    

#### Example Scenario

In this example, the progress of the **Progress** component is updated by clicking the button. After the button is clicked, the value of **progressValue** is incremented and passed by the **value** attribute to the **Progress** component, which is then updated accordingly.

@Entry
@Component
struct ProgressCase1 {
  @State progressValue: number = 0;    // Set the initial progress of the progress indicator to 0.
  build() {
    Column() {
      Column() {
        Progress({value:0, total:100, type:ProgressType.Capsule}).width(200).height(50).value(this.progressValue)
        Row().width('100%').height(5)
        // Replace $r('app.string.progress\_add') with the actual resource file. In this example, the value of the resource file is "Progress + 5."
        Button($r('app.string.progress\_add'))
          .onClick(()=>{
            this.progressValue += 5;
            if (this.progressValue > 100){
              this.progressValue = 0;
            }
          })
      }
    }.width('100%').height('100%')
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/04/v3/kbxK1FzLRtacq6aBqXlQDA/en-us_image_0000002568764445.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061935Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=B60D013D7DD820C980D85E8BDB94A450AEF126174F1B568D2BEC260DC207E9CB)

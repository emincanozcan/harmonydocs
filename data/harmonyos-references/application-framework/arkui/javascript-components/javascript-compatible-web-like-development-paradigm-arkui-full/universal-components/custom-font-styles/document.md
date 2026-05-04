# Custom Font Styles

The custom font can be loaded from the font file in a project. The font file must be in .ttf or .otf format.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/woJenGXmTNm85gmzqCDMHQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062253Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=5F7E13DB1E205876FB425CDD4ABC87C02FA0A6EFB9CF071FCE308EBEB1380A8D)

This component is supported since API version 4. Updates will be marked with a superscript to indicate their earliest API version.

#### Defining @font-face

// xxx.js
@font-face {
  font-family: font;
  src: url('/common/font.ttf');
}

**font-family**

Customize a font.

**src**

Supported sources of custom fonts:

-   Font file in the project: Specify the absolute path of the font file in the project through **url**. For details, see [File Access Rules](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/js-framework-file#file-access-rules).
    
-   You can set only one **src** attribute.
    

#### Using font-face

You can set **font-face** in **style** and specify the name of the **font-face** using **font-family**.

**Example**

Page layout:

<!-- xxx.hml -->
<div>    
  <text class="demo-text">Test the custom font.</text>  
</div>

Page style:

/\*xxx.css\*/
@font-face {
  font-family: font;
  src: url("/common/font.ttf");
}
.demo-text {
  font-family: font;
}

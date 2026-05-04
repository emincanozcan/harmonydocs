# Changing the Page-Turning Mode, Font Size, and Line Height

You can implement real-time change of the page-turning mode, font size, and line height for the reading content on your app through the **flipMode**, **fontSize**, and **lineHeight** attributes of [ReaderSetting](https://developer.huawei.com/consumer/en/doc/harmonyos-references/reader-read-core#section13615732174218), respectively.

#### API Description

This function involves one API. See the following table for detailed API information.

| 
API

 | 

Description

 |
| :-- | :-- |
| 

[setPageConfig](https://developer.huawei.com/consumer/en/doc/harmonyos-references/reader-read-core#section6297758718)(pageConfig: ReaderSetting): void

 | 

Sets or modifies page typesetting attributes.

 |

#### Preparations

Before changing the page-turning mode, font size, and line height, ensure that you have [built a reader](../../building-a-reader/document.md).

#### Development Procedure

1.  Change the page-turning mode.
    
    this.readerSetting.flipMode = '1'; // **0** indicates simulated page turning and **1** indicates swipe page turning.
    
2.  Change the font size.
    
    this.readerSetting.fontSize = 20;
    
3.  Change the line height.
    
    this.readerSetting.lineHeight = 2;
    
4.  Call the **setPageConfig** API of **ReaderComponentController** to re-render the UI.
    
    this.readerComponentController.setPageConfig(this.readerSetting);

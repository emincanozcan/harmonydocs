# Pseudo-Localization Testing for UI Mirroring

#### Application Scenario

The pseudo-localization testing for UI mirroring aims to check whether the text reading direction is correct. In some languages, the text is not read from left to right. For example, in Arabic, text is read from right to left.

#### Test Process

1.  Switch to the target locale for pseudo-localization testing, for example, **ar-XB**.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/-rOsmDDeTmefBWWgDE508w/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061956Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=350C42B2670CD70CAF94E73854A13E3C92A17F450FEADE0AB1E91586B176D087)
    
    The **setSystemLanguage** API is a system API and needs to be called by the system applications. Once the target locale is successfully set, non-system applications can then perform pseudo-localization testing.
    
    import { i18n } from '@kit.LocalizationKit';
    
    i18n.System.setSystemLanguage('ar-XB');
    
2.  Traverse the applications to be tested.
    

#### **Test Item**

1.  Check whether the UI layout, text direction, and control logic comply with the reading habit of the target locale. For details, see [UI Mirroring](../../../application-internationalization/ui-design-for-internationalization/document.md#ui-mirroring).
    
2.  Check whether related functions are normal.

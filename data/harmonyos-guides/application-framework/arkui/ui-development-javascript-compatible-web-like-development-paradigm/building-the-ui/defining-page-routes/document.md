# Defining Page Routes

An application generally consists of more than one page. For example, a music application may come with a music list page and a playback page. You need to link these pages through the page router to implement redirection as required.

The page router finds the target page based on the page URI. The following describes how to implement redirection between two pages:

1.  In the **Project** window, open **src** > **main** > **MainAbility**, right-click the **pages** folder, and choose \*\*NewJS Page \*\*from the shortcut menu to create a details page.
    
2.  Call **router.push()** to navigate users to the **detail** page.
    
3.  Call **router.back()** to navigate users to the **index** page.
    

#### Building the Page Layout

The **index** and **detail** pages each contains a **<text>** component that specifies the current page, and a **<button>** component that implements the switching between two pages. Example code in **.hml** files is as follows:

<!-- index.hml -->
<div class="container">
  <text class="title">This is the index page.</text>
  <button type="capsule" value="Go to the second page" class="button" onclick="launch"></button>
</div>

<!-- detail.hml -->
<div class="container">
  <text class="title">This is the detail page.</text>
  <button type="capsule" value="Go back" class="button" onclick="launch"></button>
</div>

#### Setting Page Styles

Set styles for the **index** and **detail** pages. Center the **<text>** and **<button>** components and space the two components with 50 pixels. The CSS code for the two pages is as follows:

/\* index.css \*/
/\* detail.css \*/
.container {
  width: 100%;
  height: 100%;
  flex-direction: column;
  justify-content: center;
  align-items: center;
}

.title {
  font-size: 50px;
  margin-bottom: 50px;
}

#### Implementing Redirection

To make the **launch** method of the **<button>** component take effect, the redirection logic needs to be implemented in the **.js** file of the page. Call **router.push()** to add the page URI to the route stack, that is, to jump to the page specified by the URI. You need to import the **router** module before calling the **router** method. The sample code is as follows:

// index.js
import router from '@ohos.router';
export default {
  launch() {
    router.push ({
      url: 'pages/detail/detail',
    });
  },
}

// detail.js
import router from '@ohos.router';
export default {
  launch() {
    this.getUIContext().getRouter().back();
  },
}

The figure below shows the effect.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/g9VT76P0QCOSyRnGAe_0IA/en-us_image_0000002568684621.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061942Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=4AA5A011A2225B412ABD1FDC545B3023B5EF5C07B272720DBDA3A5F8705E8FAD)

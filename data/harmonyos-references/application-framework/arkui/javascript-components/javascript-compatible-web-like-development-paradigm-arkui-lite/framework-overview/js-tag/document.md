# "js" Tag

The "js" tag contains the instance name and page route information.

| Tag | Type | Default Value | Mandatory | Description |
| :-- | :-- | :-- | :-- | :-- |
| name | string | default | Yes | Name of the JavaScript instance. |
| pages | Array | \- | Yes | Route information. For details, see ["pages"](#pages). |

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/sNkCHnXDS5KsJLnCPo_KYw/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062258Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=0ABE876EB98F1F247191DD8EAF8BB7D23DE2577DFA8BA0CF09BC2D2D505E372E)

The "name" and "pages" tags are configured in the "js" tag of the **config.json** file.

#### pages

The **"pages"** defines the route information of each page. Each page consists of the page path and page name. The following is an example:

{
  // ...
  "pages": \[
    "pages/index/index",
    "pages/detail/detail"
  \]
  // ...
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/uBJMlei5TzqoA_5d_oxxCQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062258Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=66E275EE646F85B451DF7FE146B602A5135D3D9B466B5A2B6D7F2EACCC687B4B)

-   The application home page is fixed to **pages/index/index**.
    
-   The page name should not be a component name, for example, **text.hml** or **button.hml**.
    

#### Example

{
  "app": {
    "bundleName": "com.example.player",
    "version": {
        "code": 1,
        "name": "1.0"
    },
    "vendor": "example"
  },
  "module": {
    // ...
    "js": \[
      {
        "name": "default",
        "pages": \[
          "pages/index/index",
          "pages/detail/detail"
        \]
      }
    \],
    "abilities": \[
      {
        // ...
      }
    \]
  }
}

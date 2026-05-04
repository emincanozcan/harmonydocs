# list-item-group

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/-CGf4OylT_KwfNMZlNCtvQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062254Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=A8FCB528A192C4EC7FD55AEF04242061D5DA2F699CEF085840D2BCF6BDE97940)

This component is supported since API version 4. Updates will be marked with a superscript to indicate their earliest API version.

**<list-item-group>** is a child component of [<list>](../list/document.md) and is used to group items in a list. By default, the width of **<list-item-group>** is equal to that of **<list>**.

-   To use this component, you must set the **columns** attribute of the parent component **<list>** to **1**. Otherwise, this component is not displayed.
    
-   You can customize the width of each **<list-item-group>**. However, if you retain the default value **stretch** of **align-items** for the parent component **<list>**, the width of **<list-item-group>** is equal to that of **<list>**. To make the customized **<list-item-group>** width take effect, set **align-items** to other values rather than **stretch**.
    

#### Required Permissions

None

#### Child Components

Only the [<list-item>](../list-item/document.md) child component is supported.

#### Attributes

In addition to the [universal attributes](../../universal-components/universal-attributes/document.md), the following attributes are supported.

| Name | Type | Default Value | Mandatory | Description |
| :-- | :-- | :-- | :-- | :-- |
| type | string | default | No | Type of the list-item-group. A list supports multiple list-item-group types. The same type of list-item-groups must have the same view layout after being rendered. If the type is fixed, replace the **if** attribute with the **show** attribute to ensure that the view layout remains unchanged. |

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/Zow-EbvzRumtV_pChfCdKA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062254Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=28D23FC9286FA501B2AED08DC5F80072EFC2DC448EFAEDF632F059C42BDD8185)

The universal attribute **id** is used to identify a group. The input parameters of related functions and event information in the list also use **id** to uniquely identify a group.

#### Styles

In addition to the [universal styles](../../universal-components/universal-styles/document.md), the following styles are supported.

| Name | Type | Default Value | Mandatory | Description |
| :-- | :-- | :-- | :-- | :-- |
| flex-direction | string | row | No | 
Main axis direction of the flex container, which defines how items are placed in the container. Available values are as follows:

\- **column**: Items are placed vertically from top to bottom.

\- **row**: Items are placed horizontally from left to right.

 |
| justify-content | string | flex-start | No | 

How items are aligned along the main axis of the flex container. Available values are as follows:

\- **flex-start**: Items are packed toward the start edge of the container along the main axis.

\- **flex-end**: Items are packed toward the end edge of the container along the main axis.

\- **center**: Items are packed toward the center of the container along the main axis.

\- **space-between**: Items are positioned with space between the rows.

\- **space-around**: Items are positioned with space before, between, and after the rows.

\- **space-evenly**5+: Items are distributed within the container along the main axis, with even space between each two.

 |

#### Events

In addition to the [universal events](../../universal-components/universal-events/document.md), the following events are supported.

| Name | Parameter | Description |
| :-- | :-- | :-- |
| groupclick | { groupid: string } | 
Triggered when a group is clicked.

**groupid**: ID of the group that is clicked.

 |
| groupcollapse | { groupid: string } | 

Triggered when a group is collapsed.

**groupid**: ID of the group collapsed.

If the parameter is not carried or **groupid** is left empty, all groups are collapsed.

 |
| groupexpand | { groupid: string } | 

Triggered when a group is expanded.

**groupid**: ID of the group expanded.

If the parameter is not carried or **groupid** is left empty, all groups are expanded.

 |

#### Methods

The [universal methods](../../universal-components/universal-methods/document.md) are supported.

#### Example

<!-- xxx.hml -->
<div class="doc-page">
  <list style="width: 100%;" id="mylist">
    <list-item class="top-list-item" clickeffect="false">
      <div class="item-div">
        <div class="item-child">
          <button type="capsule" value="Collapse first" onclick="collapseOne"></button>
          <button type="capsule" value="Expand first" onclick="expandOne"></button>
        </div>
        <div class="item-child">
          <button type="capsule" value="Collapse all" onclick="collapseAll"></button>
          <button type="capsule" value="Expand all" onclick="expandAll"></button>
        </div>
      </div>
    </list-item>
    <list-item-group for="listgroup in list" id="{{listgroup.value}}" ongroupcollapse="collapse" ongroupexpand="expand">
      <list-item type="item" style="background-color:#FFF0F5;height:95px;">
        <div class="item-group-child">
          <text>One---{{listgroup.value}}</text>
        </div>
      </list-item>
      <list-item type="item" style="background-color: #87CEFA;height:145px;" primary="true">
        <div class="item-group-child">
          <text>Primary---{{listgroup.value}}</text>
        </div>
      </list-item>
    </list-item-group>
  </list>
</div>

/\* xxx.css \*/
.doc-page {
  flex-direction: column;
}
.top-list-item {
  width:100%;
  background-color:#D4F2E7;
}
.item-div {
  flex-direction:column;
  align-items:center;
  justify-content:space-around;
  height:240px;
}
.item-child {
  width:100%;
  height:60px;
  justify-content:space-around;
  align-items:center;
}
.item-group-child {
  justify-content: center;
  align-items: center;
  width:100%;
}

// xxx.js
import promptAction from '@ohos.promptAction';
export default {
    data: {
        direction: 'column',
        list: \[\],
        listAdd: \[\]
    },
    onInit() {
        this.list = \[\]
        this.listAdd = \[\]
        for (var i = 1; i <= 3; i++) {
            var dataItem = {
                value: 'GROUP' + i,
            };
            this.list.push(dataItem);
        }
    },
    collapseOne(e) {
        this.$element('mylist').collapseGroup({
            groupid: 'GROUP1'
        })
    },
    expandOne(e) {
        this.$element('mylist').expandGroup({
            groupid: 'GROUP1'
        })
    },
    collapseAll(e) {
        this.$element('mylist').collapseGroup({
            groupid: ''
        })
    },
    expandAll(e) {
        this.$element('mylist').expandGroup({
            groupid: ''
        })
    },
    collapse(e) {
        promptAction.showToast({
            message: 'Close ' + e.groupid
        })
    },
    expand(e) {
        promptAction.showToast({
            message: 'Open ' + e.groupid
        })
    }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/-o_MSg2nSmutqOw07Kgztg/en-us_image_0000002568765771.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062254Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=A8BEABA1C8C5A37A29B597D40D1AD36F41DACAABA0BDC5CC4DB996263C376A59)

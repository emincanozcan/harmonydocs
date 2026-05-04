# list Development

The **<list>** component provides a list container that presents a series of list items arranged in a column with the same width. Lists can be used for presenting the same type of data in a multiple and coherent row style. For details, see [list](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-components-container-list).

#### Creating a <list> Component

Create a **<list>** component in the .hml file under **pages/index**.

<!-- xxx.hml -->
<div class="container"> 
 <list>    
   <list-item class="listItem"></list-item>
   <list-item class="listItem"></list-item>
   <list-item class="listItem"></list-item>
   <list-item class="listItem"></list-item>
 </list>
</div>

/\* xxx.css \*/
.container {
  width:100%;
  height:100%;
  flex-direction: column;
  align-items: center;
  background-color: #F1F3F5;
}
.listItem{
  height: 20%;
  background-color:#d2e0e0;
  margin-top: 20px;
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/jLtA3XLFRaSyNP-6fEtyrA/en-us_image_0000002568764631.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061942Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=61AAC2ADE157D49FE16213E63D22E6CC7DA2B7A4B9280BACB7E778E6997C24DC)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/2flTNXE5S1OA3_w6VUs0ig/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061942Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=B60AFF7388CF9244D8EA5F58D78071647FCD714B73372D9A583690775637E5A4)

-   **<list-item-group>** is a child component of the **<list>** component and is used to group items in a list. It can have a **<list-item>** nested inside, but not **<list>**.
    
-   **<list-item>** is a child component of the **<list>** component and is used to display items in a list.
    

#### Adding a Scrollbar

To display a scrollbar on the right side of the screen, set **scrollbar** to **on**. The side scrollbar can be used to scroll a long list or the screen up or down.

<!-- xxx.hml -->
<div class="container">
  <list class="listCss" scrollbar="on" >
    <list-item class="listItem"></list-item>
    <list-item class="listItem"></list-item>
    <list-item class="listItem"></list-item>
    <list-item class="listItem"></list-item>
    <list-item class="listItem"></list-item>
    <list-item class="listItem"></list-item>
 </list>
</div> 

/\* xxx.css \*/
.container {
  flex-direction: column;
  background-color: #F1F3F5;
}
.listItem{
  height: 20%;
  background-color:#d2e0e0;
  margin-top: 20px;
}
.listCss{
  height: 100%;
  scrollbar-color: #8e8b8b;
  scrollbar-width: 50px;
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/RWgWlWoSR4ulI327EtapnQ/en-us_image_0000002537764906.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061942Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=33BE8FE6022B9D09F7F204848F8CC04CA0A7C1DBB0CA52482B7BD4108109FB69)

#### Adding a Side Index Bar

Set a custom **indexer** component to add an index bar at the right boundary of a list. By default, an alphabetical indexer is used.

<!-- xxx.hml -->
<div class="container">   
  <list class="listCss"  indexer="{{\['#','1','2','3','4','5','6','7','8'\]}}" >  
    <list-item class="listItem"  section="#" ></list-item>   
  </list>
</div>

/\* xxx.css \*/
.container{
  flex-direction: column;
  background-color: #F1F3F5;
 }
.listCss{
  height: 100%;
  flex-direction: column;
  columns: 1
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/jG-zU-yyRfWiE2Dyef0Wwg/en-us_image_0000002537924846.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061942Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=291A48287AF421957ED51CE140A06C0AF0673B8A907738934AE490A67EF5E7FE)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/hi9p2aSFQ5m8d_i05JgfTg/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061942Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=3093B4EED846B03BD3A780CC57C000ABD2C1816D084AE8A347012AAA8B440FAF)

-   This **indexer** attribute is valid only when **flex-direction** is set to **column** and **columns** is set to **1**.
    
-   You must include **"#"** when using a customized indexer.
    

#### Collapsing or Expanding a List

To allow a **<list>** component to collapse and expand, add **groupcollapse** and **groupexpand** events.

<!-- xxx.hml -->
<div class="doc-page">
  <list style="width: 100%;" id="mylist">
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
  background-color: #F1F3F5;
}
.list-item {
  margin-top:30px;
}
.top-list-item {
  width:100%;
  background-color:#D4F2E7;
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
    list: \[\]
  },
  onInit() {
    this.list = \[\]
    this.listAdd = \[\]
    for (var i = 1; i <= 2; i++) {
      var dataItem = {
        value: 'GROUP' + i,
      };
        this.list.push(dataItem);
    }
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/mB1gu2nMRhaYIMnkBXBqxA/en-us_image_0000002568684623.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061942Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=450E4BE653BC9614517386EEE35AA644C5680582D3CA0173FD6DCDE2B90BB89C)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/SRVTvfuRRuCXzjPpcGNIoA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061942Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=17D487DBC991EABA1F5899796ECD43F064219476B2496DA89E6D5D54FA9A697B)

The **groupcollapse** and **groupexpand** events can be used only by the **list-item-group** component.

#### Example Scenario

Search for contacts by using an alphabetical indexer.

<!-- xxx.hml -->
<div class="doc-page"> 
  <text style="font-size: 35px; font-weight: 500; text-align: center; margin-top: 20px; margin-bottom: 20px;"> 
      <span>Contacts</span> 
  </text> 
  <list class="list" indexer="true"> 
    <list-item class="item" for="{{namelist}}" type="{{$item.section}}" section="{{$item.section}}"> 
      <div class="container"> 
        <div class="in-container"> 
          <text class="name">{{$item.name}}</text> 
          <text class="number">18888888888</text> 
        </div> 
      </div> 
    </list-item> 
    <list-item type="end" class="item"> 
      <div style="align-items:center;justify-content:center;width:750px;"> 
        <text style="text-align: center;">Total: 10</text> 
      </div> 
    </list-item> 
  </list> 
</div>

/\* xxx.css \*/
.doc-page {
  width: 100%;
  height: 100%;
  flex-direction: column;
  background-color: #F1F3F5;
}
.list {
  width: 100%;
  height: 90%;
  flex-grow: 1;
}
.item {
  height: 120px;
  padding-left: 10%;
  border-top: 1px solid #dcdcdc;
}
.name {
  color: #000000;
  font-size: 39px;
}
.number {
  color: black;
  font-size: 25px;
}
.container {
  flex-direction: row;
  align-items: center;
}
.in-container {
  flex-direction: column;
  justify-content: space-around;
}

// xxx.js
export default {
   data: {
     namelist:\[{
       name: 'Zoey',
       section:'Z'
     },{
       name: 'Quin',
       section:'Q'
     },{
       name:'Sam',
       section:'S'
     },{
       name:'Leo',
       section:'L'
     },{
       name:'Zach',
       section:'Z'
     },{
       name:'Wade',
       section:'W'
     },{
       name:'Zoe',
       section:'Z'
     },{
        name:'Warren',
        section:'W'
     },{
        name:'Kyle',
        section:'K'
     },{
       name:'Zaneta',
       section:'Z'
     }\]
   },
   onInit() {
   }
 }

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/-8C5QXFkS1iwKBv03ZwZ5w/en-us_image_0000002568764633.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061942Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=99D4E56D145C855A762118947C80EC228C6C7607F615849D9F786B90C098414D)

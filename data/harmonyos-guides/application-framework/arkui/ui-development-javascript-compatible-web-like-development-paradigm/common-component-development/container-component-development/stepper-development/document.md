# stepper Development

When multiple steps are required to complete a task, you can use the **<stepper>** component to navigate your users through the whole process. For details, see [stepper](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-components-container-stepper).

#### Creating a <stepper> Component

Create a **<stepper>** component in the .hml file under **pages/index**.

<!-- xxx.hml -->
<div class="container"> 
 <stepper>    
   <stepper-item>     
     <text>Step 1</text>
   </stepper-item> 
   <stepper-item>     
     <text>Step 2</text>
   </stepper-item> 
 </stepper> 
</div>

/\* xxx.css \*/
.container {
  width:100%;
  height:100%;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  background-color: #F1F3F5;
}
text{
  width: 100%;
  height: 100%;
  text-align: center;
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/nglJuMLFS8qQp1Il9TDSZQ/en-us_image_0000002568764637.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061942Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=8934F5DEFD27B296919EF45FAB10693B3C7AE9DCF2860DE4273F218B42FF4CFD)

#### Setting the Index

Set **index** to the index value of the step that you want to display by default.

<!-- xxx.hml -->
<div class="container"> 
 <stepper index="2">    
   <stepper-item>     
     <text>stepper-item1</text>
   </stepper-item> 
   <stepper-item>     
     <text>stepper-item2</text>
   </stepper-item> 
   <stepper-item>     
     <text>stepper-item3</text>
   </stepper-item> 
  </stepper> 
</div>

/\* xxx.css \*/
.container {
  width:100%;
  height:100%;
  flex-direction: column;
  background-color: #F1F3F5;
}
text{
  width: 100%;
  height: 100%;
  text-align: center;
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1/v3/rHrltdL-Q1-O1tLFw-oByQ/en-us_image_0000002537764912.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061942Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=B171C07461DF8D179B1AEDEB116CA0EA143E1B95354977DC0D2554D2CA3EB7AD)

Set the **label** attribute to customize the button text for the **<stepper-item>**.

<!-- xxx.hml -->
<div class="container"> 
 <stepper index="1">    
   <stepper-item label="{{label\_1}}">     
     <text>stepper-item1</text>
   </stepper-item> 
   <stepper-item label="{{label\_2}}">     
     <text>stepper-item2</text>
   </stepper-item> 
   <stepper-item label="{{label\_3}}">     
     <text>stepper-item3</text>
   </stepper-item>
   <stepper-item>     
     <text>stepper-item4</text>
   </stepper-item> 
 </stepper> 
</div>

/\* xxx.css \*/
.container {
  width:100%;
  height:100%;
  flex-direction: column;
  background-color: #F1F3F5;
}
text{
  width: 100%;
  height: 100%;
  text-align: center;
}

// xxx.js
export default {
  data: {
    label\_1:{
      nextLabel: 'NEXT',
      status: 'normal'
    },
    label\_2:{
      prevLabel: 'BACK',
      nextLabel: 'NEXT',
      status: 'normal'
    },
    label\_3:{
      prevLabel: 'BACK',
      nextLabel: 'END',
      status: 'disabled'
    },
  },
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/GGl6RpxcRPi4VHQP9H3Uug/en-us_image_0000002537924852.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061942Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=65DDBAC0C76EB117FA5F962D97183C0E56E07D20547B02D9E1A968016E29093F)

#### Setting Styles

By default, the **<stepper>** component fills entire space of its container. The sample code below shows how to set the border and background color using the **border** and **background-color** attributes.

<!-- xxx.hml -->
<div class="container" > 
  <div class="stepperContent">
    <stepper class="stepperClass">    
      <stepper-item>     
        <text>stepper-item1</text>
      </stepper-item> 
    </stepper> 
  </div>
</div>

/\* xxx.css \*/
.container {
  width:100%;
  height:100%;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  background-color:#F1F3F5;
}
.stepperContent{
  width: 300px;
  height: 300px;
}
.stepperClass{
  border:1px solid silver ;
  background-color: white;
}
text{
  width: 100%;
  height: 100%;
  text-align: center;
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/N3V_ndiNQbGSb-KPk5z9IQ/en-us_image_0000002568684629.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061942Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=E3FD8E362A1ED685B0D2A8396F1A02A2022A2F9A8B3767AB619F3DF78D2D8BFE)

#### Adding Events

The **<stepper>** component supports the **finish**, **change**, **next**, **back**, and **skip** events.

-   When the **change** and **next** or **back** events exist at the same time, the **next** or **back** event is executed before the **change** event.
    
-   Before resetting the **index** attribute, you must remove the current value. Otherwise, the value change cannot be detected.
    

<!-- xxx.hml -->
<div class="container"  style="background-color:#F1F3F5;">
  <div >
    <stepper onfinish="stepperFinish" onchange="stepperChange" onnext="stepperNext" onback="stepperBack" onskip="stepperSkip" id="stepperId" index="{{index}}">
      <stepper-item>
        <text>stepper-item1</text>
        <button value="skip" onclick="skipClick"></button>
      </stepper-item>
      <stepper-item>
         <text>stepper-item2</text>
         <button value="skip" onclick="skipClick"></button>
      </stepper-item>
      <stepper-item>
        <text>stepper-item3</text>
      </stepper-item>
    </stepper>
  </div>
</div>

/\* xxx.css \*/
.doc-page {
  width:100%;
  height:100%;
  flex-direction: column;
  align-items: center;
  justify-content: center;
}
stepper-item{
  width: 100%;
  flex-direction: column;
  align-self: center;
  justify-content: center;
}
text{
  margin-top: 45%;
  justify-content: center;
  align-self: center;
  margin-bottom: 50px;
}
button{
  width: 80%;
  height: 60px;
  margin-top: 20px;
}

// xxx.js
import promptAction from '@ohos.promptAction';
export default {
  data: {
    index:0,
  },
   stepperSkip(){
    this.index=2;
  },
   skipClick(){
    this.$element('stepperId').setNextButtonStatus({status: 'skip', label: 'SKIP'});
  },
  stepperFinish(){
    promptAction.showToast({
      message: 'All Finished'
    })
  },
  stepperChange(e){
    console.info("stepperChange"+e.index)
    promptAction.showToast({
      // index indicates the sequence number of the current step.
      message: 'Previous step: '+e.prevIndex+"-------Current step:"+e.index
    })
  },
  stepperNext(e){
    console.info("stepperNext"+e.index)
    promptAction.showToast({
      // pendingIndex indicates the sequence number of the step to be redirected to.
      message: 'Current step:'+e.index+"-------Next step:"+e.pendingIndex
    })
    var index = {pendingIndex:e.pendingIndex }
    return index;
  },
  stepperBack(e){
    console.info("stepperBack"+e.index)
    var index = {pendingIndex: e.pendingIndex }
    return index;
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/co3wPWZDR-mHzEVaHo4CtA/en-us_image_0000002568764639.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061942Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=A91E089B404D419B84B1F37D6113C514007C09240F83076B807CEE3291CF9195)

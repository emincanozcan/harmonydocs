# slot

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/3PY2dHXmQ82kCwTEn8hE-A/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062257Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=2D490FBFF7EF8D77AC940C716FA881BC1DC3A4EC4A259454A6CA1D4218CC48DA)

The APIs of this module are supported since API version 7. Updates will be marked with a superscript to indicate their earliest API version.

#### Default Slot

You can use the **<slot>** tag to create a slot inside a custom component to fill the content defined in the parent component. The sample code is as follows:

<!-- comp.hml -->
<div class="item">  
   <text class="text-style">The following uses the content defined in the parent component.</text> 
   <slot></slot> 
</div>

The following references the custom component:

<!-- xxx.hml --> 
 <element name='comp' src='../common/component/comp.hml'></element>  
 <div class="container">  
   <comp>
     <text class="text-style">Content defined in the parent component</text>
   </comp>  
 </div>

#### Named Slot

When multiple slots are needed inside a custom component, you can name them, so that you can specify the slot in which you want to fill content by setting the **<name>** attribute.

<!-- comp.hml -->
<div class="item">  
   <text class="text-style">The following uses the content defined in the parent component.</text> 
   <slot name="first"></slot>
   <slot name="second"></slot> 
</div>

The following references the custom component:

<!-- xxx.hml --> 
 <element name='comp' src='../common/component/comp.hml'></element>  
 <div class="container">  
   <comp>
     <text class="text-style" slot="second">Fill in the second slot.</text> 
     <text class="text-style" slot="first">Fill in the first slot.</text>
   </comp>  
 </div>

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/Ptqa0O4WQoOg8VGD5EYVhQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T062257Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=4FBEC1A7918C4ED34E0031B87D99AC5BB7AE8D1A1F8868FB0D0258EFE29F7272)

**<name>** and **<slot>** do not support dynamic data binding.

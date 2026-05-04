# Developing Animations

Animations are classified into [static animation](#static-animation) and [continuous animation](#continuous-animation).

#### Static Animation

The **transform** attributes are the core of the static animation. A static animation can transform in the following three ways and only once in each way at a time:

-   **translate**: moves a specified component horizontally or vertically.
    
-   **scale**: scales a specified component horizontally or vertically to the required scale.
    
-   **rotate**: rotates a specified component by a specified angle along the horizontal axis, vertical axis, or center point.
    

For more information, see [Animation Styles](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-components-common-animation). The following is an example:

<!-- xxx.hml -->
<div class="container">
  <text class="translate">hello</text>
  <text class="rotate">hello</text>
  <text class="scale">hello</text>
</div>

/\* xxx.css \*/
.container {
  width: 100%;
  flex-direction: column;
  align-items: center;
}
.translate {
  height: 150px;
  width: 300px;
  margin: 50px;
  font-size: 50px;
  background-color: #008000;
  transform: translate(200px);
}
.rotate {
  height: 150px;
  width: 300px;
  margin: 50px;
  font-size: 50px;
  background-color: #008000;
  transform-origin: 200px 100px;
  transform: rotate(45deg);
}
.scale {
  height: 150px;
  width: 300px;
  margin: 50px;
  font-size: 50px;
  background-color: #008000;
  transform: scaleX(1.5);
}

**Figure 1** Static animation

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/a94hSK46SgSmyvDN6uBGOA/en-us_image_0000002568764629.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061942Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=438B2A51C31119B54B7562B99AD58FF5087088502770944F1B26FE51041C5FA0)

#### Continuous Animation

The static animation has only the start and end states. To set the transition state and conversion effect, use continuous animations.

The core of a continuous animation is animation attributes, which define the start and end states of the animation and the curve of time and speed. Animation attributes can implement the following effects:

-   **animation-name**: background color, opacity, width, height, and transformation type applied to the element after the animation is executed.
    
-   **animation-delay** and **animation-duration**: element delay and duration after the animation is executed.
    
-   **animation-timing-function**: speed curve of an animation, which makes the animation more fluent.
    
-   **animation-iteration-count**: number of animation playback times.
    
-   **animation-fill-mode**: whether to restore the initial state after the animation is executed.
    

Using **animation** attributes requires defining a keyframe in the CSS file first. Within the keyframe, set the animation transition effect, and then call it in the HML file through a style class. The following is an example for **animation-name**:

<!-- xxx.hml -->
<div class="item-container">
    <div class="item {{colorParam}}">
        <text class="txt">color</text>
    </div>
    <div class="item {{opacityParam}}">
        <text class="txt">opacity</text>
    </div>
    <input class="button" type="button" name="" value="show" onclick="showAnimation"/>
</div>

/\* xxx.css \*/
.item-container {
  margin: 60px;
  flex-direction: column;
}
.item {
  width: 80%;
  background-color: #f76160;
}
.txt {
  text-align: center;
  width: 200px;
  height: 100px;
}
.button {
  width: 200px;
  margin: 10px;
  font-size: 30px;
  background-color: #09ba07;
}
.color {
  animation-name: Color;
  animation-duration: 8000ms;
}
.opacity {
  animation-name: Opacity;
  animation-duration: 8000ms;
}
@keyframes Color {
  from {
    background-color: #f76160;
  }
  to {
    background-color: #09ba07;
  }
}
@keyframes Opacity {
  from {
    opacity: 0.9;
  }
  to {
    opacity: 0.1;
  }
}

// xxx.js
export default {
  data: {
    colorParam: '',
    opacityParam: '',
  },
  showAnimation: function () {
    this.colorParam = '';
    this.opacityParam = '';
    this.colorParam = 'color';
    this.opacityParam = 'opacity';
  }
}

**Figure 2** Continuous animation

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/lFF2L7bMQduNGOWGJksgeA/en-us_image_0000002537764904.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061942Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=97D8C361E273B458130A02C3179E6856F599DAA07C81FD30AAFF828487BD29FA)

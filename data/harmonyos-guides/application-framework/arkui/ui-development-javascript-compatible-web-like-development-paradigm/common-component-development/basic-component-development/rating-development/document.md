# rating Development

The **<rating>** component provides a rating bar, commonly used for reviews and ratings. For details, see [rating](https://developer.huawei.com/consumer/en/doc/harmonyos-references/js-components-basic-rating)

#### Creating a <rating> Component

Create a **<rating>** component in the .hml file under **pages/index**.

<!-- xxx.hml -->
<div class="container">
  <rating></rating>
</div>

/\* xxx.css \*/
.container {
  width: 100%;
  height: 100%;
  display: flex;
  justify-content: center;
  align-items: center;
  background-color: #F1F3F5;
}
.rating {
  width: 80%;
  height: 150px;
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/LV8NQRsiSwa8hwfXqol0CA/en-us_image_0000002537764932.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061943Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=EF018D32AF13E2686469E2AF9576A86059A55BB037694534D137127DE1DAA8C0)

#### Setting the Rating Level

Use the **<rating>** component to set the number of stars in a rating bar and the current rating using the **numstars** and **rating** attributes, respectively.

<!-- xxx.hml -->
<div class="container">
  <rating numstars="6" rating="5">
  </rating>
</div>

/\* xxx.css \*/
.container {
  width: 100%;
  height: 100%;
  display: flex;
  justify-content: center;
  align-items: center;
  background-color: #F1F3F5;
}
.rating {
  width: 80%;
  height: 150px;
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/hUB4h4X_S8m5fhtjxKU_Ug/en-us_image_0000002537924872.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061943Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=8B335D5F7934B76570BA56C0DB75286DC097E4EEA1715BA632BCD10EF071810F)

#### Setting the Rating Style

Use the **<rating>** component to set the background images when a rating star is unselected, selected, and partially selected using the **star-background**, **star-foreground**, and **star-secondary** attributes, respectively.

<!-- xxx.hml -->
<div class="container">
  <div style="width: 500px;height: 500px;align-items: center;justify-content: center;flex-direction: column;">
    <rating numstars="5" rating="1" class="myrating" style="width: {{ratewidth}}; height:{{rateheight}};
    star-background: {{backstar}}; star-secondary: {{secstar}};star-foreground: {{forestar}};rtl-flip: true;">
    </rating>
  </div>
</div>

/\* xxx.css \*/
.container {
  width: 100%;
  height: 100%;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  background-color: #F1F3F5;
}

// index.js
export default {
  data: {
    backstar: 'common/love.png',
    secstar: 'common/love.png',
    forestar: 'common/love1.png',
    ratewidth: '400px',
    rateheight: '150px'
  },
  onInit(){
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/NouQ8KieTlShAwur4wICog/en-us_image_0000002568684649.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061943Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=5D9033310154368640A0C33552AB6F8775A80B3F1C463A697AE555A601B3BAE6)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/1qBNF49iR32xuR4BUp_bkA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061943Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=FC242A5CC15832231DA75C75DF871F91D8310CAB8E86A4C9DEDEF77BE4213C40)

-   You must set **star-background**, **star-secondary**, and **star-foreground**. If they are not set, gray rating stars will be displayed, indicating an incorrect image source configuration
    
-   These three attributes support only PNG and JPG images from local file paths.
    

#### Binding Events

Add the **change** event to the **<rating>** component to display the current rating.

<!-- xxx.hml -->
<div class="container">
  <rating numstars="5" rating="0" onchange="showrating"></rating>
</div>

/\* xxx.css \*/
.container {
  width: 100%;
  height: 100%;
  display: flex;
  justify-content: center;
  align-items: center;
  background-color: #F1F3F5;
}
.rating {
  width: 80%;
  height: 150px;
}

// xxx.js
import promptAction from '@ohos.promptAction';
export default {
  showrating(e) {
    promptAction.showToast({
      message:'Rating' + e.rating
    })
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/putddYqmSE2EGBNQl7bYfw/en-us_image_0000002568764659.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061943Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=55CF36F06CB4492F0CA7023D2F1EEDB51969BBED25357A66218F165BC071D8D3)

#### Example

Change the switch status to toggle between the star background images and drag the slider to adjust the rating values.

<!-- xxx.hml -->
<div style="width: 100%;height:100%;flex-direction: column;align-items: center;background-color: #F1F3F5;">
    <div style="width: 500px;height: 500px;align-items: center;justify-content: center;flex-direction: column;">
        <rating numstars="{{stars}}" rating="{{rate}}" stepsize="{{step}}" onchange="showrating" class="myrating"
                style="width: {{ratewidth}};height:{{rateheight}};star-background: {{backstar}};star-secondary: {{secstar}};
                        star-foreground: {{forestar}};rtl-flip: true;"></rating>
    </div>
    <div style="flex-direction: column;width: 80%;align-items: center;">
        <div style="width: 100%;height: 100px;align-items: center;justify-content: space-around;">
            <text&>Use custom image</text&>
            <switch checked="false" showtext="true" onchange="setstar"></switch>
        </div>
        <div style="width: 100%;height:120px;margin-top: 50px;margin-bottom: 50px;flex-direction: column;align-items: center;
                justify-content: space-around;">
            <text>numstars   {{stars}}</text>
            <slider id="sli1" min="0" max="10" value="5" step="1" onchange="setnumstars"></slider>
        </div>
        <div style="width: 100%;height:120px;flex-direction: column;align-items: center;justify-content: space-around;">
            <text>rating   {{rate}}</text>
            <slider id="sli2" min="0" max="10" value="{{rate}}" step="0.5" onchange="setrating"></slider>
        </div>
    </div>
</div>

/\* xxx.css \*/
.myrating:active {
    width: 500px;
    height: 100px;
}
.switch{
    font-size: 40px;
}

// xxx.js
import promptAction from '@ohos.promptAction';
export default {
    data: {
        backstar: '',
        secstar: '',
        forestar: '',
        stars: 5,
        ratewidth: '300px',
        rateheight: '60px',
        step: 0.5,
        rate: 0
    },
    onInit(){
    },
    setstar(e) {
        if (e.checked == true) {
            this.backstar = '/common/love.png'
            this.secstar = 'common/love.png'
            this.forestar = 'common/love1.png'
        } else {
            this.backstar = ''
            this.secstar = ''
            this.forestar = ''
        }
    },
    setnumstars(e) {
        this.stars = e.progress
        this.ratewidth = 60 \* parseInt(this.stars) + 'px'
    },
    setstep(e) {
        this.step = e.progress
    },
    setrating(e){
        this.rate = e.progress
    },
    showrating(e) {
        this.rate = e.rating
        promptAction.showToast({
            message:'Rating' + e.rating
        })
    }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/UVr1KqyEQFSs0c6ZjaM9_w/en-us_image_0000002537764934.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061943Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=A0A06B32764D3A266E81273323192A5581197594B633B3C4578674AEAEE2B5EF)

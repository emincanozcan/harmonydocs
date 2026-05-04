# Responsive Grid Layout (GridRow/GridCol)

#### Overview

As an auxiliary positioning tool, the responsive grid layout is handy in UI design on mobile devices. It exhibits the following advantages:

1.  Provides rules for layout design and resolves issues of dynamic layout across devices with different sizes. By dividing a page into equal-width columns and rows, you can easily locate and typeset page elements.
    
2.  Provides a unified positioning method for the system to ensure layout consistency across layouts on different devices. This can reduce the complexity of design and development and improve work efficiency.
    
3.  Provides a flexible spacing adjustment method for applications to accommodate special layout requirements. You can adjust the spacing between columns and between rows to control the typesetting of the entire page.
    
4.  Completes the wrapping and adaptation automatically when overflow occurs. When the number of page elements exceeds the capacity of a row or column, they automatically wrap to a new row or column and adapt the typesetting to different devices.
    

The [GridRow](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-gridrow) component is a responsive grid container and must have [GridCol](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-gridcol) as its child component.

#### GridRow

## Breakpoints

**GridRow** defines breakpoints, which are screen width types in effect, based on screen width ([pixel unit](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-pixel-units), in vp). You can use the breakpoints to meet specific layout requirements.

By default, devices are categorized into four breakpoints.

| Breakpoint | Value Range (vp) | Device Description |
| :-- | :-- | :-- |
| xs | \[0, 320) | Minimum-width device. |
| sm | \[320, 600) | Small-width device. |
| md | \[600, 840) | Medium-width device. |
| lg | \[840, +∞) | Large-width device. |

You can customize breakpoints using the [BreakPoints](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-gridrow#breakpoints) parameter, supporting up to six breakpoints: xs, sm, md, lg, xl, and xxl.

| Breakpoint | Device Description |
| :-- | :-- |
| xs | Minimum-width device. |
| sm | Small-width device. |
| md | Medium-width device. |
| lg | Large-width device. |
| xl | Extra-large-width device. |
| xxl | Extra-extra-large-width device. |

-   You can configure breakpoints using a monotonically increasing array based on your application's requirements. By default, the **GridRow** container supports four breakpoints. If no custom breakpoints are specified, the default array is \["320vp", "600vp", "840vp"\]. Using the [BreakPoints](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-gridrow#breakpoints) parameter, you can support up to six breakpoints, with a maximum array length of 5.
    
    If you provide an array \[n0, n1, n2, n3, n4\], the breakpoint ranges are calculated as follows.
    
    | Breakpoint | Value Range |
    | :-- | :-- |
    | xs | \[0, n0) |
    | sm | \[n0, n1) |
    | md | \[n1, n2) |
    | lg | \[n2, n3) |
    | xl | \[n3, n4) |
    | xxl | \[n4, INF) |
    
    breakpoints: {value: \['100vp', '200vp'\]} // Three breakpoints: xs (< 100 vp), sm (100–200 vp), md (> 200 vp)
    breakpoints: {value: \['320vp', '600vp'\]} // Three breakpoints: xs (< 320 vp), sm (320–600 vp), md (> 600 vp)
    breakpoints: {value: \['320vp', '600vp', '840vp', '1440vp'\]} // Five breakpoints: xs (< 320 vp), sm (320–600 vp), md (600–840 vp), lg (840–1440 vp), xl (> 1440 vp)
    
-   The **GridRow** container implements breakpoints by listening for the changes in the window or container size, and sets the breakpoint references through **reference**. Since the application may be displayed in non-full-screen mode, it is better to design the breakpoints with the application window width as the reference.
    
    For example, you can define breakpoints to divide the application width into six ranges, and configure **columns** to specify the number of columns in the container for each breakpoint range.
    
    @Entry
    @Component
    struct WindowRefGridLayout {
      @State currentBp: string = "unknown"
      @State bgColors: ResourceColor\[\] =
        \['rgb(213,213,213)', 'rgb(150,150,150)', 'rgb(0,74,175)', 'rgb(39,135,217)', 'rgb(61,157,180)', 'rgb(23,169,141)',
          'rgb(255,192,0)', 'rgb(170,10,33)'\];
    
      build() {
        Column({ space: 6 }) {
          Text(this.currentBp)
    
          GridRow({
            columns: {
              xs: 2, // 2 columns for xs devices
              sm: 4, // 4 columns for sm devices
              md: 8, // 8 columns for md devices
              lg: 12, // 12 columns for lg devices
              xl: 12, // 12 columns for xl devices
              xxl: 12 // 12 columns for xxl devices
            },
            breakpoints: {
              value: \['320vp', '600vp', '840vp', '1440vp', '1600vp'\], // Add custom breakpoints '1440vp' and '1600vp' while retaining default breakpoints \['320vp', '600vp', '840vp'\]. In practice, set breakpoint values based on actual usage scenarios to achieve one-time development for multi-device deployment.
              reference: BreakpointsReference.WindowSize
            }
          }) {
            ForEach(this.bgColors, (color: ResourceColor, index?: number | undefined) => {
              GridCol({ span: 1 }) { // All child components span 1 column.
                Row() {
                  Text(\`${index}\`)
                }.width('100%').height('50vp')
              }.backgroundColor(color)
            })
          }
          .height(200)
          .border({ color: 'rgb(39,135,217)', width: 2 })
          .onBreakpointChange((breakPoint) => {
            this.currentBp = breakPoint
          })
        }
      }
    }
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/5hri2TuuRT6C9CHiTEjVqQ/en-us_image_0000002537924516.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=FA52E580A24FCCF8F1F012C271967BDE8957ED70F2C3E905CAC293F4D115DEF2)
    

## Columns

The **columns** attribute defines the total number of columns in the **GridRow** container.

-   Before API version 20, the default value of **columns** is 12. If **columns** is not set, the responsive grid layout is divided into 12 columns at any breakpoint.
    
-   Since API version 20, the default value of **columns** is { xs: 2, sm: 4, md: 8, lg: 12, xl: 12, xxl: 12 }.
    
    // xxx.ets
    @Entry
    @Component
    struct GridColumnsWithDefaults {
      @State bgColors: ResourceColor\[\] =
        \['rgb(213,213,213)', 'rgb(150,150,150)', 'rgb(0,74,175)', 'rgb(39,135,217)', 'rgb(61,157,180)', 'rgb(23,169,141)',
          'rgb(255,192,0)', 'rgb(170,10,33)', 'rgb(213,213,213)', 'rgb(150,150,150)', 'rgb(0,74,175)', 'rgb(39,135,217)'\];
    
      build() {
        GridRow() {
          ForEach(this.bgColors, (item: ResourceColor, index?: number | undefined) => {
            GridCol({ span: 1 }) {
              Row() {
                Text(\`${index}\`)
              }.width('100%').height('50')
            }.backgroundColor(item)
          })
        }
      }
    }
    
    Below shows the layout display before API version 20.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/emTK48buTwm4Hpd2mmX-dw/en-us_image_0000002568684293.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=726CA0E1D07B92FD0A62BD67B67CF831B892F10F85195DBA382604334C5FC36C)
    
    Below shows the layout display since API version 20, using the sm device as an example where the default number of columns is 4.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/aUfO0k7ySLSoMlT5wACVkw/en-us_image_0000002568764303.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=B562C5BE0F48D04595A8FA3751B34C59BD1078AB9F7672F5ADF17447542E47B4)
    

The **columns** attribute supports two data types: number and [GridRowColumnOption](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-gridrow#gridrowcolumnoption). You can configure the total number of responsive grid columns using either approach:

-   When **columns** is set to a number, the grid maintains the same number of columns across all device sizes. The following figures demonstrate the layout effects when the grid is configured with 4 and 8 columns respectively, with each child component spanning one column.
    
    // xxx.ets
    @Entry
    @Component
    struct FixedFourColumnGrid {
      @State bgColors: ResourceColor\[\] =
        \['rgb(213,213,213)', 'rgb(150,150,150)', 'rgb(0,74,175)', 'rgb(39,135,217)', 'rgb(61,157,180)', 'rgb(23,169,141)',
          'rgb(255,192,0)', 'rgb(170,10,33)'\];
    
      build() {
        Column({ space: 6 }) {
          Text('columns: 4').alignSelf(ItemAlign.Start)
    
          Row() {
            GridRow({ columns: 4 }) {
              ForEach(this.bgColors, (item: ResourceColor, index?: number | undefined) => {
                GridCol({ span: 1 }) {
                  Row() {
                    Text(\`${index}\`)
                  }.width('100%').height('50')
                }.backgroundColor(item)
              })
            }
            .width('100%').height('100%')
          }
          .height(160)
          .border({ color: 'rgb(39,135,217)', width: 2 })
          .width('90%')
        }
      }
    }
    
    // xxx.ets
    @Entry
    @Component
    struct FixedEightColumnGrid {
      @State bgColors: ResourceColor\[\] =
        \['rgb(213,213,213)', 'rgb(150,150,150)', 'rgb(0,74,175)', 'rgb(39,135,217)', 'rgb(61,157,180)', 'rgb(23,169,141)',
          'rgb(255,192,0)', 'rgb(170,10,33)'\];
    
      build() {
        Column({ space: 6 }) {
          Text('columns: 8').alignSelf(ItemAlign.Start)
    
          Row() {
            GridRow({ columns: 8 }) {
              ForEach(this.bgColors, (item: ResourceColor, index?: number | undefined) => {
                GridCol({ span: 1 }) {
                  Row() {
                    Text(\`${index}\`)
                  }.width('100%').height('50')
                }.backgroundColor(item)
              })
            }
            .width('100%').height('100%')
          }
          .height(160)
          .border({ color: 'rgb(39,135,217)', width: 2 })
          .width('90%')
        }
      }
    }
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/7Y4ZCWKSS-y0x6zK98kjiw/en-us_image_0000002537764578.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=7AB9ADE5780322563B47F5DB2D9413CD9736095765C7ABE5BB1FACDAE6843A09)
    
-   When **columns** is set to [GridRowColumnOption](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-gridrow#gridrowcolumnoption), you can configure the number of grid columns for each of the six device sizes (xs, sm, md, lg, xl, and xxl).
    
    @Entry
    @Component
    struct GridRowColumnOptionLayout {
      @State bgColors: ResourceColor\[\] =
        \['rgb(213,213,213)', 'rgb(150,150,150)', 'rgb(0,74,175)', 'rgb(39,135,217)', 'rgb(61,157,180)', 'rgb(23,169,141)',
          'rgb(255,192,0)', 'rgb(170,10,33)'\];
    
      build() {
        GridRow({
          columns: { sm: 4, md: 8 },
          breakpoints: {
            value: \['320vp', '600vp', '840vp', '1440vp', '1600vp'\] // Add custom breakpoints '1440vp' and '1600vp' while retaining default breakpoints \['320vp', '600vp', '840vp'\]. In practice, set breakpoint values based on actual usage scenarios to achieve one-time development for multi-device deployment.
          }
        }) {
          ForEach(this.bgColors, (item: ResourceColor, index?: number | undefined) => {
            GridCol({ span: 1 }) {
              Row() {
                Text(\`${index}\`)
              }.width('100%').height('50')
            }.backgroundColor(item)
          })
        }
        .height(200)
        .border({ color: 'rgb(39,135,217)', width: 2 })
      }
    }
    
    Layout behavior before API version 20: If the number of grid columns is not configured for xs devices, the default value of 12 columns is used.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/R2_ZNtJ8QjGnYFNr_1i8zA/en-us_image_0000002537924518.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=3AE80AF79961871A09595F1551FB448201014F83306377BBC780EE0DBFA955FE)
    
    Layout behavior since API version 20: xs devices inherit the number of grid columns from sm devices.
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/m_cBWx4nQcWaFxu3LpmBpA/en-us_image_0000002568684295.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=31882D05334599E974A3BC3143EA8138D4C46372374F75ABC6AFCA56928C6805)
    
    If only the grid column numbers for sm and md devices are configured, the xs, lg, xl, and xxl devices will use default values based on the [grid column number completion rules](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-gridrow#gridrowcolumnoption).
    

## Alignment

In the responsive grid layout, you can set the **direction** attribute of **GridRow** to define the direction in which child components are arranged. The options are [GridRowDirection](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-gridrow#gridrowdirection).Row (from left to right) or [GridRowDirection](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-gridrow#gridrowdirection).RowReverse (from right to left). An appropriate **direction** value can make the page layout more flexible and meet the design requirements.

-   When child components are arranged from left to right (default):
    
    GridRow({ direction: GridRowDirection.Row }) { /\* ... \*/ }
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/_FUVSSlUTb2ZCqvH71p3UA/en-us_image_0000002568764305.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=90F2B9FE82AD423159A720BAAEFBBDAED2ECB3056ABFC3C47A8FE2C4EE9E5B7C)
    
-   When child components are arranged from right to left (default):
    
    GridRow({ direction: GridRowDirection.RowReverse }) { /\* ... \*/ }
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/Z0lLwVy-SBqxcZSJ0xQ51g/en-us_image_0000002537764580.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=E11781FCFB844C21F96B19EE33EA9A080E1BA88670610E56E08F1C9AA7180631)
    

## Gutters

In the **GridRow** component, **gutter** is used to set the spacing between adjacent child components in the horizontal and vertical directions.

-   When **gutter** is set to a number, the number applies to both the horizontal and vertical directions. In the following example, the horizontal and vertical spacing between adjacent child components is set to **10**.
    
    GridRow({ gutter: 10 }) { /\* ... \*/ }
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/U_waEgWxTvWDt2otsrOOhQ/en-us_image_0000002537924520.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=C32423EBF71C12ACF3F5ADFBCB2BB68980600FA66F39AE30986E16E64804394B)
    
-   When **gutter** is of type [GutterOption](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-gridrow#gutteroption), horizontal and vertical spacing can be set independently: the **x** property defines horizontal spacing, and the **y** property defines vertical spacing.
    
    GridRow({ gutter: { x: 20, y: 50 } }) { /\* ... \*/ }
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/VuGNwRWiRm2KQPDdXqaURQ/en-us_image_0000002568684297.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=AC50196A7A332144451053572D12EC05553E8CF7D2431C813BA70AD51DD6BB7E)
    

#### GridCol

The **GridCol** component is a child component of the **GridRow** component. You can set the **span**, **offset**, and **order** attributes of this component by passing parameters or using setters.

-   Setting **span**
    
    let gSpan:Record<string,number> = { 'xs': 1, 'sm': 2, 'md': 3, 'lg': 4 }
    
    GridCol({ span: 2 }){}
    GridCol({ span: { xs: 1, sm: 2, md: 3, lg: 4 } }){}
    GridCol(){}.span(2)
    GridCol(){}.span(gSpan)
    
-   Setting **offset**
    
    let gOffset:Record<string,number> = { 'xs': 1, 'sm': 2, 'md': 3, 'lg': 4 }
    
    GridCol({ offset: 2, span: 1 }){}
    GridCol({ offset: { xs: 2, sm: 2, md: 2, lg: 2 }, span: 1 }){}
    GridCol({ span: 1 }){}.offset(gOffset)
    
-   Setting **order**
    
    let gOrder:Record<string,number> = { 'xs': 1, 'sm': 2, 'md': 3, 'lg': 4 }
    
    GridCol({ order: 2, span: 1 }){}
    GridCol({ order: { xs: 1, sm: 2, md: 3, lg: 4 }, span: 1 }){}
    GridCol({ span: 1 }){}.order(2)
    GridCol({ span: 1 }){}.order(gOrder)
    

## span

Sets the number of columns occupied by a child component in the grid layout, which determines the child component width. The default value is **1**.

The **span** attribute supports two data types: number and [GridColColumnOption](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-gridcol#gridcolcolumnoption). You can configure the column span in the following ways:

-   When **span** is set to a number, the child component occupies the same number of columns across all screen sizes.
    
    // xxx.ets
    @Entry
    @Component
    struct SpanNumberExample {
      @State bgColors: ResourceColor\[\] =
        \['rgb(213,213,213)', 'rgb(150,150,150)', 'rgb(0,74,175)', 'rgb(39,135,217)', 'rgb(61,157,180)', 'rgb(23,169,141)',
          'rgb(255,192,0)', 'rgb(170,10,33)'\];
    
      build() {
        GridRow({ columns: 8 }) {
          ForEach(this.bgColors, (color: ResourceColor, index?: number | undefined) => {
            GridCol({ span: 2 }) {
              Row() {
                Text(\`${index}\`)
              }.width('100%').height('50vp')
            }
            .backgroundColor(color)
          })
        }
        .border({ color: 'rgb(39,135,217)', width: 2 })
        .height('150vp')
      }
    }
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/D6NzoWHOSSODDU6ikH_glg/en-us_image_0000002568764307.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=CB3A5E6473043E2300B0AD693C1DDEE15E8AD80783882975257BFB6AC4B227B4)
    
-   When **span** is set to the **GridColColumnOption** type, you can configure different column spans for the six device sizes (xs, sm, md, lg, xl, and xxl). If column spans are only specified for certain breakpoints (for example, sm and md), the remaining breakpoints (xs, lg, xl, and xxl) will use default values based on the [GridColColumnOption completion rules](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-gridcol#gridcolcolumnoption).
    
    @Entry
    @Component
    struct SpanColumnOptionExample {
      @State currentBp: string = "unknown"
      @State bgColors: ResourceColor\[\] =
        \['rgb(213,213,213)', 'rgb(150,150,150)', 'rgb(0,74,175)', 'rgb(39,135,217)', 'rgb(61,157,180)', 'rgb(23,169,141)',
          'rgb(255,192,0)', 'rgb(170,10,33)'\];
    
      build() {
        Column({ space: 6 }) {
          GridRow({ columns: 8 }) {
            ForEach(this.bgColors, (color: ResourceColor, index?: number | undefined) => {
              GridCol({
                span: {
                  xs: 1,
                  sm: 2,
                  md: 3,
                  lg: 4
                }
              }) {
                Row() {
                  Text(\`${index}\`)
                }.width('100%').height('50vp')
              }
              .backgroundColor(color)
            })
          }
          .border({ color: 'rgb(39,135,217)', width: 2 })
          .height('150vp')
          .onBreakpointChange((breakPoint) => {
            this.currentBp = breakPoint
          })
    
          Text(this.currentBp)
        }
      }
    }
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/aK8wpAUfTw-YUKkrLAKb6Q/en-us_image_0000002537764582.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=66501EFA6A2360AF79E8ACE9E3026970BE92B9F78AF4D211400BB15AF1A53703)
    

## offset

Sets the column offset of a child component relative to the previous child component. The default value is **0**.

-   When **offset** is set to a number, the column offset remains consistent across all screen sizes.
    
    @Entry
    @Component
    struct OffsetNumberExample {
      @State bgColors: ResourceColor\[\] =
        \['rgb(213,213,213)', 'rgb(150,150,150)', 'rgb(0,74,175)', 'rgb(39,135,217)', 'rgb(61,157,180)', 'rgb(23,169,141)',
          'rgb(255,192,0)', 'rgb(170,10,33)'\];
    
      build() {
        Column() {
          GridRow({ columns: 12 }) {
            ForEach(this.bgColors, (color: ResourceColor, index?: number | undefined) => {
              GridCol({ offset: 2, span: 1 }) {
                Row() {
                  Text('' + index)
                }.width('100%').height('50vp')
              }
              .backgroundColor(color)
            })
          }
    
          Blank().width('100%').height(150)
        }.border({ color: 'rgb(39,135,217)', width: 2 })
      }
    }
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/eGDaW2lwS8yxbBGpyRod2g/en-us_image_0000002537924522.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=A7282160B4EA10907B2C8EB3A20713858E1114C04819F329039C13CF4EF18CB4)
    
    On devices with lg and larger breakpoints, the grid is divided into 12 columns. Each child component occupies one column with a two-column offset, resulting in each component and its spacing occupying three columns in total. Four child components fit within a single row.
    
-   When **offset** is set to the **GridColColumnOption** type, you can configure different offset values for specific screen size breakpoints (xs, sm, md, lg, xl, xxl).
    
    @Entry
    @Component
    struct OffsetColumnOptionExample {
      @State currentBp: string = "unknown"
      @State bgColors: ResourceColor\[\] =
        \['rgb(213,213,213)', 'rgb(150,150,150)', 'rgb(0,74,175)', 'rgb(39,135,217)', 'rgb(61,157,180)', 'rgb(23,169,141)',
          'rgb(255,192,0)', 'rgb(170,10,33)'\];
    
      build() {
        Column({ space: 6 }) {
          GridRow({ columns: 12 }) {
            ForEach(this.bgColors, (color: ResourceColor, index?: number | undefined) => {
              GridCol({
                offset: {
                  xs: 1,
                  sm: 2,
                  md: 3,
                  lg: 4
                },
                span: 1
              }) {
                Row() {
                  Text('' + index)
                }.width('100%').height('50vp')
              }
              .backgroundColor(color)
            })
          }
          .height(200)
          .border({ color: 'rgb(39,135,217)', width: 2 })
          .onBreakpointChange((breakPoint) => {
            this.currentBp = breakPoint
          })
    
          Text(this.currentBp)
        }
      }
    }
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/fB_JL1W6RrmPqBaUZsE0RA/en-us_image_0000002568684299.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=A493F7BA0AD81BCF35FAA00DF2F03A17C62950A9DC33EB42F093E68C5C2A15CC)
    

## order

Sets the display sequence number of a child component in the grid layout. When multiple components share the same **order** value or have no order set, they are displayed according to their code sequence. Components with smaller **order** values appear before those with larger values.

If **order** is set for only some child components, those with explicit **order** values are displayed after unordered components and sorted in ascending order.

-   When **order** is set to a number, components maintain the same display sequence across all screen sizes.
    
    GridRow({ columns: 12 }) {
        GridCol({ order: 4, span: 1 }) {
          Row() {
            Text('1')
          }.width('100%').height('50vp')
        }.backgroundColor('rgb(213,213,213)')
    
        GridCol({ order: 3, span: 1 }) {
          Row() {
            Text('2')
          }.width('100%').height('50vp')
        }.backgroundColor('rgb(150,150,150)')
    
        GridCol({ order: 2, span: 1 }) {
          Row() {
            Text('3')
          }.width('100%').height('50vp')
        }.backgroundColor('rgb(0,74,175)')
    
        GridCol({ order: 1, span: 1 }) {
          Row() {
            Text('4')
          }.width('100%').height('50vp')
        }.backgroundColor('rgb(39,135,217)')
    }
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/QGczlnvjTqWaiU6BPWdd-w/en-us_image_0000002568764309.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=BD8199AB21A2B60208617C9AFC4107652E0D1CA75B27A29326031D1B95B706E3)
    
-   When **order** is set to the **GridColColumnOption** type, you can configure different display sequences for specific screen size breakpoints (xs, sm, md, lg, xl, xxl). For example, you can define sequence 1234 for xs devices, 2341 for sm devices, 3412 for md devices, and 2431 for lg devices.
    
    @Entry
    @Component
    struct OrderColumnOptionExample {
      @State currentBp: string = 'unknown'
    
      build() {
        Column({ space: 5 }) {
          GridRow({ columns: 12 }) {
            GridCol({
              order: { xs: 1, sm: 5, md: 3, lg: 7 }, span: 1 }) {
              Row() {
                Text('1')
              }.width('100%').height('50vp')
            }.backgroundColor('rgb(213,213,213)')
    
            GridCol({
              order: { xs: 2, sm: 2, md: 6, lg: 1 }, span: 1 }) {
              Row() {
                Text('2')
              }.width('100%').height('50vp')
            }.backgroundColor('rgb(150,150,150)')
    
            GridCol({ order: { xs: 3, sm: 3, md: 1, lg: 6 }, span: 1 }) {
              Row() {
                Text('3')
              }.width('100%').height('50vp')
            }.backgroundColor('rgb(0,74,175)')
    
            GridCol({ order: { xs: 4, sm: 4, md: 2, lg: 5 }, span: 1 }) {
              Row() {
                Text('4')
              }.width('100%').height('50vp')
            }.backgroundColor('rgb(39,135,217)')
          }.border({ width: 1, color: 'rgb(39,135,217)' }).height('200vp').onBreakpointChange((breakpoint) => {
            this.currentBp = breakpoint
          })
    
          Text(this.currentBp)
        }
      }
    }
    
    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/D9W_fBzNTYulxuqYMyso4A/en-us_image_0000002537764584.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=7141B8A09745B71D96267FC7AADB40A33C23CCC5671F23B13E97CD4B2C3FF190)
    

#### Nesting of Responsive Grid Components

Responsive grid components can be contained in other responsive grid components.

In the following example, the responsive grid divides the entire space into 12 parts. At the first layer, **GridCol** is nested in **GridRow**, and the space is divided into the large area in the center and the footer area. At the second layer, **GridCol** is nested in **GridRow**, and the space is divided into the left and right areas. The child components take up the space allocated by the parent component at the upper layer. In this example, the pink area is made up of 12 columns of the screen space, and the green and blue areas take up the 12 columns of the parent component proportionally.

@Entry
@Component
struct GridRowExample {
  build() {
    GridRow({ columns: 12 }) {
      GridCol({ span: 12 }) {
        GridRow({ columns: 12 }) {
          GridCol({ span: 2 }) {
            Row() {
              Text('left').fontSize(24)
            }
            .justifyContent(FlexAlign.Center)
            .height('90%')
          }.backgroundColor('#ff41dbaa')

          GridCol({ span: 10 }) {
            Row() {
              Text('right').fontSize(24)
            }
            .justifyContent(FlexAlign.Center)
            .height('90%')
          }.backgroundColor('#ff4168db')
        }
        .backgroundColor('#19000000')
      }

      GridCol({ span: 12 }) {
        Row() {
          Text('footer').width('100%').textAlign(TextAlign.Center)
        }.width('100%').height('10%').backgroundColor(Color.Pink)
      }
    }.width('100%').height(300)
  }
}

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/TeC8BcW9T2qBiuKtDNtI3Q/en-us_image_0000002537924524.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061933Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=7F22FB88BC8B405BBE9AAC1805CBB7C1F09B888D10FD7C10B862F3B11F86FC30)

To sum up, the responsive grid components are powerful tools with a wide range of customization capabilities. With the required attributes set at different breakpoints, such as **Columns**, **Margin**, **Gutter**, and **span**, the layout is created automatically. You do not need to pay attention to the specific device type and device state (such as landscape and portrait).

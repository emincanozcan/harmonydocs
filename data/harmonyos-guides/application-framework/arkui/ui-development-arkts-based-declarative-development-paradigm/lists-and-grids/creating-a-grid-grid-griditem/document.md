# Creating a Grid (Grid/GridItem)

#### Overview

The grid layout consists of cells formed by rows and columns. You can specify the cells where items are located to create various layouts. The grid layout excels at dividing a page into regions and defining the proportion of child components. It is a key adaptive layout and applies to scenarios such as photo gallery, calendar, and calculator.

ArkUI provides the [Grid](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-grid) and [GridItem](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-griditem) components for building grid layouts. **Grid** is a container for defining the grid layout, while **GridItem** is a child component in the container. The **Grid** component allows creation of child components using methods such as [if/else](../../ui-paradigm-rendering-control/if-else-conditional-rendering/document.md), [ForEach](../../ui-paradigm-rendering-control/foreach-rendering-repeated-content/document.md), and [LazyForEach](../../ui-paradigm-rendering-control/lazyforeach-lazy-data-loading/document.md).

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/xYRFHlNZSoCNub5cGszkPQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061934Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=FB8C7CED6A60441D1332F0C970AEFCD8AB4BE43861CD7EB32C364E245CC8E889)

This topic presents key code excerpts. For complete executable code, see [the code for creating a grid](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkUISample/ScrollableComponent).

#### Layout and Constraints

Each item in the **Grid** container corresponds to a **GridItem** component, as shown below.

**Figure 1** Relationship between Grid and GridItem components

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/TSeiPmNcTpekVba-IgRB8g/en-us_image_0000002537924554.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061934Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=0BDD865A80C3EB88880683116C8C93025AD588461DB68F5581FB40AF31A2AF52)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/UzVzxi2aSNa6EnFmVVzDZA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061934Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=D1850ED77D0A72542531483C60A2DD052FA865EABA2AC7BD16AEE4F27353E821)

The **Grid** component accepts only **GridItem** as its child.

The grid layout is a two-dimensional layout. The **Grid** component allows you to define the number of rows and columns, proportion of each row and column, number of rows or columns that child components span, and the horizontal and vertical alignment. When it has its size changed, its child components and spacing are adjusted proportionally. By leveraging these layout capabilities, you can build grid layouts of different styles, as shown below.

**Figure 2** Grid layout

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/M5ITbroXTEazqCAMjw5IAw/en-us_image_0000002568684311.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061934Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=62AFA789A6F4805D9C4CD3F49A10736D2DBDFD34F50B5BD80F802D4ED789CB1E)

The size of the **Grid** component follows its width and height settings (if configured) or adapts to the size of its parent component.

Depending on the settings of the quantity and proportion of rows and columns, the **Grid** component behaves as follows:

-   If both the quantity and proportion are set for rows or columns, the **Grid** component displays elements only in the set number of rows or columns, and it cannot be scrolled. (This layout mode is recommended.)
    
-   If only the quantity or proportion is set for rows or columns, the **Grid** component lays out elements in the specified direction, and it can be scrolled to display excess elements.
    
-   If neither the quantity nor the proportion is set for rows or columns, the **Grid** component lays out elements in the layout direction. The number of rows and columns is determined by the layout direction and the width and height of the grid. Elements that exceed the range of rows and columns are not displayed, and the **Grid** component cannot be scrolled.
    

#### Setting the Arrangement Mode

## Setting the Number and Proportion of Rows and Columns

You can set the number and proportion of rows and columns to determine the overall arrangement mode of the grid layout. To do so, use the [rowsTemplate](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-grid#rowstemplate) and [columnsTemplate](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-grid#columnstemplate) attributes of the **Grid** component.

The values of **rowsTemplate** and **columnsTemplate** are a string consisting of 'number+fr' segments, separated by spaces. Wherein **fr** indicates the number of rows or columns in the grid layout, and the number in front of **fr** is used to calculate the proportion of the row or column in the grid width, thereby determining the width of the row or column.

**Figure 3** Example of the proportion of rows and columns

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/7ZTgYxsiQ8KgvRUZZnHHpg/en-us_image_0000002568684331.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061934Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=59EABD180C7CFAE87E8FB55A09BFCAA2715C1F4CA372B7000BB28062557CA2C5)

The preceding figure shows a grid layout with three rows and three columns. The grid layout is divided into three parts in the vertical direction with each row taking up 1/3, and four parts in the horizontal direction with the first column taking up 1/4, the second column 2/4, and the third column 1/4.

This layout can be implemented by setting **rowsTemplate** to **'1fr 1fr 1fr'** and **columnsTemplate** to **'1fr 2fr 1fr'**.

Grid() {
  // ···
}
.rowsTemplate('1fr 1fr 1fr')
.columnsTemplate('1fr 2fr 1fr')

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/eq8Ojby0Tn6NLvd_Zp5_bA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061934Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=F10254A9E35ABD4FD2848E6FB0A9159FB6AF937A84A790A58A15772C3914BDC7)

When **rowsTemplate** or **columnsTemplate** is set for the **Grid** component, its **layoutDirection**, **maxCount**, **minCount**, and **cellLength** attributes do not take effect. For details about the attributes, see [Grid Attributes](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-grid#attributes).

## Setting the Number of Rows and Columns Occupied by a Child Component

In real-world applications, an uneven grid layout, where grid cells span a varying number of cells and rows, is as common as its even counterpart. To allow a single grid cell in a grid to span multiple rows or columns, passing appropriate [GridLayoutOptions](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-grid#gridlayoutoptions10) when creating the grid. Use **irregularIndexes** and **onGetIrregularSizeByIndex** for grids with only **rowsTemplate** or **columnsTemplate**, and **onGetRectByIndex** for grids with both.

**Figure 4** Uneven grid layout

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/ZycmTDDvQ7S0KTR5drLBpg/en-us_image_0000002568764341.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061934Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=72DBF7CBF9182461B714AB6A2A1E2AC1A6374ADDF5DE4F4F26097740327E0089)

A common application with an uneven grid layout is the calculator. As shown in the following figure, the **0** key spans the first and second columns, and the **\=** key spans the fifth and sixth rows. For a grid layout created using the **Grid** component, the row and column numbers start from 0 and increase incrementally.

**Figure 5** Calculator

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/yqLnbSxLR_Kc2tWoacRJBQ/en-us_image_0000002537764616.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061934Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=2CCBCB446D95F8D7DCBE80FCAA9495C9F93174B6F519205D59669E0DD75219AF)

In the grid, use the **onGetRectByIndex** callback to return the array \[rowStart, columnStart, rowSpan, columnSpan\] to achieve a layout that spans rows and columns, wherein **rowStart** and **columnStart** indicate the start row and column numbers of the current element, and **rowSpan** and **columnSpan** indicate how many rows and columns the current element spans.

To make the **0** key span across the first and second columns, and the **\=** key span across the fifth and sixth rows, set **onGetRectByIndex** for **0** and **\=** as follows: for **0**, set **rowStart** and **columnStart** at **6** and **0**, and **rowSpan** and **columnSpan** at **1** and **2**; for **\=**, set **rowStart** and **columnStart** at **5** and **3**, and **rowSpan** and **columnSpan** at **2** and **1**.

layoutOptions: GridLayoutOptions = {
  regularSize: \[1, 1\],
  onGetRectByIndex: (index: number) => {
  // ···
    if (index = = key1) { // key1 is the index of the 0 key.
      return \[6, 0, 1, 2\];
    } else if (index == key2) { // key2 is the index of the = key.
      return \[5, 3, 2, 1\];
    }
    // ···
    // Here, you need to return the positions of other items based on the specific layout.
  }
}
// ···
Grid(undefined, this.layoutOptions) {
  // ···
}
.columnsTemplate('1fr 1fr 1fr 1fr')
.rowsTemplate('1fr 1fr 1fr 1fr 1fr 1fr 1fr')

## Setting the Main Axis Direction

When neither the number nor proportion is set for rows and columns in a grid layout, you can use the [layoutDirection](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-grid#layoutdirection8) attribute to set the main axis direction and thereby specify the arrangement mode of child components. In addition, you can use the [minCount](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-grid#mincount8) and [maxCount](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-grid#maxcount8) attributes to restrict the number of grid cells along the main axis.

**Figure 6** Main axis direction

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/bA7dtoBKT4OktDxhqmA76Q/en-us_image_0000002537924556.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061934Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=C9AF3C0BCDD4516DAE1D54C329E2050338D14DF5CAA72A1A0985E61AF9BE53A3)

When **layoutDirection** is set to **Row**, child components are arranged from left to right. When a row is full, a new row is added. When **layoutDirection** is set to **Column**, child components are arranged from top to bottom. When a column is full, a new column is added. In this example, the **maxCount** attribute is set to **3**, indicating that the maximum number of grid cells displayed along the main axis is 3.

Grid() {
  // ···
}
.maxCount(3)
.layoutDirection(GridDirection.Row)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/wxYzK554TfGsUoO05YtXPA/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061934Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=DB0B6FD5F413015DF10CCC4B0B4A02864E33E2E780D208E529264C72E3E81F33)

-   The **layoutDirection** attribute takes effect only when **rowsTemplate** and **columnsTemplate** are not set. In this case, child components are arranged in the direction set by **layoutDirection**.
-   When only **rowsTemplate** is set, the main axis of the grid runs in the horizontal direction, and the cross axis runs in the vertical direction.
-   When only **columnsTemplate** is set, the main axis of the grid runs in the vertical direction, and the cross axis runs in the horizontal direction.

#### Displaying Data in a Grid Layout

The grid layout organizes its internal elements in two-dimensional layout mode, as shown in the following figure.

**Figure 7** General office services

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/vqPeEg23QvKDHzjFyWBYdg/en-us_image_0000002568684333.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061934Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=D6E9611ED406AF9D0383ABDDD47FF133BC2778E8AED7EB0B1293794187FBD54F)

The **Grid** component can display a group of **GridItem** child components in two-dimensional layout mode.

Grid() {
  GridItem() {
    // The value in the app.string.Meeting resource file is 'Conference'.
    Text($r('app.string.Meeting'))
    // ···
  }

  GridItem() {
    // The value in the app.string.Check\_in resource file is 'Vote'.
    Text($r('app.string.Check\_in'))
    // ···
  }

  GridItem() {
    // The value in the app.string.Voting resource file is 'Sign-in'.
    Text($r('app.string.Voting'))
    // ···
  }

  GridItem() {
    // The value in the app.string.Printing resource file is 'Print'.
    Text($r('app.string.Printing'))
    // ···
  }
}
// ···
.rowsTemplate('1fr 1fr')
.columnsTemplate('1fr 1fr')

For multiple **GridItem** components with similar content structures, you are advised to nest them in **ForEach** statements to reduce repeated code.

@Entry
@Component
export struct DataInGrid {
// ···

  @State services: Array<string> = \[
    // The value in the app.string.Meeting resource file is 'Conference'.
    this.context!.resourceManager.getStringSync($r('app.string.Meeting').id),
    // The value in the app.string.Check\_in resource file is 'Vote'.
    this.context!.resourceManager.getStringSync($r('app.string.Check\_in').id),
    // The value in the app.string.Voting resource file is 'Sign-in'.
    this.context!.resourceManager.getStringSync($r('app.string.Voting').id),
    // The value in the app.string.Printing resource file is 'Print'.
    this.context!.resourceManager.getStringSync($r('app.string.Printing').id)
  \];
// ···

  build() {
    // ···
      Column() {
        // ···
          Grid() {
            ForEach(this.services, (service: string) => {
              GridItem() {
                Text(service)
              }
            // ···
            }, (service: string): string => service)
          }
          .rowsTemplate(('1fr 1fr') as string)
          .columnsTemplate(('1fr 1fr') as string)
        // ···
      }
    // ···
  }
}

#### Setting the Gap Between Rows and Columns

The horizontal spacing between two grid cells is called row spacing, and the vertical spacing is called column spacing, as shown in the following figure.

**Figure 8** Row spacing and column spacing

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/oaldoNdsQbugOOUM4d7i0g/en-us_image_0000002568764343.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061934Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=0812A66D1FBF1A3FE9701F91B739E36B7A7F49E587E36664C6F47041D6607E8E)

To configure the row and column spacing of a grid layout, use the [rowsGap](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-grid#rowsgap) and [columnsGap](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-grid#columnsgap) attributes of the **Grid** component. In the calculator shown in Figure 5, the row spacing is 15 vp, and the column spacing is 10vp.

Grid() {
  // ···
}
.columnsGap(10)
.rowsGap(15)

#### Building a Scrollable Grid Layout

The scrollable grid layout is often used on the file list, product list, video list, and similar pages, as shown in the following figure. When only the number or proportion is set for rows and columns, that is, only the **rowsTemplate** or **columnsTemplate** attribute is set, the elements in the grid are arranged in the configured direction. When the content goes beyond the display area, the grid can be scrolled.

**Figure 9** Horizontal scrollable grid layout

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/J59ckM4zShmFWrnA1oqluw/en-us_image_0000002537764618.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061934Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=7205345C287C3429E451C1D23DC3FDAA7561826F0C9D4D6D4AC0000FAC345DAD)

If **columnsTemplate** is set, the grid scrolls vertically. If **rowsTemplate** is set, the grid scrolls horizontally.

In the horizontal scrollable grid layout shown in the preceding figure, **rowsTemplate** is set but **columnsTemplate** is not. When the content exceeds the width of the grid, the grid can scroll horizontally to display the content outside of the display area.

@Entry
@Component
export struct ScrollableGrid {
  // ...
  @State services: Array<string> = \[
    // The value in the app.string.Live\_Streaming resource file is "Live streaming."
    this.context!.resourceManager.getStringSync($r('app.string.Live\_Streaming').id),
    // The value in the app.string.Imported resource file. In this example, the value of the resource file is "Import."
    this.context!.resourceManager.getStringSync($r('app.string.Imported').id)
    \];
  // ...
  build() {
    // ...

      Column({ space: 5 }) {
        // ...

          Grid() {
            ForEach(this.services, (service: string, index: number) => {
              GridItem() {
              }
              .width('25%')
            }, (service: string): string => service)
          }
          .rowsTemplate('1fr 1fr') // Set only the rowsTemplate attribute. When the content exceeds the display area of the grid, the grid can be scrolled horizontally.
          .rowsGap(15)

          // ...
        }
      }
      // ...
}

#### Controlling the Scrolling Position

Similar to the Back to top button in a list layout, the feature of controlling the scrolling position is commonly used in the grid layout, for example, page turning in the calendar application, as shown below.

**Figure 10** Page turning in the calendar application

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/ltRzF9IQTdizEcF15NO3XA/en-us_image_0000002537924558.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061934Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=65C7BAE33DD72679FF438B39F9B159D0B910FAEC3EC5B6F7E81E3B132FCB3174)

When the **Grid** component is initialized, it can be bound to a [Scroller](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-scroll#scroller) object for scrolling control. In this example, the [scrollPage](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-scroll#scrollpage9) API of the **Scroller** object is used to turn pages.

private scroller: Scroller = new Scroller();

On the calendar page, when a user clicks the **Next** button, the application responds to the click event by setting the **next** parameter in the **scrollPage** API to **true** to scroll to the next page.

Column({ space: 5 }){
  Grid(this.scroller) {
    // ...
  }
  .columnsTemplate('1fr 1fr 1fr 1fr 1fr 1fr 1fr')
  // ...
  Row({ space: 20 }) {
    // The value in the app.string.Previous\_Page resource file is "Previous."
    Button($r('app.string.Previous\_Page'))
      .onClick(() => {
        this.scroller.scrollPage({
          next: false
        });
      })
    // The value in the app.string.Next\_page resource file is "Next."
    Button($r('app.string.Next\_page'))
      .onClick(() => {
        this.scroller.scrollPage({
          next: true
        });
      })
  }
}

#### Adding an External Scrollbar

To add an external scrollbar to a [Grid](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-grid) component, you can use the [ScrollBar](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-scrollbar) component. By binding both the **Grid** and **ScrollBar** components to the same [Scroller](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-scroll#scroller) object, you can ensure they stay synchronized.

1.  Create a [Scroller](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-scroll#scroller) object named **gridScroller**.
    
    private gridScroller: Scroller = new Scroller();
    
2.  Bind the **gridScroller** object to the **Grid** component using the [scroller](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-grid#apis) parameter.
    
    // Use gridScroller to initialize the scroller parameter to bind it with the Grid component.
    Grid( this.gridScroller) {
    // ···
    }
    
3.  Bind the **gridScroller** object to the **ScrollBar** component using the [scroller](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-scrollbar#scrollbaroptions) parameter.
    
    // Use gridScroller to initialize the scroller parameter to bind it with the ScrollBar component.
    ScrollBar({ scroller: this.gridScroller })
    

**Figure 11** External scrollbar of the Grid component

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/rUUguut-S8WCFxHccEVGoA/en-us_image_0000002568684335.gif?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061934Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=D9B34B7C9248415C896A0F32E724F9F2EBA44ED0C0AFA98AC52AFA8825576B2B)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e/v3/YCg3uzoQT5CKSxYO-FFKBQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061934Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=D15873A21AE18158704F215660155476665D9504A0C684E46A24411D0D75EBC5)

-   The [ScrollBar](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-scrollbar) component can also be used with other scrollable components such as [ArcList](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-arclist), [List](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-list), [Scroll](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-scroll), and [WaterFlow](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-waterflow).
-   On devices with circular screens, you can use the [Grid](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-grid) component with the [ArcScrollBar](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-basic-components-arcscrollbar) component to add an arc scrollbar to your grid layout. For details, see [Adding an External Scrollbar: ArcScrollBar](../creating-an-arc-list-arclist-recommended-for-circular-screens/document.md#adding-an-external-scrollbar-arcscrollbar).

#### Performance Optimization

Just as [LazyForEach](../../ui-paradigm-rendering-control/foreach-rendering-repeated-content/document.md) is recommended for [handling a long list](../creating-a-list-list/document.md#handling-a-long-list), [LazyForEach](../../ui-paradigm-rendering-control/lazyforeach-lazy-data-loading/document.md) is recommended for a scrolling grid layout when a large number of grid items are involved.

For details about the implementation of on-demand loading optimization, see the example in [LazyForEach](../../ui-paradigm-rendering-control/lazyforeach-lazy-data-loading/document.md).

When the grid is rendered in lazy loading mode, to improve the grid scrolling experience and minimize white blocks during grid scrolling, you can use the [cachedCount](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-grid#cachedcount) attribute of the **Grid** component. This attribute sets the number of grid items preloaded outside of the screen and is valid only in [LazyForEach](../../ui-paradigm-rendering-control/lazyforeach-lazy-data-loading/document.md).

Specifically, the number of the grid items to cache before and after the currently displayed one equals the value of **cachedCount** multiplied by the number of columns. Grid items that exceed the display and cache range are released.

Grid() {
  LazyForEach(this.dataSource, () => {
    GridItem() {
    }
  })
}
.cachedCount(3)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/-XT2yZQTRea7Md78jGSEAQ/note_3.0-en-us.png?HW-CC-KV=V1&amp;HW-CC-Date=20260410T061934Z&amp;HW-CC-Expire=86400&amp;HW-CC-Sign=C53F8F41B3FA02DD55CE2BF3C8346838E9471AB1357CB61C613403572D0A6041)

A greater **cachedCount** value may result in higher CPU and memory overhead of the UI. Adjust the value by taking into account both the comprehensive performance and user experience.

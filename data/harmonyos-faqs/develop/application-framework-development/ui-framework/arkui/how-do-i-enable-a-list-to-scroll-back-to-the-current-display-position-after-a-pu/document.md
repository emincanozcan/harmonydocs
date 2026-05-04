# How do I enable a list to scroll back to the current display position after a pull-to-refresh operation?

**Answer**

How can the **List** component be made to stay in the position of the first visible element after a pull-to-refresh operation?

**Solution**

Add a scroller controller to the **List** component to jump back to the original position using **this.scroller.scrollToIndex**. The sample code is as follows:

@Entry
@Component
struct RefreshDemo {
  @State isRefreshing: boolean = false;
  @State arr: String\[\] = \['0', '1', '2', '3', '4', '5', '6', '7', '8', '9', '10'\];
  // Used to control the scrolling position of the list and maintain consistency of the view after refreshing
  private listScroller: Scroller = new Scroller();

  build() {
    Column() {
      Refresh({ refreshing: $$this.isRefreshing }) {
        List({ scroller: this.listScroller, space: 10 }) {
          ForEach(this.arr, (item: string) => {
            ListItem() {
              Text(item)
                .width('100%')
                .height(100)
                .textAlign(TextAlign.Center)
                .backgroundColor(Color.Grey)
            }
          }, (item: string) => item)
        }
        .onScrollIndex((first: number) => {
          console.info(first.toString());
        })
        .width('100%')
        .height('100%')
      }
      .onRefreshing(() => {
        setTimeout(() => {
          this.isRefreshing = false;
        }, 2000)
        let originalCount = this.arr.length;
        this.arr.unshift('11');
        this.arr.unshift('12');
        this.listScroller.scrollToIndex(this.listScroller.scrollToIndex(this.arr.length - originalCount));
      })
    }
  }
}

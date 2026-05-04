# @performance/tabs-on-change-check

When setting tab transition animations in the **Tabs** component, prioritize the **onAnimationStart** event over **onChange**. Using **onChange** may delay the animation effect, as it is triggered after the tab switching is completed.

#### Rule Configuration

// code-linter.json5
{
  "rules": {
    "@performance/tabs-on-change-check": "suggestion",
  }
}

#### Options

This rule is not configurable.

#### Example of Correct Code

@Builder
TabBuilder(id: number, index: number) {
  Column() {
    Text(this.tabBarArray\[id\].name)
      .fontColor(this.currentIndex === index ? this.selectedFontColor : this.fontColor)
  }
  .alignItems(HorizontalAlign.Start)
}
build() {
  Tabs({ barPosition: BarPosition.Start }) {
    ForEach(this.tabBarArray, (tabsItem: NewsTypeModel, index: number) => {
      TabContent() {
      }.tabBar(this.TabBuilder(xx, xx))
    }, (item: NewsTypeModel) => JSON.stringify(item));
  }
  .onAnimationStart((\_index: number, targetIndex: number, \_event: TabsAnimationEvent) => {
    this.currentIndex = targetIndex;
  })
}

#### Example of Incorrect Code

@Builder
TabBuilder(id: number, index: number) {
  Column() {
    Text(this.tabBarArray\[id\].name)
      .fontColor(this.currentIndex === index ? this.selectedFontColor : this.fontColor)
  }
  .alignItems(HorizontalAlign.Start)
}
build() {
  Tabs({ barPosition: BarPosition.Start }) {
    ForEach(this.tabBarArray, (tabsItem: NewsTypeModel, index: number) => {
      TabContent() {
      }.tabBar(this.TabBuilder(xx, xx))
    }, (item: NewsTypeModel) => JSON.stringify(item));
  }
  .onChange((\_index: number) => {
    this.currentIndex = \_index;
  })
}

#### Rule Set

plugin:@performance/all

For details about how to configure Code Linter check rules, see [Running Code Linter](../../../running-code-linter/document.md).

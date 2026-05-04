# How do I track component data or state in the build process of custom components? For example, how do I add log tracking for state variables in the build?

Use the @Watch callback to listen for changes in state variables. If the callback function is executed, it indicates that the UI using the state variable will be re-rendered during the next VSync signal.

The code snippet is as follows:

@Component
struct TotalView {
  @Prop @Watch('onCountUpdated') count: number = 0;
  @State total: number = 0;
  // @Watch callback
  onCountUpdated(propName: string): void {
    this.total += this.count;
  }

  build() {
    Text(\`Total: ${this.total}\`)
  }
}

@Entry
@Component
struct CountModifier {
  @State count: number = 0;

  build() {
    Column() {
      Button('add to basket')
        .onClick(() => {
          this.count++;
        })
      TotalView({ count: this.count })
    }
  }
}

**Reference**

[@Watch and Custom Component Update](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/arkts-watch#watch-and-custom-component-update)

# How does this of a function in an object point to the outer layer?

You can use the arrow function for this purpose. The sample code is as follows:

interface T {
  start: () => number
}
@Component
struct PointingOuterLayer {
  @State num: number = 1
  obj: T = {
    start: () => {
      return this.num
    }
  }

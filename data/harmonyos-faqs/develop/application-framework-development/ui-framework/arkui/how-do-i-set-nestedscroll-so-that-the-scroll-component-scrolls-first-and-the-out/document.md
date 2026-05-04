# How do I set nestedScroll so that the Scroll component scrolls first, and the outer scrolling container scrolls after the Scroll component scrolls to the edge?

**Question**

The **Scroll** component is nested in an outer scroll container. How do I set the nestedScroll to implement that the Scroll component scrolls first and then the outer scroll container after reaching the top or bottom?

**Solution**

You can use the following configuration solution:

**nestedScroll** attribute to the [NestedScrollMode.SELF\_FIRST](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-appendix-enums#nestedscrollmode10) type to achieve this effect.

**NestedScrollMode.SELF\_FIRST** indicates that the scroll component scrolls first, and then the parent component scrolls when the edge is reached.

**Reference**

[Using the nestedScroll Attribute](https://developer.huawei.com/consumer/en/doc/harmonyos-guides/web-nested-scrolling#using-the-nestedscroll-attribute)

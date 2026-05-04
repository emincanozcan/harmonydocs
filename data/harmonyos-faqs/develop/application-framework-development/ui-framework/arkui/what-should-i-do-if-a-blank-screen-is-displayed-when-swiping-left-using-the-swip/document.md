# What should I do if a blank screen is displayed when swiping left using the Swiper component?

Because the **isShown** of [cachedCount](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-container-swiper#cachedcount15) is set to **true**, preloaded nodes are drawn. When the number of cached nodes is greater than the number of child components contained in the Swiper, the blank content is rendered in the right node tree. As a result, a blank node is displayed when swiping to the left. To solve this problem, set the **isShown** of **cachedCount** to **false**.

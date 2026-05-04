# How do I correctly call the queryNavDestinationInfo API in the Navigation component when it returns undefined?

**queryNavDestinationInfo()** starts searching upward from the parent component of the current component, excluding sibling components, and returns upon finding the first **NavDestination**. If the query is performed in the custom component where NavDestination is located, **undefined** is returned.

For details, see [queryNavDestinationInfo](https://developer.huawei.com/consumer/en/doc/harmonyos-references/ts-custom-component-api#querynavdestinationinfo).

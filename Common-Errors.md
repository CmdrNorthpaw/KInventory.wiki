Here are some common errors that you may encounter using KInventory, and how to work around them.

### UnsupportedOperationExtension

When working with the `DefaultedList`s that Minecraft generally uses to store the `ItemStack`s in inventories, you may encounter an `UnsupportedOperationException`. This happens because Kotlin (quite rightly) sees `DefaultedList` as a list, and tries to be helpful and add its own functions to be run on a list. The problem is that these conflict with `DefaultedList`'s own functions, and throw this error.

The solution is to use `DefaultedList<E>.set()`, which is identical to `add()` except it returns the element that you set. However, it crucially doesn't shadow a Kotlin method, so you can use it without causing an error.
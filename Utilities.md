Aside from the inventory serialization, I've added a couple of utilities to KInventory to help with Inventory manipulation. Here they are:

## DefaultedList.setAll()
If you've read the [Common Errors page](https://github.com/CmdrNorthpaw/KInventory/wiki/Common-Errors) you'll know about Kotlin's unfortunate incompatibility with Minecraft's `DefaultedList`. `setAll()` is an extension function that allows you to easily add multiple elements to a `DefaultedList` without fear of an error. It functions identically to `List.addAll()` but, as previously mentioned, won't crash, and it also returns the elements that you set.

## Inventory.items
In what is perhaps a grave oversight, your standard inventory does not offer a way to retrieve all the items stored in it. This extension property fixes that.
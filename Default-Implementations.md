As well as giving you the tools to serialize your own inventories, KInventory provides a few default serializable inventories for you to mess around with.

## SerializableSimpleInventory

As the name suggests, this class is a serializable version of Minecraft's `SimpleInventory`, which is used for ender chests, among other things. It's very easy to call, just pass in a `List<SerializableItemStack>`:

```kotlin
val simpleInventory = SerializableSimpleInventory(listof<SerializableItemStack>())
```

However, the recommended way of creating this class is using the extension function on `SerializableSimpleInventory`, like so:

```kotlin
val simpleInventory = SimpleInventory(/*...*/).serializable()
```

## SerializableDoubleInventory
This is a serializable version of `DoubleInventory`. While it can be automatically converted to a `DoubleInventory` (like every other `SerializableInventory`), it's unique among the default implementations in that you can't automatically get a `SerializableDoubleInventory` from a `DoubleInventory`. This is because `DoubleInventory` doesn't provide typing information about what inventories it contains beyond the fact that they implement `Inventory`, so aside from trial and error there's no way to reliably find the `SerializableInventory` version of the inventories in it. To create a `SerializableDoubleInventory`, you should instead create the two serializable inventories separately, then use the constructor to make a double inventory.

```kotlin
val firstInventory = SimpleInventory(/*...*/).serializable()
val secondInventory = SimpleInventory(/*...*/).serializable()

val doubleInventory = SerializableDoubleInventory(firstInventory, secondInventory)
```

It's worth noting that in a double inventory, the `items` property is a combination of all the items in both inventories.

## SerializablePlayerInventory

`SerializablePlayerInventory` represents a `PlayerEntity`'s inventory. Aside from the regular list of items (which on the player includes the hotbar and the main inventory but not the armour or the off-hand), the class contains a list of the armour the player is wearing, the stack in the off-hand (if any) and the UUID of the owner. 

Because of the player's unique existence on both the client and server (unique among having an inventory anyway), the design of `SerializablePlayerInventory` has had to be a bit weird by design. I've made it a *sealed class*, which is an abstract class where all subtypes of that class are known at runtime. In practice, what this means is that the class can have subtypes, but only within KInventory.  The user can't make them. There are two different kinds of serializable player inventories: `SerializableClientPlayerInventory` and `SerializableServerPlayerInventory`. The one you should use differs depending on whether you're running on the logical client or the logical server, and I've used `@Environment` annotations to hopefully enforce that rule. The only thing that differs between each class is the way they fetch `player`, which represents the `PlayerEntity?` who owns this inventory.

* **SerializableServerPlayerInventory:** `player` is a `ServerPlayerEntity?` It will be null if the server hasn't finished startup, or if that player isn't online.

* **SerializableClientPlayerInventory:** `player` is a `ClientPlayerEntity?` It will be null if the player is not currently logged into a world.

To get an instance of `SerializableServerPlayerInventory` or `SerializableClientPlayerInventory`, I recommend using the `PlayerInventory.serializable()` extension function from `SerializablePlayerInventory`. It can detect whether the code is running on the client or server, and return the appropriate serializable player inventory. You can also just construct the class manually.
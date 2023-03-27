Here we list all the classes with built-in support and how to add support to a class.

Built-in Supports:
* primitive type: `int`, `boolean`, `Integer`, `String`, ...
* enum type
* NBT
* FriendlyBuf
* UUID
* ResourceLocation
* ItemStack
* FluidStack(ldlib)
* BlockPos
* Size
* Position
* IGuiTexture
* Array: T[] value.... (if T is support)
* Collection: Set<T>, List<T>.... (if T is support)
* ITagSerializable: if class inherits from `ITagSerializable` it can also be synced/persisted but it should be a `final` field.
* IManaged: if class inherits from `IManaged` it can also be synced/persisted but it should be a `final` field. Besides, syndata annotations in Imanaged can also be handled.



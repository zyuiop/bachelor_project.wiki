Engine extensions
=================

Not everything can be scripted using the built in levels, and you might be tempted to add, for example, your own item types. Here is a sneak peak about how you can tweak the engine to suit your needs.

## Adding item and lock types

Item and lock types are the easiest customizable parts of the engine. A lock type is a subclass of the `ch.epfl.lara.engine.game.items.locks.Lock` class, while an item type is a subclass of the `ch.epfl.lara.engine.game.items.Interactable` class.

Once you have implemented your lock or item, you should register it against the `LevelParser`. It's usually done in the `Game` class. 

- Register an item: `registerItemType(name: String)(builder: Map[String, String] => Interactable`
- Register a lock: `registerLockType(name: String)(builder: (Interactable, Map[String, String]) => Interactable)`. The first argument to the builder function is the underlying `Interactable` (previous lock or actual item). You usually need it to construct a lock.

### Locks

`Lock` defines multiple methods you have to implement.

#### `isLocked(state: CharacterState): Boolean` (mandatory)

This method takes a `CharacterState`, corresponding to the character trying to access the lock, and returns a boolean, indicating whether or not the lock is open for this character.

#### `interactLocked(state: CharacterState): Int` (mandatory)

This method is called when a character tries to interract with the item while it's locked (`isLocked` is `true`). Usually, this is where you display a message, or trigger some interaction with the lock (like entering a code). It must return the time (in ticks) the interaction took.

#### `interactUnocked(state: CharacterState): Int` (optional)

This method is called when a character tries to interract with the item while it's unlocked (`isLocked` is `false`). It must return the time (in ticks) the interaction took. Usually, this will just call `interact` on the underlying item.

### Items

`Interactable` defines one method you have to implement.

#### `interact(state: CharacterState): Int` 

This method is called every time a character `uses` the item. It should compute the interaction and return the time it took.

### Useful traits

Sometimes, you want your locks or items to have a more complex behaviour. Here are some traits you can use to enable that.

#### Enable multiple commands interactions: `ComplexInteractable`

Sometimes, a single interactions is not enough. For example, when you interact with an inventory, you need to use multiple commands, and a single turn interaction doesn't allow that. The `ComplexInteractable` trait automatically registers multiple command handlers when the player first interacts with your item, and then unregisters them when he stop interacting (using `leave`, `quit`...).

You must implement the `printOpen` and `printClose` methods that print a message to the character when he starts and stop interacting with the item or lock.

To handle a custom command, simply call `handle(words: String*)(action: (CharacterState, Array[String]) => Int)` in the body of your class. (See `ch.epfl.lara.engine.game.actions.ActionInterceptor` for documentation.)

If you mix the trait in, for example with a Lock, and want to enable the registration behaviour, you'll have to call `ComplexInteractable`'s `interact` method.

#### Enable inventory commands: `InventoryInterceptor` 

This trait is usually mixed with `ComplexInteractable`. It provides a few commands to interact with inventories. You have to implement all the inventories features on your own, but an easy way of doing that is by delegating calls to an actual inventory implementation like `Inventory`.

#### Allow characters to pick up the item: `Storable`

This trait allows players to take the item. The players will have to pick the item to be able to use it if you put it in an inventory. If you don't, they won't be able to pick it up as it will be part of the room.

## Adding other entities

If you want to add new entities, you will at some point have to add them to the level parser. It's quite easy to understand, and is located in `ch.epfl.lara.engine.game.data.LevelParser`.




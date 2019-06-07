Writing your own levels
=======================

Before writing your own levels, please make sure that you are up to date with the engine concepts and understand them well.

## File structure

All the levels are in the `data` folder.
Each level has its own folder, named `level-<i>` where `i` is the position of the level (level 1, level 2, ...).
A level directory contains multiple `.txt` files, that will all be parsed at once as a single long file.

## File content

The file syntax is quite simple. Usually, you define some kind of entity with its properties, using the following syntax:

```
[someEntity]

key = "value"
intKey = 12

listKey.0 = "A value"
listKey.1 = "an other value"

mapKey.hello = "World"

inventory.item = 12
```

The entities keys syntax is simple. The name of the key is always provided in the description of the entity, down below. If you need to define sub-keys (for example, for maps), you can separate them using `.`. You can also have keys containing spaces, but in that case you have to wrap them using &#96;. 

The properties are of multiple types:
 - Simple litteral (string): it can be defined in three ways
     - Int litteral: an int value. Example: `key = 12`
     - String litteral: a string value, wrapped in quotes. Example `key = "value"`
     - Long string litteral: a string value, wrapped in triple quotes. Example `key = """A value with "quotes" in it!\nAnd multiline, also."""`
 - List: a list is just a collection of strings. It works with a prefix, which is the key of the list. For example, if the key of the list is `list`, values will have keys `list.0`, `list.1`, and so on. The part after the prefix doesn't have to be consecutive. Example:
   ```
   list.0 = "Value"
   list.1 = """Other value"""
   list.5 = 1
   ```
 - Map: a map is a collection of strings, with a key that has meaning. It has a prefix, which is the key of the map. For example, if we have a map `map` with keys `name`, `description` and `date of birth`, it will look like this:
   ```
   map.name = "John Doe"
   map.description = "A surgeon"
   map.`date of birth` = "12/01/1978"
   ```
 - Inventory: a special map, where keys are interpreted as item names, and values as quantities.

There is, however, a special type of property: the program. A program is defined as follow:

``` 
[programStart]

...The content of the program...

[programEnd]
```

## Entities types

A level contains multiple types of entities, some of them being mandatory.

### `level`

It **MUST** be provided **EXACTLY ONCE**.

- `name` (string): The name of the level
- `currency` (string): The item that will be used as a currency 
- `levelFailure` (string): The conditions for the level to fail
- `levelSuccess` (string): The conditions for the level to succeed
- `startTime` (int): The item that will be used as a currency 
- `startText` (opt list): A text that will be printed when the level begins 
- `endText` (opt list): A text that will be printed when the player successfully completes the level
- `image` (opt string): the path to an image, relative to the program, that should be displayed in the level. You should not put the image in a level directory.

The conditions syntax is the same than in programs. See [Programming](https://github.com/zyuiop/bachelor_project/wiki/Programming-characters) for more details on this, as well as the available environment for you to use.

### `player`

It **MUST** be provided **EXACTLY ONCE**.

- `room` (string): The id of the room in which the player will spawn
- `inv` (inventory): The items that the player inventory contains at the begining of the level. 

### `doortype`

- `name` (string): the name of the doortype (eg: door, stairs, portal, ...)
- `leftToRight` (list): the messages to print when the player goes from the left side of the door to the right side. If multiple messages are provided, one is picked at random each time.
- `rightToLeft` (opt list): same, but in the other direction. If no message is provided, `leftToRight` is used instead.

### `room`

- `id` (string): the identifier of the room, to use with doors and characters position for example
- `name` (string): the name of the room, that will be displayed to the user
- `ambient` (string): the ambient text, to print when the player enters the room
- `inv` (inventory): the items located on the floor of the room

A room can also contain multiple items. An item is something the characters can interact with.

#### `item`

- `type` (string): the type of item (see below)
- `position` (string): the position of the item in the room (Center or a cardinal orientation: South, East, ...) (optional for `book` and `descriptive`)
- `name` (string): the name of the item, displayed to the player and used internally in programs

Depending on the type, there are more properties:
- `type == inventory`: the item will be an inventory holder (a cupboard, ...)
    - `inv` (inventory): the content of the held inventory
- `type == switch`: the item will be a switch, meaning an item that changes state when one interacts
    - `states` (list): all the states this switch can have, in order (if you have 4 states, transitions will always be 1 -> 2 -> 3 -> 4 -> 1 -> 2 ...). 
    - `transitions` (map): the messages displayed when the state changes. The values should be the text displayed when the switch takes the key state.
    - `id` (string): an id for the item, used in programs to find it easily. It should be unique.
    - `time` (optional int): the time (in seconds) it takes to use the switch¨
    - `infinite` (opt boolean, default true): if true, when the switch reaches its last state, it can go back to the first one
- `type == descriptive`: the item will simply show a text when used
    - `time` (optional int): the time (in seconds) it takes to use the switch
    - `lore` (string): the text to print when the item is used
- `type == book`: the item will show texts when used, depending on the page the user wants to read
    - `pages` (map): the text of each page (the key is the name of the page)
- `type == door`: the item will allow the player to move in an other room (you can also use the dedicated `[door]` top level entity)
    - `target` (string): the id of the room this door leads to
    - `description` (opt list): the string that will be printed when the player uses the door. If multiple strings are provided, one will be picked at random each time.

The `book` item is also a pickable item. It means you can pick it, but for that it needs to be stored in an inventory. The pickable registry works in such a way that if a special pickable has been defined (for example, a book), the next times an item with the same name will be declared in an inventory, it's actually the special one that will be used.

For example, if you want to create a book and put it in an inventory, you first have to declare the book item and THEN use it inside your inventory.

The only exception is for rooms. In a room, the lookup for the room inventory is done after all items in the room have been declared, so it means you can declare your `book` in the room and still have it in the room inventory.

An other way to declare all these items would be to create an invisible and unreachable room at the beggining of the level to declare all the items you want to reuse before they can be stored in an inventory.

Finally, an item can be locked, meaning you can block it's usage unless some conditions are met. The way you do it is by declaring `[lock]` entities just after the item. Note that if you declare multiple locks under the same item, the last one will be the first one the user will see, and the first one will be the last the user will see (each lock locks the previous lock or item).

##### `lock` 

A lock restricts the access to an `item`.

- `type` (string): the type of the lock

Available types:
 - `type == lock`: a "physical lock", requiring interaction with the player that will enter a code to unlock it. When the player finds the code, the lock remains unlocked.
    - `name` (string): the name of the lock (example: `padlock`, `keypad`...)
    - `code` (string): the code the player needs to guess to open the lock
    - `helper` (opt. string): a message displayed to describe the lock, to restrain the field of code possibilities (example: `It has 6 digits`...)
    - `successMessage` (opt. string): a message printed when the player finds the code, just before accessing to the next lock or item.
    - `failMessage` (opt. string): a message printed each time the player enters a wrong code
 - `type == condition`: an invisible lock, that automatically opens when a condition is met. The lock is checked every time the player tries to use the item, meaning that if the condition is no longer met, the lock will close again.
   - `condition` (string): a program condition to open the door (a condition is an instruction that resolves as a boolean value, see programming guide)
   - `message` (string): the message to print to the player when the condition is not fulfilled. 
    
The conditions syntax is the same than in programs. See [Programming](https://github.com/zyuiop/bachelor_project/wiki/Programming-characters) for more details on this, as well as the available environment for you to use.

### `door`

A connexion between two rooms.

- `left` (string): the id of the room at the left of the door
- `right` (string): the id of the room at the right of the door
- `leftPos` (string): the position of the door in the left room (cardinal direction)
- `rightPos` (string): the position of the door in the right room (cardinal direction)
- `doorType` (string): the type of the door, defined via a `[doortype]` entity.
- `openCondition` (opt string): the condition to open the door, as in programs.

The conditions syntax is the same than in programs. See [Programming](https://github.com/zyuiop/bachelor_project/wiki/Programming-characters) for more details on this, as well as the available environment for you to use.

### `routine` 

A message that is printed regularly. 

- `start` (int): the time at which the routine should run for the first time
- `repeat` (int): at each interval (in seconds) the routine should run
- `message` (string): the message to print each time the routine runs

### `character`

A character in the game.

- `type` (string): the type of character (see beloew)
- `room` (string): the id of the room in which the character will spawn
- `position` (string, default Center): the position of the character in the room (Center or a cardinal orientation: South, East, ...)
- `name` (string): the name of the character, displayed to the player and used internally in programs
- `inv` (inventory): the inventory of the character

Types:
- `npc` / `ppc`: a programmable NPC that cannot (respectively can) be taken control of
  - `attr` (map): attributes to give to the character (can be set and read from programs, locks, and level conditions)
  - must be followed by a program block (defined before), to describe the behaviour of the program
- `invisible`: a programmable NPC that is invisible. The main difference with a standard NPC is that the `say` action sends system messages instead of sending actual messages, and that room movements are not sent to other characters. 
  - `attr` (map): attributes to give to the character (can be set and read from programs, locks, and level conditions)
  - must be followed by a program block (defined before), to describe the behaviour of the program
- `trader`: a NPC that trades items against the level currency
  - `price` (inventory): an inventory in which the items quantities actually represent the prices of the items. All the priced items must also be in the character inventory to be sold. 

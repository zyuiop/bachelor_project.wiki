How to play a game?
===================

The game should be provided with the engine, in the `data` directory.

## How does the game work?

The scenario of the game itself will depend on the distribution, as it's very easy to write your own game.
But the principles don't really change, so here are some basic building blocks of the game!

### Rooms and doors

When you move around in the game, you move around rooms, that are separated by doors. A room can contain different objects you can interact with (see the commands below to have more information about how you interact with things). It can also have items you can pick.

Doors, as well as objects in the room, can be **locked**. It can either be a proper padlock for which you (the player) will need to know the code) or a "virtual" lock, for which you (the character) will need to have the key (or activated the right button, or anything else).

### Inventories 

You, the character, as well as the rooms and some items, have _inventories_. An inventory is something that can contain items. For example, we can picture your character's inventory as his pockets. A cupboard's inventory is, well, the content of the cupboard, while the room's inventory is the floor of the room.

An inventory contains items, and all these items can be moved across inventories. Usually, you move items from your inventory to some other inventory, or the opposite. Sometimes, you may find items that are needed to complete the level!

### Characters

The last important bit of the game is the other characters. You are not alone in the world, and while playing you'll find a lot of other characters around. They can serve different purposes, have different routines, react to different events, but there is something sure: you'll need their help to complete the level. 

You can also take control of some of them, to solve some puzzles using what they have in their inventory, or their status, or their position, or anything that can involve a character. It's up to you to find out what you can do with them!

## Commands

To play the game, you have to explain what your character does. In practice, you send commands, and the game tells you what happens. There are a lot of commands, and they mostly correspond to usual actions you could try to do in this situation. A single command can be triggered by multiple words (for example, if you want to open a cupboard you could try both `open cupboard` and `use cupboard`). Here, we listed all the commands you can find in the game.

### Global commands

The following commands are the actions you can use everywhere in the game, no matter what you are interacting with.

 - **Move around:** `go`. This command is used to move from a room to an other, through a door. It is used this way: `go <direction>` (for example, `go west`). 
 	You can replace the word `go` by one of the following alternatives: `use door`, `take door`, `pass`, `climb`, `descend`, `move`, `walk`.
 - **Let time pass:** `wait`. This command allows you to just wait some time for things to happen. As there are characters that act periodically, it might sometimes be interesting to wait a bit. You can use this action just for that. Syntax: `wait <time in seconds>` (for example `wait 120` to wait for two minutes).
 - **Get the current time:** `time`. This command simply gives you the time in the game.
 - **Interact with something:** `use`. This command allows you to interact with stuff. Whether it's a cupboard, a computer, a switch or a book, you interact with objects around you using this command. Syntax: `use <object to use>` (for example, `use book`). It will try to use an item with that name in the room or in your inventory, if you can carry it (which is indeed the case for a book, but rarely the case for a cupboard...). Alternative keywords: `interact` and `open`.
 - **Get the content of your inventory:** `open inventory`. It will just display what you have in your inventory (your pockets, if you want).
 - **Talk**: `say`. This command is used to talk to other characters in the room. Some characters can understand what you say and be talked to, so you can use this command to talk to them! Usage: `say <whatever you want to say>`.
 - **Give items to a character**: `give`. This allows you to give an item in your inventory to an other character. He can refuse to take the item. Usage: `give <how many> <items> to <character>`, for example `give 5 peanuts to Doctor` or `give 1 screwdriver to the Mecanician`. The interpretation of this action allows for slight syntax variations (quantity is optional, for example, and you can prefix the character name with `the`). Other keyword: `send`.
 - **Reply to a request**: `accept` and `refuse`. When an other character wants to send you an item, he will send you a request you then need to accept or refuse, using the corresponding command. That's quite easy, actually!
 - **Take control of a character**: `control`. Did we mention that the character you play has the ability to control other characters? To do so, you just have to use `control <character name>`. For example, `control Doctor`. Note that not all characters can be controlled! Also, you cannot control a character while already controlling an other character. You first have to release the one you control!
 - **Release control of a character**: `leave` or `realease`. It just stops controlling a character. You indeed have to control a character to stop controlling it. Note that all the items you take while controlling a character stay in that character inventory! 

### Specific commands

Some commands are only available when you are interacting with an item, for example. The commands available depend on the item you are interacting with, but there is one that is available in all items:
- `close`, `quit` or `exit`: stops the interaction with the current item

It is in general called automatically when you try to do something you can't do, like walk away while using a computer.

#### Inventory and room commands

You will find these commands when you use an inventory item, like a cupboard (we love that example). Note that these commands are also available in a room, as the room is in itself an inventory (we call it the floor).
- **List the content of the inventory**: `list` (or `search`, `probe`). It just prints what items you can find in the inventory.
- **Put items from your inventory in the inventory**: `put` (or `drop`). It transfers items from your inventory to the currently open inventory (or the floor of the room). Syntax: `put [quantity] <item(s)>`. The quantity is optional. "a" can be used instead of 1.
- **Take items in your inventory**: `take` (or `pick`). It transfers items from the currently open inventory to your own inventory. The syntax is the same as for `put`.

#### Books commands

A book has multiple pages, you therefore need a command to see them.
- **List the pages**: `list` (or `contents`, `table`). It just prints a list of the available sections in the book.
- **Read a page**: `read` (or `go to`, `open`). It displays the provided page. Usage: `read <page>`.




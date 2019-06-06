Programming
===========

The NPCs are scripted using a custom DSL. The grammar of the language is:

```
    digit ::= ('0' | '1' | ... | '9')
    character ::= 'a' | 'b' | ... | 'z' | 'A' | ... | 'Z'
    intLitteral ::= digit+ | (digit digit ':' digit digit ':' digit digit)
    stringLitteral ::= ('"' [^"]+ '"') | ('"""' .+ '"""')
    booleanLitteral ::= 'true' | 'false'
    identifier ::= ((character | '_') (character | '_' | digit)*) | '`' [^`]+ '`'
    
    Identifier ::= identifier ('.' identifier)*
    Litteral ::= stringLitteral | intLitteral | booleanLitteral | 'null'
    
    Operation ::= Value ('+' | '-' | '/' | '*' | '%' | '==' | '!=' | '<=' | '<' | '>=' | '>' | 'in' | '||' | '&&') Value
    Value ::= Identifier | Literal | Operation | '(' Operand ')' | '!' Operand
    
    Ite ::= 'if' '(' Value ')' Expr ('else' Expr)?
    While ::= 'while' '(' Value ')' Expr
    Do ::= 'do' ('now')? Value
    Set ::= Identifier ':=' Value
    Block ::= '{' Expr* '}'
        
    Expr ::= Ite | Do | Set | While | Block
    
    When ::= 'when' '(' Value ')' ('(' intLitteral ')')? Expr
    On ::= 'on' '(' identifier ('||' identifier)* ')' ('(' intLitteral ')')? Expr

    Program = Expr | When | On
    
```

You can also use a limited set of this syntax in **conditions** (for example, in locks or level success/failure conditions). In this case, the grammar is limited to a single `Value`, and it must resolve to a boolean.

Here is the details on what each of these commands do.

## Structure of a program

A program, at its top level, is composed of expressions, `when` blocks, and `on` blocks. `when` and `on`, also
refered to as interrupts, can only be at the top of the program. All other constructs mentioned in this guide can be 
inside blocks or other constructs.

## Trigger actions when conditions are met: `when`

A `when` block looks like this:
```
when (condition) {
  expr 1
  expr 2
  ...
}

when (condition) expr

when (condition)(10) {
  expr 1
  expr 2
  ...
}
```

The condition is a value that can be resolved to a boolean (see below for value resolution). If, on a given tick, this 
boolean is true, the expression is ran. 
The second, optional, parameter defines the priority of the block. If multiple `when` are true at the same tick, they 
will be scheduled in order, highest priority first.

## React to external events: `on`

A `on` block looks like this:
```
on (Event) {
  expr 1
  expr 2
  ...
}

on (Event) expr

on (Event)(10) {
  expr 1
  expr 2
  ...
}
```

The Event is the name of an event. You can react to multiple events at once by separating the event names with `||`. For
example, to react to both taking control and releasing control, you can write `on (TakenControl || ReleasedControl)`.

The second, optional, parameter defines the priority of the block. If multiple `on` react to the same event, they 
will be scheduled in order, highest priority first.

## Interrupts management for `on` and `when`

The script runner keeps a stack of running states. When a `on` or `when` expression runs, branching occurs. It means the
current execution state (including the current running expression and the expressions that still have to be executed) 
are saved and added on the top of the stack. A new state is then initialized with the `on` or `when` expression.

If multiple interrupts trigger, the program will branch multiple times.

Interrupts are scheduled in order of priority. Lowest priority gets scheduled first, so it means it's executed at the end.

## Execute multiple expressions

A program is, by itself, a block. It means it can contain multiple expressions. But if you want to execute multiple 
expressions inside an interrupt, or an if, for example, you'll need to wrap them in a block.

A block looks like this:
```
{
 expr 1
 expr 2
 expr 3
 ...
}
```

A block is considered as a single expression, that, when executed, splits in multiple expressions.

## Execute an expression only if a condition is met: `if`

An `if` block looks like this:
```
if (condition) {
  expr 1
  expr 2
  ...
} else {
  expr 1
  ...
}
```

The brackets are optional if you only run a single expression.

The else block is optional.

This construct executes the expression if the condition is met (evaluates to `true`). If not, it
executes the else block (if present) or does nothing (if not).

## Execute an expression as long as a condition is met: `while`

A `while` block looks like this:
```
while (condition) {
  expr 1
  expr 2
  ...
}
```

It executes all the expressions inside it as long as the condition evaluates to `true`. 
The condition is tested before executing the block, but if it is true all the block is executed
before testing the condition again.

When the condition is false, the program moves to the next expression.

## Make the character do things: `do`

A `do` expression looks like this:
```
do now "say hello"
do "say I am " + characters.me.name
do blocking "wait 10"
```
 
It takes a string value, the command, and runs it. A command takes some time to execute. If the `now` keyword
is present, this time will always be 0 (meaning the next expression will be executed the same tick). If not, the
NPC program is paused for `duration` ticks (where `duration` is the time it took to run the command). If the `blocking` keyword is present, the time will be spent as if the player did the action - meaning the player won't be able to do anything while a blocking command is in progress. If a command is both `now` and `blocking`, the program will continue immediately, but the player will still have to wait for the time the command took to play.

A paused program can still react to interrupts (`when` and `on` clauses). The pause time is actually part of the state, meaning that when the program branches, the pause time is set to 0 for the new branch but kept aside so that it can be recovered when coming back to the current branch.

## Set a variable to a value: `:=`

Example:
```
currentRoom := room.id
ready = true
nextMessage = "Hello !"
```

A `:=` operator sets a given identifier (left hand side) to a given value (right hand side).

The identifier must be writable. Currently, only attributes are writable.

## About values and conditions

Values were mentioned multiple times before. Here are a few things to know about them:
- There are multiple types of values: `integers`, `strings`, `booleans`, `sets` and `nulls`
    - `integers` are numbers. They can also be specified using a time construct: `hh:mm:ss` (evaluates to `hh * 3600 + mm * 60 + ss`)
    - `strings` are strings, specified using `"some text"` or `"""some text"""` if you need to be able to use the `"` character in your string
    - `booleans` are specified as `true` or `false`
    - `sets` are sets of values, they cannot be specified in the code but can be resolved
    - `nulls` represent the absence of value, they are specified as `null` in the code
- A condition is a value that evaluates to `boolean`

All operation results are values.
Here are all the operators and their effect:
- `int / int` evaluates to `int` the division of the left argument by the right argument
- `int * int` evaluates to `int` the product of the left argument by the right argument
- `int % int` evaluates to `int` the module of the left argument by the right argument
- `int + int` evaluates to `int` the sum of the left argument and the right argument
- `string|int + string` evaluates to `string` the concatenation of the left argument and the right argument
- `string + string|int` evaluates to `string` the concatenation of the left argument and the right argument
- `int - int` evaluates to `int` the difference of the left argument and the right argument

- `value == value` evaluates to `true` if the values are equal and `false` if not 
- `value != value` evaluates to `false` if the values are equal and `true` if not 
- `int <= int` evaluates to `true` if left <= right, `false` if not
- `int < int` evaluates to `true` if left < right, `false` if not
- `int > int` evaluates to `true` if left > right, `false` if not
- `int >= int` evaluates to `true` if left >= right, `false` if not
- `string|set in string|set` evaluates to `true` if left appears in right

- `boolean && boolean` evaluates to `true` if both left and right are true
- `boolean || boolean` evaluates to `true` if either left or right is true
- `! boolean` evaluates to `false` if the argument is `true`, and `true` if the argument is `false`

Identifiers (or "variables") are evaluated to values depending on the execution context (or environment).
Their type can be moving (example: "10" can be evaluated as both a string or an int).

## Execution context

The execution context can be seen as a tree. To access a given node, you will use the following syntax:
`first_node.second_node.leaf`.

Some node names contain spaces or special characters. You can refer to them using the \` character.
```first_node.`Space Node Name`.leaf```

Some nodes can be represented as lists. To access a given element in a list, use the following syntax:
```
list_node.`0`
```

You can indeed replace 0 with any index in the list.
If a given value doesn't exist, it will be resolved to `null`. Beware, as `null` values can cause the program to crash
if they are used in integer comparisons, for example. 

Also note that a node can also be interpreted as a list of its children. For example, if we have the following tree:
```
node
 |       |      |
leaf1  leaf2  child1
                |
              leaf3
```
Then `node` will resolve to a list with `leaf1`, `leaf2` and `child1`. Therefore, `"leaf1" in node` resolves to `true`, 
and `"leaf3" in node` resolves to false.

### Common pieces

Some node types are redundant in the environments. Here are their main properties:
- `inventory`: a node with one leaf per item in the inventory. The leaf value will be the amount available.
- `character`: represents a character in the game
     - `name` (`string`): the name of the character
     - `attributes`: a node with only leaves, that can be freely set. See the attributes as variables of a character.
     - `inventory` (`inventory`): the character inventory
     - `currentRoom` (`room`): the room the character is in
     - `currentPosition` (`string`): the current position of the character in the room (cardinal point)
     - `currentOpenInventory` (`list`): a list, containing either 0 or 1 inventory, corresponding to the inventory the character is interacting with
     - `activeRequests` (`list`): a list of `message`, the requests not yet answered
- `room`: a room in the game
     - `inventory` (`inventory`): the room inventory (the items on the floor, basically)
     - `id` (`string`): the identifier of the room
     - `name` (`string`): the name of the room
     - `ambient` (`string`): the ambient text of the room
     - `describe` (`string`): the complete description of the room
     - `switches`: a node containing a leaf for each switch in the room. The leaf contains the switch value, and not the switch itself.
- `message`: a signal sent between characters.
     - `__name` (`string`): the name of the message 
     - There are different types of `message`. Here is their names, that can be used for the `on` interrupt and compared with the `__name` property.
          - `TalkingMessage`: somebody in the room talked
               - `sentBy` (`character`): the character that sent the message
               - `content` (`string`): the message sent
          - `SystemMessage`: a message sent by the system (i.e. "The sun rises", ...)
               - `content` (`string`): the message sent
          - `RoomMovement`: somebody entered or left the room
               - `sentBy` (`character`): the character that entered or left
               - `entering` (`boolean`): if `true` the character entered the room, if `false` it left.
          - `TakenControl` or `ReleasedControl`: a player took/released control of this character
               - `sentBy` (`character`): the player who took/released control
          - `SwitchChangeState`: a switch in the room changed state
               - `switchId` (`string`): the id of the switch
               - `sourceState` (`string`): the previous state of the switch
               - `targetState` (`string`): the new state of the switch
          - `InventoryTradeRequest`: a trade request
               - `sentBy` (`character`): the character that sent the request
               - `target` (`character`): the character that received the request
               - `sentItems` (`inventory`): the items that `sentBy` wants to give to `target`
               - `requestedItems` (`inventory`): the items that `sentBy` wants `target` to provide
          - `TradeRequestResult`: the result of a trade request
               - `request` (`InventoryTradeRequest`): the initial request
               - `success` (`boolean`): `true` if the trade was accepted, `false` if it wasn't

The following nodes are present in all the environments
 
- `time` (`int`): the current day-time of the level, in seconds (0h00 maps to 0, 23h59:59 maps to 86'399 and is the
maximum value)
- `totalTime` (`int`): the total time of the level, namely all the seconds elapsed since the day 1 of the level at 0h00:00
- `state`: the state of the game _(some additional properties are not documented)_
     - `currency`: the item used as the currency in the game
     - `level`: the map _(some additional properties are not documented)_
        - `rooms`: a map of the rooms, where the key is the id of the room and the value is a `room`
     - `registry`: a registry of all the characters in the game
          - `player` (`character`): the player
          - `characters`: a list of all the characters in the game
 
### Character environment

- `characters`: a map of all the characters of the room. To access a given character, access `characters.characterName`.
    - `characters.me` is a shortcut to the current character
    - `characters.player` is a shortcut to the player, even if he is not in the room
- `room`: the room details
- all the attributes of the character are mapped directly to the top level
- if you are in a `on` block, the currently ran interrupt is in the `trigger` node and is a `message`.

### Condition environment

This environment runs all the conditions defined in the level files (success, failure, door opening).

- `characters`: a map of all the characters of the game. To access a given character, access `characters.characterName`.
    - `characters.player` is a shortcut to the player
- `rooms`: a map of all the rooms of the game. To access a given room, access `rooms.idOfTheRoom`

If the condition is relative to a lock, the character trying to open the lock is mapped to `self`. The same thing applies for room opening conditions.
    
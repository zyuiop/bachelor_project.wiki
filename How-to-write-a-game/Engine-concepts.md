Engine concepts
===============


The engine was made to allow anyone to write their own games with little code. It has a few important components.

## The levels

A game is made of multiple levels. When the player plays the game, he first plays the first level, then the second, than
the third, and etc until there is no more level to play.

When a level start, all the characters of the level are instantiated and spawned, and the clock starts ticking. The player
is presented with a small message, providing him the context and the situation.

The level defines two conditions: the success condition, and the failure condition. These conditions are evaluated after 
each player turn. If the success condition is met, then the game moves to the next level, after displaying a success text
to the player. If the failure condition is met, however, the level restarts from the beggining, and the player has to find 
what he can do to win.

## The map

The spacial dimension of the level is provided by the map. It is similar to a graph: the vertices of the graph are the
`rooms` and the edges are the `doors`. 

A `room` is a place, in which there can be items, characters, and where the action 
happens. A room has a descriptive text (an ambient) that is shown to the player when he enters. 
 
A `door` is a connexion between two `rooms`. The player simply crosses it to go from a room to an other. It can be locked:
if so, some conditions need to be met in order for the player to be able to cross the door.

## The scheduler

In this game, actions take some _time_. The central part of the engine that allows to keep track of the time is the scheduler.
Any action that needs to be ran in the future, or repeated regularly, is registered to the scheduler, that ensures that all
actions are ran at the appropriate time.

Player actions take some time, in general a few seconds. A small pause is created by the scheduler to simulate some time
passing. Indeed, the time goes faster in the game. We don't want a game hour to last an actual real hour.

## The characters   

The characters are all the "living" things of the game, player included. These are divided in two main categories. The NPCs
(non playable characters), and the PPCs (potentially playable characters). Both have a program (a routine they execute that
defines their behaviour) as well as triggers (some parts of the program that are ran when a specific event happens), but
the formers can also be controlled by the player. This means that the player can stop their program from running and just
control all their moves.

The main idea of the game will therefore be to use some characters to solve puzzles that you wouldn't be able to solve
on your own. 

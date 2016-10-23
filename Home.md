**Overview**

This is a prototype of the game I use for learning Unity and discovering general concepts of game development.

Basic game mechanics implemented so far:

- one playable level for testing
- Character changes attributes (size, jump power, push power) by collecting Pickups
- Character can push boxes when Fat attribute is "Chubby" (the more Chubby he is, he can do it more easily).
- Ice cream and Apple Pickups are spawned across the level. Collecting Ice Cream makes the character bigger, collecting -Apple makes him thinner.

**Basic game features implemented so far:**

- camera follows the Character
- level name is displayed on start
- level restarts on dying
- next level is triggered when player reaches far right side of the level
- canvas displays score and fat counters
- moving Spawners spawn Pickups: Ice Cream and Apple
- Pickups are animated to move up and down

**Game mechanics**

The player runs through 2D platform world and eats ice cream and apples. The more ice cream he eats, the bigger and stronger (but less mobile) he gets. The opposite goes for apples. Depending on how big he is, he can do or not do certain things in the world. This aids him in beating the level.

The player needs to reach certain size to beat the level. To make things more interesting, there should be multiple ways of playing (strategy) of beating the same level (e.g. to be able to beat the level taking Fat or Thin approach).

**Character size mechanics**

You can collect ice cream or vegetables. You can get thin or fat depending on what you collect. This gives you advantages and disadvantages. For example, a fat guy can move objects, launch balls from the leverage, but can't access narrow spaces. Thing guy can jump higher, get blown by the fan to reach high places, hide behind the tree to avoid enemy, access narrow spaces, etc.

Depending on your style (going fat or thin), the player should be able to pass the level both ways. This increases game replay ability. Ice cream and apples are sometimes spawned randomly so the player chooses what he needs to eat to advance the level.

**Future development ideas**

There should be a time countdown or target apple/ice cream amount to collect making the game more dynamic and increasingly  challenging (i.e. the Ice Cream could melt over time).
The player fat attribute could be carried to next level.
With running, the player could loose weight. 
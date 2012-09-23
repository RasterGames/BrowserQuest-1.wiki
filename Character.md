*Source file: [server/js/character.js](https://github.com/browserquest/BrowserQuest/blob/master/server/js/character.js)*

Extends `entity`.  `character` is extended by both the player and mob class. 

Properties
----------
*`orientation` -- `[Orientations]` Uses LEFT, RIGHT, UP, DOWN as defined by gametypes.js in the shared folder

*`attackers` -- `[array]` Stores `entity` objects of the current attackers at an index of the attacker `entity.id` number

*`target` -- `[number]` Is set to `entity.id` of the target to attack

*`basestate`

*`state`

*`maxHitPoints`

*`hitPoints`



Methods
-------
* `init(id, type, kind, x, y)`


**init(id, type, kind, x, y)**

Calls to `entity` superclass, sets a random `orientation` to a random direction, creates an empty list of attackers, and sets target to null. 
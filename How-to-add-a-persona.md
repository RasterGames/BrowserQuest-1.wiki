Here we are going to see which files to edit to add a new persona. To exemplify, we will follow up on the “[[How to add an item]]” article in which we created a “rosetta stone” item, to create an [epigraphist](http://en.wikipedia.org/wiki/Epigraphist) (nothing to do with the actual game…)

## Create your sprite
The logic behind the creation of the sprite is exactly the same as for an [[item|How to add an item]], except for a few details:
* of course the name of the file should not start with “item”.
* the player can perform various actions, each action will be associated to an animation, the png file should contain one line of sprites per action;
* as a consequence the .json file should define every action.

Therefore, in our example, we will create a series of ”epigraphist.png” spritesheets (in [client/img/1](https://github.com/browserquest/BrowserQuest/tree/master/client/img/1), [2](https://github.com/browserquest/BrowserQuest/tree/master/client/img/2) and [3](https://github.com/browserquest/BrowserQuest/tree/master/client/img/3)), growing in size and associate an [client/sprites/](https://github.com/browserquest/BrowserQuest/tree/master/client/sprites)epigraphist.json with all its actions.

To create a new action, it can reuse an animation line in the spritesheet or create a new one, but needs to be described in the .json file.

e.g.: For our epigraphist, we will create a scrutinize action : `"scrutinize": {"length": 4,"row": 9}`


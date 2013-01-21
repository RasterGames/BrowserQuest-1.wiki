This page is meant to guide you through the creation of a basic item.

## Draw a sprite
### General info
Every sprite in the game is present in three sizes conveniently put into the following folders:
* [client/img/1](https://github.com/browserquest/BrowserQuest/tree/master/client/img/1): smallest sprites, meant for a map with 16x16 pixels tiles;
* [client/img/2](https://github.com/browserquest/BrowserQuest/tree/master/client/img/2): medium sprites, meant for a map with 32x32 pixels tiles;
* [client/img/3](https://github.com/browserquest/BrowserQuest/tree/master/client/img/3): bigest sprites, meant for a map with 48x48 pixels tiles;
To keep inline with the visual style of the game, instead of drawing big sprites and then reducing them, one should create the sprites for the smallest map and enlarge them (with no extrapolation whatsoever).

### Create the image for your sprite
This should be a png file with transparent background containing all the "states" for your object's animations in a line. Each animation (action) is a line. The name of the png file should be explicit.
e.g.: rosettastone.png


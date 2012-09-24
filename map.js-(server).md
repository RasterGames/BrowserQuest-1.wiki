*Source file: [server/js/map.js](https://github.com/browserquest/BrowserQuest/blob/master/server/js/map.js)*

Extends `class` in the /lib subdirectory. 

Properties
----------
*`id` -- `[integer]` 

*`x` -- `[number]` 

*`y` -- `[number]`

*`width` -- `[number]` 

*`height` -- `[number]`

*`world` -- 

*`entities` -- [array]

*`hasCompletelyRespawned` -- [boolean]

Methods
-------
* `init(filepath)`

* `initMap(map)`

* `ready(f)`

* `_getRandomPositionInsideArea()`

* `removeFromArea(entity)`

* `addToArea(entity)`

* `setNumberOfEntities(nb)`

* `isEmpty()`

* `isFull`

* `onEmpty(callback)`

**init(filepath)**

Loads the JSON map file to a string if it exists, then calls `initMap(map)`

**initMap(map)**

Pulls in JSON info to local variables, such as width, height, collisions, etc. 

**ready(f)**

Sets the map to ready and loaded

**_getRandomPositionInsideArea()**

**removeFromArea(entity)**

**addToArea(entity)**

**setNumberOfEntities(nb)**

**isEmpty()**

**isFull**

**onEmpty(callback)**